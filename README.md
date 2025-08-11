// README.md

Expo Light Meter (Prototype)

This is a small Expo (React Native) prototype for a Light Meter feature. It uses the device camera EXIF data (if available) to estimate ambient brightness, and provides a calibration mode so you can map the device readings to real-world lux values.

> Important: Not all devices include EXIF brightness data. When EXIF is unavailable, the app will ask you to use the calibration procedure (provide a reference lux value) or use a fallback estimation. Camera-based estimates are approximate — true lux readings require a dedicated ambient light sensor or external hardware.




---

Files

App.js — main React Native (Expo) app. Contains the Light Meter screen and calibration UI.

package.json — dependencies.



---

How to run (development)

1. Install Node.js (LTS) and npm.


2. Install Expo CLI globally (optional): npm install -g expo-cli.


3. From the project folder:

npm install
expo start


4. Open Expo Go on your Android phone and scan the QR code — or run on an Android emulator.




---

How to build signed APK (using EAS)

This repo is prepared for EAS builds. Steps overview:

1. Create an Expo account (https://expo.dev) and login locally: npx expo login.


2. Install EAS CLI: npm install -g eas-cli and login: eas login.


3. Configure eas.json (a basic production profile will be provided in README inside the code doc).


4. Run: eas build -p android --profile production and follow instructions to let EAS manage credentials.


5. Download the produced .apk from the EAS dashboard.




---

// package.json

{ "name": "expo-light-meter", "version": "0.1.0", "private": true, "main": "node_modules/expo/AppEntry.js", "scripts": { "start": "expo start", "android": "expo run:android", "web": "expo start --web" }, "dependencies": { "expo": "^48.0.0", "expo-camera": "~13.2.0", "expo-dev-client": "^1.3.0", "react": "18.2.0", "react-native": "0.71.8" } }

// App.js

import React, { useState, useEffect, useRef } from 'react'; import { StyleSheet, Text, View, TouchableOpacity, Platform, TextInput, Alert } from 'react-native'; import { Camera } from 'expo-camera'; import * as FileSystem from 'expo-file-system';

export default function App() { const [hasPermission, setHasPermission] = useState(null); const cameraRef = useRef(null); const [exifInfo, setExifInfo] = useState(null); const [statusText, setStatusText] = useState('Press "Measure" to capture EXIF (if available)'); const [calibrationLux, setCalibrationLux] = useState(''); const [calibrationReading, setCalibrationReading] = useState(null); const [calibrationRatio, setCalibrationRatio] = useState(1);

useEffect(() => { (async () => { const { status } = await Camera.requestCameraPermissionsAsync(); setHasPermission(status === 'granted'); })(); }, []);

const takeAndReadExif = async () => { if (!cameraRef.current) return; setStatusText('Capturing picture...'); try { const photo = await cameraRef.current.takePictureAsync({ quality: 0.5, exif: true, skipProcessing: true }); // photo.exif may contain BrightnessValue or other fields on some devices const exif = photo.exif || null; setExifInfo(exif);

if (exif) {
    // Try common EXIF fields that may indicate brightness
    const candidates = [
      exif.BrightnessValue,
      exif.ExposureBiasValue,
      exif.ExposureTime,
      exif.ISOSpeedRatings,
      exif.ExposureProgram,
      exif.LightSource
    ];
    setStatusText('EXIF captured. See values below. Use calibration for lux estimate.');
    // If BrightnessValue exists, set as reading
    if (exif.BrightnessValue !== undefined) {
      setCalibrationReading(Number(exif.BrightnessValue));
    } else {
      // no direct brightness; still keep exif for advanced user
      setCalibrationReading(null);
    }
  } else {
    setStatusText('No EXIF data available on this device/image. Use calibration mode.');
  }

  // Clean up temporary file if needed
  if (photo && photo.uri) {
    // keep small; optionally delete
    // await FileSystem.deleteAsync(photo.uri, { idempotent: true });
  }
} catch (err) {
  console.error(err);
  Alert.alert('Capture failed', String(err));
  setStatusText('Capture failed — see console');
}

};

const applyCalibration = () => { if (!calibrationLux || !calibrationReading) { Alert.alert('Calibration required', 'Both a known lux value and a device reading are required.'); return; } const lux = Number(calibrationLux); const reading = Number(calibrationReading); if (isNaN(lux) || isNaN(reading) || reading === 0) { Alert.alert('Invalid values', 'Please enter numeric calibration values and ensure reading != 0'); return; } const ratio = lux / reading; setCalibrationRatio(ratio); Alert.alert('Calibration saved', Mapping ratio set to ${ratio.toFixed(3)} (lux per device-reading)); };

const getEstimatedLux = () => { if (!calibrationReading) return null; return calibrationReading * calibrationRatio; };

if (hasPermission === null) { return <View style={styles.container}><Text>Requesting camera permission...</Text></View>; } if (hasPermission === false) { return <View style={styles.container}><Text>No access to camera</Text></View>; }

return ( <View style={styles.container}> <Text style={styles.title}>Light Meter (Prototype)</Text> <View style={styles.cameraContainer}> <Camera style={styles.camera} ref={cameraRef} ratio="16:9" /> </View>

<TouchableOpacity style={styles.button} onPress={takeAndReadExif}>
    <Text style={styles.buttonText}>Measure (capture)</Text>
  </TouchableOpacity>

  <Text style={styles.status}>{statusText}</Text>

  <View style={styles.infoBox}>
    <Text style={styles.infoTitle}>EXIF Data (if any)</Text>
    <Text selectable>{exifInfo ? JSON.stringify(exifInfo, null, 2) : 'No EXIF data captured yet.'}</Text>
  </View>

  <View style={styles.calBox}>
    <Text style={styles.infoTitle}>Calibration</Text>
    <Text>Device reading: {calibrationReading !== null ? String(calibrationReading) : '—'}</Text>
    <TextInput
      style={styles.input}
      placeholder="Enter known lux value (e.g. 500)"
      keyboardType="numeric"
      value={calibrationLux}
      onChangeText={setCalibrationLux}
    />
    <TouchableOpacity style={styles.smallButton} onPress={applyCalibration}>
      <Text style={styles.buttonTextSmall}>Apply Calibration</Text>
    </TouchableOpacity>
    <Text>Estimated lux: {getEstimatedLux() !== null ? getEstimatedLux().toFixed(1) : '—'}</Text>
    <Text style={{ marginTop: 6, fontSize: 12, color: '#666' }}>
      Note: If EXIF BrightnessValue exists that's used as device reading. Otherwise calibrationReading will be empty and you must use an alternate known reading.
    </Text>
  </View>

  <View style={{ height: 36 }} />
</View>

); }

const styles = StyleSheet.create({ container: { flex: 1, backgroundColor: '#fff', padding: 12 }, title: { fontSize: 20, fontWeight: '600', marginBottom: 8 }, cameraContainer: { height: 200, backgroundColor: '#000', borderRadius: 8, overflow: 'hidden' }, camera: { flex: 1 }, button: { backgroundColor: '#1976D2', padding: 12, borderRadius: 8, alignItems: 'center', marginTop: 10 }, buttonText: { color: '#fff', fontWeight: '600' }, status: { marginTop: 8, color: '#333' }, infoBox: { marginTop: 10, padding: 8, borderWidth: 1, borderColor: '#ddd', borderRadius: 6 }, infoTitle: { fontWeight: '600', marginBottom: 6 }, calBox: { marginTop: 10, padding: 8, borderWidth: 1, borderColor: '#ddd', borderRadius: 6 }, input: { borderWidth: 1, borderColor: '#ccc', padding: 8, borderRadius: 6, marginTop: 6 }, smallButton: { backgroundColor: '#388E3C', padding: 8, borderRadius: 6, alignItems: 'center', marginTop: 8 }, buttonTextSmall: { color: '#fff' } });

