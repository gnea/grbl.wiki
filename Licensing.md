void setup() {
  Serial.begin(9600);
  testMove(100, 0);    // beklenen: a=+8000, b=+8000 (ikisi aynı yön)
  testMove(0, 100);    // beklenen: a=+8000, b=-8000 (zıt yön)
  testMove(100, 100);  // beklenen: a=+16000, b=0
}

void testMove(float dx, float dy) {
  long a = lround((dx + dy) * 80.0);
  long b = lround((dx - dy) * 80.0);
  Serial.print("dx="); Serial.print(dx);
  Serial.print(" dy="); Serial.print(dy);
  Serial.print(" -> a="); Serial.print(a);
  Serial.print(" b="); Serial.println(b);
}

void loop() {}