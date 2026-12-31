# How to Enable Developer Mode on Free4Talk

Developer Mode allows you to add and test your own External Apps on Free4Talk before submitting them for publication.

Follow the steps below to get started.

## 1. Open a Free4Talk Room

First, open any Free4Talk room.

For example:

```text
https://www.free4talk.com/room/abcde
```

## 2. Enable Developer Mode

Add the following query parameter to the room URL:

```text
?app-store-dev=true
```

Your URL should look like this:

```text
https://www.free4talk.com/room/abcde?app-store-dev=true
```

Open the modified URL to enter the room with Developer Mode enabled.

## 3. Add Your App

Once you are inside the room:

1. Open **App Store**.
2. Select **Add New App**.
3. Enter your app endpoint.
4. Follow the instructions to add your app as a developer app.
5. You can then test your app inside the room.

### Supported App Endpoints

Developer Mode only accepts endpoints hosted on **GitHub Pages** or **localhost**.

- **Local development:** Use `localhost`, `127.0.0.1`, or a subdomain of `.localhost`. Both HTTP and HTTPS are supported. Custom ports are allowed.
- **Production:** Use a GitHub Pages domain such as `https://username.github.io/your-app/`. Both HTTP and HTTPS are supported, but custom ports are not allowed.

Other hosting domains, such as Vercel, Netlify, or ngrok, are not supported.

## 4. Try the Demo App

A sample app named **Demo** is already available in the developer environment.

You can use it as a reference to understand how External Apps work.

You can find the [Demo Source Here](./src/apps/demo).

## 5. Developer Documentation

The following documents will help you understand, develop, and publish your External App:

- **[Before You Start](./Before-You-Start.md)** – Learn about important limitations, privacy requirements, supported features, and policies before starting development.
- **[Integration Guide](./Integration-Guide.md)** – Learn how External Apps communicate with Free4Talk using `postMessage`, handle participants, and display participant profiles.
- **[Publishing Guide](./Publish-Guide.md)** – Learn the hosting requirements and how to submit your app for publication.

Please read **[Before You Start](./Before-You-Start.md)** and **[Integration Guide](./Integration-Guide.md)** before development. Refer to **[Publishing Guide](./Publish-Guide.md)** when you are ready to submit your app.

---

**Note:** Developer Mode is intended for development and testing only. Apps added through **Add New App** are private developer apps and are not automatically published to the official Free4Talk External App Store. To publish your app, follow the [Publishing Guide](./Publish-Guide.md).
