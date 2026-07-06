Every off-the-shelf WLED controller ships blind. It drives your LED strips and has zero idea how much current any channel is pulling. Short a strip or overload a connector, and the firmware never knows.

Adding per-channel current sensing sounds like a small feature. It is actually four design problems that fight each other:

→ **The INA219 address space runs out at four channels.** Most layouts route only GND and VS+ on the address pins, so 16 possible addresses collapse to 4. Channel five forces a new chip or a second bus.

→ **Two voltage domains fight each other.** Sensing lives on the high-current LED rail; the bus belongs to the 3.3V ESP32. Power the sensor from 5V and its I2C output kills the ESP32 GPIO without level shifting.

→ **Shunt sizing bites at both ends.** Too high and a 5A channel burns 2.5W in one resistor. Too low and noise eats your resolution. 10mΩ is the compromise — but it forces a Kelvin shunt so trace resistance stays out of the reading.

→ **The fix is an integrated decision, not four parts.** v1.0 keeps all four INA219s on 3.3V, commits to four channels, and uses Kelvin shunts — so overcurrent detection and thermal protection finally become possible.

Read more → https://irjudson.github.io/2026/06/29/led-controller-current-monitoring-design/

#hardware #wled #esp32 #electronics #kickstarter
