Indoor IoT Air Quality Monitoring and Controlling using ENS160 

//============Downloaded Library===============
// Arduino AVR Boards by Arduino
// Adafruit Unified Sensor by Adafruit
// Adafruit GFX Library by Adafruit
// Adafruit AHTX0 by Adafruit
// Adafruit SSD1306 Wemos Mini OLED by Adafruit
// Blynk by Volodymyr Shymanskyy
// BlynkNcpDriver by Volodymyr Shymanskyy
// BlynkESP32_BT_WF by Khoi Hoang
// esp32 by Espressif Systems
// DFRobot_ENS160 by DFRobot
// ThingSpeak by Mathworks

// ================= BLYNK =================
#define BLYNK_TEMPLATE_ID "TMPL6z5r7W7Em"
#define BLYNK_TEMPLATE_NAME "Monitoring Indoor eCO2"
#define BLYNK_AUTH_TOKEN "hunuN1sJa5YaHEcpDCZT_uixvoZTSStl"

// ================= INCLUDE =================
#include <WiFi.h>
#include <Wire.h>

#include <BlynkSimpleEsp32.h>
//#include <ThingSpeak.h>

#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_AHTX0.h>
#include <SparkFun_ENS160.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

// ================= WIFI =================
char ssid[] = "namawifi"; // Sesuaikan dengan wifi masing-masing
char pass[] = "passwordwifi";

// ================= THINGSPEAK =================
//unsigned long channelID = 3375104;
//const char * writeAPIKey = "PPX1OHSU090XG0Q2";

WiFiClient client;

// ================= OLED =================
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

// ================= SENSOR =================
Adafruit_AHTX0 aht;
SparkFun_ENS160 ens160;

// ================= RELAY =================
#define RELAY_FAN 26

// ================= TIMER & VARIABEL GLOBAL =================
BlynkTimer timer;

uint16_t g_eco2 = 0;
uint16_t g_tvoc = 0;
float    g_temp = 0;
float    g_hum  = 0;

// ================= FUNGSI KIRIM BLYNK =================
void kirimBlynk() {
  Blynk.virtualWrite(V0, g_eco2);
  Blynk.virtualWrite(V1, g_tvoc);
  Blynk.virtualWrite(V2, g_temp);
  Blynk.virtualWrite(V3, g_hum);
}

// ================= FUNGSI KIRIM THINGSPEAK =================
//void kirimThingSpeak() {
  //ThingSpeak.setField(1, g_eco2);
  //ThingSpeak.setField(2, g_tvoc);
  //ThingSpeak.setField(3, g_temp);
  //ThingSpeak.setField(4, g_hum);
  //ThingSpeak.writeFields(channelID, writeAPIKey);
}

void setup() {

  Serial.begin(115200);
  Wire.begin(21, 22);

  // Relay
  pinMode(RELAY_FAN, OUTPUT);
  digitalWrite(RELAY_FAN, HIGH); // OFF aktuator

  // OLED
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("OLED gagal");
    while (1);
  }

  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  // AHT21
  if (!aht.begin()) {
    Serial.println("AHT21 gagal");
    while (1);
  }

  // ENS160
  if (!ens160.begin()) {            // Tanda ! artinya "kebalikan dari"
    Serial.println("ENS160 gagal");
    while (1);                      // Agar program stop disini, tidak lanjut ke line berikut kalau eror
  }

  ens160.setOperatingMode(SFE_ENS160_STANDARD); // Bisa mode IDLE, SLEEP, RESET

  // WiFi
  WiFi.begin(ssid, pass);
  Serial.print("Menghubungkan WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected");

  // Blynk
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);

  // ThingSpeak
  ThingSpeak.begin(client);

  // ================= DAFTARKAN TIMER =================
  timer.setInterval(1000L, kirimBlynk);      // Atur Blynk tiap 1 detik
  //timer.setInterval(1000L, kirimThingSpeak); // Atur ThingSpeak tiap 1 detik

  Serial.println("Sistem Siap");

  delay(30000);
}

void loop() {

  Blynk.run(); // jalankan Blynk
  timer.run(); // jalankan timer

  sensors_event_t humidity, temp; // Aktivasi sensor AHT21
  aht.getEvent(&humidity, &temp);

  uint16_t eco2 = ens160.getECO2(); // Pembacaan ekivalen CO2
  uint16_t tvoc = ens160.getTVOC(); // Pembacaan Total Volatile Organic Compound

  if (eco2 == 0 || eco2 > 65000) { // Batas ambang pembacaan sensor ENS160
    Serial.println("Data invalid");
    delay(2000);
    return;
  }

  // ================= SIMPAN KE VARIABEL GLOBAL =================
  g_eco2 = eco2;
  g_tvoc = tvoc;
  g_temp = temp.temperature;
  g_hum  = humidity.relative_humidity;

  // ===== RELAY =====
  if (eco2 > 600) {
    digitalWrite(RELAY_FAN, LOW); // ON (aktif aktuator)
  } else {
    digitalWrite(RELAY_FAN, HIGH); // OFF (aktuator mati)
  }

  // ===== OLED =====
  display.clearDisplay();
  display.setCursor(0, 0);

  display.print("eCO2 : ");
  display.print(eco2);
  display.println(" ppm");

  display.print("TVOC : ");
  display.print(tvoc);
  display.println(" ppb");

  display.print("Temp : ");
  display.print(temp.temperature);
  display.println(" C");

  display.print("Hum  : ");
  display.print(humidity.relative_humidity);
  display.println(" %");

  display.display();

// ===== SERIAL =====
Serial.println("====================");
Serial.print("eCO2 : "); Serial.print(g_eco2); Serial.println(" ppm");
Serial.print("TVOC : "); Serial.print(g_tvoc); Serial.println(" ppb");
Serial.print("Temp : "); Serial.print(g_temp); Serial.println(" C");
Serial.print("Hum  : "); Serial.print(g_hum);  Serial.println(" %");
Serial.println("====================");

  delay(2000); // baca sensor tiap 2 detik, kirim data tiap 2 detik jika set via timer
}
