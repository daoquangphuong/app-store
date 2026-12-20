# Free4Talk External App – Publishing Guide

## 1. Overview

Free4Talk allows third-party developers to publish their apps in the External App Store.

To publish an app:

1. Host your app using GitHub Pages.
2. Prepare the required files and app information.
3. Send a publishing request to Free4Talk by email.
4. Wait for the team to review and publish your app.

Free4Talk will configure the app endpoint and add it to the External App Store.

## 2. Hosting Requirements

Your app must meet the following requirements:

- Use a public GitHub repository.
- Enable GitHub Pages.
- Make sure your app is accessible through its GitHub Pages URL.
- Include `index.html` and `icon.png` in the app directory.
- The `icon.png` must be a PNG image with exactly **48 × 48 pixels**.

Example directory structure:

```text
your-repository/
└── your-app/
    ├── index.html
    ├── icon.png
    └── ...
```

You can organize additional files and assets as needed.

## 3. App Information

Prepare the following information before submitting your publishing request:

| Field | Description                                                                                                                                              | Requirement |
|---|----------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| App Name | The name displayed in the Free4Talk External App Store.                                                                                                  | Required, maximum 20 characters |
| App Description | A short description explaining what your app does.                                                                                                       | Required, maximum 150 characters |
| GitHub Username | Your GitHub account username.                                                                                                                            | Required |
| GitHub Repository | The name of your public GitHub repository containing the app.                                                                                            | Required |
| App Path | The path to your app directory within the repository. This directory must contain `index.html` and `icon.png`.                                           | Required |
| Contact Email | An email address used by the Free4Talk team to contact you about your app. This email address will not be publicly displayed or shared with other users. | Required |

**Example:**

If your GitHub Pages URL is:

`https://username.github.io/my-repository/my-app`

Provide the following information:

| Field | Value |
|---|---|
| GitHub Username | `username` |
| GitHub Repository | `my-repository` |
| App Path | `my-app` |

## 4. Submit a Publishing Request

Send an email to:

**free4talk.help@gmail.com**

Subject:

**Request to Publish an External App on Free4Talk**

Include the following information:

```text
App Name:
App Description:

GitHub Username:
GitHub Repository:
App Path:

Contact Email:
```

Example:

```text
App Name: My App
App Description: A simple application for Free4Talk users.

GitHub Username: your-github-username
GitHub Repository: your-repository
App Path: your-app

Contact Email: developer@example.com
```

Replace the example values with your actual information.

## 5. Review and Publication

After receiving your request, Free4Talk will:

1. Review your app information and hosting configuration.
2. Check whether the required files are accessible.
3. Configure the app endpoint.
4. Add the app to the External App Store if approved.

Submitting a request does not guarantee publication. Free4Talk reserves the right to approve or reject any app.

## 6. App Content Policy

Published apps must not contain or promote:

- Copyright-infringing content or materials used without authorization.
- Inappropriate, offensive, hateful, harassing, or discriminatory content.
- Sexual, pornographic, or adult (18+) content.
- Malware, phishing, scams, or other malicious or deceptive functionality.
- Illegal activities or content that may harm users.

Developers are responsible for ensuring their apps and all included content comply with applicable laws and these guidelines.

Free4Talk may reject, remove, or disable apps that violate this policy without prior notice.

## 7. Important Notes

- Keep your GitHub repository public and GitHub Pages enabled.
- Do not rename or move your app directory after publication without notifying Free4Talk.
- Do not remove or rename `index.html` or `icon.png`.
- Contact Free4Talk if you change your repository or app path so the endpoint can be updated.
- Keep your contact email up to date.
- Your app must follow the Free4Talk External App Integration Protocol and applicable security requirements.

Thank you for contributing to the Free4Talk External App ecosystem!
