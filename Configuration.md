You can find customization options in `.env.example` (you have to rename this file to `.env`). The file looks like this: 
```.env
PORT=
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
MONGODB=
URL=
PROTOCOL=
```

---

# Variables

### PORT
*optional* - default: `3000` \
This is the port your Nexus server will be running on. For example if you give this a value of `8080` then you can access your Nexus server through `http://localhost:8080`.

### SMTP_HOST
*required* \
This is the host of your SMTP server. If you don't know the host of your SMTP server, look up "smtp settings" followed by your email provider (like GMail, Outlook, ...)

### SMTP_PORT
*required* \
This is the port of your SMTP server. If you don't know the port of your SMTP server, look up "smtp settings" followed by your email provider (like GMail, Outlook, ...)

### SMTP_USER
*required* \
This is your username for your SMTP server. If you don't know what to insert as username for your SMTP server, look up "smtp settings" followed by your email provider (like GMail, Outlook, ...)

### SMTP_PASS
*required* \
The password to connect with your email account through the SMTP server. This is your normal password to login to your email. If you have 2FA enabled, this is a specific app-password. If you don't know what to insert as password for the SMTP server, look up "smtp settings" followed by your email provider (like GMail, Outlook, ...)

### MONGODB
*required* \
This is the URI that connects to your MongoDB database. It should look something like this: `mongodb+srv://<username>:<password>@nexus.d5fpv1d.mongodb.net/?retryWrites=true&w=majority` \
Here's a youtube video that can help you setting up your database: https://www.youtube.com/watch?v=bhiEJW5poHU

### URL
*optional* - default: empty
This will be used to show your Nexus server's url throughout the app and emails. If this is not set, it will *try* to automatically determine the url.

### PROTOCOL
*optional* - default: `http`
Whether your website uses SSL or not (thus https or http). This is also used to determine the website's url. If this is not set, it will default to `http`, which might cause vulnerable connections.

---

# Example(s)

### Example Gmail configuration
```.env
PORT=3000
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=my.email@gmail.com
SMTP_PASS=my.password!
MONGODB=mongodb+srv://<username>:<password>@nexus.d5fpv1d.mongodb.net/?retryWrites=true&w=majority
URL=https://mycoolchatapp.com
PROTOCOL=https
```

### Example Outlook configuration
```.env
PORT=3000
SMTP_HOST=smtp-mail.outlook.com
SMTP_PORT=587
SMTP_USER=my.email@outlook.com
SMTP_PASS=my.password!
MONGODB=mongodb+srv://<username>:<password>@nexus.d5fpv1d.mongodb.net/?retryWrites=true&w=majority
URL=https://mycoolchatapp.com
PROTOCOL=https
```