---
layout: post
title: A practical approach to event sourcing, CQRS and DDD
author: Tadas Šubonis
date: '2026-12-31'
tags:
- event sourcing
- CQRS
- domain driven design
- software architecture
---

## Event sourcing

I have been meaning to write this post for a couple of years now. Most articles about event sourcing either stay at a very abstract level or immediately jump into Kafka clusters, distributed message brokers and eventual consistency across ten microservices. That makes the pattern look way heavier than it actually is.

You don't need distributed infrastructure to use event sourcing. You can run the whole thing inside a single web application backed by one regular database, and still get most of the benefits people talk about.

Quite a few years ago, we built a pupil performance monitoring application. The system collected data from several sources - grades, attendance records, national assessments and questionnaires filled out by pupils, parents and teachers. The goal was to spot emerging problems early and figure out when an intervention was needed.

The tricky part was that we had a pretty good idea of *what* data we needed to collect, while the business rules for interpreting that data kept changing. Domain experts would refine how questionnaire answers mapped to risk indicators, adjust what counted as a significant drop in grades, or add new views for teachers and principals. If we had stored only the latest derived state in standard CRUD tables, every change to those rules would have meant painful migrations - or worse, realising we had already thrown away the raw inputs we needed to recalculate historical results.

Event sourcing solved that cleanly. Instead of mutating a row in place and overwriting what used to be there, you store an append-only log of business events - facts about things that happened. The current state of any entity is just the result of folding its events in order.

To keep the examples concrete without getting bogged down in education-specific scoring rules, I'll use a shipping domain (`Shipment`) alongside the pupil monitoring experience throughout this post. Shipping is a great domain for this: packages get created, items are added, shipments are dispatched or cancelled, and the business rules around what's allowed at each step are immediately obvious.

Before diving into code, here is the high-level shape of the architecture we actually used:

```text
  READS (conventional REST)              WRITES (unified command endpoint)
  GET /api/shipments/{id}                POST /api/commands
           |                                      |
           v                                      v
  +------------------+                   +------------------+
  |  View Repository |                   |  CommandService  |
  | (persisted views)|                   |  & Handlers      |
  +------------------+                   +------------------+
           ^                                      | produces new Event(s)
           |                                      v
           |                             +------------------+
           |  updates views              |   EventService   |
           +-----------------------------| (loads history,  |
                                         |  replays queue,  |
                                         |  runs handlers)  |
                                         +------------------+
                                                  | appends new events
                                                  v
                                         +------------------+
                                         |  EventRepository |
                                         |  (append-only)   |
                                         +------------------+
```

