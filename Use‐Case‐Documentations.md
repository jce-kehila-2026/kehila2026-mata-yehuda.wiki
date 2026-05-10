## System Actors

1. **User** – A user who browses activities and registers for events without creating an account.

2. **Staff Member** – A staff member of the association who manages activities and registrations.

3. **External Payment Systems** – A third-party payment service that processes online payments for paid activities.

4. **DB** - External Data Storage Service


## Use-Case UML

The system includes the following main use cases:

User:
- View Activities 
- View Monthly Calender
- Send Request
- Register to Activities
- Payments extends : 
   - Pay by Credit Card 
   - Pay by PayPal
   - Pay by Bit
   - Pay Cash
- Cancel the registration 

Staff Member:
- Staff login 
- View requests 
- Manage cancelled registration 
- Manage activities extends : 
   - Send notification 
   includes : 
   - update monthly calendar 
- Add staff member
- Filter the data
- Manage activity registration 
- Check attendance 
- View statistics 

Volunteer:
- Register as Volunteer 
- Select Help types
- Set Availability
- Select Languages

## Use Case Diagram

<img width="513" height="693" alt="צילום מסך 5786-08-23 ב-16 20 47" src="https://github.com/user-attachments/assets/cd654bb8-1775-48f4-9e78-8db9229e9c00" />


## UC1 – View Monthly Calendar

**Primary Actor:** User  
**Preconditions:** The website is available.  
**Postconditions:** The monthly calendar is displayed.
[Copy of Blank diagram.pdf](https://github.com/user-attachments/files/27566871/Copy.of.Blank.diagram.pdf)


### Basic Flow:
1. The user clicks the Calendar button.
2. The system displays the current month with marked activities.
3. The user may navigate to another month.

### Exception Flows:
- If there are no activities in the selected month, the system displays a "No activities available" message .

## UC2 – Payments
**Primary Actor:** User
**Supporting Actor:** External Payment System
**Preconditions:** A pending registration exists.
**Postconditions:** Payment status is updated.


### Basic Flow:
1. The user chooses a payment method.
2. The system redirects the user to the selected payment service.
3. The user enters the required payment details.
4. The payment service processes the transaction.
5. The payment result is returned to the database system.
6. The system updates the registration status accordingly.

### Extensions:
1. UC2.1 – Pay with Credit Card
2. UC2.2 – Pay with PayPal
3. UC2.3 – Pay with Bit
4. UC2.4 – Pay with Cash

### Exception Flows:
- If payment fails, the system displays an error message.
- If the payment service is unavailable, the system asks the user to try again later.

## UC3 – Manage Activities

**Primary Actor:** Staff Member.
**Preconditions:** The Staff Member is authorized.  
**Postconditions:** Activities are updated in the system.

### Basic Flow:
1. The Staff Member opens the management panel.
2. The Staff Member creates, edits, or deletes an activity.
3. The system validates the data.
4. The system saves changes and updates the calendar.

### Exception Flows:
- If invalid data is entered, the system displays an error message.

## UC4 – Manage Activity Registration
**Primary Actor:** Staff Member
**Supporting Actors:** DB
**Preconditions:** Staff Member is authorized (logged in). Activities exist.
**Postconditions:** Registration list is displayed and changes (if any) are saved.

### Basic Flow:
1. Staff Member opens the management panel.
2. Staff Member selects an activity.
3. The system displays all registrations for that activity (name, phone, status, payment, attendance flags).
4. Staff Member filters/sorts registrations (optional).
5. Staff Member updates a registration status (e.g., cancel / mark as paid / move to waitlist).
6. The system validates the change.
7. The system saves the update in the DB and shows a success message.
   
### Exception Flows:
- If DB is unavailable → system shows “Try again later” and no changes are saved.
- If Staff Member is not authorized → access denied.
- If 15 minutes pass without any activity while the user is logged in, the system signs them out.

## UC5 – Check Attendance
**Primary Actor:** Staff Member
**Supporting Actors:** DB
**Preconditions:** Staff Member is authorized. The activity exists and has registrations.
**Postconditions:** Attendance is updated for selected participants.

### Basic Flow:
1. Staff Member selects an activity from the management panel.
2. The system displays the list of registered participants.
3. Staff Member marks participants as “Present/Absent”.
4. The system saves attendance results in the DB.
   
### Exception Flows:
- If no registrations exist → system displays “No participants registered”.
- If saving fails → system shows an error and keeps previous attendance state.
  










