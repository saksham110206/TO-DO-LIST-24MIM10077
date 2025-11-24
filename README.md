## 🚀 5.1 README.md: Java To-Do List Application
saksham raut
24MIM10077

Here is the content for your `5.1 README.md` file, providing a complete overview of the Java To-Do List project.

-----

### **📋 Project Title**

**Java Desktop To-Do List Application**

-----

### **💡 Overview of the Project**

This project is a **standalone, graphical desktop application** built using **Java** to help users efficiently manage their daily tasks. It provides a simple, intuitive interface for adding, tracking, and prioritizing tasks, with the assurance that all data is **saved locally** between sessions. The application focuses on delivering core task management functionality for personal organization and productivity.

-----

### **✨ Features**

  * **CRUD Operations:** Users can **Create, Read, Update, and Delete** tasks.
  * **Task Status Tracking:** Easily mark tasks as **Complete** or **Incomplete** using a checkbox.
  * **Prioritization:** Assign a **Priority level** (High, Medium, Low) to each task.
  * **Due Dates:** Set and view a **Due Date** for time-sensitive tasks.
  * **Filtering & Sorting:** Filter the main view by task status (Active/Completed) and sort the list by Priority or Due Date.
  * **Local Data Persistence:** All tasks are **automatically saved** to a local file (e.g., `tasks.json`) and loaded upon startup, ensuring data is not lost.

-----

### **🛠️ Technologies/Tools Used**

| Category | Technology/Tool | Purpose |
| :--- | :--- | :--- |
| **Primary Language** | **Java** (JDK 17 or higher) | Core application logic and structure. |
| **GUI Framework** | **JavaFX** (Recommended) or **Swing** | Creating the desktop graphical user interface. |
| **Build Tool** | **Maven** or **Gradle** | Dependency management and project build automation. |
| **Data Storage** | **JSON/CSV** File I/O (or **SQLite** for advanced persistence) | Local storage of task data. |
| **IDE** | IntelliJ IDEA, Eclipse, or VS Code | Development environment. |

-----

### **⚙️ Steps to Install & Run the Project**

Follow these steps to clone and run the application on your local machine.

#### **Prerequisites**

1.  **Java Development Kit (JDK):** Ensure you have **JDK 17 or newer** installed. You can check your version using:
    ```bash
    java -version
    ```
2.  **Git:** Installed for cloning the repository.

#### **Installation**

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/YourUsername/java-todo-list.git
    cd java-todo-list
    ```
2.  **Build the Project (Using Maven):**
    ```bash
    # This command compiles the source code and creates the necessary JAR files
    mvn clean install
    ```

#### **Running the Application**

1.  **Execute the JAR File:**
    ```bash
    # Replace 'app-name-version.jar' with the actual output file name from the target directory
    java -jar target/todo-list-1.0-SNAPSHOT.jar
    ```
2.  The graphical interface (GUI) for the To-Do List application should now launch.

-----

### **🧪 Instructions for Testing**

The application can be tested both manually via the GUI and through unit tests.

#### **Manual GUI Testing**

1.  **Create Tasks:** Click the "Add Task" button and verify that the task appears in the list with the correct details (Title, Priority, Due Date).
2.  **Edit/Update:** Double-click or select a task and click "Edit." Verify that changes to the title, description, and priority are successfully saved.
3.  **Delete:** Select a task and click "Delete." Confirm that the task is permanently removed from the list.
4.  **Complete Status:** Check the box next to a task. Verify that it is marked as completed and moves to the 'Completed' filter view if active.
5.  **Persistence:** Add a new task, close the application, and then re-open it. Verify that the new task is still present.

#### **Unit Testing**

The project includes unit tests for core logic (e.g., Task model, Persistence handler).

1.  **Run Tests (Using Maven):**
    ```bash
    mvn test
    ```
2.  Verify that all tests pass. If any tests fail, review the test output for details on the error.

-----

Feel free to open an issue or submit a pull request if you encounter any bugs or have suggestions for improvements\!
