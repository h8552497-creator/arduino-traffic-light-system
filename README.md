int red = 8;
int yellow = 9;
int green = 10;

void setup() {
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
}

void loop() {

  // 🚗 GREEN LIGHT
  digitalWrite(green, HIGH);
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  delay(5000);

  // 🟡 YELLOW BLINK
  digitalWrite(green, LOW);

  for(int i = 0; i < 5; i++) {
    digitalWrite(yellow, HIGH);
    delay(300);
    digitalWrite(yellow, LOW);
    delay(300);
  }

  // 🔴 RED LIGHT
  digitalWrite(red, HIGH);
  digitalWrite(yellow, LOW);
  digitalWrite(green, LOW);
  delay(5000);

  // 🔴🟡 RED + YELLOW
  digitalWrite(red, HIGH);
  digitalWrite(yellow, HIGH);
  delay(2000);

}
