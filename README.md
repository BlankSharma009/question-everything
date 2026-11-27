# Question Everything — Automatic Quiz Generation from Study Material

> Hackathon project built for **SpaceJam 2021** as part of a team. Prototype stage.

## Business problem

Teachers and students spend a lot of time turning notes, textbooks and handouts into practice questions. That work is repetitive, and it means fewer students get regular self-testing, which is one of the most effective ways to learn.

## Objective

Build a desktop app that takes study material in any common format (a PDF, pasted text or a photo of a page) and automatically produces practice questions. The user chooses how many questions they want and which kind (for example, "Who…?" questions or fill-in-the-blanks).

## Solution overview

```
 PDF ──► pdfminer ─┐
 Photo ─► OpenCV + Tesseract OCR ─┼─► raw text ─► NLP pipeline ─► questions ─► output.txt
 Text ──────────────────┘            (AllenNLP SRL + NER, NLTK POS tagging)
                                            ▲
                                    Kivy desktop UI (choose number and type of questions)
```

| Component | File | What it does |
|---|---|---|
| PDF ingestion | `PDFReader.py` | Extracts text from selected PDF pages using pdfminer |
| Image ingestion (OCR) | `ImageRecog.py` | Reads text from photos with Tesseract and can draw boxes around detected words |
| Question generation | `question_generator.py` | Uses semantic role labelling (who did what to whom) and named-entity recognition to turn sentences into "Who…?" questions |
| NLP experiments | `d_analysis.py` | Scratch work for exploring SRL and NER output |
| User interface | `main_app.py`, `Teacher_app.py`, `app.py`, `my.kv` | Kivy screens for choosing input and question settings, plus camera capture |

## Tech stack

Python · Kivy · AllenNLP (BERT-based SRL, NER) · NLTK · spaCy · pdfminer · OpenCV · Tesseract OCR

## Running it locally

1. Install [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) (on Windows the default path is `C:\Program Files\Tesseract-OCR`).
2. Install the Python dependencies:
   ```bash
   pip install kivy allennlp allennlp-models nltk spacy pdfminer.six opencv-python pytesseract
   python -m spacy download en_core_web_sm
   python -c "import nltk; nltk.download('punkt'); nltk.download('averaged_perceptron_tagger')"
   ```
3. Put your source text in `text.txt` and run:
   ```bash
   python main_app.py
   ```
   Generated questions are written to `output.txt`.

> AllenNLP downloads its pretrained models (about 400 MB) on first run. AllenNLP needs an older Python (3.8 is the safest choice).

## Status and possible next steps

This is a 48-hour hackathon prototype. "Who…?" question generation works end to end. Fill-in-the-blank questions and the full UI flow are only partly done. If I took it further:
- Replace the rule-based generator with a transformer question-generation model, such as a T5 fine-tuned on SQuAD
- Add multiple-choice questions with automatically generated distractors
- Package it as a web app so there's nothing to install locally

## Credits

Team project, forked from [Dominastorm/question-everything](https://github.com/Dominastorm/question-everything).
