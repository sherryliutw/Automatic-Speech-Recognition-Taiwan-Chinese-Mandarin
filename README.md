# ASR (Automatic Speech Recognition)

This project is designed for Chinese Mandarin (Taiwanese style) speech recognition and text correction, with a special focus on conversations and terminology related to carbon emissions, carbon management, and climate change. It ensures accurate transcription and post-processing of Mandarin audio, aligning terminology and language usage with Taiwanese standards and the carbon emission context.

## Structure

- `audio_processing.py`  
  Audio file preprocessing and feature extraction utilities.

- `config.py`  
  Configuration settings, environment variable loading, and constants such as system prompts and error correction mappings.

- `dictionary_loader.py`  
  Functions for loading and managing custom dictionaries used in text processing.

- `main_script.py`  
  Main entry point for running the ASR pipeline on audio files.

- `text_processing.py`  
  Text normalization, error correction, and fuzzy matching logic for Chinese ASR output.

## Methodology

The ASR pipeline includes:

- **Speech-to-text transcription** using Mandarin models.
- **Text post-processing** with a focus on Taiwanese Mandarin:
  - Custom error correction for common misrecognitions.
  - Fuzzy matching and correction of key terms using a Chinese soundex-like algorithm based on pinyin and tone information (see `text_processing.py`).
  - Ensuring output matches Taiwanese terminology and writing style.

## Usage

```
python main_script.py <audio filename>
```

## Notes

- Environment variables (such as API keys) should be set in `environment.env` (not tracked by git).
- Custom dictionaries should be in the `dictionary/` directory.
