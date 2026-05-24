# SCT_WD_4

# TaskFlow — Modern To-Do App

A clean, modern, and fully interactive To-Do List application built with HTML, CSS, and Vanilla JavaScript. TaskFlow is designed to help you organize your daily tasks with ease, featuring a beautiful UI, task filtering, and persistent storage.

## ✨ Features

* **Modern UI:** A beautiful interface featuring a soft gradient background, rounded corners, and subtle hover effects for a premium feel.
* **Task Management:** Easily add, edit, and delete tasks.
* **Due Dates:** Assign specific dates and times to your tasks.
* **Inline Editing:** Edit task names and due dates directly within the list without opening a separate modal.
* **Status Tracking:** Mark tasks as completed with a simple checkbox toggle. Completed tasks are visually distinct (strikethrough and faded text).
* **Task Filtering:** Filter your view to show 'All', 'Active', or 'Completed' tasks.
* **Live Statistics:** A counter at the top of the list dynamically shows the total number of tasks and how many have been completed.
* **Persistent Storage:** All tasks are saved to your browser's `localStorage`, meaning your data persists even if you refresh or close the page.
* **Responsive Design:** Fully adaptable layout that works seamlessly on desktop, tablet, and mobile screens.

## 🛠️ Technologies Used

* **HTML5:** Semantic markup for the app structure.
* **CSS3:** Styling, Flexbox for layout, responsive media queries, and modern aesthetic choices (like `backdrop-filter`).
* **Vanilla JavaScript:** Handles all application logic, DOM manipulation, event delegation, and `localStorage` integration.

## 📁 Project Structure

The entire application is contained within a single file for maximum portability:

* `todolist.html`: Contains the HTML structure, an inline `<style>` block for all CSS, and a `<script>` block containing the JavaScript logic for task management and UI interactions.

## 📝 Usage Guide

* **Adding a Task:** Type your task into the "Task name" input field, optionally select a due date and time, and press the `+ Add task` button (or hit `Enter` on your keyboard).
* **Completing a Task:** Click the checkbox next to a task to mark it as done.
* **Editing a Task:** Click the `✏️ Edit` button on a task. The task will switch to edit mode, allowing you to change the name and date. Click `💾 Save` to apply changes or `✖ Cancel` to discard them.
* **Deleting a Task:** Click the `🗑️` button to permanently remove a task.
* **Filtering:** Use the 'All', 'Active', and 'Completed' buttons above the task list to filter your view.
