# KindNest

Connecting Kindness - A community donation management application.

## Project Structure

The project is divided into two main components: `frontend` (Flutter app) and `backend` (Node.js API).

### Backend (`/backend`)
Handles the REST API, MongoDB connection, and business logic.
- `config/`: Configuration files and environment variables handling.
- `controllers/`: Request handlers for API endpoints.
- `models/`: Mongoose schemas (User, Donation, DonationRequest, DeliveryTask, Complaint, Feedback).
- `routes/`: API route definitions.
- `middleware/`: Custom Express middlewares (authentication, role validation, etc.).
- `utils/`: Helper functions and utility classes.

### Frontend (`/frontend`)
The mobile application built using Flutter.
- `lib/models/`: Dart data models corresponding to the backend entities.
- `lib/screens/`: UI screens organized by role and feature.
  - `auth/`: Login and Signup screens.
  - `beneficiary/`: Beneficiary dashboard and request pages.
  - `donor/`: Donor dashboard and donation history pages.
  - `volunteer/`: Volunteer deliveries dashboard.
  - `coordinator/`: Coordinator oversight dashboard.
  - `admin/`: Admin system oversight pages.
- `lib/services/`: API client services for communicating with the backend.
- `lib/widgets/`: Reusable uncoupled UI components (buttons, input fields, cards).
- `lib/utils/`: Constants, theme styling, and helper methods.
