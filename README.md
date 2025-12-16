# Speech Dataset Analytics & ASR Error Analysis

## Objective
To analyze a real-world speech dataset and study how speaker and audio characteristics
(such as accent, noise level, and duration) influence automatic speech recognition (ASR)
performance.

## Motivation
Speech recognition systems often show varying performance across different accents,
recording conditions, and speaker profiles. Understanding these variations through
data analysis can help identify biases and limitations in ASR systems.

## Dataset
- **Mozilla Common Voice (English)**
- Publicly available speech dataset with rich metadata such as accent, gender,
  age group, and recording information.
- Only a subset of the dataset is used for analysis.

Dataset link: https://commonvoice.mozilla.org/

## Initial Research Questions
- Does accent have an impact on ASR error rates?
- How does background noise affect transcription accuracy?
- Is there a relationship between audio duration and word error rate (WER)?
- Do speaker demographics show noticeable differences in recognition performance?

## Planned Approach
1. Load and clean metadata and audio information
2. Extract basic audio features (duration, energy, MFCC statistics, etc.)
3. Perform exploratory data analysis (EDA) and visualizations
4. Generate ASR transcripts using a pre-trained model
5. Compute Word Error Rate (WER)
6. Analyze error trends across different factors

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Librosa
- Scikit-learn
- Pre-trained ASR models (e.g., Whisper)

## Project Status
🚧 In progress — analysis and feature extraction stage.

## Future Work
- Extend analysis to multiple languages
- Compare multiple ASR models
- Perform noise-robustness experiments
- Convert analysis into a deployable demo
