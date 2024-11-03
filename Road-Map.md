The software development road map aims to gradually increase the capabilities of the software utilizing the real-time POSIX library as a message bus.

## Phase 1
Adapt the code to use librt message queues

## Phase 2
Create a subsystem ( more accurately a process ) that handles disk reads and writes

## Phase 3
Create a subsystem that automatically downloads tracks from a [polaris](https://github.com/agersant/polaris) music server

## Phase 4
Define realtime messages that relay information used by the display subsystem. These messages would show things like when to display a 'busy' icon on the screen.

## Phase 5
Modify the controller code to accept USB HID mouse events. This will be combined with the activity of creating a PS2 thumb joystick USB device.

## Phase 6
Create a terminal UI app that allows the display of running and enqueued tracks.

