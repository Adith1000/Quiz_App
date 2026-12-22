# Quiz App

Upload a PDF and get a true/false quiz about it. A college project from 2025.

The Flask server extracts the text (with Tesseract for scanned pages), asks a model on Groq to write ten true/false questions, and stores them in Supabase. The page then shows them one at a time and keeps score.

## Layout

- `app.py`: routes and scoring
- `Control/`: text extraction, question generation, database access
- `View/`: the upload and question pages

## Status

I'm not maintaining this. It needs an `api_keys.py` with Supabase and Groq keys, and some file paths in the code still point to my own machine, so it won't run elsewhere without editing.
