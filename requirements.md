# Idea Button - Project Requirements & Design

## 1. Project Overview
A physical "hardware companion" device designed to capture spontaneous ideas via voice. The device records audio upon a button press, uploads it to the cloud, transcribes the audio, generates a summary, and saves the structured data to a database (e.g., Notion).

## 2. System Architecture

```mermaid
graph LR
    subgraph Hardware
        Button -->|Wake/Start| MCU[ESP32]
        Mic -->|I2S Audio| MCU
        MCU -->|Wi-Fi/HTTPS| Cloud
    end

    subgraph Backend
        Cloud[Cloud Functions] -->|Raw Audio| Storage[Google Cloud Storage]
        Cloud -->|Trigger| Service[Processing Service]
        Service -->|Audio| STT[GCP Speech-to-Text]
        STT -->|Text| Service
        Service -->|Text| LLM[Gemini Pro]
        LLM -->|Summary| Service
        Service -->|Data| DB[(Notion Database)]
    end
```

## 3. Hardware Requirements

### Core Components
*   **MCU**: ESP32-S3 (Preferred for PSRAM/AI) or ESP32-C3.
*   **Connectivity**: Wi-Fi (Primary for upload), Bluetooth (Optional for config/app pairing).
*   **Audio Input**: I2S MEMS Microphone (e.g., INMP441 or MSM261S4030H0). Analog mics are possible but I2S is preferred for digital quality.
*   **Input Interface**: Physical Push Button (Tactile switch).
*   **Power**: Li-Po Battery + Charging Circuit (TP4056 or dedicated PMIC).
*   **Output**: Neopixel LED (Status indication).

### Schematic Concepts
*   **Button**: Connected to a GPIO capable of waking ESP32 from Deep Sleep (RTC GPIO).
*   **Mic**: Connected via I2S interface (SCK, WS, SD).

## 4. Software Architecture

### Firmware (ESP32)
*   **Language**: **MicroPython**.
*   **Modules**:
    *   `urequests`: For HTTPS POST.
    *   `machine.I2S`: For audio recording.
    *   `network`: For Wi-Fi management.
*   **State Machine**:
    1.  **Deep Sleep**: Low power mode.
    2.  **Wake & Record**: On interrupt -> Buffer audio to memory/SD.
    3.  **Upload**: Stream buffer to Google Cloud Function.
    4.  **Feedback**: Pulse LED during upload.

### Backend & Processing
1.  **Ingestion**: Google Cloud Functions (Python).
2.  **Storage**: Google Cloud Storage (Bucket).
3.  **Transcription**: Google Cloud Speech-to-Text V2.
4.  **Summarization**: Google Gemini Pro (via Vertex AI).
5.  **Database**: Notion API (for user access).

## 5. Data Flow
1.  **User** pushes button.
2.  **Device** wakes, records audio (WAV/Raw).
3.  **Device** uploads to GCF Endpoint.
4.  **GCF** saves file to GCS.
5.  **GCF** triggers async processing:
    *   Send GCS URI to **GCP Speech-to-Text**.
    *   Receive Transcript.
    *   Send Transcript to **Gemini Pro** for summarization.
    *   Format entry and push to **Notion**.

## 6. Detailed Technical Considerations

### Audio Buffering & Wi-Fi Latency
*   **Challenge**: Wi-Fi connection takes 2-5 seconds. Recording must start *immediately* upon button press to capture the user's thought.
*   **Solution**:
    1.  **PSRAM**: Use an ESP32-S3 with 2MB+ PSRAM.
    2.  **Flow**:
        *   Button Interrupt -> Wake.
        *   Start I2S Recording -> Write to Circular Buffer in PSRAM.
        *   Parallel Task: Start Wi-Fi Connect.
        *   Once Wi-Fi Connected -> Stream from Buffer to Cloud.

### Audio Codec
*   **Raw PCM (WAV)**: High quality, large file size (~32KB/sec @ 16kHz 16-bit). Easiest to implement.
*   **Opus/AAC**: Low bandwidth, high CPU usage. Requires ESP-ADF.
*   **Recommendation**: Start with **ADPCM** or **Raw PCM** (16kHz mono) for MVP to ensure low latency and simpler firmware.

### Power Management
*   **Deep Sleep**: The device spends 99% of time in deep sleep (uA range).
*   **Battery**: A small 500mAh Li-Po could last weeks depending on usage frequency.
*   **Upload Power**: Wi-Fi transmission is power-hungry (~200mA). Batching uploads is complex; real-time streaming is simpler but uses radio longer. First version: Record -> Local Buffer -> Stop -> Upload -> Sleep.

## 7. Next Steps
*   Select specific hardware (BoM).
*   Prototype firmware for simple "Press to Record" functionality.
*   Set up basic backend receiver.
