
## ✅ Project Statement for a Java To-Do List Application

Here is the content for your `5.2 statement.md` file, outlining the key aspects of a **Java-based To-Do List Application**.

---

### 📝 Problem Statement

Modern life requires effective organization and time management. People often juggle multiple tasks across personal and professional domains, making it easy to forget deadlines or overlook important responsibilities. There is a need for a **simple, reliable, and multi-platform desktop application** built with Java that allows users to digitally **capture, track, prioritize, and manage their daily tasks** in a structured and efficient manner.

---

### 🎯 Scope of the Project

The primary scope is to develop a **standalone desktop application** using **Java (Standard Edition/Swing/JavaFX)** that provides core task management functionality.

* **In Scope:**
    * Development of a **graphical user interface (GUI)**.
    * Core functionality: **Adding, viewing, editing, and deleting** tasks.
    * Ability to **mark tasks as complete/incomplete**.
    * **Local persistence** of task data (e.g., using file I/O like CSV/JSON or a lightweight database like SQLite) so tasks are saved between sessions.
* **Out of Scope (Phase 1):**
    * Cloud synchronization or multi-user support.
    * Mobile application development or web integration.
    * Advanced features like recurring tasks, geographical reminders, or team collaboration.

---

### 👥 Target Users

The application is targeted at individuals who need a dedicated, straightforward tool for personal organization and task tracking.

* **Students:** For managing assignments, study schedules, and exam dates.
* **Professionals:** For keeping track of project milestones, meeting preparation, and daily work activities.
* **General Users:** Anyone seeking to manage personal errands, shopping lists, appointments, and household chores.

---

### 🌟 High-Level Features

The application will offer the following core functionalities:

1.  **Task Management CRUD (Create, Read, Update, Delete):**
    * **Add Task:** A form to quickly input a task title and description.
    * **View List:** Display all active tasks in a clear, scrollable list.
    * **Edit Task:** Modify the title, description, or due date of an existing task.
    * **Delete Task:** Remove a task from the list.
2.  **Task Status:**
    * A simple toggle or checkbox to **mark a task as 'Complete'**.
    * Option to view only **Active** tasks, only **Completed** tasks, or **All** tasks.
3.  **Task Prioritization & Organization:**
    * Ability to assign a **Priority level** (e.g., High, Medium, Low) to each task.
    * Option to set a **Due Date** for each task.
    * **Sorting and Filtering** the list based on Priority and/or Due Date.
4.  **Data Persistence:**
    * Automatically **save and load** the task list upon application launch and exit, ensuring no data loss.

