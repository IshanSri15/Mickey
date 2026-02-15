# Requirements Document

## Introduction

Mickey is a privacy-first Android mobile application designed specifically for non-technical, Hindi-speaking Indian users (especially parents, seniors, and budget-phone owners). The application addresses two critical problems facing Indian families: massive losses from Hindi-language scam calls (fake banks, OTP urgency, UPI tricks) and privacy leaks at repair shops where technicians access personal photos, chats, and banking information. Mickey provides simple, offline-first protection through on-device AI processing and an intuitive "Family Safe Mode" that creates a secure environment during phone repairs.

## Problem Statement

India faces billions in losses from digital fraud, particularly targeting vulnerable populations in Tier 2/3 cities. Existing solutions are often English-first, premium-phone only (e.g., Pixel scam detection), or too complex for elderly users. Non-tech families in cities like Kanpur need simple, offline, Bharat-focused protection that works on budget Android devices.

## Project Objectives

- Reduce scam call success rate for vulnerable Hindi-speaking users
- Enable safe phone repairs without data exposure
- Deliver intuitive digital safety for Hindi-speaking families and seniors
- Prioritize on-device processing for privacy and low-resource budget phones
- Demonstrate measurable impact on everyday fraud and privacy risks

## Target Users

- Hindi-speaking adults and seniors in India
- Parents/elderly giving phones for repair (broken screen, battery issues)
- Budget Android users (mid-range/old devices without native premium features)
- Non-technical families concerned about UPI scams and data leaks
 
## Glossary

- **Mickey_App**: The Android application system providing privacy-first scam and repair protection
- **Family_Safe_Mode**: One-tap protection mode (also called "Parivaar Suraksha Mode") that activates stricter scam filtering and isolated repair environment
- **Repair_Room**: Android Work Profile-based isolated environment with no access to personal data
- **Scam_Call_Screener**: On-device AI system that auto-answers and analyzes unknown calls in Hindi
- **AI_Detection_Engine**: On-device machine learning component (Gemini Nano/MediaPipe/TFLite) that detects Hindi scam patterns
- **User**: A smartphone owner in India, typically Hindi-speaking, using the Mickey application
- **Personal_Data**: Photos, messages, apps, files, and other private information stored on the device
- **Scam_Call**: An incoming phone call identified as potentially fraudulent through Hindi pattern detection
- **Silent_Owner_Alert**: Opt-in feature that captures photo and location when wrong passwords are attempted during repair
- **Privacy_Risk_Score**: Real-time monitoring score (HIGH/MEDIUM/SAFE) displayed during repair mode
- **Repair_Report**: AI-generated Hindi summary of repair session activities and safety status
- **Activity_Log**: Local record of system events, detections, and user actions (on-device only)

## Requirements

### Requirement 1: Hindi-First AI Scam Call Screener - Auto-Answer

**User Story:** As a senior Hindi-speaking user, I want unknown scam calls to be auto-detected and blocked in Hindi, so I don't lose money to fraud.

#### Acceptance Criteria

1. WHEN an incoming call from an unknown number is received, THE Scam_Call_Screener SHALL auto-answer the call within 1 second
2. WHEN the call is auto-answered, THE Scam_Call_Screener SHALL play a natural Hindi voice message asking "Kaun bol rahe ho? Kya maamla hai?" (Who is speaking? What is the matter?)
3. THE Scam_Call_Screener SHALL use on-device AI (Gemini Nano, MediaPipe, or TFLite) for all processing
4. THE Mickey_App SHALL work offline without requiring internet connectivity for scam detection
5. THE Mickey_App SHALL be optimized to run on Android 10+ budget phones with limited resources

### Requirement 2: Hindi-First AI Scam Call Screener - Real-Time Analysis

**User Story:** As a user, I want the AI to analyze caller responses in real-time and warn me about scams, so I can make informed decisions about answering calls.

#### Acceptance Criteria

1. WHEN the caller responds to the auto-answer greeting, THE AI_Detection_Engine SHALL transcribe the Hindi audio in real-time
2. THE AI_Detection_Engine SHALL detect Hindi scam patterns including "Aapka OTP", urgency phrases, fake bank requests, and link pushes
3. THE AI_Detection_Engine SHALL calculate a scam likelihood score within 1 second of receiving caller response
4. WHEN the scam likelihood score exceeds the threshold, THE Mickey_App SHALL display a warning notification with a beep sound
5. WHEN a high-confidence scam is detected, THE Mickey_App SHALL automatically hang up the call and notify the user

