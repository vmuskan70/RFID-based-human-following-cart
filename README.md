🔹 Description - This system uses an RFID reader (MFRC522) connected to a microcontroller (like Arduino) to detect a specific RFID tag. When the robot detects the authorized tag (target UID), it moves forward, simulating a “following” action. If the tag is not detected, the robot stops.

🔹 Working Principle
1. RFID Detection - The RFID reader continuously scans for nearby RFID tags.
   When a tag comes in range, it reads its UID (Unique Identification Number).
2. UID Matching - The scanned UID is compared with a predefined UID (targetUID).
   If both match → valid user detected.
   If not → ignored.
3. Motor Control Logic - If the correct tag is detected → robot moves forward.
   If no tag or wrong tag → robot stops.

🔹 Main Components
1. Arduino (Microcontroller) – controls the system
2. MFRC522 RFID Module – detects RFID tags
3. RFID Tag/Card – used as an identifier
4. DC Motors – for robot movement
5. Motor Driver (L298N/L293D) – drives motors
6. Power Supply – battery

🔹 Code Function Explanation
1. setup() - Initializes Serial communication
   Starts SPI and RFID module
   Sets motor pins as OUTPUT
2. loop() - Continuously checks for RFID tag
   Calls:
   moveForward() → if tag matches
   moveStop() → if no tag
3. readRFID() - Detects new RFID card
   Reads UID
   Compares with predefined UID
   Returns:
   true → if matched
   false → otherwise
4. Motor Functions - moveForward() → robot moves forward
   moveStop() → robot stops

🔹 Key Features
- Contactless identification
- Simple autonomous movement
- Easy to modify (add turning, speed control, etc.)

🔹 Limitations
1. RFID has very short range (~2–5 cm)
2. Not true “tracking” (only detects presence)
3. Cannot detect direction of the tag

🔹 Applications
1. Human-following robot (basic level)
2. Access-based movement systems
3. Industrial material transport
