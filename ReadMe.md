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
3. Follow the instructions to add your app as a developer app.
4. You can then test your app inside the room.

## 4. Try the Demo App

A sample app named **Demo** is already available in the developer environment.

You can use it as a reference to understand how the External App works.

You can find the [Demo Source Here](./src/apps/demo).

## 5. Developer Documentation

The following documents will help you understand, develop, and publish your External App:

- **[Before You Start](./Before-You-Start.md)** – Learn about important limitations, privacy requirements, supported features, and policies before starting development.
- **[Integration Protocol](./Integration-Protocol.md)** – Learn how External Apps communicate with Free4Talk using postMessage, handle participants, and render participant profiles.
- **[How to Publish App](./Publish.md)** – Learn the hosting requirements and how to submit your app for publication.

Please read all three documents before starting development and submitting your app for publication.

---

**Note:** Developer Mode is intended for development and testing. Adding an app through **Add New App** does not automatically publish it to the official Free4Talk App Store.
