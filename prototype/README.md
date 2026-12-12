# C# / UWP GUI Prototype

| 폴더 | 구성 |
|---|---|
| list-view | 뉴스 제목 목록, CalendarView |
| text-view | 뉴스 제목 및 발행일, CalendarDatePicker |

## 기술
C#, XAML, UWP, HttpClient, Newtonsoft.Json, Ical.Net, RSS, XML

## 🏗️ Prototype Architecture

```mermaid
flowchart TB
    subgraph API["External Data Sources"]
        WEATHER["OpenWeatherMap API"]
        DUST["Public Data API"]
        RSS["News RSS Feed"]
        CAL["Google Calendar iCal"]
    end

    subgraph APP["C# / UWP Application"]
        subgraph REQUEST["Data Acquisition"]
            HTTP["HttpClient"]
            SYN["SyndicationClient"]
        end

        subgraph LOGIC["Application Logic"]
            JSON["Newtonsoft.Json"]
            XML["XmlDocument"]
            ICAL["Ical.Net"]
            DUSTSTATUS["Dust Status Evaluation"]
            TIMER["DispatcherTimer"]
        end

        subgraph UI["XAML User Interface"]
            LIST["List View"]
            TEXT["Text View"]
        end
    end

    WEATHER --> HTTP
    DUST --> HTTP
    CAL --> HTTP
    RSS --> SYN

    HTTP --> JSON
    HTTP --> XML
    HTTP --> ICAL
    XML --> DUSTSTATUS

    JSON --> UI
    DUSTSTATUS --> UI
    ICAL --> UI
    SYN --> UI
    TIMER --> UI

    classDef api fill:#FFF7ED,stroke:#EA580C,color:#9A3412
    classDef logic fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef ui fill:#E8F0FE,stroke:#4285F4,color:#174EA6

    class WEATHER,DUST,RSS,CAL api
    class HTTP,SYN,JSON,XML,ICAL,DUSTSTATUS,TIMER logic
    class LIST,TEXT ui
```

외부 API 및 RSS, iCal 데이터를 비동기 방식으로 수집하고,
JSON·XML·iCal 데이터를 처리하여 XAML 기반 GUI에 표시합니다.

리스트 형식과 텍스트 형식의 두 가지 UI 프로토타입을 구현했습니다.
