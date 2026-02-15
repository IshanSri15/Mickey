# Design Document: Mickey - Hindi-first AI Scam Call & Repair Safety Assistant

## Design Overview

Mickey is a privacy-first, mobile-only Android application built for non-technical Hindi-speaking users in India. It combines on-device AI for real-time scam call protection with a simple, secure repair mode using Android's native Work Profile isolation. The design prioritizes minimalism, elderly-friendliness, offline operation, and strong privacy guarantees.

## 1. System Architecture (High-Level)

### Platform
- **Target Platform**: Android (API 29+ / Android 10+ for broad budget device compatibility)
- **Primary Language**: Kotlin
- **Minimum Device Requirements**: 2GB RAM, Android 10+

### Core Components

1. **On-device AI Inference Engine**
   - Gemini Nano via AICore (where available)
   - Fallback to TensorFlow Lite / MediaPipe LLM Inference API
   - Hindi speech-to-text and pattern matching

2. **Android Work Profile API**
   - Isolated "repair room" environment
   - No access to personal profile storage, Gallery, or app data
   - Clean, minimal launcher/home screen

3. **Accessibility Service**
   - Call screening and voice response
   - UI monitoring for repair mode
   - Declared with clear justification for user transparency

4. **Background Services**
   - Foreground services for active monitoring
   - WorkManager for low-priority tasks
   - Battery-optimized scheduling

5. **Local Storage**
   - EncryptedSharedPreferences for sensitive data
   - Room Database for logs and alert configurations
   - AES-256 encryption for all sensitive data

### Data Flow Principle

All sensitive processing (call audio, transcription, camera, location) happens on-device. No cloud upload of audio, images, or personal data. Optional AWS Bedrock usage only for tip generation (not core functionality).


## 2. High-Level Workflow – Scam Call Screener

### Call Screening Flow

1. **Incoming Call Detection**
   - PhoneStateListener / Telecom API detects incoming call
   - Check if number is unknown/not in contacts

2. **On-Device AI Analysis**
   - Real-time audio analysis using on-device speech-to-text
   - Pattern matching for Hindi scam phrases:
     - "Aapka OTP" (Your OTP)
     - Urgency phrases ("turant", "abhi", "jaldi")
     - Fake bank names + link requests
     - UPI/payment urgency

3. **Auto-Answer with Hindi Voice**
   - If high risk detected, AI auto-answers
   - Plays natural Hindi voice: "Kaun bol rahe ho? Kya maamla hai?" (Who is speaking? What is the matter?)

4. **Real-Time Transcription**
   - On-device STT transcribes caller reply
   - No audio stored or transmitted

5. **Scam Likelihood Scoring**
   - Keyword analysis + urgency detection + intent scoring
   - Confidence score: 0.0 to 1.0

6. **Outcome Actions**
   - **Scam detected (>0.8)**: Auto-hang-up + beep + notification to user
   - **Suspicious (0.5-0.8)**: User warning notification with details
   - **Safe (<0.5)**: Pass call to user normally

### Performance Requirements
- Analysis must complete within 1 second
- Works offline without internet connectivity
- Optimized for low-end Android devices


## 3. Repair Mode Architecture (Family Safe Mode / Parivaar Suraksha Mode)

### Trigger Methods

1. **Manual Activation**
   - One-tap big button in app
   - Large, Hindi-labeled: "परिवार सुरक्षा मोड" (Parivaar Suraksha Mode)

2. **Voice Command**
   - Hindi voice trigger: "Repair mode on" or "Parivaar Suraksha Mode on"
   - On-device voice recognition

3. **Auto-Activation via Geofence**
   - GPS-based detection near known repair locations
   - Requires explicit location permission (opt-in)
   - Suggests activation, requires user confirmation

### Activation Flow

1. **User Confirmation**
   - User taps button or confirms voice/location prompt
   - Authentication required (PIN/pattern/password/biometric)

2. **Work Profile Creation/Management**
   - App creates or activates Android Work Profile
   - Clean, empty profile with minimal apps
   - Isolated from personal profile storage

3. **UI Switch**
   - Foreground switches to Work Profile UI
   - Minimal launcher/home screen displayed
   - Clear visual indicator: "Repair Mode Active"

4. **Enhanced Protection**
   - Stricter call screening (lower scam threshold: 0.6 instead of 0.8)
   - Personal notifications disabled
   - Monitoring starts for suspicious activity

### Monitoring During Repair Mode

The app monitors (via Accessibility Service):
- App launch attempts
- Gallery/file access attempts
- Permission grant requests
- Password/authentication failures

All monitoring data stays on-device and feeds into the real-time Privacy Risk Score.


## 4. Silent Owner Alert Flow (Ethical & Opt-in)

### Design Principles
- **Disabled by default**: User must explicitly opt-in
- **Clear consent**: Plain-language explanation of what happens
- **Minimal data collection**: Only photo + location, no storage
- **Direct transmission**: SMS/email only, no cloud storage

### Activation Flow

1. **Wrong Password Detection**
   - In repair mode: Monitor authentication attempts
   - Counter tracks consecutive failures
   - Threshold: 3 or more wrong attempts

2. **Immediate On-Device Action**
   - Capture single frame from front camera (CAMERA permission)
   - Capture current GPS location (LOCATION permission)
   - Timestamp the event

