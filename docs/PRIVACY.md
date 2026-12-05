# GATAS Connect Privacy Policy

Last updated December 5, 2026.

## Who is responsible

Ries van Twisk and Jens Rodenhausen are responsible for GATAS Connect. Ries van
Twisk also operates the GATAS traffic server. You can contact us about privacy
at [therapie_kuppel7l@icloud.com](mailto:therapie_kuppel7l@icloud.com).

This policy covers the GATAS Connect app and participation in its TestFlight beta.

## Traffic, weather and aircraft lookups

- **Local use.** GATAS Connect processes data received from a paired GATAS over
  Bluetooth. In Standalone mode or when GPS fallback is active, it uses the
  mobile device's location to display your position and calculate nearby traffic
  alerts. If you enable EFB forwarding, a compatible app on the same device can
  receive aircraft position and traffic data through GDL90. That app handles the
  data under its own privacy policy.
- **Internet traffic.** When this feature is active, the app sends aircraft
  position and configuration data to the selected GATAS traffic server over
  unencrypted UDP. The data can include precise coordinates, time, altitude,
  speed, track, the aircraft address and a GATAS or app-generated identifier. In
  Bluetooth relay mode, the app forwards configuration data received from the
  GATAS device. The traffic service uses the position to select nearby traffic.
  Your aircraft's position and identifier can also be made visible to other
  traffic-service users.
- **Weather and radar airports.** A request can include a station code or
  coordinates for the area you are viewing. GATAS Connect sends these requests
  over HTTPS to the GATAS server to retrieve weather or airport data.
- **Aircraft metadata.** If the app looks up an aircraft's registration and
  type, it sends the aircraft's ICAO address over HTTPS to [adsbdb](https://www.adsbdb.com/).
  Network requests also make the originating IP address available to the
  recipient service.

Use **Hardware only** in the app settings to stop the app's Internet traffic,
weather and aircraft lookups while keeping local radar and EFB forwarding
available. A GATAS device's own server connection is managed in its settings.

## TestFlight, Discord and support

When you test an iOS beta, Apple automatically provides the development team
with crash reports and beta usage information, such as the app version, device
model, OS version and session counts. Apple also forwards the feedback and
screenshots you choose to send through TestFlight. The team uses these data to
investigate problems and improve the app.

If you join only through the public TestFlight link, Apple hides your name and
email address from the team. An email address you provide with specific feedback
is visible with that feedback. With a personal invitation, the team uses the
address supplied for the invitation to enroll you and manage your participation.
If you request an invitation on Discord, Discord handles your account and
messages under its own privacy policy. We can see what you share with us there.
See [Apple's TestFlight privacy notice](https://www.apple.com/legal/privacy/data/en/test-flight/)
and the [Discord privacy policy](https://discord.com/privacy).

GitHub issues and public Discord channels can be read by others. When reporting
a problem, review your attachments for personal information, including positions
or aircraft identifiers on screenshots.

## Diagnostic recordings

Diagnostics are off by default. When you start a recording or enable **Record
every session**, the app stores a technical log on the device. It records app
and OS versions, relative timings, selected settings, GPS availability and
accuracy ranges, and connection or session events. It excludes coordinates,
aircraft and device identifiers, server addresses and packet contents. A file
leaves the app's local storage when you choose to share it through the system
share menu. If you send it to us, we use it to investigate your report.

You can delete recordings in **Settings → Diagnostics**. The app keeps up to
five automatic recordings and removes recordings older than seven days when it
checks saved sessions. Copies you export are managed separately from the app.

## Why we use the data

Where the GDPR applies, we process data needed to provide the app and beta
features you request under Article 6(1)(b). We process diagnostic and support
data and use technical logs under Article 6(1)(f) for our legitimate interests
in operating the service, diagnosing problems and improving the app.

## Retention

The GATAS server uses current positions to return nearby traffic. In the live
fleet view, a position expires about one minute after the most recent update.
The server does not keep a flight history. The latest stored device
configuration can include coordinates if the server receives the configuration
after a position in the same request. The project has not set a specific
retention period for saved device configurations or server logs.

We keep invitation details while they are needed to manage your beta
participation. We keep feedback and diagnostic files you send us for as long
as needed to process your report and investigate or resolve the issue.
Apple explains its own retention practices in the TestFlight privacy notice.

## Your rights

Where the applicable law provides these rights, you can ask for access to,
correction or deletion of your personal data, or for restrictions on its use.
You can also object to certain processing, request data portability or withdraw
consent where consent is the legal basis. You may lodge a complaint with the
competent data protection authority. For requests about our handling of your
data, use the privacy contact above. To manage data Apple holds, visit
[Apple Data and Privacy](https://privacy.apple.com/).
