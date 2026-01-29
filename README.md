GitHub folder structure
Copy code

smart-parking-system/
│
├── arduino/
│   └── smart_parking.ino
│
├── server/
│   ├── app.py
│   └── templates/
│       └── index.html
│
├── README.md
└── requirements.txt
1️⃣ Arduino code (arduino/smart_parking.ino)
Copy code
Cpp
// 3 parking slots example
int slot1 = 2;
int slot2 = 3;
int slot3 = 4;

void setup() {
  Serial.begin(9600);
  pinMode(slot1, INPUT);
  pinMode(slot2, INPUT);
  pinMode(slot3, INPUT);
}

void loop() {
  int s1 = digitalRead(slot1);
  int s2 = digitalRead(slot2);
  int s3 = digitalRead(slot3);

  // Send data like: 1,0,1
  Serial.print(s1);
  Serial.print(",");
  Serial.print(s2);
  Serial.print(",");
  Serial.println(s3);

  delay(1000);
}
(Assume sensor gives 1 = free, 0 = occupied)
2️⃣ Python Flask server (server/app.py)
Copy code
Python
from flask import Flask, render_template
import serial

app = Flask(__name__)

# change COM port for your system (e.g. COM3 or /dev/ttyUSB0)
ser = serial.Serial('COM3', 9600)

slots = [1, 1, 1]

@app.route('/')
def index():
    global slots
    if ser.in_waiting:
        line = ser.readline().decode().strip()
        data = line.split(',')
        if len(data) == 3:
            slots = [int(x) for x in data]
    return render_template('index.html', slots=slots)

if __name__ == '__main__':
    app.run(debug=True)
3️⃣ Web page (server/templates/index.html)
Copy code
Html
<!DOCTYPE html>
<html>
<head>
    <title>Smart Parking</title>
    <meta http-equiv="refresh" content="2">
    <style>
        .slot {
            width:120px; height:120px;
            display:inline-block;
            margin:20px;
            line-height:120px;
            font-size:20px;
            color:white;
        }
        .free { background:green; }
        .full { background:red; }
    </style>
</head>
<body>
    <h1>Smart Parking System</h1>

    {% for s in slots %}
        {% if s == 1 %}
            <div class="slot free">FREE</div>
        {% else %}
            <div class="slot full">FULL</div>
        {% endif %}
    {% endfor %}
</body>
</html>
4️⃣ Requirements (requirements.txt)
Copy code

flask
pyserial
Install with:
Copy code
Bash
pip install -r requirements.txt
5️⃣ README.md (for GitHub)
Copy code
Markdown
# Smart Parking System 🚗

A simple IoT-based smart parking system using Arduino and Python Flask.

## Features
- Detects free and occupied parking slots using IR sensors
- Displays live parking status on a web page
- Low-cost and easy to build

## Hardware
- Arduino Uno
- IR sensors (one per slot)
- USB cable

## Software
- Arduino IDE
- Python 3
- Flask
- PySerial

## How it works
1. IR sensors detect vehicles in each slot.
2. Arduino reads sensor values and sends data via Serial.
3. Python Flask server reads serial data.
4. Web page shows slot status (Green = Free, Red = Full).

## Run the project
1. Upload `smart_parking.ino` to Arduino.
2. Connect Arduino to PC.
3. Update COM port in `app.py`.
4. Run:
   ```bash
   python app.py
Open browser: http://127.0.0.1:5000
Copy code

## How to upload to GitHub

```bash
git init
git add .
git commit -m "Smart Parking System project"
git branch -M main
git remote add origin https://github.com/yourusername/smart-parking-system.git
git push -u origin main# Smart-parking-system-
