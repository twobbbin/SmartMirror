<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=16324F&height=200&section=header&text=SmartMirror&fontSize=60&fontColor=ffffff" width="100%"/>

### 음성 제어 기반 IoT 스마트 미러

Voice-Controlled IoT Smart Mirror

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Spotify](https://img.shields.io/badge/Spotify-1DB954?style=flat-square&logo=spotify&logoColor=white)

</div>

## 📌 Project Overview

Raspberry Pi와 MagicMirror²를 기반으로 일상생활에 필요한
정보를 제공하고, 음성 명령을 통해 음악 재생과 다양한
서비스를 이용할 수 있도록 구현한 IoT 스마트 미러입니다.

<p align="center">
  <img src="./readme_assets/smart-mirror.png" width="60%"/>
</p>

| 항목 | 내용 |
| :--- | :--- |
| 개발 기간 | 2024.04.01 ~ 2024.06.17 |
| 개발 인원 | 3명 |
| 프로젝트 유형 | IoT 팀 프로젝트 |
| 담당 역할 | 음성인식 및 외부 서비스 연동 |

<br>

## 👩‍💻 My Role

- Google Assistant 음성인식 모듈 연동
- Google Cloud API 및 OAuth 2.0 인증 설정
- 호출 키워드 기반 음성인식 기능 연동
- Spotify API 계정 접근 권한 및 토큰 인증 설정
- Spotify 음악 재생 모듈 연동
- JavaScript 기반 Recipe 수정 및 음성 명령 처리
- MagicMirror 모듈 설정 및 서비스 통합

<br>

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| Language | JavaScript |
| Runtime | Node.js |
| Framework | MagicMirror² |
| OS | Linux |
| External Service | Google Assistant, Spotify API |
| Authentication | OAuth 2.0 |
| Hardware | Raspberry Pi 4 |

<br>

## ⚙️ Hardware

| Component | Description |
| :--- | :--- |
| Raspberry Pi 4 | 스마트 미러 시스템 실행 |
| Monitor | 사용자 인터페이스 출력 |
| Half Mirror Film | 거울 및 디스플레이 기능 |
| Microphone | 사용자 음성 입력 |
| Speaker | 음성 응답 및 음악 출력 |

<br>

## 💻 Key Features

### 01. Information Dashboard

날씨, 날짜, 시간, 일정 및 뉴스 등 일상생활에 필요한
정보를 스마트 미러 화면에 제공합니다.

<p align="center">
  <img src="./readme_assets/smart-mirror-main.png" width="60%"/>
</p>

### 02. Voice-Controlled Weather

음성 명령을 통해 날씨 정보를 확인할 수 있습니다.

- [날씨 호출 시연 영상](./readme_assets/weather.mp4)

### 03. Spotify Music Control

Spotify 서비스를 연동하여 음성 명령으로 음악을
검색하고 재생하거나 제어할 수 있습니다.

- [음악 재생 시연 영상](./readme_assets/music.mp4)

### 04. Google Assistant Conversation

호출 키워드를 통해 Google Assistant를 활성화하고,
사용자의 음성 명령에 대한 응답을 제공합니다.

- [Google Assistant 대화 시연 영상](./readme_assets/conversation.mp4)

<br>

## 🏗️ System Architecture

```mermaid
flowchart TB
    USER["User"]
    MIC["USB Microphone"]
    DISPLAY["Monitor + Half Mirror"]
    SPEAKER["USB Speaker"]

    subgraph RPI["Raspberry Pi 4"]
        subgraph MM["MagicMirror² / Node.js"]
            direction LR

            subgraph INFO["Information Modules"]
                CLOCK["Clock"]
                CAL["Calendar"]
                WEATHER["Weather"]
                NEWS["News"]
                AIR["MMM-AirQuality"]
            end

            subgraph VOICE["Voice Control"]
                DET["EXT-Detector"]
                GA["MMM-GoogleAssistant"]
                RECIPE["JavaScript Recipes"]

                DET --> GA
                GA --> RECIPE
            end

            subgraph MUSIC["Music Integration"]
                SP["MMM-Spotify"]
                LIB["EXT-Librespot"]
            end

            CONFIG["config.js"]
        end
    end

    subgraph EXTERNAL["External Services"]
        DATA["Weather / Air Quality / RSS / Calendar"]
        GOOGLE["Google Assistant API"]
        SPOTIFY["Spotify API / Service"]
    end

    USER --> MIC
    MIC --> DET

    GA <-->|OAuth 2.0| GOOGLE
    SP <-->|Authentication| SPOTIFY
    LIB <--> SPOTIFY

    RECIPE -->|Music Commands| LIB

    DATA --> INFO
    CONFIG -.-> INFO
    CONFIG -.-> VOICE
    CONFIG -.-> MUSIC

    INFO --> DISPLAY
    GA --> DISPLAY
    SP --> DISPLAY

    GA --> SPEAKER
    LIB --> SPEAKER

    classDef hardware fill:#F1F5F9,stroke:#64748B,color:#334155
    classDef voice fill:#E8F0FE,stroke:#4285F4,color:#174EA6
    classDef music fill:#E6F4EA,stroke:#1DB954,color:#137333
    classDef info fill:#F1F5F9,stroke:#94A3B8,color:#334155
    classDef external fill:#FFF7ED,stroke:#EA580C,color:#9A3412

    class USER,MIC,DISPLAY,SPEAKER hardware
    class DET,GA,RECIPE voice
    class SP,LIB music
    class CLOCK,CAL,WEATHER,NEWS,AIR,CONFIG info
    class DATA,GOOGLE,SPOTIFY external
```

- **Information Modules**: 날짜, 시간, 날씨, 일정, 뉴스 및 미세먼지 정보 제공
- **Voice Control**: Google Assistant 기반 음성 인식 및 명령 처리
- **Music Integration**: Spotify 연동 및 음성 명령 기반 음악 재생
- **External Services**: 외부 서비스 연동 및 인증 처리

> 파란색과 초록색 영역은 직접 담당한 음성 제어 및 음악 서비스 연동 영역입니다.

<br>


<img src="https://capsule-render.vercel.app/api?type=waving&color=16324F&height=100&section=footer" width="100%"/>
