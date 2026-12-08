# speech2context
Speech2Context – Multilingual NLP Python project that converts audio recordings into text, generates PDF transcripts, and extracts relevant information using keyword-based search.

## Features
- Convert audio files to WAV format using FFmpeg.
- Transcribe audio using Whisper Medium.
- Generate PDF files from transcripts.
- Extract text from PDFs using PyMuPDF.
- Retrieve relevant paragraphs using spaCy.

## Technologies
- Python
- Hugging Face Transformers
- OpenAI Whisper
- FFmpeg
- spaCy
- FPDF
- PyMuPDF

## Workflow
1. Convert the audio file to WAV.
2. Transcribe the audio into text.
3. Export the transcript as a PDF.
4. Extract PDF content.
5. Search for relevant paragraphs using keywords.

## Installation

```bash
pip install pydub transformers fpdf spacy pymupdf
pip install git+https://github.com/openai/whisper.git

python -m spacy download fr_core_news_sm
python -m spacy download en_core_web_sm
