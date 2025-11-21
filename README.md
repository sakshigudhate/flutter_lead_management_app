# 🚀 Mini Lead Manager App

## 📝 App Overview
This application serves as a "Mini Lead Manager" designed to demonstrate practical Flutter development skills in UI, state management, and persistent local storage. It reflects real-world business use cases seen in CRM and lead tracking applications.

### Core Functionality

**Add Leads:** Allows the user to add new leads with required **Name** and **Contact** details, and optional **Notes/Description** 
**View & Filter Leads:** Displays all leads in a scrollable list and provides simple status filtering by **All, New, Contacted, Converted,** or **Lost**
**Update Status:** Supports updating a lead's status to **New, Contacted, Converted,** or **Lost**.
**Edit & Delete:** Allows users to edit information or completely delete existing leads .
**Persistence:** All data is reliably stored locally using a persistent database.

---

## 🛠️ How to Run Locally

Follow these steps to set up and run the application on your local machine:

1.  **Clone the Repository:**
   
    git clone (https://github.com/sakshigudhate/flutter_lead_management_app)
    cd lead_manager_app
   
2.  **Install Dependencies:**
    
    flutter pub get
   
3.  **Run the App:**
   
    flutter run
  

## ⚙️ Architecture Explanation

The application adheres to a clean, modular structure, aiming for separation of concerns and reusable components [cite: 76-77]. [cite_start]This structure uses a layered approach for organization, aligning with code quality criteria .

### Folder Structure (Layered Architecture)

The `lib` directory is organized into distinct layers:

| Folder           | Purpose                              | Key Files/Components                                                                                 |

|    core/         | Global constants, utilities,theming. | `constant/` (app_colors`, `lead_status`), `theme/` (`app_theme.dart`), `utils/` (`data_utils.dart`). |
|    data/         | Data sources , data models.          | `database/` (`database_helper.dart`), `models/` (`lead_model.dart`).                                 |
|  presentation/   | UI layer, state management,screens.  | `provider/`, `screens/`, `widgets/`.                                                                 |

### State Management

**Method:** **Provider** 
* **Implementation:** The application uses the `provider` package to manage the application state.
*  The **`LeadProvider`** class encapsulates all the business logic and communication with the data layer, ensuring screens are updated reactively whenever data changes.This reflects proper state management usage.

### Local Storage

* **Database:** **SQLite (via `sqflite` package)** 
* **Implementation:** All lead data is persistently stored using `sqflite`.
*  The **`DatabaseHelper`** class in the `data/database/` layer handles all necessary
*   **CRUD operations** (Create, Read, Update, Delete) , ensuring data persistence and reliability.

---

## 📦 Packages Used

The following third-party packages are included in `pubspec.yaml`:

* `provider`: For state management.
* `sqflite`: To implement the local persistent database.
* `path_provider`: Used to find the correct platform-specific path for storing the database file.
* `intl`: Used for number and date formatting.
*share_plus`: Used to implement the export functionality (optional bonus feature).
