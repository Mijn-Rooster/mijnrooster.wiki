## What is Svelte and Electron?
For more information:
* https://electron-vite.org/
* https://svelte.dev/
* https://www.electronjs.org/
* Tutorial on Svelte: https://learn.svelte.dev/tutorial/welcome-to-svelte

## Run the application
You can run the application with the following commands.

Start the application: 
```shell
cd frontend
npm run dev
```

Open a new terminal window and start the backend:
```shell
cd backend
npm start
```

To stop the process, use `CTRL+C`


## Build the frontend application
Future work...

## Project structure

```shell
├── build # Output location for executables
├── resources # Static files such as the icon of the application
└── src
    ├── main # Electron code
    ├── preload # Code that is loaded with Electron before starting Svelte
    └── renderer # Svelte code
        └── src # Here we build are application
            ├── assets # Static files such as css, icons and fonts
            ├── components # In this folder you'll find all components
                └── subfolder # Please use subfolders for combined components such as the timetable 
            └── routes # Here you'll find the main pages like the home and timetable screen
```

## Create a new page

## Create a new component

## Navigate between pages

## Svelte Stores