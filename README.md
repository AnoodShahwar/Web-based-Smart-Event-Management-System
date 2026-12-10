<div align="center">

<img src="docs/banner.png" alt="WSEMS: Web-based Smart Event Management System" width="100%"/>

<br/>

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-OPEN_WSEMS-0D9488?style=for-the-badge)](https://wsems-uok.web.app/)
![Built with](https://img.shields.io/badge/BUILT_WITH-FLUTTER_WEB-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/BACKEND-FIREBASE-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Roles](https://img.shields.io/badge/ROLES-STUDENT_%2B_ADMIN-0D9488?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-DEPLOYED-brightgreen?style=for-the-badge)

### No more missing events because they were buried in a WhatsApp group. 🎓

*Discover. Participate. Lead.*

**[▶ Open the live site](https://wsems-uok.web.app/)** (best on your phone)

</div>

---

## 🤔 The Problem

University events get posted across WhatsApp groups, Instagram stories and physical notice boards, and students still miss them. Organizers lose track of who is coming. Admins have no view of what's happening on campus.

## ✨ The Solution

**WSEMS** is a web app with one feed of events and two roles. **Students** browse, filter by department and mark themselves as attending. **Admins** create and manage events, see every user, and watch a live dashboard.

> 🎓 A course project, designed for the University of Karachi. Not an official university product.

---

## 🚀 Features

| | Feature | What it does |
|---|---|---|
| 🔐 | **Role-based access** | Students and admins each get their own screens, and protected routes keep them apart. |
| 📅 | **Real-time event feed** | Events appear as soon as an admin adds them, with type, price and attendance counts. |
| 🏷️ | **"New" and "Coming Soon" ribbons** | Fresh events get a ribbon, and events without a date are marked clearly. |
| 🏫 | **Department filter** | Type-ahead search to find events from any department. |
| ✅ | **One-tap attendance** | Press "I'm Attending" on an event and the count goes up. |
| 🔖 | **My Events** | Everything a student has signed up for, in one list. |
| 📝 | **Event form** | Admins set the title, description, location, department, category, free or paid, and a date and time (or switch on "Coming Soon"). |
| 🗂️ | **Event management** | Admins create, edit and delete events. |
| 📊 | **Live dashboard** | Total events, attending, upcoming and paid events at a glance. |
| 👤 | **User management** | Admins can see every registered user and their role. |
| 🔒 | **Secure sign-in** | Firebase email and password accounts. |
| 💸 | **Paid events, honestly** | Paid events say so up front, and tickets are bought onsite on the day. |

---

## 📱 How It Works

```
 🎓 Student:  🔐 Sign in  →  🔍 Browse or filter by department  →  ✅ I'm Attending  →  🔖 My Events

 🗂️ Admin:    🔐 Sign in  →  ➕ Create or edit an event  →  📊 Watch the live dashboard
```

1. **Sign in or register.** After sign-in, the app sends you to the student or the admin screens.
2. **Students** scroll the events feed, search a department, open an event for the details, and press "I'm Attending".
3. **Admins** add events from the Events tab, check users in the Users tab, and see the numbers on the Dashboard.
4. Attendance counts update for everyone, so the admin's numbers match what students see.

---

## 🖼️ The Tour

*Captured on a phone.*

### 🎓 Student view

<div align="center">

| Sign in | Events feed | Find a department |
|:---:|:---:|:---:|
| <img src="docs/login.png" width="230"/> | <img src="docs/student-events.png" width="230"/> | <img src="docs/department-search.png" width="230"/> |
| **Sign in or register** | **New ribbons, price and type tags, attendance counts** | **Type-ahead department search** |

| Filtered events | My Events | Profile |
|:---:|:---:|:---:|
| <img src="docs/department-filter.png" width="230"/> | <img src="docs/my-events.png" width="230"/> | <img src="docs/profile.png" width="230"/> |
| **A "Coming Soon" event in one department** | **Everything a student signed up for** | **Role badge and logout** |

</div>

### 🗂️ Admin view

<div align="center">

| Manage events | Create an event | Live dashboard |
|:---:|:---:|:---:|
| <img src="docs/admin-events.png" width="230"/> | <img src="docs/create-event.png" width="230"/> | <img src="docs/admin-dashboard.png" width="230"/> |
| **Edit, delete, or add a new event** | **Department, category, free or paid, Coming Soon** | **Events, attending, upcoming and paid at a glance** |

</div>

---

## 🧠 Under the hood

- **Two roles, one app.** `go_router` sends each user to their own screens after sign-in, and protected routes keep students out of the admin screens.
- **Live data.** Events and attendance live in Firestore, so the feed and the dashboard update without a refresh.
- **Small, separated layers.** Screens only draw the UI. The Firebase logic sits in services, so the screens stay simple.
- **Built in sprints.** I worked solo in 4 Agile/Scrum sprints, shipping working features before starting new ones.

## 💡 What I learned

- **Cut scope, don't ship half-finished features.** The sprints forced a "does this work end to end?" check each time.
- **Roles change everything.** Two kinds of users means two navigation trees, route guards, and two sets of screens to test.
- **Real-time data is a feature.** Seeing an attendance count change live makes the dashboard worth opening.

## 🚧 Honest limits

- 📱 **Phone-first design.** On a large desktop screen the layout stretches wide and looks less polished.
- 🎟️ **"Attending" is not ticketing.** Tapping it counts you in. There's no online payment, and paid event tickets are bought onsite.
- 🏫 **Built for one university.** The departments and look are University of Karachi's.
- 🎓 **A course project.** It has not been used by real organizers at scale.

<!-- Add anything else that is true, for example: how your Firestore security rules limit who can read or write. -->

---

## 🧰 Tech

| Layer | What it uses |
|---|---|
| Framework | Flutter Web (Dart) |
| Backend | Firebase: Firestore and Auth |
| Routing | `go_router` (role-based navigation) |
| State | Provider |
| Hosting | Firebase Hosting |

<details>
<summary><b>📁 Project layout</b></summary>

```
lib/
├── models/          # Data models (User, Event)
├── screens/         # UI screens per role
├── services/        # Firebase business logic
├── utils/           # Router, constants, helpers
└── widgets/         # Reusable UI components
```

</details>

## 🏃 Run it

You need Flutter with web support, and your own Firebase project with **Authentication** (email/password) and **Firestore** turned on.

```bash
git clone https://github.com/AnoodShahwar/Web-based-Smart-Event-Management-System.git
cd Web-based-Smart-Event-Management-System
flutter pub get
flutter run -d chrome
```

<!-- If your repo does not include firebase_options.dart, add a line telling people to run `flutterfire configure` with their own project. -->

## 🗺️ Next steps

- [ ] A better layout for large desktop screens
- [ ] Online payment for paid events
- [ ] Reminders for events you're attending
- [ ] An organizer role between student and admin

---

## 👤 Author

**Anood Shahwar**, BSSE student at the University of Karachi

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/anood-shahwar/)
[![Gmail](https://img.shields.io/badge/Gmail-anoodshahwar@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anoodshahwar@gmail.com)

---

<div align="center">

Made with 💚 by [**@AnoodShahwar**](https://github.com/AnoodShahwar)

*If WSEMS looks useful, drop a ⭐ on the repo!*

</div>
