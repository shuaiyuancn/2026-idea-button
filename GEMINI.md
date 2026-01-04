# Gemini AI - Context & Standards

## 1. Project Context
**Project Name**: Idea Button (Hardware Companion)
**Goal**: Create a wearable/portable device that captures voice notes, uploads them, and uses AI to transcribe and summarize them into a structured database (Notion).

## 2. Core Philosophy
*   **Simplicity**: The hardware should be minimal (One button, one LED, microphone).
*   **Reliability**: Offline buffering is critical. Don't lose ideas if Wi-Fi is slow.
*   **Privacy**: Raw audio is processed securely and stored only where necessary.

## 3. Development Standards

### Hardware
*   **MCU**: ESP32-S3 (Preferred for PSRAM/AI) or ESP32-C3.
*   **Style**: Use `espidf` framework (preferred for control) or `arduino` if prototyping speed is critical.
*   **Power**: Design for deep sleep. Use interrupts.

### Firmware Code
*   **Language**: MicroPython.
*   **Structure**: Modular (State machine, Wi-Fi manager, Audio buffer).
*   **Comments**: Clear explanation of hardware constraints (e.g., "Blocking here will stall I2S DMA").

### Backend
*   **Language**: Python (FastAPI/Functions).
*   **Infrastructure**: Google Cloud Functions preferred for low cost/maintenance.
*   **Integrations**: GCP, Notion API.

## 4. Documentation
*   `requirements.md`: Detailed technical specs, pinouts, and architecture.
*   `task.md`: Current progress tracker.
