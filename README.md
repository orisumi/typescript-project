# typescript-project
Johnvic Remo
BSIT3A

setup steps
1. Install Node.js if you don't have it.
2. Put server.js and index.html in the same folder.
3. In that folder, run:
    npm init -y
    npm install express socket.io
4. Start the server:
    node server.js
5. Open http://localhost:3000 in two browser tabs and send messages between them.

Description:
ID Chat is a basic real-time group chat app. It uses Express to serve the page and Socket.IO to pass messages over WebSockets. When someone sends a message, the server broadcasts it to every connected browser, and the page appends it to the chat area. The "Online Users" panel and the users array are placeholders and aren't wired up yet.

screenshot
![alt text](image.png)
![alt text](image-1.png)
