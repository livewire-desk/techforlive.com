---
title: How to Use a DHT11 Temperature Sensor With Arduino
seo_title: DHT11 With Arduino: Wiring, Code and Nan Fixes
description: Wire a DHT11 temperature sensor to Arduino pin 2, install the Adafruit DHT library, and read humidity and temperature in the Serial Monitor.
date: 2026-12-18T15:45:00
updated: 2026-12-18T15:45:00
category: robotics-diy
desk: science
image: /media/arduino-uno-board-viewed-from-above-on-a-white-bac-8bb7677793-1200.webp
image_alt: Arduino Uno board viewed from above on a white background
source: contentforge
cf_id: 24115
---
<div class="key"><b>In short:</b> Wire the DHT11 VCC pin to 5V, GND to GND and DATA to Arduino pin 2. Install the Adafruit DHT sensor library, upload a sketch that reads every two seconds, and open Serial Monitor at 9600 baud.<ul><li>Check whether your module already includes a pull-up.</li><li>A bare 4-pin sensor needs a 10k ohm pull-up resistor.</li><li>Give the slow sensor time between reads.</li><li>Expect whole numbers, not decimal precision.</li><li>Check isnan before trusting any reading.</li></ul></div>
<h2>What the DHT11 measures, and what it cannot</h2>
<p>Learning how to use dht11 temperature sensor with arduino starts with its limits, and this small blue sensor reports air temperature and relative humidity. Relative humidity means how much water vapour the air holds, compared with the most it could hold. One digital wire carries both readings to a single Arduino pin, so no analog input is needed at all, and simple hardware.</p>
<p>The Aosong DHT11 datasheet lists 0 to 50 C and 20 to 90 percent RH as its operating ranges. Accuracy is about plus or minus 2 C, and humidity accuracy is plus or minus 5 percentage points of relative humidity. Those wide bands mean a reading can look exact on screen while still sitting a couple of degrees away from the true room temperature. Guide, not gospel.</p>
<p>This sketch rounds readings to whole numbers for display, and printing extra decimal places would not improve the sensor accuracy. That coarse step suits this sensor, and a room can warm slowly while the display stays flat. Then it jumps by one degree, and nothing is broken when that happens.</p>
<p>Speed is the other limit. The DHT11 is slow, so leave a pause between reads, and faster polling can return failed or stale values. For a bedroom or greenhouse, that pace is fine, and for fast control loops, pick another sensor.</p>
<p>Good first projects play to those strengths, and a desk weather display only needs broad room trends. Plant shelves and storage boxes suit it too, and medical, food safety and precision heating control do not. Choosing the right job matters more than squeezing false precision from code, and honest limits make the build satisfying.</p>
<table><thead><tr><th>At a glance</th><th>Answer</th></tr></thead><tbody><tr><td>Temperature range</td><td>0 to 50 C</td></tr><tr><td>Temperature accuracy</td><td>Plus or minus 2 C</td></tr><tr><td>Humidity range</td><td>20 to 90 percent RH</td></tr><tr><td>Humidity accuracy</td><td>Plus or minus 5 percent RH</td></tr><tr><td>Data pin used here</td><td>Arduino pin 2</td></tr><tr><td>Serial speed</td><td>9600 baud</td></tr></tbody></table>
[[tool:led-resistor-calculator]]
<h2>Module or bare sensor changes the wiring</h2>
<figure class="fig"><img src="https://tse1.mm.bing.net/th?q=blue+DHT11+sensor+module+on+white+background&amp;w=560&amp;h=380&amp;c=7&amp;rs=1&amp;p=0&amp;o=5&amp;pid=1.7" alt="blue DHT11 sensor module on white background" loading="lazy" decoding="async"></figure>
<p>Two forms cause most beginner confusion, and a 3-pin module mounts the sensor on a small board. Its pins are usually labelled VCC, DATA and GND, and most such modules include a pull-up resistor on the board. Three wires are enough. Easiest start.</p>
<p>A bare 4-pin sensor looks different. Hold it with the grille facing you and the leads pointing down, then number the pins left to right. Pin 1 is VCC, pin 2 is DATA, pin 3 is not connected, and pin 4 is GND.</p>
<p>A pull-up resistor holds the data line high between messages, and the sensor pulls the line low in timed pulses to send bits. If nothing holds the line high, the Arduino sees mush, and Module boards hide this detail. Bare sensors make you handle it yourself.</p>
<p>Pin order is not universal on modules, and some boards put DATA in the middle. Others arrange the pins differently, even when the sensor looks identical. Read the printing beside the pins and trust those labels over wire colour, memory, or any photo you found online. One swap wastes an evening.</p>
<p>Buying advice follows from that choice, and beginners should favour the labelled 3-pin module. It removes one part and one common error, and Bare sensors suit compact builds on custom boards. Either version reports the same kind of data, and price and packaging differ more than performance does here.</p>
<table><caption>DHT11 wiring to an Arduino Uno</caption><thead><tr><th>Sensor connection</th><th>Arduino connection</th><th>Note</th></tr></thead><tbody><tr><td>VCC</td><td>5V</td><td>3.3V can work on some boards</td></tr><tr><td>DATA or OUT</td><td>Digital pin 2</td><td>Change DHTPIN if you move it</td></tr><tr><td>GND</td><td>GND</td><td>Shared ground is required</td></tr><tr><td>Bare sensor pin 3</td><td>Leave unconnected</td><td>Only on the 4-pin version</td></tr><tr><td>10k ohm resistor</td><td>Between DATA and VCC</td><td>Bare sensor only, modules include it</td></tr></tbody></table>
<div class="note warn"><b>Warning:</b> Unplug USB power before moving wires. Check every wire once more before reconnecting USB power.</div>
<h2>How to use a DHT11 temperature sensor with Arduino</h2>
<p>Start with the board unplugged. Place the sensor or module on a breadboard, which is a reusable board for temporary circuits, and keep its grille facing open air. Do not press it flat against warm parts, and air needs to reach the sensing element inside.</p>
<p>This wiring uses 5 V because it assumes a 5 V board such as the Uno R3, and Arduino boards do not all use the same GPIO voltage. Connect VCC to the 5V pin, and connect GND to a GND pin next. Then connect DATA to digital pin 2, and Pin 2 is a common choice in examples. Any free digital pin can work, if the code matches, and short wires help.</p>
<p>Check your module documentation before adding parts. Most DHT11 modules include a pull-up, and if yours has no onboard pull-up, add a 10k ohm resistor between DATA and VCC. A bare sensor needs that resistor fitted between its DATA and VCC rows.</p>
<p>Look over the circuit once before power, and VCC should not touch GND. DATA should land on pin 2, not beside it, and the unused pin on a bare sensor stays empty. Then plug in USB. A module LED may light, if your board has one, and no smoke. No heat. No smell.</p>
<p>Wire colours are your own choice, and red for VCC and black for GND is a helpful habit. Yellow or white often marks DATA in example builds, and colour never proves a connection, though. Trace each wire end to end before power, and that slow check prevents reversed connections.</p>
[[amazon:DHT11 temperature humidity sensor module|DHT11 sensor module|The 3-pin module suits beginners because its pull-up resistor is already fitted.]]
[[amazon:Arduino starter kit breadboard jumper wires|Arduino starter kit|A kit gives beginners the board, breadboard and jumper wires this build needs.]]
<h2>Install the library before uploading code</h2>
<p>Arduino cannot read this sensor with plain pin commands alone, and the DHT11 uses timed pulses on one wire. A library handles that timing for you, and Adafruit publishes the common choice, named DHT sensor library. Install it through the Arduino IDE Library Manager.</p>
<p>Open Tools, then Manage Libraries, in the Arduino IDE, and search for DHT sensor library and choose the Adafruit entry. Accept the Adafruit Unified Sensor dependency if the IDE offers it, and that second library is required by recent versions. Skipping it causes compile errors.</p>
<p>Compile errors mention missing files, such as DHT.h, and that usually means the library is absent, not that your wiring failed. Install first, then upload again. Keep the board and port selections correct too, and Tools menus hold both settings. Wrong port means no upload, however good the wiring and code may be.</p>
<p>Examples inside the library are worth opening, and they show the same pin, type and isnan pattern used below. Reading one example also confirms the library installed properly, and change only the pin and sensor type at first. Small changes are easier to debug.</p>
<p>Library updates rarely change this basic pattern, and Pin definition, sensor type and begin call stay familiar. If an update breaks an old sketch, read its release notes, and also confirm both Adafruit libraries updated together. Mismatched versions can confuse beginners.</p>
<ol class="steps"><li>Open Tools, then Manage Libraries.</li><li>Search for DHT sensor library by Adafruit.</li><li>Install it and accept the Unified Sensor dependency.</li><li>Restart the IDE if the library does not appear.</li></ol>
<h2>Upload this sketch and watch Serial Monitor</h2>
<figure class="fig"><img src="https://tse1.mm.bing.net/th?q=Arduino+DHT11+sensor+breadboard+temperature+display&amp;w=560&amp;h=380&amp;c=7&amp;rs=1&amp;p=0&amp;o=5&amp;pid=1.7" alt="Arduino DHT11 sensor breadboard temperature display" loading="lazy" decoding="async"></figure>
<p>The sketch below reads humidity first, then temperature in Celsius, and it waits two seconds at the top of each loop. That pause respects the slow sensor, and it also gives you readable output, line by line. Faster output helps nobody.</p>
<p>Two settings matter most. DHTPIN is set to 2, matching the wiring, and DHTTYPE is set to DHT11, matching the sensor. If either value is wrong, readings fail, and the isnan check catches failed reads. Isnan means is not a number, so nan never reaches your project logic.</p>
<p>Upload the sketch, then open Serial Monitor from the Tools menu, and set the speed to 9600 baud, matching Serial.begin in the code. Baud means symbols per second on that serial link, and Mismatched speeds produce garbled text. Correct speeds produce clean humidity and temperature lines.</p>
<p>A good line looks like Humidity: 51 % Temperature: 24 C in the monitor. Breathe gently near the sensor, and humidity should rise. Cupping warm hands nearby may nudge temperature upward, and give it a minute to settle afterwards. Slow response is built into this part, because the sensing element and its plastic case both need time to match the surrounding air. Patience helps.</p>
<p>Serial output is only the first milestone, and later, the same two values can drive a small display. They can also switch a fan through a relay module, and keep the isnan guard in every version. Bad data should pause action, not trigger it, and that habit protects plants, pets and equipment.</p>
<p><b>Read a DHT11 on pin 2</b></p><pre><code>#include &lt;DHT.h&gt;

