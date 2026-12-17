## Проект Arduino (обратный отсчёт от 5 до 0)

* **Ссылка на wokwi:** https://wokwi.com/projects/483663718972971009

### Код скетча (`sketch.ino`):
```cpp
void setup() {
  Serial.begin(9600);

  for (int i = 5; i >= 0; i--) {
    Serial.println(i);
    delay(1000);
  }
}

void loop() {
}
```
