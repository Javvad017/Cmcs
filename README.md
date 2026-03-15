# CMCS — College Management & Communication System

An Android app for managing college communication, attendance, notes, notices, and more — built with Firebase and Java.

## Features

- **Authentication** — Phone number login with OTP verification
- **Chat** — Real-time 1-on-1 messaging with message forwarding
- **Notices** — Post and view notices with image/video attachments
- **Stories** — Instagram-style stories with viewer tracking
- **Notes** — Hierarchical notes system (class → subject → note)
- **Attendance** — QR code-based session attendance with scanner
- **Marksheet** — Local marksheet storage using Room database
- **Posts** — Feed and grid post views
- **Fees** — Student fee information (read-only)
- **Highlights** — Pinned media highlights
- **Features** — Slideshow-style feature cards
- **Timetable** — Teacher timetable viewer (zoomable image)
- **University Credentials** — Reauthentication-gated credential storage

## Tech Stack

| Layer | Library |
|---|---|
| Language | Java |
| Min SDK | 28 (Android 9) |
| Backend | Firebase Realtime Database + Firebase Auth |
| Media Storage | Cloudinary |
| Local DB | Room |
| Image Loading | Glide |
| Camera | CameraX |
| QR Codes | ZXing + ML Kit Barcode Scanning |
| Charts | MPAndroidChart |
| Calendar | MaterialCalendarView |
| Video | Media3 / ExoPlayer |

## Getting Started

### Prerequisites

- Android Studio Hedgehog or newer
- JDK 11
- A Firebase project with Realtime Database and Phone Auth enabled
- A Cloudinary account

### Setup

1. Clone the repo
   ```bash
   git clone https://github.com/your-username/cmcs.git
   ```

2. Open the project in Android Studio.

3. Add your `google-services.json` to the `app/` directory (from your Firebase console).

4. Configure Cloudinary credentials in your app (cloud name, API key, API secret).

5. Build and run on a device or emulator running Android 9+.

## Project Structure

```
app/src/main/java/com/example/cmcs/
├── adapters/       # RecyclerView adapters
├── db/             # Room database (marksheet)
├── fragments/      # Bottom nav fragments (Home, Chats, Notices, Me)
├── login/          # Splash, Login, OTP, SetPassword
├── models/         # Data models
└── *.java          # Activity files
```

## Permissions

- `INTERNET` — Firebase & Cloudinary
- `CAMERA` — QR code scanning
- `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` — Media picker (API 33+)
- `READ_EXTERNAL_STORAGE` — Media picker (API < 33)

## License

This project is for educational purposes.
