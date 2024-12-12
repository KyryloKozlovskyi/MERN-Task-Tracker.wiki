# Core Features
**Task Management**
* Create Tasks. Add new tasks with detailed information, including:
    * Title
    * Description
    * Due Date
    * Status (Pending, In Progress, or Completed). 
    * Image (uploaded or via URL)
    * View Tasks: Display all tasks in a responsive grid layout.
    * Edit Tasks: Update task details, including status and images.
    * Delete Tasks: Remove tasks that are no longer needed from the database.
# Favorite Tasks
* Mark tasks as favorites using a dedicated button.
* Access favorite tasks on a separate Favorite Tasks page.

# Dynamic Theme Switching
**Light Mode: Bright and clean interface for daytime use.**
**Dark Mode: A sleek, eye-friendly dark interface for nighttime or low-light environments.**
**Toggle the theme instantly using a switch in the navigation bar.**

# Image Handling
* Upload custom images for tasks using a file upload option.
* Provide external image URLs for flexibility.
* Images are stored securely in the database and displayed dynamically.

# Responsive UI
* Built with React-Bootstrap, ensuring the application is fully responsive and works seamlessly across devices.
* Task cards are color-coded based on their status:
* Blue for Pending
* Yellow for In Progress
* Green for Completed

# File Uploads
* File upload functionality enabled via Multer, allowing users to attach images directly to tasks.
* Uploaded files are securely processed and stored in binary format in the database.