# Driver Drowsiness Detection

An in-car device that watches the driver's eyes, alerts when the driver shows signs of drowsiness, and keeps a history the driver can look back on later.

## People and devices

**Device**:
One unit, made of the PCB and the ESP32-S3-CAM module, installed in one car
_Avoid_: board (when you mean the whole unit), machine

**Driver**:
The person the Device watches, who is also the person viewing their own history. One Device has one Driver
_Avoid_: user (only acceptable when talking about the web pages)

## Monitoring

**Eye Region**:
The square around one eye in the camera image. This part is cropped out and sent to the model to decide the Eye State
_Avoid_: ROI, crop box

**Eye State**:
The per-frame decision on whether the eye in the Eye Region is open, closed, uncertain or not visible
_Avoid_: eye status (when you mean Drowsiness Level)

**PERCLOS**:
The share of time the eyes are closed within a set look-back window (60 seconds by default)
_Avoid_: P80, eye closure rate

**Drowsiness Level**:
How drowsy the driver is at one moment, in 4 levels: 0 normal, 1 getting tired, 2 drowsy, 3 Microsleep
_Avoid_: warning level, alert level, stage

**Microsleep**:
Eyes continuously closed for as long as the threshold (3 seconds by default). This is Drowsiness Level 3
_Avoid_: asleep, sleep

**Distraction**:
A period in which no eye is visible in the Eye Region for as long as the threshold, such as when turning away or looking down at a phone. Counted separately from drowsiness
_Avoid_: No Face, NO_FACE, face not found

**Unmonitored**:
A period in which the Driver's face is visible but the Eye State cannot be decided for as long as the threshold, such as when wearing sunglasses or when the image is too dark or too bright. No drowsiness Alert is raised during this time
_Avoid_: cannot detect (only acceptable as an on-screen message), error, Distraction

## Alerts and history

**Alert**:
A warning the Device gives the Driver through the buzzer, LED or OLED while driving
_Avoid_: notification (when you mean a message sent to a phone)

**Trip**:
The time from when the Device receives power until the power is cut. This is the unit of history
_Avoid_: session, drive, round

**Sample**:
The summary values for each 1 second within a Trip (Eye State, PERCLOS, Drowsiness Level, brightness, IR status)
_Avoid_: log line, record

**Event**:
Something that happens at one point in time in a Trip, such as a change of Drowsiness Level, a Microsleep or a Distraction
_Avoid_: incident, occurrence (when you mean Sample)

**Trip Summary**:
The summary numbers of one Trip, such as driving time, share of time drowsy, number of Microsleeps and longest eye closure
_Avoid_: report, trip report

**Sync**:
Sending the Samples, Events and Trip Summaries that have not been sent yet from the Device to the cloud, when the Device can reach the internet
_Avoid_: upload, backup

**Device Dashboard**:
The web page served by the Device itself, used to view live status, change settings and view Trips that have not been Synced
_Avoid_: local web, on-board web page

**Cloud Dashboard**:
The web page in the cloud where the Driver views the history of every Trip and trends across Trips
_Avoid_: web app, history page