3. **Alert Payload Composition**
   - Photo (JPEG, compressed)
   - GPS coordinates
   - Timestamp
   - Device identifier (anonymized)

4. **Direct Transmission**
   - Send via SMS using SmsManager API
   - Or send via email using Intent.ACTION_SENDTO
   - Pre-configured family number/email from setup

5. **Data Deletion**
   - Photo deleted immediately after send
   - Location data not stored
   - Only transmission log kept (success/failure)

### User Consent Screen

Shown during initial setup:
- **Hindi Title**: "मालिक सूचना" (Owner Alert)
- **Explanation**: "अगर मरम्मत के दौरान कोई 3 बार गलत पासवर्ड डालता है, तो फोटो और जगह की जानकारी आपके परिवार को भेजी जाएगी।" (If someone enters wrong password 3 times during repair, photo and location will be sent to your family.)
- **Opt-in checkbox**: Disabled by default
- **Family contact configuration**: Phone number and/or email


## 5. AI Privacy Risk Score Design

### Purpose
Provide real-time, simple visual feedback about suspicious activity during repair mode.

### Input Data (Real-Time, Local)

1. **Failed Authentication Count**
   - Weight: High (each failure adds significant risk)

2. **App Open Attempts in Work Profile**
   - Weight: Medium (attempts to access personal apps)

3. **Gallery / File Access Attempts**
   - Weight: High (direct attempts to access personal data)

4. **New Permission Grants**
   - Weight: Medium (suspicious if many permissions granted)

### Processing

**Simple Rule-Based Classifier** (on-device):
```
Risk Score = (failed_auth * 30) + (app_attempts * 10) + (gallery_attempts * 25) + (permissions * 15)

If Risk Score < 30: 🟢 SAFE
If 30 <= Risk Score < 70: 🟡 MEDIUM
If Risk Score >= 70: 🔴 HIGH
```

**Optional Lightweight ML Classifier**:
- TensorFlow Lite model (< 1MB)
- Trained on synthetic repair session data
- Inputs: Same as above + temporal patterns
- Output: Risk probability (0.0 to 1.0)

### Output Display

**Visual Indicator in App UI**:
- Large, color-coded icon
- 🟢 SAFE: "सब सुरक्षित" (All Safe)
- 🟡 MEDIUM: "थोड़ा जोखिम" (Some Risk)
- 🔴 HIGH: "उच्च जोखिम" (High Risk)

**Hindi Text Explanation**:
- SAFE: "कोई संदिग्ध गतिविधि नहीं" (No suspicious activity)
- MEDIUM: "कुछ ऐप खोलने की कोशिश हुई" (Some app access attempts)
- HIGH: "कई गलत पासवर्ड या डेटा एक्सेस की कोशिश" (Multiple wrong passwords or data access attempts)

### Update Frequency
- Real-time updates (within 1 second of monitored action)
- Persistent display during entire repair session


## 6. Auto Repair Report Generation

### Data Collection

**Local Logs During Repair Mode**:
- Repair session start timestamp
- Repair session end timestamp
- List of apps attempted to be accessed
- Count of blocked access attempts
- Authentication failure count
- Final Privacy Risk Score
- Any Silent Owner Alerts triggered

### Summary Generation

**Option 1: On-Device Lightweight AI**
- Use TFLite/MediaPipe with prompt-based generation
- Template: "Repair session from {start} to {end}. {apps_accessed}. {suspicious_actions}. Final status: {risk_score}."
- Translate to natural Hindi

**Option 2: Rule-Based Template**
- Simpler, more reliable for MVP
- Pre-defined Hindi templates based on risk level
- Fill in specific details (times, app names, counts)

### Output Format

**Simple Hindi Card** shown after exiting repair mode:

```
📱 मरम्मत रिपोर्ट (Repair Report)

⏰ समय: 2:30 PM - 4:15 PM
📅 तारीख: 15 फरवरी 2026

✅ सुरक्षा स्थिति: सब सुरक्षित (All Safe)

📊 विवरण:
- कोई संदिग्ध गतिविधि नहीं
- 0 गलत पासवर्ड प्रयास
- 0 ऐप एक्सेस प्रयास

🔒 आपका डेटा सुरक्षित रहा।
```

**For Medium/High Risk**:
```
📱 मरम्मत रिपोर्ट (Repair Report)

⏰ समय: 2:30 PM - 4:15 PM
📅 तारीख: 15 फरवरी 2026

⚠️ सुरक्षा स्थिति: थोड़ा जोखिम (Some Risk)

📊 विवरण:
- 2 गलत पासवर्ड प्रयास
- Gallery खोलने की 1 कोशिश (रोक दी गई)
- WhatsApp खोलने की 1 कोशिश (रोक दी गई)

🔒 सभी प्रयास रोक दिए गए।
```

### Delivery Method
- Shown as notification immediately after exiting repair mode
- Also available in-app under "Repair History" section
- Can be shared via screenshot or text


## 7. UX Principles

### Hindi-First Design

**Primary Language**: Hindi (Devanagari script)
- All UI text in Hindi by default
- English fallback option in settings
- Voice guidance in Hindi for key actions

**Font and Typography**:
- Large, readable Devanagari fonts (minimum 16sp for body text)
- High contrast for readability
- Support for regional Hindi variations

