📦 Discord URL Shortener Bot:
This is a Discord Bot built with Node.js that listens to user messages and responds intelligently. If a user sends a message starting with create followed by a URL, the bot generates a shortened URL and sends it back as a reply.

The shortened URLs are created using the shortid library and stored in a MongoDB database. The bot is structured using MVC architecture, and an Express server handles the redirection of short URLs.

🔧 Features
✅ Responds to Discord messages

🔗 Generates short URLs when a user types:

nginx
Copy
Edit
create https://example.com
🌐 Hosts an Express server to handle URL redirects

🗃 Stores URL mappings using MongoDB via Mongoose

🧱 Clean MVC architecture for maintainability

🛠 Tech Stack
Node.js

Discord.js

Express.js

Mongoose (MongoDB ODM)

shortid (for generating unique short codes)

🚀 How It Works
The bot listens for the messageCreate event.

If a message starts with create, it extracts the URL.

The bot generates a short ID, stores the mapping in MongoDB.

Replies with a short URL like:

bash
Copy
Edit
http://localhost:3001/url/abc123
When someone visits that short URL, the Express server redirects to the original URL.

📂 Project Structure
bash
Copy
Edit
/controllers      # Logic for creating and fetching URLs
/models           # Mongoose schema for URL documents
/routers          # Express routes for URL operations
connection.js     # MongoDB connection logic
index.js          # Entry point, sets up bot and Express server
📌 Requirements
Node.js

MongoDB

Discord Bot Token

