# AdvProg2-3: ChatApp, part 2 (server and client)

Part 3 of the ChatApp series for Advanced Programming 2 (Bar-Ilan University, 2023). It adds a back end to the React client from [AdvProg2-2](https://github.com/GLPRL/AdvProg2-2), making it a working real-time chat.

## Stack

- **Server**: Node.js and Express, a REST API following the course's Swagger specification, structured as routes, controllers, services and models
- **Storage**: MongoDB with Mongoose (users, chats, messages)
- **Auth**: JSON Web Tokens issued on login
- **Real time**: Socket.IO pushes new messages to connected clients
- **Client**: React, React Router and Bootstrap 5, served by the Express server from `build/`

## Run

Requires Node.js and a local MongoDB on `mongodb://127.0.0.1:27017`.

```bash
npm install
cd server
node app.js
```

Open http://localhost:5000.

Profile pictures are stored in MongoDB, so upload small images only; large ones make registration fail.

## Security note

This is coursework, not production code. The JWT signing key is hard-coded and passwords are stored and compared in plain text.

## The series

1. [AdvProg2-1](https://github.com/GLPRL/AdvProg2-1): static UI
2. [AdvProg2-2](https://github.com/GLPRL/AdvProg2-2): React client
3. **AdvProg2-3**: server and client (this repo)
4. [AdvProg2-4](https://github.com/GLPRL/AdvProg2-4): Android client

Authors: Dekel Schreiber, Naor Gavrielov, Gal Pearl
