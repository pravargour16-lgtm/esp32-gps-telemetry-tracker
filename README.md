# esp32-gps-telemetry-tracker


#include <WiFi.h>
#include <FirebaseESP32.h>
#include <FS.h>
#include <SD.h>
#include <SPI.h>
#include <TinyGPS++.h>

// 1. Mobile Hotspot Details
const char* ssid     = "Brahman";     
const char* password = "harekrishna (ssid / password)"; 

// 2. Firebase Configuration
#define FIREBASE_HOST "YOUR_FIREBASE_AUTH_TOKEN "
#define FIREBASE_AUTH "YOUR_FIREBASE_AUTH_TOKEN" 

FirebaseData firebaseData;
FirebaseAuth auth;
FirebaseConfig config;

#define SD_CS_PIN 5
#define RXD2 16
#define TXD2 17
HardwareSerial gpsSerial(2);

TinyGPSPlus gps;

unsigned long lastSDLogTime = 0;
unsigned long lastCloudSyncTime = 0;
unsigned long lastDebugTime = 0;

const unsigned long SD_LOG_INTERVAL = 5000;     // SD log every 5 sec
const unsigned long CLOUD_SYNC_INTERVAL = 3000;   // Firebase push every 3 sec

void logToSD(float lat, float lng, float speed, String timeStr) {
  File file = SD.open("/gps_log.csv", FILE_APPEND);
  if (file) {
    file.print(lat, 6);
    file.print(",");
    file.print(lng, 6);
    file.print(",");
    file.print(speed, 2);
    file.print(",");
    file.println(timeStr);
    file.close();
  }
}

void sendDataToFirebase(float lat, float lng, float speed, String timeStr) {
  if (WiFi.status() == WL_CONNECTED) {
    FirebaseJson json;
    json.set("latitude", lat);
    json.set("longitude", lng);
    json.set("speed", speed);
    json.set("timestamp", timeStr);

    if (Firebase.setJSON(firebaseData, "/gps/current", json)) {
      Serial.println("-> [Real GPS Data] Firebase Update Success!");
    } else {
      Serial.print("Error sending to Firebase: ");
      Serial.println(firebaseData.errorReason());
    }
  } else {
    Serial.println("WiFi Disconnected!");
  }
}

void setup() {
  Serial.begin(115200);
  delay(1000); // Power stabilize delay

  gpsSerial.begin(9600, SERIAL_8N1, RXD2, TXD2);

  if (!SD.begin(SD_CS_PIN)) {
    Serial.println("SD Card initialization failed!");
  } else {
    Serial.println("SD Card initialized successfully.");
  }

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  Serial.print("Connecting to Hotspot...");

  int retryCount = 0;
  while (WiFi.status() != WL_CONNECTED && retryCount < 30) {
    delay(500);
    Serial.print(".");
    retryCount++;
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\nWiFi Connected successfully!");
    Serial.print("ESP32 IP: ");
    Serial.println(WiFi.localIP());

    config.host = FIREBASE_HOST;
    config.signer.tokens.legacy_token = FIREBASE_AUTH;

    Firebase.begin(&config, &auth);
    Firebase.reconnectWiFi(true);
  } else {
    Serial.println("\nWiFi Connection Failed! Check Hotspot settings.");
  }
}

void loop() {
  // Feed incoming GPS NMEA sentences
  while (gpsSerial.available() > 0) {
    gps.encode(gpsSerial.read());
  }

  // Strictly execute ONLY when GPS fix/location is valid
  if (gps.location.isValid()) {
    float realLat = gps.location.lat();
    float realLng = gps.location.lng();
    float realSpeed = gps.speed.kmph();

    String timeStr = "Fix Acquired";
    if (gps.time.isValid()) {
      char timeBuff[20];
      snprintf(timeBuff, sizeof(timeBuff), "%02d:%02d:%02d UTC", gps.time.hour(), gps.time.minute(), gps.time.second());
      timeStr = String(timeBuff);
    }

    // Cloud Sync to Firebase (Every 3 Seconds)
    if (millis() - lastCloudSyncTime >= CLOUD_SYNC_INTERVAL) {
      sendDataToFirebase(realLat, realLng, realSpeed, timeStr);
      lastCloudSyncTime = millis();
    }

    // Log to SD Card (Every 5 Seconds)
    if (millis() - lastSDLogTime >= SD_LOG_INTERVAL) {
      logToSD(realLat, realLng, realSpeed, timeStr);
      lastSDLogTime = millis();
    }

  } else {
    // Print GPS lock status every 5 seconds on Serial Monitor
    if (millis() - lastDebugTime >= 5000) {
      Serial.print("Waiting for Satellite Fix... Satellites tracked: ");
      Serial.println(gps.satellites.value());
      lastDebugTime = millis();
    }


    
  }
}
