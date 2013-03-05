## 2013-03-04

### Admin

* Update class location options when the track changes
* Fix a defect which allowed locations of "Yes" or "No" when there was no track assigned.

### Classes

* Increase allowed session count from 4 to 10
* Send email to admin and the instructor on class creation

## 2013-03-03

### Track Coordinator

* #34 Multiple tracks are allowed for coordinators.
* (partial #35) Locations are limited to coordinator-allowed locations.
* #23 Added a second submit and cancel button near the top of the class form, to make it easier than having to scroll a lot.
* #26 Added more track names and locations.

### Admin

* #32 Instructor session limits can be changed.

### Classes

* #30 Private Camp and Merchant Area classes are handled differently.  They now allow one or the other (or none) to be set, giving more detail to the coordinators.
* #25 Default track for all newly added classes is "Pennsic University"

## 2013-03-02

### Track Coordinator

* Times and locations can now be set on classes.
* Multiple instances of classes are supported, each with their own time and location.

### Admin

* Administrators can now do anything a track coordinator can do, including scheduling.
* Email addresses for "all instructors" and "all track coordinators" can be found under the Admin menu.

### Classes

* Classes have instances of classes, which defines a time and a location.
* Location is optional if the class is scheduled to be in a camp or a merchant; in this case, it should be left blank.
* Inputting of date and time is crude, but may be improved later.
* Ensure that not only must a user be a coordinator to modify someone else's class, but they are a coordinator for the track the class belongs to.

## 2013-02-25

### Track Coordinator

* Added a track coordinator listing page, which shows relevant information about the classes which they are able to manage.
* Tract coordinators can edit any class under their track, including marking classes as "approved."  Approved classes will soon be able to be scheduled.
* Under the "track" menu, multiple ways to list classes are available:  all under track, approved, not approved, etc.

### Admin

* Administrators can edit any class, anywhere.

## 2013-02-24

### Admin

* Administrators can edit user names, email addresses, etc.
* Administrators can assign a track to a user, which turns them into a track coordinator for that specific class.
