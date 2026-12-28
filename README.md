# WhatsApp Chat Emotion Analyzer (Hybrid Text + Emoji)

A hybrid NLP-based application that transforms WhatsApp conversations into meaningful emotion and communication insights through interactive data visualizations.

## Project Overview

Digital conversations contain emotional expressions through both text and emojis. Traditional text-only analysis may overlook important emotional signals conveyed through emojis.

This project addresses this limitation by combining RoBERTa-based text emotion classification with a custom emoji-to-emotion mapping mechanism. The application processes exported WhatsApp conversations and presents analytical insights through an interactive Streamlit dashboard.

## Key Features

- **Hybrid Emotion Detection:** Combines transformer-based text classification with emoji-based emotion detection.
- **Emotion Conflict Detection:** Identifies disagreements between textual and emoji-based emotional expressions.
- **Interactive Dashboard:** Displays emotion distribution, message activity and emotional trends.
- **Advanced Filtering:** Supports date-range filtering, participant filtering, emotion filtering and keyword search.
- **Participant Anonymization:** Replaces participant names with anonymous identifiers in supported views.
- **Communication Analytics:** Provides sender-wise emotion analysis, hourly activity patterns and activity heatmaps.
- **Emotion Explanations:** Provides explanations of how overall emotion labels are determined.
- **PDF Report Generation:** Generates downloadable reports containing summary statistics, emotion distribution and key findings.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Natural Language Processing | RoBERTa |
| Transformer Framework | Hugging Face Transformers |
| Deep Learning | PyTorch |
| Data Processing | Pandas |
| Data Visualization | Matplotlib |
| Web Application | Streamlit |
| Emoji Processing | Emoji Library |
| Report Generation | ReportLab |

## System Workflow

1. WhatsApp chat file upload
2. Chat parsing and preprocessing
3. Text-based emotion classification
4. Emoji extraction and emotion mapping
5. Hybrid emotion classification
6. Emotion conflict detection
7. Interactive analytics and visualization
8. PDF report generation

## Sample Analysis Results

The application was tested using a WhatsApp group chat export.

| Metric | Observed Result |
|---|---:|
| Messages Analyzed | 6,936 |
| Participants | 69 |
| Dominant Emotion | Joy |
| Most Active Hour | 11 AM |
| Emotion Conflicts | 215 |
| Conflict Percentage | 3.10% |

These results demonstrate the application's analytical capabilities on a sample conversation. They are not model accuracy or performance benchmark measurements.

## Application Screenshots

### Chat Summary

![Chat Summary](screenshots/01-chat-summary.png)

### Daily Message Activity

![Daily Message Activity](screenshots/02-daily-activity.png)

### Emotion Analysis

![Emotion Analysis](screenshots/03-01-emotion-analysis.png)

![Emotion Distribution](screenshots/03-02-emotion-analysis.png)

### Emotion Conflict Detection

![Emotion Conflict](screenshots/04-emotion-conflict.png)

### Chat Preview and Anonymization

![Chat Preview](screenshots/05-01-chat-preview.png)

![Participant Anonymization](screenshots/05-02-chat-preview.png)

### Communication Activity Analysis

![Communication Analysis](screenshots/06-01-communication-analysis.png)

![Communication Analysis](screenshots/06-02-communication-analysis.png)

![Communication Analysis](screenshots/06-03-communication-analysis.png)

![Communication Analysis](screenshots/06-04-communication-analysis.png)

### PDF Report Generation

![PDF Report](screenshots/07-pdf-report.png)

## Privacy Considerations

- Participant anonymization helps protect participant identities in supported application views.
- Personal WhatsApp chat exports are not included in this repository.
- Emotion classifications represent detected expressions rather than verified psychological states.
- Analysis may be affected by sarcasm, linguistic variations and conversational context.

## Future Scope

- Multilingual emotion classification
- Context-aware emotion detection
- Improved text and emoji fusion strategies
- Advanced conversational pattern analysis
- Enhanced privacy-preserving data processing

## Project Domains

Artificial Intelligence | Natural Language Processing | Data Science | Data Analytics | Data Visualization

## Repository Notice

This repository serves as a public portfolio showcase of the project, presenting its methodology, features, analytical capabilities and application interface.

The complete implementation and source code are maintained in a separate private repository.

## Project Team

This project was collaboratively developed by a team of three members.

| Team Member | GitHub Profile |
|---|---|
| Tulasi B | [GitHub](https://github.com/tulasi-birudu) |
| Mythri Durshetti | [GitHub](https://github.com/MythriDurshetti) |
| Sri Purvaja Sai U | 

