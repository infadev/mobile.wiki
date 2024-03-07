
The problem statement was to book mobile and release for testing team members. 

There are 3 tables which store information on Employee, Mobile and Bookings. In Employee employee details are stored. In the Mobile table we store mobile inventory like name and quantity(this is an improvement made to the initial statement. We can store more than 1 mobile of a given type). Every time a booking is made Mobile inventory quantity is updated. 

The last entity is Booking where booking information is stored. BookingId, EmployeeId and MobileId form the composite key in the table. Other attributes are like date of booking and booking status. Booking status identifies whether a booking is active or released. In this way, we have a history also we if ever wanted to check past bookings. The controller provides two endpoints to get active as well as all bookings.