### Elderly-Friendly Interface

**Large Buttons**:
- Minimum touch target: 48dp x 48dp
- Primary actions: 64dp x 64dp
- Clear spacing between interactive elements

**High-Contrast Colors**:
- WCAG AA compliant color combinations
- Primary: Deep blue (#1565C0) on white
- Warning: Orange (#F57C00) on white
- Danger: Red (#C62828) on white
- Success: Green (#2E7D32) on white

**Minimal Screens**:
- Maximum 3-4 elements per screen
- Clear visual hierarchy
- No hidden menus or complex navigation

**Voice Guidance**:
- Text-to-speech for key actions
- Voice confirmation for mode changes
- Audio feedback for button presses

### One-Tap Actions

**Core Flows Require 1-2 Taps**:
1. Activate Family Safe Mode: 1 tap + authentication
2. View Repair Report: 1 tap from notification
3. Check Protection Status: Visible on home screen (0 taps)

### Minimal Jargon

**Use Simple Hindi Words**:
- "सुरक्षा मोड" (Suraksha Mode) instead of "Protection Mode"
- "सब सुरक्षित" (Sab Safe) instead of "All Secure"
- "स्कैम रोक दिया" (Scam Rok Diya) instead of "Scam Blocked"
- "मरम्मत" (Marammat) instead of "Repair"

### Onboarding

**3-Step Wizard**:

**Step 1: Welcome**
- Hindi greeting: "नमस्ते! Mickey में आपका स्वागत है।" (Welcome to Mickey!)
- Brief explanation with visuals
- Voice narration option

**Step 2: Permissions**
- Clear explanation for each permission
- Why it's needed in simple terms
- Visual icons showing what each permission does
- Optional permissions clearly marked

**Step 3: Setup**
- Configure authentication method
- Optional: Set up Silent Owner Alert
- Optional: Add repair shop locations
- Voice command demo


## 8. Privacy & Ethics Considerations

### Consent and Transparency

**Explicit Permissions**:
- Plain-language explanations for every permission
- Visual demonstrations of what each permission enables
- Opt-in for all sensitive features (camera, location, alerts)
- Easy opt-out at any time

**Permission Explanations**:
- **Phone**: "स्कैम कॉल को रोकने के लिए" (To block scam calls)
- **Accessibility**: "मरम्मत के दौरान ऐप्स को रोकने के लिए" (To block apps during repair)
- **Camera**: "गलत पासवर्ड पर फोटो लेने के लिए (केवल अगर आप चाहें)" (To take photo on wrong password - only if you want)
- **Location**: "मरम्मत की दुकान के पास सूचना के लिए (केवल अगर आप चाहें)" (For notification near repair shop - only if you want)

### No Cloud Storage

**On-Device Only**:
- Call audio: Processed in real-time, never stored
- Transcriptions: Temporary, deleted after analysis
- Photos (Silent Alert): Sent directly via SMS/email, never stored
- Location data: Captured only when needed, not stored
- Activity logs: Encrypted locally, never sent to cloud

**Optional Cloud Features**:
- AWS Bedrock for tip generation only (opt-in)
- Anonymized, aggregated statistics only
- No personal data ever transmitted

### Data Minimization

**Collect Only What's Needed**:
- Scam detection: Only metadata (number pattern, timing)
- Repair monitoring: Only action types, not content
- Logs: Event types and counts, not personal details

**Automatic Deletion**:
- Call transcriptions: Deleted immediately after analysis
- Detection cache: Cleared after 24 hours
- Old logs: Deleted after 90 days

### Transparency

**In-App Privacy Dashboard**:
- Shows what data is collected
- Shows what data is stored locally
- Shows what data (if any) is shared
- Clear controls to delete all data

**Privacy Policy**:
- Simple Hindi language
- Visual infographics
- No legal jargon
- Accessible from main screen

### Accessibility Service Justification

**Clear Use Cases**:
1. **Call Screening**: Detect incoming calls and auto-answer for scam detection
2. **Repair Mode Monitoring**: Track app launch attempts to protect personal data
3. **UI Monitoring**: Detect authentication failures for Silent Owner Alert

**Limitations**:
- Only active when explicitly enabled by user
- Clear notification when service is running
- Can be disabled at any time
- No data collection beyond stated purposes


## 9. Scalability & Future-Proofing

### Budget Device Support

**Tested on Low-RAM Devices**:
- Target: 2GB RAM Android 10+ devices
- Lightweight AI models (< 10MB total)
- Aggressive memory management
- Background process optimization

**Performance Targets**:
- App launch: < 2 seconds
- Mode activation: < 2 seconds
- Call analysis: < 1 second
- SMS analysis: < 2 seconds
- RAM usage: < 100MB
- CPU usage: < 5% average

### Battery Optimization

**Foreground Service Strategy**:
- Use foreground service only when actively monitoring
- Clear notification explaining why service is running
- Automatic stop when not needed

**WorkManager for Background Tasks**:
- Log cleanup: Daily, during device idle
- Cache cleanup: Every 6 hours, during device idle
- Model updates: Weekly, on WiFi + charging

**Aggressive Battery Optimization**:
- Doze mode compatibility
- App Standby Bucket optimization
- Battery Saver mode adaptation (reduce monitoring frequency)

### Future Expansion

**Modular AI Architecture**:
- Separate models for different languages
- Easy to add Tamil, Telugu, Bengali, etc.
- Language packs downloadable on-demand

**Feature Modularity**:
- Scam Call Screener: Independent module
- Repair Mode: Independent module
- Silent Owner Alert: Optional module
- Easy to add new protection features

**Potential Future Features**:
- SMS scam detection (currently focused on calls)
- UPI transaction monitoring
- App permission auditing
- Family sharing (multiple devices linked)
- Community scam reporting

### Technology Evolution

**AI Model Updates**:
- Over-the-air model updates
- A/B testing for new models
- Rollback capability if issues detected
- User feedback loop for model improvement

**Android Version Support**:
- Current: Android 10+ (API 29+)
- Future: Maintain support for 3 major versions back
- Graceful degradation for older devices


## 10. Technical Implementation Details

### Technology Stack

**Android Application**:
- **Language**: Kotlin
- **Minimum SDK**: Android 10 (API 29)
- **Target SDK**: Android 14 (API 34)

**Key Libraries**:
- **AI/ML**: 
  - Gemini Nano (via AICore API) - primary
  - TensorFlow Lite - fallback
  - MediaPipe LLM Inference API - fallback
- **Work Profile**: Android Enterprise APIs (DevicePolicyManager)
- **Accessibility**: AccessibilityService
- **Storage**: 
  - Room Database for structured data
  - EncryptedSharedPreferences for sensitive data
- **Encryption**: Android Keystore + AES-256-GCM
- **Networking** (optional): Retrofit + OkHttp for AWS communication
- **Background**: WorkManager for scheduled tasks
- **UI**: Jetpack Compose for modern, declarative UI

**Optional AWS Backend**:
- **Lambda**: Python 3.11 runtime for tip generation
- **Bedrock**: For optional AI-powered tips
- **S3**: For optional anonymized analytics (opt-in)
- **CloudWatch**: For monitoring (if AWS features used)

### AI Model Architecture

**Scam Call Detector**:
- **Input**: Audio stream (16kHz, mono)
- **Processing Pipeline**:
  1. Speech-to-Text (on-device, Hindi)
  2. Text preprocessing and tokenization
  3. Feature extraction (keywords, urgency markers, patterns)
  4. Classification (scam vs. legitimate)
- **Model**: Lightweight LSTM or Transformer (< 5MB)
- **Output**: Scam probability (0.0 to 1.0) + threat type

**Privacy Risk Scorer**:
- **Input**: Event sequence (app attempts, auth failures, etc.)
- **Processing**: Rule-based + optional lightweight ML
- **Model**: Simple feedforward network (< 1MB) or decision tree
- **Output**: Risk level (SAFE/MEDIUM/HIGH)

### Data Storage Schema

**Room Database Tables**:

```kotlin
@Entity(tableName = "repair_sessions")
data class RepairSession(
    @PrimaryKey val id: String,
    val startTime: Long,
    val endTime: Long?,
    val riskScore: String,
    val appAttempts: Int,
    val authFailures: Int,
    val alertsTriggered: Int
)

@Entity(tableName = "scam_detections")
data class ScamDetection(
    @PrimaryKey val id: String,
    val timestamp: Long,
    val phoneNumberHash: String,
    val confidenceScore: Float,
    val threatType: String,
    val action: String  // "blocked", "warned", "allowed"
)

@Entity(tableName = "activity_logs")
data class ActivityLog(
    @PrimaryKey val id: String,
    val timestamp: Long,
    val eventType: String,
    val detailsJson: String  // Encrypted
)
```

**EncryptedSharedPreferences Keys**:
- `protection_mode_state`: Current protection mode
- `auth_method`: Selected authentication method
- `silent_alert_enabled`: Boolean
- `family_contact_phone`: Encrypted phone number
- `family_contact_email`: Encrypted email
- `repair_locations`: List of GPS coordinates


### Android Permissions Required

**Essential Permissions** (requested on first use):
- `READ_PHONE_STATE`: Detect incoming calls
- `ANSWER_PHONE_CALLS`: Auto-answer for scam screening
- `RECORD_AUDIO`: Analyze call audio (on-device only)
- `BIND_ACCESSIBILITY_SERVICE`: Monitor app launches in repair mode

**Optional Permissions** (requested only if features enabled):
- `CAMERA`: For Silent Owner Alert (opt-in)
- `ACCESS_FINE_LOCATION`: For location-based repair mode activation (opt-in)
- `SEND_SMS`: For Silent Owner Alert via SMS (opt-in)

**Work Profile Permissions**:
- `BIND_DEVICE_ADMIN`: Create and manage Work Profile
- `MANAGED_PROFILE`: Isolate personal data

### Security Implementation

**Encryption**:
```kotlin
object SecurityManager {
    private const val KEY_ALIAS = "mickey_master_key"
    
    fun encryptData(plaintext: ByteArray): EncryptedData {
        val cipher = Cipher.getInstance("AES/GCM/NoPadding")
        val key = getOrCreateKey()
        cipher.init(Cipher.ENCRYPT_MODE, key)
        return EncryptedData(
            ciphertext = cipher.doFinal(plaintext),
            iv = cipher.iv
        )
    }
    
    fun decryptData(encrypted: EncryptedData): ByteArray {
        val cipher = Cipher.getInstance("AES/GCM/NoPadding")
        val key = getOrCreateKey()
        val spec = GCMParameterSpec(128, encrypted.iv)
        cipher.init(Cipher.DECRYPT_MODE, key, spec)
        return cipher.doFinal(encrypted.ciphertext)
    }
    
    private fun getOrCreateKey(): SecretKey {
        val keyStore = KeyStore.getInstance("AndroidKeyStore")
        keyStore.load(null)
        
        return if (keyStore.containsAlias(KEY_ALIAS)) {
            keyStore.getKey(KEY_ALIAS, null) as SecretKey
        } else {
            val keyGenerator = KeyGenerator.getInstance(
                KeyProperties.KEY_ALGORITHM_AES,
                "AndroidKeyStore"
            )
            keyGenerator.init(
                KeyGenParameterSpec.Builder(
                    KEY_ALIAS,
                    KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
                )
                .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
                .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
                .setKeySize(256)
                .setUserAuthenticationRequired(false)
                .build()
            )
            keyGenerator.generateKey()
        }
    }
}
```

**Authentication**:
```kotlin
class AuthenticationManager(private val context: Context) {
    private val biometricPrompt: BiometricPrompt
    private var failedAttempts = 0
    private var lockoutUntil: Long = 0
    
    fun authenticate(callback: AuthCallback) {
        if (isLockedOut()) {
            callback.onLockout(getRemainingLockoutTime())
            return
        }
        
        when (getAuthMethod()) {
            AuthMethod.BIOMETRIC -> authenticateBiometric(callback)
            AuthMethod.PIN -> authenticatePin(callback)
            AuthMethod.PATTERN -> authenticatePattern(callback)
            AuthMethod.PASSWORD -> authenticatePassword(callback)
        }
    }
    
    private fun onAuthSuccess(callback: AuthCallback) {
        failedAttempts = 0
        callback.onSuccess()
    }
    
    private fun onAuthFailure(callback: AuthCallback) {
        failedAttempts++
        if (failedAttempts >= 3) {
            lockoutUntil = System.currentTimeMillis() + 30_000
            callback.onLockout(30_000)
        } else {
            callback.onFailure(3 - failedAttempts)
        }
    }
}
```


## 11. Testing Strategy

### Dual Testing Approach

Mickey will use both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Test concrete scenarios with known inputs and outputs
- Verify integration points between components
- Test error handling paths
- Validate UI behavior with specific user interactions

**Property-Based Tests**: Verify universal properties across all inputs
- Test invariants that should hold for any valid input
- Use randomized input generation to discover edge cases
- Validate correctness properties from the design document
- Each property test runs minimum 100 iterations

Together, these approaches provide comprehensive coverage: unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Testing Framework Configuration

**Android Testing Stack**:
- **JUnit 5**: For unit tests
- **Kotest**: For property-based testing in Kotlin
- **Mockk**: For mocking dependencies
- **Espresso**: For UI testing
- **Robolectric**: For Android framework testing without emulator

**Property Test Configuration**:

Each property-based test must:
1. Run minimum 100 iterations (configured via Kotest)
2. Include a comment tag referencing the design property
3. Use appropriate generators for input data
4. Validate the correctness property from the design document

Example configuration:

```kotlin
class ProtectionManagerPropertyTests : StringSpec({
    "Property 1: Mode activation timing" {
        checkAll(100, Arb.protectionMode()) { mode ->
            // Feature: mickey-privacy-app, Property 1
            // For any protection mode, activation SHALL complete within 2 seconds
            
            val manager = ProtectionManager()
            val startTime = System.currentTimeMillis()
            
            manager.activate(mode)
            
            val duration = System.currentTimeMillis() - startTime
            duration shouldBeLessThan 2000
        }
    }
})
```

### Test Coverage Requirements

**Unit Test Coverage**:
- Minimum 80% code coverage for business logic
- 100% coverage for security-critical components (encryption, authentication)
- All error handling paths must be tested

**Property Test Coverage**:
- Every correctness property in the design document must have a corresponding property test
- Each property test must be tagged with its property number


## 12. Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria from the requirements document, I identified several testable properties that capture the core correctness guarantees of Mickey. These properties focus on:

1. **Timing constraints**: Operations must complete within specified time limits
2. **State persistence**: Protection modes must survive device reboots
3. **Authentication requirements**: Mode changes require proper authentication
4. **Data isolation**: Personal data must be blocked during repair mode
5. **Privacy guarantees**: All processing happens on-device, no cloud storage of sensitive data
6. **Performance constraints**: Resource usage must stay within limits

The following properties provide comprehensive validation coverage while avoiding redundancy.

### Hindi-First AI Scam Call Screener Properties

**Property 1: Auto-answer timing for unknown calls**
*For any* incoming call from an unknown number, when the Scam Call Screener auto-answers, the auto-answer action SHALL complete within 1 second of call detection.
**Validates: Requirements 1.1**

**Property 2: Hindi voice greeting playback**
*For any* auto-answered call, the system SHALL play the Hindi voice greeting "Kaun bol rahe ho? Kya maamla hai?" immediately after auto-answering.
**Validates: Requirements 1.2**

**Property 3: On-device AI processing**
*For any* scam detection analysis, the AI Detection Engine SHALL use only on-device models (Gemini Nano, MediaPipe, or TFLite) without transmitting audio to external servers.
**Validates: Requirements 1.3, 17.1, 17.2, 17.3**

**Property 4: Offline scam detection capability**
*For any* incoming call, the Scam Call Screener SHALL perform detection analysis without requiring internet connectivity.
**Validates: Requirements 1.4**

**Property 5: Real-time transcription timing**
*For any* caller response during auto-answered call, the AI Detection Engine SHALL transcribe the Hindi audio in real-time with latency less than 500ms.
**Validates: Requirements 2.1**

**Property 6: Hindi scam pattern detection**
*For any* transcribed caller response containing known Hindi scam patterns ("Aapka OTP", urgency phrases, fake bank requests), the AI Detection Engine SHALL detect at least one pattern.
**Validates: Requirements 2.2**

**Property 7: Scam likelihood scoring timing**
*For any* caller response, the AI Detection Engine SHALL calculate a scam likelihood score within 1 second of receiving the complete response.
**Validates: Requirements 2.3**

**Property 8: High-confidence scam auto-hangup**
*For any* call with scam likelihood score exceeding 0.8, the system SHALL automatically hang up the call and display a notification to the user.
**Validates: Requirements 2.4, 2.5**


### Family Safe Mode Properties

**Property 9: One-tap activation timing**
*For any* user tap on the Family Safe Mode button, the mode SHALL activate within 2 seconds of the tap (after authentication).
**Validates: Requirements 3.2**

**Property 10: Confirmation message display**
*For any* Family Safe Mode activation, the system SHALL display a confirmation message in Hindi (with English fallback) to the user.
**Validates: Requirements 3.3**

**Property 11: Voice command activation**
*For any* voice command "Repair mode on" or "Parivaar Suraksha Mode on" in Hindi, the system SHALL recognize the command and prompt for activation confirmation.
**Validates: Requirements 3.4**

**Property 12: Mode state persistence across reboots**
*For any* active Family Safe Mode session, if the device reboots, the mode SHALL remain active after the reboot completes (round-trip property).
**Validates: Requirements 3.5**

**Property 13: Stricter scam filtering in repair mode**
*For any* incoming call while Family Safe Mode is active, the Scam Call Screener SHALL use a lower scam threshold (0.6) compared to normal mode (0.8).
**Validates: Requirements 4.1, 4.2**

**Property 14: Persistent repair mode notification**
*For any* time period while Family Safe Mode is active, a persistent notification indicating "Repair Mode Active" SHALL be displayed.
**Validates: Requirements 4.3**

**Property 15: Work Profile isolation**
*For any* attempt to access personal profile apps (Gallery, messaging, user-installed apps) while Repair Room is active, the access SHALL be blocked.
**Validates: Requirements 5.2, 5.3, 5.4**

**Property 16: System settings accessibility**
*For any* system settings app required for repair diagnostics, while Repair Room is active, the app SHALL remain accessible.
**Validates: Requirements 5.5**

**Property 17: Location-based activation suggestion**
*For any* GPS location within 100 meters of a known repair location (when location permission granted), the system SHALL display a notification suggesting Family Safe Mode activation.
**Validates: Requirements 6.2**

**Property 18: Post-repair safety scan timing**
*For any* Family Safe Mode deactivation, the post-repair safety scan SHALL complete within 10 seconds.
**Validates: Requirements 7.1, 7.2**

**Property 19: Suspicious app detection**
*For any* new application installed during Family Safe Mode session, the post-repair scan SHALL detect and report it to the user.
**Validates: Requirements 7.3**


### Silent Owner Alert Properties

**Property 20: Default disabled state**
*For any* fresh installation of Mickey, the Silent Owner Alert feature SHALL be disabled by default.
**Validates: Requirements 8.1**

**Property 21: Consent screen display**
*For any* attempt to enable Silent Owner Alert, the system SHALL display a clear consent screen explaining the feature before enabling.
**Validates: Requirements 8.2**

**Property 22: Wrong password threshold detection**
*For any* sequence of 3 or more consecutive wrong password attempts during Family Safe Mode, the Silent Owner Alert mechanism SHALL be triggered (if enabled).
**Validates: Requirements 9.2**

**Property 23: Photo and location capture**
*For any* triggered Silent Owner Alert, the system SHALL capture exactly one front-camera photo and the current GPS location.
**Validates: Requirements 9.3, 9.4**

**Property 24: Direct transmission without storage**
*For any* captured alert data (photo + location), the system SHALL send it via SMS/email to the pre-configured family contact and SHALL NOT store it in any local or cloud storage.
**Validates: Requirements 9.5, 9.6**

### AI Privacy Risk Score Properties

**Property 25: Real-time monitoring during repair mode**
*For any* time period while Family Safe Mode is active, the system SHALL monitor device actions (app opens, gallery attempts, password failures) in real-time.
**Validates: Requirements 10.1, 10.2**

**Property 26: Risk score calculation timing**
*For any* monitored action during Family Safe Mode, the Privacy Risk Score SHALL be updated within 1 second of the action.
**Validates: Requirements 10.5**

**Property 27: Risk score accuracy for safe behavior**
*For any* repair session with zero suspicious actions (no failed auth, no blocked access attempts), the Privacy Risk Score SHALL display 🟢 SAFE.
**Validates: Requirements 11.1**

**Property 28: Risk score accuracy for medium risk**
*For any* repair session with 1-2 blocked app access attempts and zero password failures, the Privacy Risk Score SHALL display 🟡 MEDIUM.
**Validates: Requirements 11.2**

**Property 29: Risk score accuracy for high risk**
*For any* repair session with 3+ blocked access attempts OR 1+ wrong password attempts, the Privacy Risk Score SHALL display 🔴 HIGH.
**Validates: Requirements 11.3**


### Auto Repair Report Properties

**Property 30: Automatic report generation**
*For any* Family Safe Mode deactivation, the system SHALL automatically generate a Repair Report.
**Validates: Requirements 12.1**

**Property 31: Report completeness**
*For any* generated Repair Report, the report SHALL include repair start time, end time, apps attempted, suspicious actions detected, and final Privacy Risk Score.
**Validates: Requirements 12.2, 12.3, 12.4, 12.5**

**Property 32: Hindi language display**
*For any* generated Repair Report, the report SHALL be displayed in Hindi by default (with English fallback option available).
**Validates: Requirements 13.1**

**Property 33: Simple language usage**
*For any* Repair Report with no suspicious activity (risk score SAFE), the report SHALL display "सब सुरक्षित" (Sab Surakshit - All Safe) prominently.
**Validates: Requirements 13.3**

### User Interface Properties

**Property 34: Hindi-first UI display**
*For any* UI element in the application, the element SHALL display text in Hindi by default with English as a fallback option.
**Validates: Requirements 14.1**

**Property 35: Large button touch targets**
*For any* interactive button in the UI, the touch target SHALL be at least 48dp x 48dp.
**Validates: Requirements 14.2**

**Property 36: Voice guidance for key actions**
*For any* key action (mode activation, deactivation), the system SHALL provide voice-guided instructions in Hindi.
**Validates: Requirements 14.3**

**Property 37: Main screen status visibility**
*For any* time the app is in the foreground, the main screen SHALL display the current Family Safe Mode status and Scam Call Screener status prominently.
**Validates: Requirements 15.1, 15.2**

### Authentication Properties

**Property 38: Authentication requirement for deactivation**
*For any* attempt to deactivate Family Safe Mode, the system SHALL require authentication before proceeding.
**Validates: Requirements 23.1**

**Property 39: Authentication method support**
*For any* authentication attempt, the system SHALL support PIN, pattern, password, and biometric authentication methods.
**Validates: Requirements 23.2**

**Property 40: Authentication failure denial**
*For any* failed authentication attempt, the system SHALL deny the deactivation request and display an error message.
**Validates: Requirements 23.3**

**Property 41: Lockout after repeated failures**
*For any* sequence of 3 consecutive authentication failures, the system SHALL implement a 30-second lockout period.
**Validates: Requirements 23.4**

**Property 42: Successful authentication proceeds**
*For any* successful authentication, the system SHALL proceed with deactivating Family Safe Mode and generate the Repair Report.
**Validates: Requirements 23.5**


### Privacy and Data Protection Properties

**Property 43: On-device call audio processing**
*For any* call audio processed by the Scam Call Screener, the audio SHALL be processed entirely on-device and SHALL NOT be transmitted to any external server.
**Validates: Requirements 17.1, 17.2**

**Property 44: No call audio storage**
*For any* call audio processed by the system, the audio SHALL NOT be stored locally after analysis is complete.
**Validates: Requirements 17.3**

**Property 45: Local log encryption**
*For any* Activity Log stored locally, the log SHALL be encrypted using AES-256 encryption.
**Validates: Requirements 17.4**

**Property 46: Minimal permission requests**
*For any* fresh installation, the system SHALL request only essential permissions (phone state, answer calls, record audio, accessibility) and SHALL NOT request optional permissions (camera, location) until features requiring them are enabled.
**Validates: Requirements 16.1, 16.2, 16.3, 16.4, 16.5**

**Property 47: Permission denial graceful degradation**
*For any* denied permission, the system SHALL explain the impact in simple Hindi and allow continued use with limited features.
**Validates: Requirements 16.6**

**Property 48: Optional cloud feature opt-in**
*For any* cloud feature (AWS Bedrock tips), the feature SHALL be opt-in only and SHALL NOT be enabled by default.
**Validates: Requirements 18.1**

**Property 49: Anonymized cloud data**
*For any* data transmitted to cloud services (if opt-in enabled), the data SHALL contain only anonymized, aggregated statistics.
**Validates: Requirements 18.2**

**Property 50: Offline functionality**
*For any* core feature (Scam Call Screener, Family Safe Mode, Privacy Risk Score, Repair Report), the feature SHALL function fully without internet connectivity.
**Validates: Requirements 18.5**

### Performance Properties

**Property 51: CPU usage constraint**
*For any* 5-minute time period while Scam Call Screener is active, the average CPU consumption SHALL be less than 5%.
**Validates: Requirements 19.1**

**Property 52: Memory usage constraint**
*For any* time period while monitoring is active, the RAM usage SHALL be less than 100MB.
**Validates: Requirements 19.2**

**Property 53: Call analysis timing**
*For any* incoming call, the AI detection analysis SHALL complete within 1 second.
**Validates: Requirements 19.3**

**Property 54: Low battery mode adaptation**
*For any* time period when device battery is below 15%, the system SHALL reduce background processing frequency compared to normal battery mode.
**Validates: Requirements 19.5**

**Property 55: Budget device compatibility**
*For any* Android device with minimum 2GB RAM running Android 10+, the application SHALL install and function with all core features operational.
**Validates: Requirements 20.2, 20.3**


### Error Handling and Resilience Properties

**Property 56: Detection failure resilience**
*For any* AI detection failure on a call, the system SHALL log the error locally and continue monitoring subsequent calls without crashing.
**Validates: Requirements 21.1**

**Property 57: Activation failure error messaging**
*For any* Family Safe Mode activation failure, the system SHALL display a clear error message in Hindi with troubleshooting steps.
**Validates: Requirements 21.2**

**Property 58: Work Profile fallback**
*For any* device where Work Profile cannot be created, the system SHALL fall back to basic app hiding functionality.
**Validates: Requirements 21.3**

**Property 59: Error logging without crash**
*For any* unexpected error during operation, the system SHALL log the error details locally without crashing the application.
**Validates: Requirements 21.4**

### Activity Logging Properties

**Property 60: Mode change logging**
*For any* Family Safe Mode activation or deactivation, the system SHALL create a log entry with timestamp.
**Validates: Requirements 22.1**

**Property 61: Scam detection logging**
*For any* scam call detection, the system SHALL create a log entry with phone number (if available) and confidence score.
**Validates: Requirements 22.2**

**Property 62: Repair action logging**
*For any* suspicious repair action detected (blocked access, password failure), the system SHALL log the action type and timestamp.
**Validates: Requirements 22.3**

**Property 63: Log encryption**
*For any* Activity Log stored locally, the log SHALL be encrypted using AES-256 encryption.
**Validates: Requirements 22.4**

**Property 64: Log retention period**
*For any* Activity Log created, the log SHALL be retained for at least 90 days before automatic deletion.
**Validates: Requirements 22.5**

### Accessibility Properties

**Property 65: TalkBack screen reader support**
*For any* UI element in the application, the element SHALL support Android TalkBack screen reader with appropriate content descriptions.
**Validates: Requirements 24.1**

**Property 66: Voice feedback for key actions**
*For any* key action (mode activation, scam detection), the system SHALL provide voice feedback in Hindi.
**Validates: Requirements 24.2**

**Property 67: High-contrast color schemes**
*For any* UI screen, the color scheme SHALL meet WCAG AA standards for contrast ratios.
**Validates: Requirements 24.3**

**Property 68: Text scaling support**
*For any* text element in the UI, the element SHALL support text scaling up to 200% without breaking layouts.
**Validates: Requirements 24.4**


### Success Metrics Properties

**Property 69: Scam detection accuracy**
*For any* set of 100 test calls with known scam patterns, the system SHALL correctly identify at least 80 as scams (≥80% accuracy).
**Validates: Requirements 25.1**

**Property 70: Budget device compatibility rate**
*For any* sample of 100 budget Android devices (2GB RAM, Android 10+) in the Indian market, the application SHALL function on at least 70 devices (≥70% compatibility).
**Validates: Requirements 25.3**

**Property 71: Demo video timing**
*For any* demonstration of the application showing Hindi scam block, repair mode activation, and report generation, the demonstration SHALL complete in less than 2 minutes.
**Validates: Requirements 25.4**

### Notes on Non-Testable Requirements

The following acceptance criteria are not suitable for property-based testing:

**User Satisfaction Metrics** (Requirement 25.2):
- ≥90% user satisfaction with Family Safe Mode
- Validated through pilot surveys and user feedback, not automated testing

**Impact Goals** (Requirement 25.5):
- Prevent at least 1 scam or privacy incident per 10 users in pilot
- Measured through real-world deployment, not automated testing

**Design Guidelines**:
- Material Design compliance (implied in UX principles)
- Validated through design reviews and manual testing

**Infrastructure and Operational Requirements**:
- AWS service configuration (if optional features used)
- Validated through infrastructure testing and monitoring

These requirements are still important but are validated through:
- User research and surveys
- Real-world pilot testing
- Design reviews
- Manual testing
- Infrastructure validation

## 13. Deployment and Distribution

### Initial Release (MVP)

**Target**: AI for Bharat 2026 Hackathon Demo

**Core Features**:
1. Hindi-first AI Scam Call Screener
2. One-tap Family Safe Mode with Work Profile
3. AI Privacy Risk Score
4. Auto Repair Report in Hindi

**Optional Features** (if time permits):
- Silent Owner Alert
- Location-based auto-activation
- Voice command activation

### Distribution Strategy

**Phase 1: Hackathon Demo** (February 2026)
- APK for demo purposes
- Video demonstration (<2 minutes)
- Documentation and presentation

**Phase 2: Pilot Testing** (Post-Hackathon)
- Limited release to 50-100 users in Tier 2/3 cities
- Gather feedback and metrics
- Iterate based on user feedback

**Phase 3: Public Release** (Future)
- Google Play Store listing
- Hindi-first app store description
- Community outreach in target cities

This design document provides the complete blueprint for Mickey's development, ensuring privacy-first protection for Hindi-speaking Indian families while maintaining simplicity and accessibility for non-technical users.
