## Multiple Schedules
This describes a **work in progress**.

One goal of Thing is to expand it from a University-only scheduling system
into a more general purpose entire-event scheduling system.  Battlefields,
Performing Arts, and any other thing that has a coordinated scheule should
be able to add events and assign them times and locations.

For Pennsic 42, we decided late in the implementation cycle to add any
events desired to the schedule, all of which became part of the University
schedule.  This was a little messy and confusing.

I believe having multiple schedules is a worthy goal, but they should remain
separate, published as a stand-alone item.  The University should have its
own schedule, Performing Arts theirs, Courts theirs, etc.  Each of these
scheduling systems has some characteristics in common:

### Schedules

Schedules are created by a site administrator.

* Schedules have a unique name.
* A list of scheduling administrators.  These are the people who
add tracks, coordinators, etc.
* Schedules have a list of days which they will accept events for.

### Tracks

Tracks are created by a schedule administrator.

* Tracks have unique names (within that schedule)
* Tracks have track coordinators.
* Tracks have a list of locations they may schedule into.

### Locations

Locations are created by a site admin.

* Locations have unique names.
* Locations have a list of tracks they are able to be scheduled into.
* Locations have certain tags, such as:  "tent", "power", "water", etc.

