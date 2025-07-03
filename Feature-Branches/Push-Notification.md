## Sending Push Notification

> This guide explains the push notification implementation in the `feature/push-notification` branch of Exzly, covering how notifications are sent using Web Push and Firebase, and how they are handled by the service worker.

---

- [Sending Push Notification](#sending-push-notification)
- [Overview](#overview)
- [Configuration](#configuration)
- [New Environment](#new-environment)
  - [Environment Variables](#environment-variables)
- [Sending Push Notification Using WebPush](#sending-push-notification-using-webpush)
- [Sending Push Notification Using Firebase Admin SDK](#sending-push-notification-using-firebase-admin-sdk)

## Overview

Exzly provides built-in support for sending and receiving push notifications using both **Web Push** and **Firebase Cloud Messaging (FCM)**. Notifications can be triggered from the backend using the `pushNotificationHelper`, and are handled in the browser through the service worker.

## Configuration

## New Environment

| **Variable**         | **Description**                                                                                  | **Example Value**                       | **Actions secrets and variables** |
| -------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------- | --------------------------------- |
| **Web Push**         |                                                                                                  |                                         |                                   |
| `PUBLIC_VAPID_KEY`   | Public key for VAPID (Voluntary Application Server Identification) for Web Push Notifications    | `BFC0B3D8B4D8F1...`                     | `secret`                          |
| `PRIVATE_VAPID_KEY`  | Private key for VAPID used to sign push notifications                                            | `K56F9G93V8...`                         | `secret`                          |
| `DEVELOPER_EMAIL`    | Developer contact email address used in Web Push configurations                                  | `developer@example.com`                 | `secret`                          |
| **Firebase**         |                                                                                                  |                                         |                                   |
| `FIREBASE_ADMIN_SDK` | Path to the Firebase Admin SDK service account key JSON file used for server-side authentication | `./src/firebase/serviceAccountKey.json` | `secret`                          |

### Environment Variables

Pada branch ini telah ditambahkan beberapa environment baru sebagai berikut:

## Sending Push Notification Using WebPush

This example demonstrates how to send a push notification using the **WebPush**.

```js
const { pushNotificationHelper } = require('@exzly-helpers');

// Subscription object received from the browser
const subscription = {
  endpoint:
    'https://fcm.googleapis.com/fcm/send/duPu_oHMe8E:APA91bEyB3xE4F9ebJi_53JIPuC1bDNn94nhwVipC2IVg2A1c5IV9t-zBiH0pOUlvzGHlP1lC4DiP1rs1tPcCV0V3ymoFFtWi7bDzQkirGKzHQ9SxpaGZYcGKHwfEMThI7cjkGKF8iMO',
  expirationTime: null,
  keys: {
    p256dh:
      'BFXWc9abFD8okNvsyngBSfJ3uEBl8obIHeOjETSm30not2Wb3jqSccoBm755TpKfS3KBcMIQMgT6lKIYsCZsjSw',
    auth: 'G4lmio_rf5kev73ebveCXg',
  },
};

// Sending the Web Push notification
await pushNotificationHelper.webPushSendNotification(subscription, {
  title: 'Web Push Notification',
  body: 'This is an example of a notification sent through Web Push',
  image: 'https://616f-36-71-139-209.ngrok-free.app/2444825.jpg',
});
```

**Example of Web Push Notification Display:**

![Web Push Notification Test](https://github.com/user-attachments/assets/40434cdb-e028-4370-b06e-577451bc7b86)

## Sending Push Notification Using Firebase Admin SDK

This example demonstrates how to send a push notification using the **Firebase Admin SDK**.

```js
const { pushNotificationHelper } = require('@exzly-helpers');

// Subscription received from the client (usually a Firebase token)
const subscription =
  'elNuWUohhiClK1_FxioURK:APA91bGH6vbm1qy9rn0vWiDjvesSwGHWlHq8bD5CI3RBJ1JIjmj1Q6r7GAmeByYmOmfZqUrpygNP7JPfc1mJJ8kQBplrxAajW1BDsOVPCddE9b8J_XduiUI';

// Sending the notification using Firebase Admin SDK
await pushNotificationHelper.firebaseSendNotification(subscription, {
  title: 'Firebase Notification',
  body: 'This is an example of a notification sent through Firebase',
  image: 'https://616f-36-71-139-209.ngrok-free.app/2444825.jpg',
});
```

**Example of Firebase Push Notification Display:**

![Firebase Push Notification Test](https://github.com/user-attachments/assets/a49fd3a7-1a99-48ce-b688-044cce6e32de)
