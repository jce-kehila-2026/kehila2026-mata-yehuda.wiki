# Architecture Design

---

---


<img width="1024" height="1536" alt="ChatGPT Image May 9, 2026, 06_47_36 PM (4)" src="https://github.com/user-attachments/assets/105d941e-cb05-47da-80b7-556fe46ba535" />


## 1. Presentation Layer (UI / Screens)

This layer contains all the screens that the users interact with.

### Public Users (No Login)
- Courses Page
- Course Details Page
- Registration Page
- Payment Page

### Staff / Employees
- Admin Dashboard
- Courses Management
- Registrations Management
- Participant Information Form
- Attendance Management
- Messages / SMS

### Instructors / Course Leaders
- My Courses
- Attendance Page

### Volunteers
- Volunteer Dashboard
- Availability
- My Requests / Matches

### Public Home Help
- Home Help Request Page


## 2. Service Layer  
Business Logic + Data Access

This layer contains the main services of the system.

### Main Services
- AuthService
- CourseService
- RegistrationService
- PaymentService
- ParticipantService
- AttendanceService
- VolunteerService
- HomeHelpService
- MatchingService
- MessageService
- AdminService


## Business Rules

- Registrations remain pending until staff approval.
- Cash payments are completed on the activity day.
- Users can cancel up to 48 hours before the activity.
- Volunteers are matched based on preferences and availability.
- Partial matching is used if no exact match is found.
- Instructors can access only their assigned activities.


## Data Access Layer (Repositories)

This layer stores and retrieves data from the database.

### Repositories
- UserRepository
- CourseRepository
- RegistrationRepository
- PaymentRepository
- ParticipantRepository
- AttendanceRepository
- VolunteerRepository
- HomeHelpRepository
- MessageRepository
- LogRepository


## 3. Data Source Layer

The system uses a database to store all system information, including users, courses, registrations, payments, attendance, volunteers, home-help requests, messages, and logs.


![Architecture Diagram](https://github.com/user-attachments/assets/b085f045-ab6d-41b4-ad3a-0fffe9880c1f)