The write path and the read path are completely separate (that's the CQRS part - Command Query Responsibility Segregation). Writes go through commands, produce events, reconstruct the aggregate in memory and update persisted views. Reads never touch the event log at all; they just query the view repositories directly.

## Domain driven design

Event sourcing plays very nicely with Domain-Driven Design because businesses rarely think in terms of database tables and `UPDATE` statements. They think in terms of processes and things that happened: a shipment was created, a grade was recorded, a questionnaire was submitted, an intervention was started. Entities and their current state are a consequence of those events.

If you want a refresher on the tactical DDD patterns (entities, aggregates, repositories, factories), I wrote a [Crash course on Domain-Driven Design]({% post_url 2022-07-31-crash-course-domain-driven-design %}) a while back. Here, the single most important concept is the **aggregate root**.

An aggregate root is the consistency boundary for a cluster of domain objects. In a shipping system, `Shipment` is an aggregate root - it owns its line items, destination address, dispatch status and history. In the pupil monitoring system, `Pupil` was the aggregate root for that pupil's profile, subject grades, questionnaire records and intervention scenarios.

In event sourcing, the aggregate root gives you a natural way to partition the event log. Every event carries an `aggregate_id`. When you want to process a change to shipment `A`, you don't load every event in the system - you only load the events where `aggregate_id == A`. That keeps individual event streams small, independent and fast to replay.

## Commands, Events, Entities and Aggregates

There is a simple but important distinction between **commands** and **events**:

- A **command** is a request to do something (`CreateShipmentCommand`, `DispatchShipmentCommand`). It expresses intent and can be rejected if the input is invalid or the business rules don't allow it.
- An **event** is a fact that has already happened (`ShipmentCreated`, `ShipmentDispatched`). It's named in the past tense, it's immutable, and once recorded it doesn't get rejected.

In our Python backend we used `attrs` (these days standard `dataclasses` work just as well, so I'll use `dataclasses` in the examples below for readability). Every event inherits from a small base class carrying metadata that the event loop needs:

```python
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Optional


@dataclass(frozen=True)
class Event:
    aggregate_id: str
    id: Optional[str] = None
    creation_datetime: datetime = field(default_factory=lambda: datetime.now(timezone.utc))
    source_event_id: Optional[str] = None
    is_saved: bool = False
    is_replay: bool = False
    is_transient: bool = False
    event_name: str = field(init=False)

    def __post_init__(self):
        object.__setattr__(self, "event_name", self.__class__.__name__)
```

Those boolean flags (`is_saved`, `is_replay`, `is_transient`) might look a bit unusual if you've only seen textbook event sourcing diagrams. They turn out to be very practical once you start dealing with derived events and external side effects like emails. We'll get to them shortly.

Let's define a few commands and events for our `Shipment` aggregate:

```python
@dataclass(frozen=True)
class CreateShipmentCommand:
    shipment_id: str
    destination: str


@dataclass(frozen=True)
class AddItemCommand:
    shipment_id: str
    sku: str
    quantity: int


@dataclass(frozen=True)
class DispatchShipmentCommand:
    shipment_id: str
    carrier: str


@dataclass(frozen=True)
class ShipmentCreated(Event):
    destination: str = ""


@dataclass(frozen=True)
class ItemAdded(Event):
    sku: str = ""
    quantity: int = 0


@dataclass(frozen=True)
class ShipmentDispatched(Event):
    carrier: str = ""
```

To route commands and events cleanly without giant `if isinstance(...)` chains, we used a small `@method_dispatch` decorator built on Python's `functools.singledispatch`:

```python
import functools


def method_dispatch(func):
    dispatcher = functools.singledispatch(func)

    def wrapper(*args, **kw):
        return dispatcher.dispatch(args[1].__class__)(*args, **kw)

    wrapper.register = dispatcher.register
    functools.update_wrapper(wrapper, func)
    return wrapper
```

With that in place, a `CommandHandler` validates incoming commands and yields `CommandResult` objects containing the resulting events (or even follow-up commands if one command needs to trigger another):

```python
@dataclass(frozen=True)
class CommandResult:
    event: Optional[Event] = None
    command: Optional[object] = None


class ShipmentCommandHandler:
    def __init__(self, shipment_repo, clock):
        self.shipment_repo = shipment_repo
        self.clock = clock

    @method_dispatch
    def apply(self, command):
        raise CommandNotSupported()

    @apply.register(CreateShipmentCommand)
    def _(self, command: CreateShipmentCommand):
        if not command.destination.strip():
            raise ValueError("Destination cannot be empty")

        yield CommandResult(
            event=ShipmentCreated(
                aggregate_id=command.shipment_id,
                destination=command.destination.strip(),
                creation_datetime=self.clock.get_now(),
            )
        )

    @apply.register(AddItemCommand)
    def _(self, command: AddItemCommand):
        if command.quantity <= 0:
            raise ValueError("Quantity must be positive")

        yield CommandResult(
            event=ItemAdded(
                aggregate_id=command.shipment_id,
                sku=command.sku,
                quantity=command.quantity,
                creation_datetime=self.clock.get_now(),
            )
        )

    @apply.register(DispatchShipmentCommand)
    def _(self, command: DispatchShipmentCommand):
        shipment = self.shipment_repo.find_one_by_id(command.shipment_id)
        if not shipment.items:
            raise ValueError("Cannot dispatch an empty shipment")
        if shipment.status != "packing":
            raise ValueError(f"Cannot dispatch shipment in status '{shipment.status}'")

        yield CommandResult(
            event=ShipmentDispatched(
                aggregate_id=command.shipment_id,
                carrier=command.carrier,
                creation_datetime=self.clock.get_now(),
            )
        )
```

Then the `Shipment` aggregate itself knows how to apply events to build up its state. Using `@dataclass(frozen=True)` with `replace()` keeps state transitions explicit and avoids accidental mutation bugs:

```python
from dataclasses import replace


@dataclass(frozen=True)
class ShipmentItem:
    sku: str
    quantity: int


@dataclass(frozen=True)
class Shipment:
    id: str
    destination: str
    status: str = "packing"
    carrier: Optional[str] = None
    items: tuple[ShipmentItem, ...] = ()
    last_updated: Optional[datetime] = None

    @classmethod
    def create(cls, event: ShipmentCreated) -> "Shipment":
        return cls(
            id=event.aggregate_id,
            destination=event.destination,
            last_updated=event.creation_datetime,
        )

    @method_dispatch
    def apply(self, event: Event) -> "Shipment":
        raise EventNotSupported()

    @apply.register(ItemAdded)
    def _(self, event: ItemAdded) -> "Shipment":
        new_item = ShipmentItem(sku=event.sku, quantity=event.quantity)
        return replace(
            self,
            items=self.items + (new_item,),
            last_updated=event.creation_datetime,
        )

    @apply.register(ShipmentDispatched)
    def _(self, event: ShipmentDispatched) -> "Shipment":
        return replace(
            self,
            status="dispatched",
            carrier=event.carrier,
            last_updated=event.creation_datetime,
        )
```

Notice how clean the `Shipment` class is. It doesn't know about HTTP, databases, queues or email servers. It just takes an event and returns the next state.

### IDs

I'm a big fan of randomly generated, client-assigned IDs. Some people still get uncomfortable with this and insist that the database should own ID generation via auto-increment sequences, but in an event-sourced system client-generated IDs make life noticeably easier.

When a client wants to create a new shipment (or a new pupil, or a new intervention scenario), the client generates the ID up front and includes it in the command:

```json
{
  "shipment_id": "01941b2c-8e3a-7d10-b2a1-9f3c4e5d6a7b",
  "destination": "Vilnius, LT"
}
```

Why does this matter so much here? First, there is no round-trip or centralized lock needed just to allocate an ID. Second, the client already knows the resource's URL (`/api/shipments/{shipment_id}`) the moment it sends the command, which simplifies UI code and makes retries much easier to reason about. Third, every event in our system needs an `aggregate_id` right from the start so the event log can be partitioned cleanly.

In our actual implementation we used BSON `ObjectId`s (which embed a timestamp in the leading bytes), so sorting events by `id` gave us chronological order for free. If I were building the same system today, I would use **UUIDv7** or **ULID** instead - they give you the same time-sortable property without tying your domain identifiers to a MongoDB/BSON library.

## Main Entity and Projection Views

A common misconception about event sourcing is that every time a user opens a page, the backend has to load and replay thousands of events to render the screen. You *can* do that, I guess, if you enjoy slow read endpoints and impossible SQL queries.

We did the opposite: **we reconstruct aggregates on writes, not on reads**.

In this setup, a reconstructed aggregate is a **temporary object**. It only lives in memory for the duration of handling a command (or running a batch replay). Once all events for that `aggregate_id` have been applied and the aggregate reaches its latest state, we pass it to one or more projection handlers, save the resulting state into view repositories, and throw the in-memory aggregate away.

Reads then go straight to those persisted view repositories. You can index them however you want, filter by status, teacher, school or date range, sort them, paginate them - all the things that are trivial on normal database tables/collections and painful on raw event logs.

Now, you *can* maintain a completely separate internal aggregate class and a separate read-model class. Sometimes that's worth it. What I found much simpler in practice is to **keep your main aggregate and your primary view aligned**.

In our pupil monitoring app, `Pupil` was both the aggregate we reconstructed during event processing and the main document we saved to `PupilViewRepository`. The aggregate temporarily held child lists while replaying events (`subject_records`, `questionnaire_records`, `scenarios`, `email_history`) so domain rules could inspect them - for example, calculating a subject's current grade average or checking whether a notification email had already been sent in the last 24 hours.

Right before saving the main `Pupil` view, the projection handler simply stripped out those heavy collections because they were persisted in their own dedicated view repositories:

```python
class PupilProjection:
    def __init__(self, pupil_repo):
        self.pupil_repo = pupil_repo

    def save(self, pupil):
        if pupil.is_deleted:
            self.pupil_repo.delete_one(pupil.id)
            return

        summary = replace(
            pupil,
            subject_records=(),
            questionnaire_records=(),
            scenarios=(),
            email_history=(),
        )
        self.pupil_repo.save(summary)
```

That saved us a huge amount of boilerplate mapping code while keeping the main view lean and fast to query.

## REST API

If you've ever tried mapping a rich domain model onto a strict CRUD REST API, you know how awkward it gets. In my [RESTful APIs introduction]({% post_url 2021-08-21-quick-practical-introduction-to-restful-apis-and-interfaces %}) and the DDD post, I complained about how `PUT /api/shipments/123` with a full JSON blob doesn't tell you *why* something changed or which business operation the user was trying to perform.

CQRS makes the HTTP layer refreshingly simple:

- **Reads** stay completely conventional REST: `GET /api/shipments`, `GET /api/shipments/{id}`, `GET /api/pupils/{id}/subject-records`. Standard URL hierarchy, standard JSON responses, straight from the view repositories.
- **Writes** don't use `POST`/`PUT`/`PATCH` on individual resource URLs at all. Instead, there is **one unified endpoint** for submitting commands: `POST /api/commands`.

In our backend, the client indicated which command it was sending via a custom `Content-Type` header (like `application/vnd.shipping.DispatchShipmentCommand+json`) and sent the command fields as JSON. The endpoint deserialized the payload into the matching command class, handed it to `CommandService`, and returned a simple acknowledgement (or a `Location` header / new version if you want the client to follow up):

```python
COMMAND_TYPES = {
    "application/vnd.shipping.CreateShipmentCommand+json": CreateShipmentCommand,
    "application/vnd.shipping.AddItemCommand+json": AddItemCommand,
    "application/vnd.shipping.DispatchShipmentCommand+json": DispatchShipmentCommand,
}


class CommandsResource:
    def __init__(self, command_service, converter):
        self.command_service = command_service
        self.converter = converter

    def post(self):
        command_cls = COMMAND_TYPES.get(request.content_type)
        if not command_cls:
            return {"error": "Unrecognized command"}, 400

        command = self.converter.structure(request.get_json(), command_cls)
        self.command_service.handle_command(command)
        return {"status": "received"}, 202


class ShipmentsResource:
    def __init__(self, shipment_repo, converter):
        self.shipment_repo = shipment_repo
        self.converter = converter

    def get(self, shipment_id=None):
        if shipment_id:
            shipment = self.shipment_repo.find_one_by_id(shipment_id)
            return self.converter.unstructure(shipment)

        shipments = list(self.shipment_repo.find_all_by())
        return self.converter.unstructure(shipments)
```

One small note in hindsight: using vendor `Content-Type` headers worked fine, though passing a `"command_type"` field in the JSON body (or `POST /api/commands/{command_name}`) is usually easier to debug with `curl` and browser dev tools. Either way, having one command entry point eliminates an entire category of awkward REST controller glue code.

## Processing events

This is the core of the whole system, and it's much smaller than people expect.

When `CommandService` receives a command, it passes it to the registered command handlers. Whichever handler supports that command type yields one or more `CommandResult`s containing new events, and hands them to `EventService.handle_events`.

Here is what `EventService` does for every batch of incoming events:

```text
  Incoming Event(s)
         |
         v
  Group by aggregate_id
         |
         v
  Load historical events from EventRepository (mark is_replay=True)
         |
         v
  Merge + sort by id + deduplicate -> event_queue (deque)
         |
         v
  +---------------------------------------------------------+
  | While event_queue is not empty:                         |
  |   1. Pop next event                                     |
  |   2. aggregate = aggregate.apply(event)  (if exists)    |
  |   3. For each EventHandler:                             |
  |        result = handler.apply(event, aggregate)         |
  |        (if result has a follow-up event, append to queue)|
  |   4. Append event to events_to_save                     |
  +---------------------------------------------------------+
         |
         v
  Save new events (skip is_saved=True and is_transient=True)
         |
         v
  Run ProjectionHandlers for type(aggregate) -> save views
```

And here is a simplified version of the actual loop we ran in production:

```python
from collections import deque
from dataclasses import replace
from itertools import groupby
from operator import attrgetter


@dataclass(frozen=True)
class EventResult:
    aggregate: object = None
    event: Optional[Event] = None


class EventService:
    def __init__(self, event_repo, event_handlers, projection_handlers, clock):
        self.event_repo = event_repo
        self.event_handlers = event_handlers
        self.projection_handlers = projection_handlers
        self.clock = clock

    def handle_events(self, events):
        if not events:
            return []

        events = [self._assign_id(e) for e in events]
        events.sort(key=attrgetter("aggregate_id"))
        processed = []

        for aggregate_id, group in groupby(events, attrgetter("aggregate_id")):
            former = [
                replace(e, is_replay=True)
                for e in self.event_repo.find_all_by(aggregate_id=aggregate_id)
            ]

            combined = sorted(former + list(group), key=attrgetter("id"))
            seen = set()
            unique_events = []
            for e in combined:
                if e.id not in seen:
                    seen.add(e.id)
                    unique_events.append(e)

            event_queue = deque(unique_events)
            aggregate = None
            events_to_save = []

            def process_result(result):
                if isinstance(result, EventResult):
                    if result.event:
                        event_queue.append(result.event)
                    return result.aggregate
                return result

            while event_queue:
                event = event_queue.popleft()

                if aggregate is not None:
                    try:
                        aggregate = process_result(aggregate.apply(event))
                    except EventNotSupported:
                        pass

                for handler in self.event_handlers:
                    try:
                        result = handler.apply(event, aggregate)
                        if inspect.isgenerator(result):
                            for item in result:
                                aggregate = process_result(item)
                        else:
                            aggregate = process_result(result)
                    except EventNotSupported:
                        pass

                events_to_save.append(event)

            self._store_events(events_to_save)
            self._update_projections(aggregate)
            if aggregate is not None:
                processed.append(aggregate)

        return processed

    def _store_events(self, events):
        to_save = [
            replace(self._assign_id(e), is_saved=True)
            for e in events
            if not e.is_saved and not e.is_transient
        ]
        if to_save:
            self.event_repo.save_all(to_save)

    def _update_projections(self, aggregate):
        if aggregate is None:
            return
        for aggregate_type, handler in self.projection_handlers:
            if type(aggregate) is aggregate_type:
                handler.save(aggregate)
```

A few things are worth pointing out in this loop:

1. **Creation is just another event handler.** When `ShipmentCreated` arrives, `aggregate` is still `None`, so `aggregate.apply(event)` is skipped and `ShipmentEventHandler` creates the initial `Shipment` instance and returns it.
2. **Events can produce additional events.** Because `event_queue` is a `deque` and `process_result` appends `result.event` to the queue, processing one event can emit follow-up events that are processed in the very same pass. We used this all the time - for instance, a new grade arriving could emit a `GradeDeteriorated` event, which in turn triggered an email notification handler.
3. **No message broker required.** Everything runs synchronously in-process in a predictable order. You can step through the entire chain in a debugger.

One thing I'd tighten up today: in our original code, `self._store_events(events_to_save)` ran inside a `finally` block. That meant if a handler crashed halfway through the queue, events processed before the crash could still get saved while projections never updated. Unless you have a very specific reason to keep partial progress, it's cleaner to only persist new events once the queue finishes cleanly - and if you're using a relational database like Postgres, wrap storing the events and updating the projections in a single transaction.

## External dependencies

If aggregates are pure, temporary domain objects, where do external services and messy calculations live?

That's what the injectable **event handlers** in `self.event_handlers` are for. Unlike aggregates, event handlers are singletons managed by a dependency injection container. They can take repositories, scoring services, external API clients or factories in their constructor.

In the pupil monitoring system, when a `QuestionnaireDataReceived` event arrived, the `Pupil` aggregate didn't parse raw questionnaire JSON or run ten different psychological/academic inference models. Instead, `PupilEventHandler` had all those inference services injected into it. It parsed the raw payload, computed the updated profile, applied the result to the `Pupil` aggregate, and compared the new profile against the previous one. If anything had deteriorated, it returned an `EventResult` carrying a new `PupilDetailsDeteriorated` event.

When constructing an object itself requires external dependencies - like rendering templates, translating labels, or pulling configuration - use a **Factory**. In our codebase, `EmailFactory` took an MJML template renderer and a translation service so the event handler didn't have to care about HTML strings or localization:

```python
class ShipmentNotificationFactory:
    def __init__(self, template_renderer, tracking_url_builder):
        self.template_renderer = template_renderer
        self.tracking_url_builder = tracking_url_builder

    def create_dispatched_email(self, shipment: Shipment, recipient_email: str) -> Email:
        tracking_url = self.tracking_url_builder.for_shipment(shipment.id, shipment.carrier)
        html = self.template_renderer.render(
            "shipment_dispatched.html",
            shipment_id=shipment.id,
            carrier=shipment.carrier,
            tracking_url=tracking_url,
        )
        return Email(
            name="shipment_dispatched",
            to_email=recipient_email,
            subject=f"Your shipment {shipment.id} is on the way",
            html_part=html,
        )
```

Keeping object assembly in a factory and external orchestration in injectable handlers keeps the aggregate classes small and easy to test.

## Sending emails

External side effects - sending emails, calling webhooks, charging credit cards - are where naive event sourcing implementations tend to hurt themselves.

Remember that on every write (and whenever we reprocess history), we replay *all* past events for that aggregate. If event #4 in a pupil's history triggered a warning email to the school principal, you definitely don't want that email to be sent again every time the pupil gets a new grade.

We handled this with three pieces working together:

1. **Transient derived events (`is_transient=True`).** When a handler detects a condition from incoming data - say, a grade dropped by a full point compared to the previous year's average, or a shipment missed its delivery SLA - it emits a derived event with `is_transient=True`. Because it's transient, `EventService` processes it through the queue but **never saves it** to the event repository. If the detection rule changes later, old false-positive alerts aren't sitting in your event log.
2. **Checking `event.is_replay`.** When the `EmailEventHandler` sees a derived event (like `GradeDeteriorated` or `ShipmentDelayed`), it immediately returns if `event.is_replay` is `True`. It also checks `aggregate.email_history` to avoid sending the same notification repeatedly within a cooldown window (for example, once per 24 hours).
3. **Persisting the side effect as an `EmailSent` event.** When an email actually needs to go out, the handler doesn't just fire and forget - it yields an `EmailSent` event (which *is* persisted, `is_transient=False`). When `EmailSent` is applied, it appends an `EmailRecord` to `aggregate.email_history`, and calls `email_gateway.send(...)` only if `not event.is_replay`.

```python
@dataclass(frozen=True)
class ShipmentDelayed(Event):
    hours_late: int = 0
    is_transient: bool = True


@dataclass(frozen=True)
class EmailSent(Event):
    email: Email = None
    record: EmailRecord = None


class EmailEventHandler:
    def __init__(self, email_factory, email_gateway, customer_repo):
        self.email_factory = email_factory
        self.email_gateway = email_gateway
        self.customer_repo = customer_repo

    @method_dispatch
    def apply(self, event, aggregate=None):
        raise EventNotSupported()

    @apply.register(ShipmentDelayed)
    def _(self, event: ShipmentDelayed, shipment: Shipment):
        if event.is_replay:
            return shipment

        if shipment.was_notified_recently("shipment_delayed", hours=24, now=event.creation_datetime):
            return shipment

        customer = self.customer_repo.find_one_by_id(shipment.customer_id)
        email = self.email_factory.create_delay_notice(shipment, customer.email)

        yield EventResult(
            aggregate=shipment,
            event=EmailSent(
                aggregate_id=shipment.id,
                email=email,
                record=EmailRecord(name=email.name, sent_at=event.creation_datetime),
            ),
        )

    @apply.register(EmailSent)
    def _(self, event: EmailSent, shipment: Shipment):
        updated = replace(shipment, email_history=shipment.email_history + (event.record,))

        if not event.is_replay:
            self.email_gateway.send(event.email)

        return updated
```

On every future replay, `EmailSent` rebuilds `shipment.email_history` accurately (so throttling and audit history keep working) without ever touching `email_gateway`.

Now, to be completely honest about the weakness here: calling `self.email_gateway.send(...)` synchronously inside an event handler means that if the email provider times out - or the process crashes right after sending the email but before `EmailSent` is written to the database - you can end up sending an email without recording it, or failing the whole write. We even had a `# TODO Probably it should be a command` comment sitting on `EmailSent` in our codebase. For a low-volume internal tool it was fine in practice; if I were building a system where delivery guarantees mattered, I'd write an outbox record in the same transaction as the event and let a background worker send the email.

## Projections

Because `EventService` simply loops over all projection handlers registered for an aggregate's type, a single aggregate can feed **multiple views** tailored to different queries.

In the pupil monitoring system, one `Pupil` aggregate updated four separate view repositories:

```python
projection_handlers = [
    (Pupil, pupil_summary_projection),
    (Pupil, pupil_subject_records_projection),
    (Pupil, pupil_questionnaires_projection),
    (Pupil, pupil_scenarios_projection),
]
```

Each projection pulled out only the slice it cared about. The main `Pupil` view held summary fields and current averages so dashboards could list an entire class in one query. The `SubjectRecord` projection saved individual grade and attendance rows so we could plot timelines and filter by subject. The `Scenario` projection saved intervention plans so teachers could query active actions across all their pupils.

In our shipping example, a single `Shipment` aggregate could update a `ShipmentSummaryView` for customer tracking, a `WarehousePickListView` for items still in `"packing"` status, and a `CarrierDispatchView` for daily handoff manifests:

```python
class WarehousePickListProjection:
    def __init__(self, picklist_repo):
        self.picklist_repo = picklist_repo

    def save(self, shipment: Shipment):
        if shipment.status != "packing":
            self.picklist_repo.delete_one(shipment.id)
            return

        self.picklist_repo.save(
            PickListEntry(
                shipment_id=shipment.id,
                destination=shipment.destination,
                items=shipment.items,
            )
        )
```

This is where CQRS really pays off. If the frontend needs a new view or a new filterable field, you don't write a tricky backfill migration against production tables. You add or modify a projection handler, wipe that view table if needed, and replay the events.

## Changing the business rules

This was the single biggest win we got out of event sourcing on the pupil monitoring project.

Because we stored the raw inputs - every grade record, every questionnaire response - as immutable events, changing how we interpreted them was straightforward. When domain experts decided that a certain questionnaire scale should be weighted differently, or that a different threshold should flag a subject as deteriorating, we updated the inference code or aggregate logic, deployed it, and ran a reprocessing script over the affected aggregates:

```python
def reprocess_all(aggregate_ids, event_repo, event_service):
    for aggregate_id in aggregate_ids:
        events = [
            replace(e, is_replay=True)
            for e in event_repo.find_all_by(aggregate_id=aggregate_id, sort=True)
        ]
        event_service.handle_events(events)
```

Every historical event was replayed through the new business rules, every projection was regenerated with the updated calculations, and because every event had `is_replay=True`, no duplicate emails were sent.

You can capture data today while your understanding of the domain is still rough, and refine the interpretation months later without losing historical accuracy. That's hard to beat in a domain where the rules are still being discovered.

## Testing

An unexpected bonus of storing partitioned event streams is how good it makes debugging and regression testing.

Normally, when a weird bug happens in production for one specific customer or pupil, reproducing it locally is a chore - you have to guess what sequence of actions put the database into that state and manually recreate rows across five tables.

With event sourcing, an aggregate's entire state is completely determined by its events. Whenever something went wrong for a particular pupil in production, we exported that single `aggregate_id`'s events to a gzipped JSON file, dropped it into `tests/files/`, and wrote an integration test that replayed those exact events against a clean database with a mock `EmailGateway` and a fixed `Clock`:

```python
def test_grade_drop_sends_one_notification_and_throttles_duplicates():
    email_module = MockEmailGatewayModule()

    with given([
        prepare_api_server(modules=[email_module]),
        clean_databases(),
        apply_events(
            event_data_source("files/aggregate_5d7bbd35_events.jsona.gz"),
            aggregate_id="5d7bbd35",
            save_events=True,
        ),
    ]) as context:
        command_service = context.injector.get(CommandService)

        with when("two low grades are recorded on the same day"):
            command_service.handle_command(
                AddSubjectGradeCommand(pupil_id="5d7bbd35", subject="Math", grade=4)
            )
            command_service.handle_command(
                AddSubjectGradeCommand(pupil_id="5d7bbd35", subject="Math", grade=4)
            )

        with then():
            assert len(email_module.sent_emails) == 1
```

Being able to replay real production histories locally turned hours of guesswork into five-minute bug fixes - and left us with a regression test built on real data rather than synthetic fixtures.

## What's the catch?

Event sourcing isn't free, and if you apply it to the wrong problem it will make your life noticeably worse. Here are the limitations you actually run into.

### Writes

Every write loads and replays the *entire* event history for that aggregate.

If an aggregate has 20 or 300 events over its lifetime (a shipment, an order, a pupil's school year), replaying them in Python takes a few milliseconds and you'll never notice. If an aggregate accumulates 50,000 events - say, a high-frequency IoT sensor, a busy bank ledger, or a clickstream - writes will get slower and slower over time.

The textbook answer is **snapshots**: periodically save the aggregate's state at event N so you only have to replay events after N. We never needed snapshots because our aggregates stayed small. Honestly, if you already know on day one that your aggregates will have huge event histories and high write throughput, that's usually a sign to reconsider whether event sourcing is the right tool for that entity.

### Concurrent updates

Look closely at the `EventService.handle_events` loop above and ask yourself what happens if two requests submit commands for the *same* `aggregate_id` at the exact same time.

Both requests load the same historical events, both validate against the same old state, and both append their new events. You can easily end up with two conflicting events - for example, a shipment that gets both cancelled and dispatched, or two active intervention scenarios created at once. (In fact, we ran into duplicate scenario creation in production and ended up with a workaround inside `apply` to close any previous active scenario.)

If I were building this again, I would add **optimistic concurrency control** from the start: give each event a monotonically increasing `version` per `aggregate_id`, put a unique constraint on `(aggregate_id, version)` in the event store, and have writes check that no new events were appended while the command was being processed. On a conflict, either retry the command or return HTTP `409 Conflict`.

### Changing the events

Because events are immutable and stay in the database forever, schema changes hurt more than they do in a regular CRUD app. If you rename a field, change a type, or split an event class in two, deserializing old events from two years ago will blow up.

In practice, you have to treat your event schema like a public API:

- Prefer additive changes: add new fields as optional with sensible defaults.
- When you *must* change structure, either introduce a new event class (`ShipmentCreatedV2`) and handle both in your aggregate, or add a small upcasting step in `EventRepository` that transforms old JSON payloads into the new shape on read.

And, as we saw with emails, any side effect wired into an event handler is a potential footgun during replays. Keep side effects isolated, explicit, and guarded against `is_replay`.

## Would I use it again?

Yes - for the right kind of system.

If I'm building a straightforward CRUD app where the domain is well understood and nobody cares about historical recalculation, I wouldn't bother with event sourcing. Standard tables and repositories are simpler and faster to write.

Where this practical, single-process event sourcing + CQRS setup shines is when:

- You know what data you need to capture, but the business rules for interpreting it are still evolving.
- Audit history and understanding *how* an entity reached its current state actually matter.
- You need multiple, query-heavy read views that will change shape over time.
- Each aggregate has a bounded, moderate number of events and write volume isn't extreme.

You don't need Kafka or a team of twenty engineers to get those benefits. A single event table partitioned by `aggregate_id`, a hundred-line replay loop, injectable handlers for external dependencies, and persisted view repositories will take you surprisingly far.
