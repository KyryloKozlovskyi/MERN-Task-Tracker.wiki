# Navigation Bar
**Provides Quick Access Links**
* Favorite Tasks: Access tasks marked as favorites.
* All Tasks: View and manage all tasks.
* New Task: Navigate to the task creation form to add new tasks.
* Dynamic Theme Toggle
<img width="1256" alt="image" src="https://github.com/user-attachments/assets/5e7297be-ff22-408f-b478-f14dd82f08f1" />

# New Task Page
**1. Allows users to create a new task with detailed information, including:**
* Title
* Description
* Due Date
* Status
* Image
<img width="1253" alt="image" src="https://github.com/user-attachments/assets/c572ffb2-d643-4383-a0a0-f14302338e6b" />

**2. Status is color-coded:**
* Blue for Pending
* Yellow for In Progress
* Green for Completed

<img width="347" alt="image" src="https://github.com/user-attachments/assets/02adc10a-153f-406b-8522-0707180b0248" />

**3. Date can be typed-in or picked using date-picker**

<img width="218" alt="image" src="https://github.com/user-attachments/assets/35f41362-0908-4e2d-ad1a-863ec0743421" />

**4. Image can be attached by URL or Uploaded**

<img width="1102" alt="image" src="https://github.com/user-attachments/assets/b5ae6afc-31ef-4e20-9c4b-74a6d06a4daa" />

# All Tasks Page
**1. Tasks are displayed as individual cards in a responsive grid layout.**

**2. Each card contains:**
* Title: A brief summary of the task.
* Description: A detailed explanation of the task.
* Due Date: The deadline for the task.
* Status: Indicates whether the task is Pending, In Progress, or Completed.

**3. Color-Coded Status:**
* Pending: Blue background for tasks awaiting action.
* In Progress: Yellow background for ongoing tasks.
* Completed: Green background for finished tasks.

**4. Interactive Options**
* Edit: Modify task details.
* Delete: Remove a task from the database.
* Favorite: Mark or unmark tasks as favorites.
<img width="1256" alt="image" src="https://github.com/user-attachments/assets/42b9c695-6fbd-4676-bee3-8a4d18c66733" />

# Edit Task Page
* Access it by clicking "Edit" button on the task you want to edit.
* Modify task details such as title, description, status, due date, or image.
* Press update to save changes.
<img width="1259" alt="image" src="https://github.com/user-attachments/assets/505f7bbe-9086-4654-8d7b-213b37043098" />
<img width="1259" alt="image" src="https://github.com/user-attachments/assets/9ba00543-0217-4e09-8d00-ffb6415a8ac4" />


# Favorite Tasks Page
* Mark tasks as favorites using a dedicated button.
* Access favorite tasks on a separate Favorite Tasks page.
<img width="1259" alt="image" src="https://github.com/user-attachments/assets/6cb5f59f-6ab5-4300-ae3d-7cece5fe7823" />
<img width="1262" alt="image" src="https://github.com/user-attachments/assets/77d5eb1d-0960-4cad-aa9f-3ebee54d5c4d" />

# Dynamic Theme Switching
* Light Mode.
* Dark Mode.
* Toggle the theme using a switch in the navigation bar.

<img width="1252" alt="image" src="https://github.com/user-attachments/assets/1ad1e6eb-d107-4c8d-91ad-22a1b8fa487c" />
<img width="1250" alt="image" src="https://github.com/user-attachments/assets/9f180076-4adc-47ee-880f-ccd27a60b214" />


# File Upload and Image Handling
* File upload enabled via Multer, allowing users to attach images directly to tasks.
* Uploaded files are stored in binary format in the database and displayed dynamically.
* Images can be added via file upload or by providing a valid URL.