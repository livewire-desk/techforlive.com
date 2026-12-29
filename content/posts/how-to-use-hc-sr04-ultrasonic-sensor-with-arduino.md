---
title: How to Use HC-SR04 Ultrasonic Sensor With Arduino
seo_title: HC-SR04 Ultrasonic Sensor With Arduino: Wiring Guide
description: Wire an HC-SR04 ultrasonic sensor to an Arduino Uno, upload a short sketch, and turn echo timing into a distance reading in centimetres.
date: 2026-12-28T15:14:00
updated: 2026-12-29T10:59:00
category: robotics-diy
desk: science
image: /media/blue-hc-sr04-ultrasonic-sensor-module-with-two-rou-0c6f40cb10-1200.webp
image_alt: Blue HC-SR04 ultrasonic sensor module with two round transducers and VCC Trig Echo GND pins
source: contentforge
cf_id: 26224
---
<div class="key"><b>In short:</b> To use an HC-SR04 ultrasonic sensor with Arduino, connect VCC to 5V, GND to GND, Trig to pin 9 and Echo to pin 10. Send a 10-microsecond pulse on Trig, time the Echo pulse, then convert that time into centimetres.<ul><li>Power the classic HC-SR04 from 5V, not the 3.3V pin.</li><li>Trig starts a measurement; Echo reports how long the sound took.</li><li>Distance in centimetres is roughly the echo time in microseconds divided by 58.</li><li>Aim at a flat, hard surface first, and keep the space in front clear.</li><li>Treat a reading of zero as no echo received, never as an object touching the sensor.</li></ul></div>
<h2>How to use HC-SR04 ultrasonic sensor with Arduino</h2>
<p>Learning how to use HC-SR04 ultrasonic sensor with Arduino starts with one simple idea: sound takes time to travel. The module sends a short burst of ultrasound, which is sound pitched too high for people to hear. That burst hits an object, bounces back, and the module reports how long the round trip took. Your sketch then turns that time into a distance. Nothing touches the object, so the sensor suits robots, parking helpers and bin-level projects.</p>
<p>Look at the front of the board and you will see two round metal cans. One is the transmitter, the part that sends the sound. The other is the receiver, the part that listens for the echo. Below them sit four pins labelled VCC, Trig, Echo and GND. Those labels matter more than wire colours. Read them on your own module before plugging anything in, because clones can look slightly different even when the pin order matches.</p>
<p>A measurement has three beats. First, the Arduino holds Trig HIGH for 10 microseconds, a millionth-of-a-second unit written as µs. Next, the module sends its burst and raises Echo HIGH. Echo falls LOW when the reflected sound returns. Because the sound travelled out and back, the distance is half the total path. That halving step is the part beginners most often forget, and skipping it doubles every reading.</p>
<table><thead><tr><th>At a glance</th><th>Answer</th></tr></thead><tbody><tr><td>Supply voltage</td><td>5 V DC</td></tr><tr><td>Trig pin here</td><td>Arduino pin 9</td></tr><tr><td>Echo pin here</td><td>Arduino pin 10</td></tr><tr><td>Trigger pulse</td><td>10 microseconds HIGH</td></tr><tr><td>Rated range</td><td>About 2 to 400 cm</td></tr><tr><td>Distance shortcut</td><td>Echo microseconds divided by 58</td></tr></tbody></table>
[[tool:led-resistor-calculator]]
<h2>What you need, and the voltage rule to respect</h2>
<p>Gather an Arduino Uno or a similar 5-volt board, an HC-SR04 module, four jumper wires and a USB cable. A breadboard, the plastic board with rows of holes for temporary circuits, makes wiring easier but is not essential. You also need the Arduino IDE, the free app where you write and upload sketches. A sketch is simply the name Arduino gives to a program. No extra library is required for the basic reading in this guide.</p>
<p>Voltage is the one rule to get right before power. The classic HC-SR04 is a 5-volt part, so VCC goes to the Arduino pin marked 5V. Do not use the 3.3V pin and hope for the best. Underpowered modules may stay silent, read short, or behave differently from one power-up to the next. GND, short for ground, is the shared return path for the circuit. Sensor and Arduino must share that ground or the signals mean nothing.</p>
<p>Boards differ, though. An Arduino Uno uses 5-volt logic, meaning its pins speak in 5-volt signals, so Echo can connect directly. Many newer boards use 3.3-volt logic instead. On those, a classic HC-SR04 can send a 5-volt Echo signal into a pin that expects less. That can damage the board. Use a voltage divider, two resistors that lower a signal: 1 kilohm from Echo to the board pin and 2 kilohms from that pin to ground brings 5 volts down to about 3.3 volts. Or choose a sensor variant made for 3.3 volts. Check your board first.</p>
<div class="note warn"><b>Warning:</b> Classic HC-SR04 modules run on 5V and answer on Echo at 5V. Never feed that Echo signal straight into a 3.3V-only board.</div>
<h2>Wire the sensor to an Arduino Uno</h2>
<figure class="fig"><img src="/media/teal-arduino-uno-board-showing-digital-pins-and-th-851cceb593-800.webp" alt="Teal Arduino Uno board showing digital pins and the 5V and GND power pins" loading="lazy" decoding="async"><figcaption>Photo: Dllu, via Wikimedia Commons, CC BY-SA 4.0</figcaption></figure>
<p>Unplug the USB cable while you wire. Working unpowered prevents a slipped wire from shorting power to ground. Push one jumper wire onto each sensor pin, then connect the other ends using the table below. Pins 9 and 10 are the pair used throughout this guide. They are not magic numbers. Any two free digital pins can work, as long as the numbers in your sketch match the wires you actually placed.</p>
<p>Take a second look before powering up. VCC should land on 5V, and GND should land on GND. Swapping those two is the classic beginner mistake, and it can harm the module. Trig is an input to the sensor, so the Arduino drives it. Echo is an output from the sensor, so the Arduino only listens there. Mixing Trig and Echo gives silence or nonsense, which at least makes the fault easy to spot once you know the pattern.</p>
<p>Mount or hold the sensor so both cans face the target. Keep wires, breadboard edges and table clutter out of the space directly ahead. The sensor listens in a cone, not along a laser-thin line. Nearby objects at the edge of that cone can answer first. For your first test, face a wall or a large book, square-on and unobstructed.</p>
<ol class="steps"><li>Unplug the USB cable, then connect VCC to 5V and GND to GND.</li><li>Connect Trig to pin 9 and Echo to pin 10.</li><li>Check every wire against the pin labels, then plug USB back in.</li></ol>
<table><caption>HC-SR04 wiring for an Arduino Uno</caption><thead><tr><th>HC-SR04 pin</th><th>Arduino Uno</th><th>Job</th></tr></thead><tbody><tr><td>VCC</td><td>5V</td><td>Powers the sensor</td></tr><tr><td>Trig</td><td>Pin 9</td><td>Starts each measurement</td></tr><tr><td>Echo</td><td>Pin 10</td><td>Reports the echo time</td></tr><tr><td>GND</td><td>GND</td><td>Shared ground</td></tr></tbody></table>
[[amazon:HC-SR04 ultrasonic sensor module|HC-SR04 sensor module|The four-pin distance sensor used in this guide, handy for robot obstacle sensing and level checks.]]
[[amazon:Arduino Uno starter kit jumper wires breadboard|Arduino starter kit|A board, breadboard and jumper wires give a beginner everything needed for this first build.]]
<h2>Upload this sketch and read the distance</h2>
<p>Paste the sketch below into the Arduino IDE, choose your board and port, then upload it. Open the Serial Monitor, the IDE window that shows messages from the board, and set it to 9600 baud. Baud here simply means the speed both sides agreed to talk at. You should see a distance in centimetres appear about five times a second. Slide your hand closer, then farther away. The number should follow in a calm, believable way.</p>
<p>Read the code top to bottom once. The setup section names pin 9 as an output and pin 10 as an input. Inside the loop, Trig goes LOW briefly, then HIGH for 10 microseconds, then LOW again. That short HIGH pulse is the starting pistol. The pulseIn function then waits for Echo to go HIGH and times how long it stays there. Arduino documents pulseIn as returning that length in microseconds, or zero if no complete pulse arrives before the timeout.</p>
<p>The maths is one line. Sound travels at roughly 0.0343 centimetres per microsecond in air, so distance equals echo time multiplied by 0.0343, divided by two for the return trip. Many datasheets give the same idea as a shortcut: echo microseconds divided by 58 gives centimetres. Either form is fine. What matters is handling zero separately. Zero means the echo never came back, so the sketch prints a plain message instead of pretending something sits at zero centimetres.</p>
<p><b>HC-SR04 distance sketch for Arduino Uno</b></p><pre><code>const int trigPin = 9;
const int echoPin = 10;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  digitalWrite(trigPin, LOW);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  unsigned long duration = pulseIn(echoPin, HIGH, 30000UL);

  if (duration == 0) {
    Serial.println(&quot;No echo received&quot;);
  } else {
    float distanceCm = duration * 0.0343 / 2.0;
    Serial.print(&quot;Distance: &quot;);
    Serial.print(distanceCm);
    Serial.println(&quot; cm&quot;);
  }

  delay(200);
}</code></pre>
<h2>Make the readings steadier and more useful</h2>
<p>Datasheets for the classic 5-volt HC-SR04 commonly rate it from about 2 centimetres to 400 centimetres. Treat both ends as best-case figures, not promises. Very close objects can blur into the outgoing burst. Far objects need to be large, flat and facing the sensor to send back a usable echo. In everyday rooms, expect the comfortable middle of the range to behave best. A robot that brakes for a wall needs reliable readings well before contact, not heroics at maximum range.</p>
<p>Surface and angle shape every result. Hard, flat targets such as walls, doors and book covers reflect sound cleanly. Soft fabric, foam and angled surfaces scatter or absorb it. A chair leg may appear and vanish as you move. None of that means your wiring is broken. It means the echo is weak or heading somewhere else. Prove the setup on an easy target first, then look at trickier ones with that baseline in mind.</p>
<p>For a steadier number, take several readings and use the middle value. That approach, called a median, ignores the odd wild spike better than a plain average. Leave a short pause between measurements too, so late echoes from one ping do not confuse the next. The 200-millisecond delay in the sketch is plenty for a first project. Faster loops are possible later. Calm data beats fast data when a robot is deciding whether to turn.</p>
<ul><li>Note the reading at a few measured distances before trusting it on a robot.</li><li>Use the middle of several readings when one value jumps oddly.</li><li>Leave a pause between pings so old echoes can die away.</li><li>Slow down or stop sooner when readings start disagreeing with each other.</li></ul>
<h2>Common mistakes when readings look wrong</h2>
<figure class="fig"><img src="/media/hc-sr04-ultrasonic-sensor-wired-with-jumper-cables-d348f673ce-800.webp" alt="HC-SR04 ultrasonic sensor wired with jumper cables to an Arduino Uno and breadboard" loading="lazy" decoding="async"><figcaption>Photo: Pradana Aumars via Wikimedia Commons, CC BY-SA 4.0</figcaption></figure>
<p>No readings at all? Start with the jumpers themselves. Push each one fully home, and swap any wire that feels loose in its socket. Loose Dupont wires, the common push-on jumper type, cause more grief than faulty sensors do. Then check Trig and Echo against the sketch. If the wires use pins 9 and 10 but the code says something else, the Arduino is shouting into one room and listening in another. Match them and retest.</p>
<p>Readings stuck at zero usually mean no echo returned in time. The target may be too far, too soft, too angled, or simply not in front of the sensor. Move to a solid target at a modest distance and try again. Wild jumps point elsewhere: a wobbling sensor, or measurements fired too quickly. Fix the module in place and slow the loop down. Change one thing at a time so you learn which fix actually worked.</p>
<p>One myth deserves retiring: this sensor does not measure like a ruler in every material. It times sound in air, and air temperature shifts the speed of sound slightly. For obstacle avoidance, parking beeps and rough level checks, that hardly matters. For precise measurement, it does. Use the HC-SR04 for what it is good at. It tells a small robot that something is near, cheaply and simply, and that is exactly why beginners keep reaching for it.</p>
<h2>Quick answers</h2>
<h3>Can I use different Arduino pins for Trig and Echo?</h3>
<p>Yes. Pins 9 and 10 are only a convention from common examples. Pick any two free digital pins, wire Trig and Echo to them, and change trigPin and echoPin in the sketch to match. Power and ground stay on 5V and GND.</p>
<h3>Why does my sketch print no echo received?</h3>
<p>That message means pulseIn timed out without a complete Echo pulse. The target may be too far, too soft or angled away, or a wire may be loose. Move to a solid target at a modest distance, then reseat each jumper.</p>
<h3>Does the HC-SR04 need a library?</h3>
<p>No. The basic reading needs only digitalWrite, delayMicroseconds and pulseIn, which are built into Arduino. Libraries exist and can tidy up repeated readings, but learning the raw timing first makes later troubleshooting far easier.</p>
<h3>Can I power the HC-SR04 from 3.3V?</h3>
<p>Not the classic module. It is specified for 5V, and its Echo output is a 5V signal. Some variants are made for lower-voltage boards, so read the markings and the seller specification for your exact module before wiring it to a 3.3V board.</p>
