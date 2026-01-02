# Task Manager Application

This is a simple Task Manager application built with Next.js, TypeScript, and React Query. The application allows users to manage tasks with a user-friendly interface.

## Features

- Create, read, and display tasks
- Fetch tasks from a JSON Server API
- Responsive design

## Technologies Used

- Next.js
- TypeScript
- React Query
- JSON Server

## Project Structure

```
task-manager-app
├── public
├── src
│   ├── components
│   │   ├── TaskList.tsx
│   │   ├── TaskItem.tsx
│   │   └── TaskForm.tsx
│   ├── hooks
│   │   └── useTasks.ts
│   ├── pages
│   │   ├── _app.tsx
│   │   ├── index.tsx
│   │   ├── tasks
│   │   │   ├── index.tsx
│   │   │   └── [id].tsx
│   │   └── about.tsx
│   ├── services
│   │   └── taskService.ts
│   ├── styles
│   │   └── globals.css
│   └── types
│       └── task.ts
├── db.json
├── package.json
├── tsconfig.json
└── README.md
```

## Setup Instructions

1. **Clone the repository:**

   ```bash
   git clone <repository-url>
   cd task-manager-app
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Set up JSON Server:**

   Create a `db.json` file in the root directory with the following initial data:

   ```json
   {
     "tasks": [
       {
         "id": 1,
         "title": "Sample Task 1",
         "completed": false
       },
       {
         "id": 2,
         "title": "Sample Task 2",
         "completed": true
       }
     ]
   }
   ```

4. **Run JSON Server:**

   In a separate terminal, run:

   ```bash
   npx json-server --watch db.json --port 3001
   ```

5. **Run the Next.js application:**

   In the original terminal, run:

   ```bash
   npm run dev
   ```

6. **Access the application:**

   Open your browser and navigate to `http://localhost:3000`.

## Usage

- Navigate to the home page to view the dashboard.
- Go to the tasks page to see the list of tasks.
- Click on a task to view its details.
- Use the form to create new tasks.

## License

This project is licensed under the MIT License.