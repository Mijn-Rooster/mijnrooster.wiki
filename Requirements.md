These requirements represent our Minimum Viable Product (MVP). They outline the essential features and functionalities that our application must have to meet the basic needs of our users. 

# Technological stack
## Operating System
Our application needs to be compatible with different devices. It shouldn't be limited to working on just one specific device developed by us. Our goal is to make our application work with both Windows and Linux, using any USB RFID reader. Our plan is to build our kiosk device with a Raspberry Pi 4 (with Raspbian/Debian Linux) and a USB RFID reader that we will select later.

## Programming Language
### Frontend
For the frontend, we use HTML, CSS, and JavaScript, combined with Electron to create a cross-platform application with integration for the USB RFID reader (https://www.electronjs.org/docs/latest/tutorial/devices). Additionally, we are using [Svelte](https://svelte.dev/doc) as our framework. Why? Because there's no need to reinvent the wheel and its a relative simple framework to learn. We use [electron-vite](https://electron-vite.org/guide/) for quick generation of the electron-svelte combination. For UI we use [Flowbite Svelte](https://flowbite-svelte.com/) and [Tailwind CSS](https://tailwindcss.com/)

## Backend
Our backend is based on PHP. With this, we are building a REST API that allows the application to communicate and retrieve data from Zermelo via the Zermelo API.

## RFID-intergration
Our goal is to ensure compatibility with any RFID USB reader. Further research will be needed to understand how these readers communicate with the computer and our application.

# Functional Requirements
## Frontend
* A fullscreen web application that runs in kiosk mode.
* The UI must be user-friendly, featuring large buttons and clear instructions, specifically designed for touchscreens.
* The application must integrate the RFID reader, potentially using Electron, allowing users to log in with their school ID card.
* The application must be robust and resistant to misuse or unwanted actions.
* Users should be automatically logged out after a period of inactivity.
* The schedule should be viewable on a daily basis.
* Schedule changes must be immediately visible within the timetable and clearly marked.

## Backend
* There must be a connection to the Zermelo API using a token with read-only access to the schedules of all users.
* The API must be secured to ensure that only our application can communicate with it.

## Additional Functional Requirements
These are for later development, not part of the MVP:

* A mechanism for automatic software updates (with the use of electron-updater).
* An admin interface for managing devices, with the ability to link devices via a unique pairing code. This could be done through a dashboard accessible only to authorized administrators.
* Users should be able to sign up for classes (such as KWT hours).
* Users should have the ability to look up the schedule of a teacher or fellow student if needed.
* Settings for customizing the UI (background, colors, logo) through the dashboard.


# Security

* **API Security:** Ensure that only authorized devices have access to the API through the use of unique tokens and device registration. This prevents unauthorized access to schedules.

* **Kiosk Mode:** Lock down the interface so users cannot navigate to other parts of the device. This can be achieved by disabling hardware buttons and making only the kiosk application visible.

* **Data Protection:** Minimize the storage of personal data on the device. All sensitive information should remain in the backend as much as possible and be accessed via secure connections.