### Requirement 3: Family Safe Mode - One-Tap Activation

**User Story:** As a parent, I want one-tap "Family Safe Mode" before repair, so my photos and chats stay hidden from the technician.

#### Acceptance Criteria

1. THE Mickey_App SHALL provide a single large button for activating Family_Safe_Mode on the main screen
2. WHEN a user taps the Family Safe Mode button, THE Mickey_App SHALL activate the mode within 2 seconds
3. WHEN Family_Safe_Mode is activated, THE Mickey_App SHALL display a confirmation message in Hindi (with English fallback)
4. THE Mickey_App SHALL support voice command activation in Hindi: "Repair mode on" or "Parivaar Suraksha Mode on"
5. WHEN Family_Safe_Mode is activated, THE Mickey_App SHALL persist the mode state across device reboots

### Requirement 4: Family Safe Mode - Stricter Scam Filtering

**User Story:** As a user in repair mode, I want stricter scam call filtering active, so the repair technician doesn't accidentally answer scam calls on my phone.

#### Acceptance Criteria

1. WHEN Family_Safe_Mode is active, THE Mickey_App SHALL automatically enable enhanced scam call filtering
2. WHILE Family_Safe_Mode is active, THE Scam_Call_Screener SHALL auto-reject calls with scam likelihood above 60% (lower threshold than normal mode)
3. WHILE Family_Safe_Mode is active, THE Mickey_App SHALL display a persistent notification indicating enhanced protection is active
4. THE Mickey_App SHALL log all scam detection events during Family_Safe_Mode to the Activity_Log
5. WHEN Family_Safe_Mode is deactivated, THE Mickey_App SHALL restore normal scam filtering thresholds

### Requirement 5: Family Safe Mode - Repair Room (Work Profile Isolation)

**User Story:** As a user, I want my personal data completely isolated during repair, so technicians cannot access my gallery, apps, or files.

#### Acceptance Criteria

1. WHEN Family_Safe_Mode is activated, THE Mickey_App SHALL create or activate an Android Work Profile as the Repair_Room
2. WHILE Repair_Room is active, THE Mickey_App SHALL block access to the personal photo gallery application
3. WHILE Repair_Room is active, THE Mickey_App SHALL block access to messaging applications (WhatsApp, SMS, etc.)
4. WHILE Repair_Room is active, THE Mickey_App SHALL hide or restrict access to all user-installed applications
5. WHILE Repair_Room is active, THE Mickey_App SHALL allow access only to system settings required for repair diagnostics
6. WHILE Repair_Room is active, THE Mickey_App SHALL display a clear visual indicator that the device is in repair mode

### Requirement 6: Family Safe Mode - Location-Based Auto-Activation

**User Story:** As a user, I want the app to suggest activating Family Safe Mode when I'm near a repair shop, so I don't forget to protect my data.

#### Acceptance Criteria

1. WHEN the user grants location permission (opt-in), THE Mickey_App SHALL monitor GPS location in the background
2. WHEN the user is within 100 meters of a known repair location, THE Mickey_App SHALL display a notification suggesting Family_Safe_Mode activation
3. THE Mickey_App SHALL allow users to add repair shop locations manually or from a curated list
4. WHEN location-based suggestion is displayed, THE Mickey_App SHALL require explicit user confirmation before activating Family_Safe_Mode
5. THE Mickey_App SHALL provide clear opt-in consent for location-based features with ability to disable at any time

### Requirement 7: Family Safe Mode - Post-Repair Safety Check

**User Story:** As a user, I want the app to scan for suspicious changes after repair, so I know if anything was tampered with.

#### Acceptance Criteria

1. WHEN Family_Safe_Mode is deactivated, THE Mickey_App SHALL perform an on-device scan for new applications installed during repair
2. WHEN the scan is complete, THE Mickey_App SHALL check for new permissions granted to existing applications
3. IF suspicious apps or permissions are detected, THEN THE Mickey_App SHALL display a warning notification with details
4. THE Mickey_App SHALL provide recommendations for removing suspicious apps or revoking permissions
5. THE scan SHALL complete within 10 seconds and not require internet connectivity

