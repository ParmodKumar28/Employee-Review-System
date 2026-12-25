# Employee Review System

A web app for peer performance reviews. Admins choose who reviews whom, employees write feedback for their colleagues, and everyone can read the feedback they have received.

**Live demo:** https://employee-review-system-r8tw.onrender.com/api/employee/register<br>
**Video walkthrough:** https://youtu.be/mvHhUozvC0w

![Admin dashboard](docs/screenshots/admin.png)

## Features

**Employees**

- Sign up and log in
- Write feedback for the colleagues assigned to them
- See the feedback they have received and given

**Admins**

- Dashboard with employee, pending and completed feedback counts
- Assign one employee to review another
- Add, edit and remove employees, or promote them to admin
- View all pending and completed feedback
- Give feedback too, and edit it later

## Screenshots

**Assign a review**

![Assign feedback form](docs/screenshots/assign.png)

**Write feedback**

![Employee writing feedback](docs/screenshots/give-feedback.png)

**Feedback received and given**

![Employee feedback page](docs/screenshots/my-feedback.png)

**Manage employees**

![All employees page](docs/screenshots/employees.png)

**All feedback**

![Completed and pending feedback](docs/screenshots/all-feedback.png)

## Tech Stack

| Part | Technology |
| --- | --- |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Pages | EJS, Bootstrap 5 |
| Login | express-session, bcrypt |

## Getting Started

You need [Node.js](https://nodejs.org) and a MongoDB database (local or Atlas).

```bash
git clone https://github.com/ParmodKumar28/Employee-Review-System.git
cd Employee-Review-System
npm install
```

Create a `.env` file in the main folder:

```env
PORT=3000
MONGO_DB=mongodb://127.0.0.1:27017/employee-review
```

Start the app:

```bash
node index.js
```

Open `http://localhost:3000`. Choose the **Admin** role when you sign up to try the admin side.

## Main Routes

| Route | Page |
| --- | --- |
| `/api/employee/register` | Sign in and sign up |
| `/api/employee` | Employee home |
| `/api/feedback/assigned` | Feedback to write |
| `/api/feedback/received` | Feedback received and given |
| `/api/admin` | Admin dashboard |
| `/api/admin/assign` | Assign a review |
| `/api/admin/employees` | Manage employees |
| `/api/feedback/employees-feedback` | All feedback |

## Project Structure

```
Employee-Review-System/
├── config/           # MongoDB connection
├── public/           # CSS and logo
├── src/
│   ├── features/
│   │   ├── admin/    # Dashboard, assigning and employees
│   │   ├── employee/ # Sign up, login and employee records
│   │   └── feedback/ # Writing and viewing feedback
│   ├── middlewares/  # Login check
│   └── views/        # EJS pages
└── index.js          # App entry point
```

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
