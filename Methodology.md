# Networking
A large part of this project was the networking required to communicate between the ESP32 and the client device. Because of the simplicity of the ESP32 and due to the location of the project, we can only connect it to the Middlebury-IoT network. This was particularly challenging because of the constraints of the Middlebury-IoT network, which greatly restricts communication to devices outside of the network. To solve this, we use the MQTT communication protocol when interfacing with the ESP32, the standard for IoT network communication. We first connect the ESP32 to a private MQTT broker and subscribe to a topic on the broker. We can then publish to the same topic on the broker on a different device, which will be picked up and parsed by the ESP32.

<img width="554" height="234" alt="Screenshot 2026-12-18 at 9 22 52 AM" src="https://github.com/user-attachments/assets/6115639d-4738-4c41-8079-fa9e386b767c" />

Once connected and subscribed, all devices are ready for communication. First, the client sends a command to the server through a web interface with the username and password attached. The server parses this data and attempts to connect to the mqtt broker on the client's behalf. The server then publishes a message to a specific topic on the broker that is then picked up by the ESP32, causing it to activate and open the door.

<img width="325" height="234" alt="Screenshot 2026-12-18 at 9 22 49 AM" src="https://github.com/user-attachments/assets/4c08c649-d5ec-49c1-a6cf-b6eea80f1710" />
