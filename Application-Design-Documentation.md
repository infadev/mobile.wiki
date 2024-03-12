
The problem statement was to book mobile and release for testing team members. 

For implementation jdk17, springboot 3.2.3 and the H2 database are used. 

There are 3 tables which store information on Employee, Mobile and Bookings. In Employee table employee details are stored. In the Mobile table we store mobile inventory like name and quantity(this is an improvement made to the initial statement. We can store more than 1 mobile of a given type). Every time a booking is made Mobile inventory quantity is updated. 

The last entity is Booking where booking information is stored. BookingId, EmployeeId and MobileId form the composite key in the table. Other attributes are like date of booking and booking status. Booking status identifies whether a booking is "Booked" or "Released". In this way, we store the history also if we ever want to check past bookings. The controller provides two endpoints to get active as well as all bookings.

The code in such a way service layer for business logic, a facade layer which creates a facade for the repository layer. The rest of the code is self-explanatory. 

<img width="856" alt="Screenshot 2024-03-12 at 12 28 43 AM" src="https://github.com/infadev/mobile/assets/57114635/d643f1ec-64b9-44d2-9a2d-731976e0411d">