### Requirement 8: Silent Owner Alert - Opt-In Configuration

**User Story:** As a family member, I want an alert with photo and location if someone tries wrong passwords during repair, so I can check on my loved one.

#### Acceptance Criteria

1. THE Mickey_App SHALL provide a Silent_Owner_Alert feature that is disabled by default
2. WHEN configuring Silent_Owner_Alert, THE Mickey_App SHALL display a clear consent screen explaining the feature
3. THE Mickey_App SHALL allow users to link a family member's phone number and/or email address for alerts
4. THE Mickey_App SHALL require explicit opt-in confirmation before enabling Silent_Owner_Alert
5. THE Mickey_App SHALL provide an easy toggle to disable Silent_Owner_Alert at any time

### Requirement 9: Silent Owner Alert - Wrong Password Detection

**User Story:** As a user with Silent Owner Alert enabled, I want the app to capture evidence when wrong passwords are attempted, so I have proof if something goes wrong.

#### Acceptance Criteria

1. WHILE Family_Safe_Mode is active AND Silent_Owner_Alert is enabled, THE Mickey_App SHALL monitor authentication attempts
2. WHEN 3 or more consecutive wrong password attempts are detected, THE Mickey_App SHALL trigger the alert mechanism
3. WHEN the alert is triggered, THE Mickey_App SHALL capture a photo using the front-facing camera
4. WHEN the alert is triggered, THE Mickey_App SHALL capture the current GPS location
5. THE Mickey_App SHALL send the photo and location via SMS and/or email to the pre-linked family contact
6. THE Mickey_App SHALL NOT store the photo or location data in any cloud service or app storage

### Requirement 10: AI Privacy Risk Score - Real-Time Monitoring

**User Story:** As a user, I want to see a simple safety score during repair mode, so I know if anything suspicious is happening.

#### Acceptance Criteria

1. WHILE Family_Safe_Mode is active, THE Mickey_App SHALL monitor device actions in real-time
2. THE Mickey_App SHALL track app open attempts, gallery access attempts, and password failures
3. THE Mickey_App SHALL calculate a Privacy_Risk_Score based on monitored actions
4. THE Mickey_App SHALL display the Privacy_Risk_Score using simple indicators: 🟢 SAFE, 🟡 MEDIUM, 🔴 HIGH
5. THE Mickey_App SHALL update the Privacy_Risk_Score within 1 second of any monitored action

### Requirement 11: AI Privacy Risk Score - Risk Calculation

**User Story:** As a user, I want the risk score to accurately reflect suspicious behavior, so I can trust the safety assessment.

#### Acceptance Criteria

1. WHEN no suspicious actions are detected, THE Privacy_Risk_Score SHALL display 🟢 SAFE
2. WHEN 1-2 blocked app access attempts occur, THE Privacy_Risk_Score SHALL display 🟡 MEDIUM
3. WHEN 3+ blocked access attempts OR 1+ wrong password attempts occur, THE Privacy_Risk_Score SHALL display 🔴 HIGH
4. THE Mickey_App SHALL persist the Privacy_Risk_Score throughout the Family_Safe_Mode session
5. THE Mickey_App SHALL reset the Privacy_Risk_Score when Family_Safe_Mode is deactivated

### Requirement 12: Auto Repair Report - Report Generation

**User Story:** As a non-tech user, I want a simple post-repair report saying "Sab safe" (All safe), so I feel relieved.

#### Acceptance Criteria

1. WHEN Family_Safe_Mode is deactivated, THE Mickey_App SHALL automatically generate a Repair_Report
2. THE Repair_Report SHALL include repair start time and end time
3. THE Repair_Report SHALL list all apps that were attempted to be accessed during repair
4. THE Repair_Report SHALL list all suspicious actions detected (password failures, blocked access attempts)
5. THE Repair_Report SHALL display the final Privacy_Risk_Score status

### Requirement 13: Auto Repair Report - Hindi Summary Display

**User Story:** As a Hindi-speaking user, I want the repair report in simple Hindi, so I can easily understand what happened.

#### Acceptance Criteria

