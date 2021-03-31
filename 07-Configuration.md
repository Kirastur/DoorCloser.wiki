# Global settings
## Time: 5
The Time (in integer seconds) to allow the door to remain open.

## IgnoreIfInCreative: true
True if you want to ignore the door when the player is in creative mode.

## IgnoreIfSneaking: false
True if you want to ignore the door when the player is sneaking.

## SynchronizeDoubleDoor: true
Automatically open and close the second door when you click on one of the doors in a pair.

## OptimisticDoubleDoorSync: false
The synchonization of the double door is normally done one tick later then the player interact event to be sure that the open was not cancelled e.g. by permission or region. But this lead to the effect that in a paired door the second door opens one tick later. To get a better optical effect you can be optimistic and open the paired door at the same time as the original door (and close it just one tick later if the open was cancelled).

## PlaySound: true
True if the door/gate/trapdoor closing sound should be played.

# Materials
## TrapDoorBlocks:
List of all trapdoor types (materials) the DoorClose should care about.

## GateBlocks
List of all gate types (materials) the DoorClose should care about.

## DoorBlocks
List of all door types (materials) the DoorClose should care about.
