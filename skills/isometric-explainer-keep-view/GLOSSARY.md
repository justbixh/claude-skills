# Isometric explainer (keeps your view)

The vocabulary for describing an animated 3D isometric explainer of a system: things move between places, the camera flies between chapters, and the viewer can poke at it. The language is topic-neutral; topic words (Kafka "broker", "partition", etc.) belong only in a given explainer's labels.

## Language

### Story

**Explainer**:
One finished interactive page that teaches one topic through a sequence of chapters.
_Avoid_: video, animation, demo

**Chapter**:
One idea with its own eyebrow, title, camera view and scene.
_Avoid_: scene, slide, step

**Kept view**:
The viewer's own camera position and angle, carried from chapter to chapter until they reset it.
_Avoid_: locked camera, saved view

### Things on stage

**Actor**:
Anything that sends, receives or processes items (a service, a server, a warehouse, a cell).
_Avoid_: node (that's a helper name), service, component

**Source**:
An actor that items come from.
_Avoid_: producer, publisher, client

**Sink**:
An actor that items go to.
_Avoid_: consumer, subscriber, receiver

**Item**:
One unit of the thing that flows (a message, a request, a parcel). Shown as a cube. It is either **new** (not yet handled) or **done** (handled).
_Avoid_: message, event, packet, cube

**Log**:
An ordered row of items that grows at one end and is read from the other.
_Avoid_: queue, stream, partition, topic

**Panel**:
A floor area that groups actors or logs that live together (a machine, a region, a team).
_Avoid_: broker, container, zone

**Zone**:
A translucent floor overlay marking a logical group of actors (an autoscaling group, a team, a subscription). A panel is where things live; a zone is a grouping that can overlap or change.
_Avoid_: group, area

### State

**Failure**:
An actor that has stopped working, and the items it is losing.
_Avoid_: error, down, crash

**Idle**:
An actor present but with nothing assigned to it.
_Avoid_: inactive, unused