1. THE Repair_Report SHALL be displayed in Hindi by default (with English fallback option)
2. THE Repair_Report SHALL use simple, non-technical language appropriate for elderly users
3. WHEN no suspicious activity is detected, THE Repair_Report SHALL display "सब सुरक्षित" (Sab Surakshit - All Safe) prominently
4. THE Repair_Report SHALL be shown as an easy-to-read card or notification
5. THE Mickey_App SHALL allow users to view past Repair_Reports from a history screen

### Requirement 14: User Interface - Hindi-First Design

**User Story:** As a Hindi-speaking senior, I want a simple interface with large buttons in Hindi, so I can use the app without technical knowledge.

#### Acceptance Criteria

1. THE Mickey_App SHALL display all UI elements in Hindi by default with English as a fallback option
2. THE Mickey_App SHALL use large, touch-friendly buttons (minimum 48dp touch target)
3. THE Mickey_App SHALL provide voice-guided instructions in Hindi for key actions
4. THE Mickey_App SHALL use high-contrast colors for better visibility
5. THE Mickey_App SHALL follow Android Material Design guidelines adapted for elderly users

### Requirement 15: User Interface - Main Screen Status

**User Story:** As a user, I want to see my protection status clearly on the main screen, so I always know if I'm protected.

#### Acceptance Criteria

1. THE Mickey_App SHALL display the current Family_Safe_Mode status prominently on the main screen
2. THE Mickey_App SHALL display the current Scam_Call_Screener status on the main screen
3. WHEN a user interacts with mode toggles, THE Mickey_App SHALL provide immediate visual and haptic feedback
4. THE Mickey_App SHALL show the most recent scam detection count on the main screen
5. THE Mickey_App SHALL provide quick access to Activity_Log from the main screen

### Requirement 16: Permissions and Privacy - Minimal Permission Requests

**User Story:** As a privacy-conscious user, I want the app to request only necessary permissions with clear explanations, so I understand why each permission is needed.

#### Acceptance Criteria

1. WHEN the Mickey_App is installed, THE Mickey_App SHALL request only permissions required for core functionality
2. THE Mickey_App SHALL request phone call permissions for Scam_Call_Screener functionality
3. THE Mickey_App SHALL request accessibility permissions for Repair_Room (Work Profile) functionality
4. THE Mickey_App SHALL request camera permission only if Silent_Owner_Alert is enabled
5. THE Mickey_App SHALL request location permission only if location-based auto-activation is enabled
6. WHEN a permission is denied, THE Mickey_App SHALL explain the impact in simple Hindi and allow continued use with limited features

### Requirement 17: Data Privacy - 100% On-Device Processing

**User Story:** As a user, I want all my call data and personal information processed on my device only, so my privacy is completely protected.

#### Acceptance Criteria

1. THE Mickey_App SHALL process all call audio and transcriptions on-device using local AI models
2. THE Mickey_App SHALL NOT transmit call audio, transcripts, or Personal_Data content to any cloud service
3. THE Mickey_App SHALL NOT store call audio or transcripts after analysis is complete
4. THE Mickey_App SHALL store Activity_Logs locally on the device with AES-256 encryption
5. THE Mickey_App SHALL comply with India's Digital Personal Data Protection (DPDP) Act requirements

### Requirement 18: Data Privacy - Optional Cloud Features

**User Story:** As a user, I want control over any optional cloud features, so I can choose my privacy level.

#### Acceptance Criteria

1. IF the Mickey_App uses AWS Bedrock for optional tip generation, THEN it SHALL be opt-in only
2. WHEN cloud features are used, THE Mickey_App SHALL transmit only anonymized, aggregated statistics
3. THE Mickey_App SHALL provide a clear privacy settings screen showing what data (if any) is shared
4. THE Mickey_App SHALL allow users to delete all cloud-stored data at any time
5. THE Mickey_App SHALL function fully offline without any cloud connectivity

### Requirement 19: Performance - Budget Phone Optimization

**User Story:** As a budget phone user, I want the app to run smoothly without draining my battery or slowing down my phone.

#### Acceptance Criteria

1. WHILE Scam_Call_Screener is active, THE Mickey_App SHALL consume less than 5% of CPU on average
2. WHILE monitoring is active, THE Mickey_App SHALL use less than 100MB of RAM
3. WHEN performing AI detection, THE Mickey_App SHALL complete call analysis within 1 second
4. THE Mickey_App SHALL implement battery optimization techniques to minimize power consumption
5. WHEN the device is in low battery mode (below 15%), THE Mickey_App SHALL reduce background processing frequency

