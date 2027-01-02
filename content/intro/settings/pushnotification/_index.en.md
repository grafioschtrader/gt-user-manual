---
title: "Push notifications"
date: 2026-12-07T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
A triggered alarm and, if you wish, further messages reach your phone or tablet as a notification of the operating system, also on the lock screen and in the notification centre. GT uses the Web Push standard for this, which the browsers of Apple, Google, Mozilla and Microsoft support. No app from an app store and no account at Apple or Google is needed. The receiver is the phone application of GT, which you open in the browser of the device under the address of the instance followed by `/grafioschtrader/m/`.
Every GT instance sends directly to the push service of the browser vendor, which passes the notification on to the device. The content is encrypted between GT and your device; the push service cannot read it.
{{< mermaid >}}
graph LR
    A[Alarm or message in GT] --> B[GT server]
    B -->|encrypted| C[Push service of Apple, Google, Mozilla or Microsoft]
    C --> D[Phone or tablet]
    D -->|Tap| E[Phone application of GT]
{{< /mermaid >}}

## Requirements of the instance
Push notifications are only available when the administrator has set up the instance accordingly. If a requirement is missing, the **Notifications** page of the phone application names the reason.
- The global parameter `g.webpush.use` is 1, which is the default. With 0 the administrator switches off all push notifications; the registered devices are kept.
- `g.public.base.url` holds a public address with HTTPS and a host name. An address with `localhost`, an IP address or `http` is not sufficient, because Apple rejects such a sender.
- The instance has a valid TLS certificate. iPhone and iPad do not accept a self-signed certificate for an installed web application.
- The server may reach the push services of Apple, Google, Mozilla and Microsoft over HTTPS (port 443).

If the page reports that the key for push notifications cannot be read, the encryption password of the instance differs from the one the key was created with. Push then pauses without losing devices or the key; with the correct password everything works as before.

## Supported devices
| Device | Browser | Installation on the home screen |
|---|---|---|
| iPhone | Safari | required, from iOS 16.4 |
| iPad | Safari | required, from iPadOS 16.4 |
| Android | Chrome, Edge, Samsung Internet, Opera | not needed |
| Android | Firefox | not needed |

On iPhone and iPad notifications work only in the installed application. Open the phone application in Safari, tap **Share** and then **Add to Home Screen**. From then on, always open GT from the new icon. In an ordinary Safari tab the page offers this instruction instead. On an Android device the browser is sufficient; installing on the home screen is possible but not needed. The desktop browser receives no push notifications from GT.

## Enable notifications
In the dashboard of the phone application, tap the bell in the header. The **Notifications** page shows what is possible on this device. With **Enable notifications** the browser asks whether GT may send notifications. If you allow it, the device is registered and appears under **Your devices**. GT proposes the kind of device and the browser as device name, for example "iPhone · Safari" or "Android · Chrome"; you can change the name afterwards. By default at most ten devices per user are possible.
Depending on the situation, the page shows one of the following states:
- **Preparing notifications …** appears briefly until the browser is ready.
- **This browser does not support notifications.** Use one of the browsers named above.
- **Notifications are blocked.** You declined the browser's question earlier. On iPhone and iPad allow notifications again under Settings → Notifications → GT, on Android in the site settings of the browser for the address of the instance.
- **Complete registration** appears when the browser allowed notifications but the registration at the server failed. The button repeats only the last step.
- **Notifications are active on this device.** Below, you change the device name, choose the extent of the text, send a test notification or disable notifications.

The page offers no activation to a [demo account]({{% relref "/intro/settings#demokonto" %}}), because many visitors use the same account.

## Short or full text
A newly activated device shows only a short text that says there is a new alarm and for which strategy, for example "New alarm: Momentum strategy". Whoever sees your locked phone learns neither the instrument nor prices. With the switch **Show the full text on this device** this device receives the whole message, for example "Price alert triggered: Nestlé – upper limit 95.00 crossed, last price 95.40". The choice applies per device. For a message of the message system the short text reads only "New message", because messages can contain private content.
The push service never sees the content, but it does see the device, the size, the time, the validity period and the urgency of a notification.

## Test notification
With **Send test notification** you check whether notifications reach this device. The answer only says whether the push service accepted the notification, not whether the device showed it. Therefore close the application after the test and check the lock screen. Five test notifications within ten minutes are possible per user.

## Tapping a notification
A tap opens the dashboard of the phone application with the algo monitoring widget. If the application is already open, it switches there. Without a valid session you sign in first and then reach the dashboard. The phone application always shows the client you are signed in with. If you look after a client as an advisor, an alarm can come from that client's portfolio while the dashboard shows your own.

## What GT sends as push notification
A triggered alarm goes to every registered device by default; by activating a device you have agreed to this. In the settings of the message system you can switch this off for the message type **Algo alarm triggered** in the column **Push**, or conversely receive alarms only as push notification, see [Setting message]({{% relref "/admindata#messagesettings" %}}). For the announcements and personal messages of the administrator and for the other system messages, push is off at first and can be switched on in the same column. Messages between users and change proposals for shared data are never pushed.
A push notification of an alarm is valid until 24 hours after the alarm. If a device is unreachable for longer, or GT could not send for that long, it expires; the GT message and the e-mail remain. An outage of the push service does not delay the GT message and the e-mail. GT tries the push notification again later, but only for the devices that have not yet accepted it. How far the delivery of an alarm got is shown by the column **Push notification** in the [alert diagnostics]({{% relref "/algoalert/alert#alert-diagnostics" %}}).
{{% callout note %}}
Delivery of a push notification is not guaranteed. "Accepted by the push service" does not mean that the device showed the notification. The GT message, the e-mail and, if you receive alarms only as push notification, the list of notifications in the alert diagnostics remain authoritative.
{{% /callout %}}

## End notifications and remove devices
With **Disable notifications** you end notifications on the device you are using. Under **Your devices** you see all your devices with the push service, the name and the time the push service last accepted a notification. There you also delete another device, for example a lost phone. Without a phone at hand, remove a device in the browser through the **Settings** menu, see [Push notification devices]({{% relref "/intro/settings#pushdevices" %}}). A removed device stays removed until you activate it again on that device itself. Notifications the push service has already accepted may still arrive.
Signing out and closing the application do not end notifications; they keep arriving. If another user signs in on the same browser, your registration on this device ends, and the other user receives notifications only after choosing **Enable notifications** themselves. If GT finds after a sign-in that this device is no longer registered, the dashboard shows the notice **Notifications are not active on this device.**
A password reset by e-mail removes all your devices, because it is the path of someone who lost control of the account. An ordinary password change, a new passkey or a change of the authenticator app keeps the devices; the security notice by e-mail then names your registered devices, so that a foreign device catches your eye. On iPhone and iPad, deleting the icon from the home screen removes the registration; GT deletes the device itself at the next send attempt.

## Notes on the platforms
- **iPhone and iPad**: You configure the notifications of GT under Settings → Notifications → GT. Focus modes and the setting "Show Previews" also apply to GT.
- **Android**: The power saving features of some manufacturers delay notifications; an exemption for the browser helps. Devices without Google Play services receive push notifications only in Firefox. After "Force stop" of the browser no notifications arrive until the browser is started again.
