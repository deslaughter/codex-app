# Codex (working title)

This is an app for playing Magic the Gathering online, and is in pre-alpha stage; ie. nothing works.

## Development Stack

The main framework is Tauri (https://v2.tauri.app/) which provides a web-based frontend and Rust backend. The front-end is being developed in Vue.js with TypeScript. Storybook is used for developing the components. 

Run `npm run storybook` to start the storybook server.

Run `npm run tauri dev` to build and run the app in development mode.

## Server

A separate server application will be developed to host games and share data between clients.

