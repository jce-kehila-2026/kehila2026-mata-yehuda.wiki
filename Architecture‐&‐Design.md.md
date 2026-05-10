---

---

<img width="1024" height="1536" alt="ChatGPT Image May 9, 2026, 06_47_36 PM (4)" src="https://github.com/user-attachments/assets/105d941e-cb05-47da-80b7-556fe46ba535" />


# Presentation Layer

The Presentation Layer manages all user interactions. It displays pages, captures user input, and shows feedback or errors.

## Key Components:

- Login Screen  
- Courses Page  
- Course Details  
- Registration Page  
- Payment Page  
- Admin Dashboard  
- Instructor Attendance Page  

# Service Layer

The Service Layer handles the application logic and coordinates the system processes. It receives requests from the UI and interacts with the database.

## Key Components:

- AuthService  
- Login Use Case  
- Register to course  
- Payment process   
- Cancel Unpaid Registration  
- AttendanceService
- Admin managment 

# Business Rules

The Business Rules define the logic and constraints of the system.

## Key Components:

- Regular users log in with standard credentials  
- Staff members log in using a special password  
- If payment method is credit card → registration is confirmed  
- If payment method is cash → registration is reserved temporarily  
- If payment is not completed before the registration deadline → registration is cancelled  
- Course attendance is managed by the instructor  

# Data Layer

The Data Layer is responsible for storing and retrieving system data, as well as communicating with external services.

## Key Components:

- Users  
- Courses  
- Registrations  
- Payments  
- Attendance  
- Categories  
- Images  
- Messages / Notifications  

### External APIs:
- Payment API  
- SMS / Notification API  

![Architecture Diagram](https://github.com/user-attachments/assets/b085f045-ab6d-41b4-ad3a-0fffe9880c1f)
