
# DARNA — Literature Review

## 1. Introduction

Smart home technologies aim to improve household comfort, safety and efficiency through connected devices and mobile applications.

However, managing household information and accessing security notifications can become challenging when applications are fragmented or do not consider users with disabilities.

DARNA explores the combination of household management, basic home security and digital accessibility in a single Android application.

This literature review examines the main concepts and technologies related to the project.

## 2. Smart Home Management

Smart home management applications help users organize household activities and access information about their homes.

Common functionalities include:
- Household expense tracking.
- Bill management.
- Maintenance scheduling.
- Notifications and reminders.
- Digital document organization.

These features can simplify everyday activities by centralizing household information.

**Relevance to DARNA:** The application will provide a centralized space for recording expenses, organizing bills and scheduling maintenance activities.

## 3. Home Security Applications

Smart home security systems use cameras and sensors to help users observe events occurring in their homes.

Motion detection is one of the basic techniques used to identify changes in a camera's field of view.

A simple motion detection approach can compare consecutive image frames and identify significant pixel differences.

Security applications can also maintain an event history to help users consult previously detected events.

**Relevance to DARNA:** The application will explore camera-based image capture, basic motion detection and a visual history of security events.

This functionality is intended as a basic demonstration and not as a replacement for professional surveillance systems.

## 4. Digital Accessibility

Digital accessibility aims to make applications usable by people with different abilities.

### 4.1 Accessibility for Blind and Visually Impaired Users

Screen readers such as Android TalkBack allow users to interact with interface elements through spoken feedback.

Text-to-Speech technology can also read important information aloud.

Useful accessibility practices include:
- Descriptive labels for interface elements.
- Logical navigation order.
- Sufficient contrast.
- Support for screen readers.
- Spoken descriptions of important events.

### 4.2 Accessibility for Deaf and Hard-of-Hearing Users

Applications should not rely exclusively on sound to communicate important information.

Alternative notification methods include:
- Visual alerts.
- Written descriptions.
- Vibration notifications.
- Clear notification indicators.

**Relevance to DARNA:** Accessibility will be integrated into both household management and security features rather than treated as a separate optional module.

## 5. Document Digitization and OCR

Optical Character Recognition (OCR) is a technology that extracts text from images containing printed or handwritten characters.

OCR can be useful for digitizing household documents such as:
- Bills.
- Receipts.
- Maintenance documents.
- Other important household records.

Google ML Kit provides text recognition capabilities that can be integrated into Android applications.

**Relevance to DARNA:** Users will be able to capture documents and extract readable text for consultation.

## 6. Technologies Related to the Project

The following technologies are being considered:

| Technology | Purpose |
|---|---|
| Kotlin | Android application development |
| Jetpack Compose | User interface development |
| MVVM | Application architecture |
| Firebase Authentication | User authentication |
| Cloud Firestore | Data storage |
| CameraX | Camera access |
| Google ML Kit | OCR |
| TalkBack | Screen reader accessibility |
| Text-to-Speech | Spoken information |
| WorkManager | Background reminders |
| Cloudinary | Image hosting |

## 7. Research Gap and Project Motivation

Household management, security monitoring and accessibility are often addressed through different tools and interfaces.

DARNA proposes exploring their integration into one mobile application.

Its main focus is not simply adding expense tracking or camera features, but making household information and security events accessible through alternative visual, written, vibration and audio interactions.

The project will evaluate the feasibility of this approach within the limited development period.

## 8. Limitations

The project has several limitations:
- Motion detection will be basic.
- Camera-based monitoring will depend on device capabilities and Android restrictions.
- OCR accuracy may vary depending on image quality.
- Internet access may be required for some services.
- External services may impose free-plan quotas.
- Accessibility will require testing with actual Android accessibility services.

## 9. Conclusion

The reviewed concepts provide a foundation for developing DARNA.

The project combines household management, basic security and inclusive interaction in an Android application.

Further academic research and practical testing will be necessary to evaluate its usability and technical feasibility.

## 10. References

See `SOURCES.md` for the initial list of official technical documentation.

Academic papers and additional research references will be added after verification.
