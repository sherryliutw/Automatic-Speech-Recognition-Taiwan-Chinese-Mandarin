# ASR (Automatic Speech Recognition)

This directory contains the core source code for the ASR project.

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

## Usage

Most scripts in this directory are used internally by the main script. To run the ASR pipeline, use:

```sh
python main_script.py <audio filename>