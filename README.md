# Blazing Sun Node Chat

A real-time, room-based chat application built with Node.js, Express and Socket.IO, served over HTTPS. Users pick a username and a room, then exchange messages, see who is online, and can share their location as a map image. An old playground from 2020, built as a learning project and kept for reference.

## Features

- Join page with a username and a choice of two rooms (`domine` or `obican`)
- Real-time messaging scoped to the selected room (Socket.IO rooms)
- Welcome message, join notices and disconnect notices from the server
- Live list of users in the current room, with the current user highlighted
- Duplicate usernames in the same room get a numeric suffix
- Profanity filter on outgoing messages (`bad-words`); rejected messages are not broadcast
- Location sharing via the browser Geolocation API, rendered as a Yandex static map image
- Message acknowledgements (callbacks) from the server
- HTTPS server using a local certificate (`server.key` / `server.cert`)

## Tech stack

- Node.js, Express 4
- Socket.IO 2
- bad-words
- Vanilla JavaScript, HTML and CSS on the client
- nodemon for development

## Getting started

```bash
npm install
npm start          # node src/index.js
# or
npm run dev        # nodemon src/index.js
```

The server listens on `PORT` (default `3000`) over HTTPS. Open https://localhost:3000 and accept the self-signed certificate warning.

The repository includes a self-signed certificate for local testing only. To use your own, generate one in the project root:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -sha256 -subj '/CN=localhost' \
  -keyout server.key -out server.cert
```

## Project structure

```
blazingsun-node-chat/
├── src/
│   ├── index.js           # Express + HTTPS + Socket.IO server
│   └── utils/
│       ├── users.js       # in-memory user/room tracking
│       ├── messages.js    # message objects with timestamps
│       └── location.js    # location message with map image
└── public/
    ├── index.html         # join form (username + room)
    ├── chat.html          # chat room page
    ├── chatDomine.html    # chat page for the "domine" room
    ├── js/chat.js         # Socket.IO client logic
    └── css/
```

## Notes

Users are kept in memory, so all state is lost when the server restarts.

## License

PolyForm Noncommercial 1.0.0 — see [LICENSE](LICENSE).