### Requirement 20: Performance - Low-End Device Support

**User Story:** As a user with an older Android phone, I want the app to work reliably on my device, so I don't need to buy a new phone for protection.

#### Acceptance Criteria

1. THE Mickey_App SHALL support Android 10 and above
2. THE Mickey_App SHALL function on devices with minimum 2GB RAM
3. THE Mickey_App SHALL use lightweight AI models optimized for low-end processors
4. THE Mickey_App SHALL gracefully degrade features on very low-end devices while maintaining core protection
5. THE Mickey_App installation size SHALL be less than 50MB

### Requirement 21: Error Handling and Resilience

**User Story:** As a user, I want the app to handle errors gracefully, so protection features remain reliable even when issues occur.

#### Acceptance Criteria

1. IF the AI_Detection_Engine fails to analyze a call, THEN THE Mickey_App SHALL log the error locally and continue monitoring subsequent calls
2. IF Family_Safe_Mode fails to activate, THEN THE Mickey_App SHALL display a clear error message in Hindi with troubleshooting steps
3. IF the Work Profile cannot be created, THEN THE Mickey_App SHALL fall back to basic app hiding functionality
4. WHEN an unexpected error occurs, THE Mickey_App SHALL log the error details locally without crashing
5. THE Mickey_App SHALL provide a "Report Problem" feature that generates a diagnostic report for support

### Requirement 22: Activity Logging - Local Storage

**User Story:** As a user, I want my protection activity logged securely on my device, so I can review what happened without sharing data with anyone.

#### Acceptance Criteria

1. WHEN Family_Safe_Mode is activated or deactivated, THE Mickey_App SHALL log the event with timestamp
2. WHEN a scam call is detected, THE Mickey_App SHALL log the detection with phone number (if available) and confidence score
3. WHEN suspicious repair actions are detected, THE Mickey_App SHALL log the action type and timestamp
4. THE Mickey_App SHALL store all Activity_Logs locally with AES-256 encryption
5. THE Mickey_App SHALL retain Activity_Logs for a minimum of 90 days
6. THE Mickey_App SHALL provide a user interface for viewing Activity_Logs in chronological order

### Requirement 23: User Authentication

**User Story:** As a user, I want to authenticate before deactivating Family Safe Mode, so repair technicians cannot disable my protections.

#### Acceptance Criteria

1. WHEN a user attempts to deactivate Family_Safe_Mode, THE Mickey_App SHALL prompt for authentication
2. THE Mickey_App SHALL support PIN, pattern, password, and biometric authentication methods
3. WHEN authentication fails, THE Mickey_App SHALL deny the deactivation request and display an error message
4. WHEN authentication fails three consecutive times, THE Mickey_App SHALL implement a 30-second lockout period
5. WHEN authentication succeeds, THE Mickey_App SHALL proceed with deactivating Family_Safe_Mode and generate the Repair_Report

### Requirement 24: Accessibility Features

**User Story:** As a user with visual or hearing impairments, I want the app to be accessible, so I can use all protection features independently.

#### Acceptance Criteria

1. THE Mickey_App SHALL support Android TalkBack screen reader for all UI elements
2. THE Mickey_App SHALL provide voice feedback in Hindi for key actions and alerts
3. THE Mickey_App SHALL use high-contrast color schemes that meet WCAG AA standards
4. THE Mickey_App SHALL support text scaling up to 200% without breaking layouts
5. THE Mickey_App SHALL provide haptic feedback for important actions and alerts

### Requirement 25: Success Metrics and Validation

**User Story:** As a product team, we want to measure the app's effectiveness, so we can validate impact and improve the product.

#### Acceptance Criteria

1. THE Mickey_App SHALL achieve ≥80% scam detection accuracy on common Hindi scam patterns in testing
2. THE Mickey_App SHALL demonstrate ≥90% user satisfaction with Family_Safe_Mode in pilot surveys
3. THE Mickey_App SHALL function on ≥70% of budget Android devices in the Indian market
4. THE Mickey_App SHALL be demonstrable in a <2 minute video showing live Hindi scam block, repair mode activation, and report generation
5. THE Mickey_App SHALL prevent at least 1 scam or privacy incident per 10 users in pilot testing
