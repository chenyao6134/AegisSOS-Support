# AegisSOS App Introduction, Technical Support, and Privacy Policy

Last updated: June 7, 2026

## 1. App Introduction

AegisSOS is an audio and light assistive communication tool designed for urgent situations, outdoor activities, and communication accessibility needs. Users can express requests for help, warnings, or communication needs more quickly through spoken voice, flashlight signals, common phrases, and text-to-flash features.

Voice and flashlight are two independent outputs in AegisSOS. Users can play voice only, use the flashlight only, or enable voice and flashlight at the same time. Flashlight signals use separate built-in patterns or custom rhythms, and spoken text is not converted into Morse code by default.

### Key Features

- Voice playback: Supports text to speech, multilingual recognition, speech rate, volume, and pitch settings.
- Background audio: Voice playback can continue in the background, which is useful when a prompt needs to keep playing.
- Flashlight signals: Built-in SOS, quick help, slow warning, heartbeat flash, strong strobe, and custom rhythms.
- Start voice and light together: Voice and flashlight can be configured separately and started together from the main entry.
- Common phrases: Provides categorized phrases for help, medical, travel, communication accessibility, and outdoor scenarios, with support for adding, editing, pinning, and deleting.
- Text to flash: Converts entered text into Morse code rhythm and controls the flashlight accordingly.
- Live Activity and widgets: Show current status and provide quick actions to open, start, or stop.
- History: Keeps only the latest 5 usage records to keep the settings page clean.

### Important Notice

AegisSOS is an assistive communication tool. It does not replace emergency calls, first aid, medical services, official rescue equipment, or local safety procedures. In a real emergency, please call your local emergency number first and follow professional rescue guidance. Flashing lights may cause discomfort to others. Please use the flashlight feature carefully, legally, and only when it will not affect nearby people.

## 2. Technical Support

If you encounter any issue while using AegisSOS, you can contact technical support through the following methods:

- Support email: TODO_SUPPORT_EMAIL
- Support URL: TODO_SUPPORT_URL
- Developer: TODO_DEVELOPER_NAME

To help us locate the issue more quickly, please include the following information when reporting a problem:

- Device model, such as iPhone 15 Pro.
- iOS version.
- AegisSOS app version.
- Steps performed before the issue occurred.
- Screenshots or screen recordings of the issue.
- Whether Low Power Mode, Silent Mode, Bluetooth headphones, or other audio devices were enabled.

### Frequently Asked Questions

#### 1. The flashlight cannot start

Please confirm that your device has an available flashlight. Some simulators, iPads, or devices without a flashlight cannot use this feature. If the flashlight is being used by the system or another app, it may also be temporarily unavailable. Close other apps that are using the camera or flashlight and try again.

#### 2. Background voice playback does not continue

Please make sure the device volume is turned up, and check whether Bluetooth headphones or another audio output device is connected. AegisSOS uses iOS system audio features for voice playback. Voice playback supports background audio, but system interruptions, headphone switching, or manually stopping playback may end the session.

#### 3. The flashlight stops after entering the background

AegisSOS provides a safety setting to automatically stop flashing when the app enters the background. To reduce accidental activation, battery drain, and impact on nearby people, we recommend keeping this setting enabled. To adjust it, go to the app's settings page.

#### 4. Live Activity or Dynamic Island does not appear

Live Activity requires iOS 16.1 or later, and the system must allow the app to use Live Activities. Please check the Live Activity permission for AegisSOS in iOS Settings.

#### 5. Widget buttons cannot start or stop directly

Interactive widget features depend on newer iOS versions. If your current system does not support interactive actions, the widget can still be used as a quick entry point to open the app.

## 3. Privacy Policy

This Privacy Policy explains how AegisSOS handles data related to users. By using AegisSOS, you acknowledge and agree to the contents of this Privacy Policy.

### 1. What Data We Collect

Based on the current implementation, AegisSOS does not create accounts, does not require login, does not integrate advertising SDKs, does not use third-party analytics SDKs, and does not actively upload user data to developer servers.

AegisSOS stores the following content locally on the user's device to provide app functionality:

- Common phrases created, edited, hidden, or pinned by the user.
- Voice settings, such as default language, speech rate, volume, and pitch.
- Flashlight settings, such as short flash duration, long flash duration, loop interval, maximum continuous flashing duration, and brightness.
- Safety settings, such as confirmation before starting SOS, safety notice before flashing, low power warning, and stopping flash in the background.
- The latest 5 usage history records, such as voice playback, SOS flash, Morse conversion, or common phrase actions.
- Status information required by widgets and Live Activity, such as the current start mode, whether it is enabled, and stop request counters.

This data is used to restore settings on the device, display history, update widgets, and control Live Activity. It is not used for advertising tracking or user profiling.

### 2. Permissions and System Capabilities

AegisSOS uses the following iOS system capabilities:

- Flashlight/camera hardware access: Used only to control the device flashlight switch and brightness. AegisSOS does not take photos, record videos, read the photo library, or upload any camera content.
- System speech synthesis: Used to read aloud text entered by the user or common phrases. AegisSOS does not record audio and does not store the user's voice.
- Background audio: Used to keep voice playback running in the background.
- Haptic feedback: Used to provide local haptic feedback during interactions.
- Live Activity and widgets: Used to display status and provide quick stop, open, or start actions.
- App Groups local shared storage: Used to share necessary status between the main app, widgets, and Live Activity on the same device.

### 3. Data Storage Location

AegisSOS settings, common phrases, and history records are stored locally on the user's device. Widget and Live Activity status is shared on the same device through iOS App Group local storage.

Deleting the app usually deletes local data associated with the app. Users can also clear history, restore default phrases, or reset settings from the app's settings page.

### 4. Data Sharing

AegisSOS does not sell, rent, or share user data with advertisers or data brokers. The current version does not include third-party advertising, third-party analytics, or third-party tracking features.

If a user voluntarily contacts technical support by email or other means, the information provided during that communication will be used only to handle the support request.

### 5. Children's Privacy

AegisSOS does not direct data collection toward children and does not knowingly collect children's personal information. If a guardian believes that a child has provided us with personal information, please contact us through technical support.

### 6. User Controls

Users can manage local data in the following ways:

- Clear history from the settings page.
- Edit, hide, delete, or restore common phrases.
- Reset all settings.
- Uninstall the app to remove locally stored app data.

### 7. Changes to This Privacy Policy

If AegisSOS features, data handling methods, or third-party services change, this Privacy Policy may be updated. The updated Privacy Policy will revise the "Last updated" date.

### 8. Contact Us

If you have any questions about this Privacy Policy or data handling practices, please contact us through the following method:

- Support email: chenyao6134@gmail.com

## 4. App Store Connect Privacy Recommendation

Based on the current code implementation, AegisSOS may be eligible to select "Data Not Collected" for App Store Connect privacy labels. This is based on the current version having no accounts, no uploads to developer servers, no third-party advertising SDKs, no third-party analytics SDKs, and no third-party tracking SDKs.

If crash analytics, statistics, cloud sync, accounts, customer support systems, advertising, subscription payments, location maps, or any capability that transmits data off the device is added in the future, the App Store Connect privacy labels and this document should be reviewed again.