#define DHTPIN 2
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  delay(2000);
  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();

  if (isnan(humidity) || isnan(temperature)) {
    Serial.println(&quot;Failed to read from DHT sensor&quot;);
    return;
  }

  Serial.print(&quot;Humidity: &quot;);
  Serial.print(humidity, 0);
  Serial.print(&quot; %  Temperature: &quot;);
  Serial.print(temperature, 0);
  Serial.println(&quot; C&quot;);
}</code></pre>
<h2>Common mistakes that cause nan or odd readings</h2>
<p>Nan is the classic DHT11 complaint. Work through the wiring table once, slowly, and compare it with the code pin. One change at a time shows which fix mattered.</p>
<p>Reading too fast is next. Take a reading about every two seconds in this example. Calling the Adafruit library more frequently does not necessarily give you a fresh measurement, and later projects can use timers instead of delay. The reading gap still matters, however you schedule it.</p>
<p>Placement can bend readings without any fault, and direct sun warms the plastic case. A nearby voltage regulator adds heat too, and sealed boxes trap stale, humid air around the grille. Mount the sensor in open shade instead, and keep it away from motors, lamps and warm chips.</p>
<p>Odd values also follow from expecting too much, and two degrees of error is within specification. Humidity can lag after a shower or open window, and compare trends over an hour, not single lines. If accuracy starts to matter, move to a DHT22, and same idea, better numbers, still slow.</p>
<p>Keep a short fault log while testing, and note the wiring, code pin and result after each change. Patterns appear quickly on paper. Random swapping hides the real cause, and methodical checks also help when asking others for support. Clear details get useful answers faster than vague complaints.</p>
<div class="note warn"><b>Common mistake:</b> Do not delete the isnan check to hide nan. A failed read is useful information, so keep it visible while testing.</div>
<h2>Quick answers</h2>
<h3>Can a DHT11 run from 3.3V instead of 5V?</h3>
<p>Use 5 V for the Uno R3 setup shown here. On a 3.3 V board, verify the sensor or module supports 3.3 V operation first. Never connect a DATA line pulled up to 5 V directly to a GPIO pin that is not 5 V tolerant.</p>
<h3>Why does my DHT11 print nan?</h3>
<p>Nan means the read failed. Check pin order, the data pin number in code, and the pull-up resistor on a bare sensor.</p>
<h3>How accurate is a DHT11 in a normal room?</h3>
<p>Plan on about plus or minus 2 C and plus or minus 5 percent humidity. It suits room trends and learning projects. It does not suit precise control.</p>
<h3>Can I use a different Arduino pin?</h3>
<p>Yes. Pick another free digital pin, wire DATA there, and change DHTPIN in the sketch to match. Avoid pins already used by other parts.</p>
<h3>Should I buy a DHT11 or a DHT22?</h3>
<p>Choose the DHT11 for a first low cost build. Choose the DHT22 when you need a wider range and finer, more accurate readings.</p>
