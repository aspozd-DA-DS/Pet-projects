<a id="top"></a>

<p align="right">
  <a href="#ru">🇷🇺 RU</a> | <a href="#en">🇬🇧 EN</a>
</p>

---

<a id="ru"></a>

# **GeoExtract ETL: Система интеллектуального анализа и структурирования геологической документации (Oil & Gas)**

## 📌 Описание

GeoExtract ETL — масштабный pet‑проект по построению **полного промышленного ETL‑конвейера** для геологических документов: отчётов по сейсморазведке, данных скважин, геологических карт, интерпретаций и фондовых материалов.

Система автоматически:

- извлекает текст из PDF, DOCX, XLSX, TXT и изображений (native + OCR),
- классифицирует тип документа (scientific_paper / seismic_geology_study / technical_report),
- сегментирует документ на логические блоки (header, paragraph, list, table, figure),
- нормализует текст и исправляет OCR‑ошибки,
- извлекает ключевые геологические параметры (depth, porosity, formation, lithology, horizon, wavelet),
- строит эмбеддинги (MiniLM),
- формирует FAISS‑индекс,
- выполняет семантический поиск (Hit@3 = 0.84–1.0),
- генерирует поисковые запросы (Query Suggestion),
- предоставляет REST API для интеграции в корпоративные системы.

Практическая ценность:

- автоматизация анализа геологических отчётов,
- ускорение интерпретации данных (экономия времени ≈ 99%),
- подготовка данных для RAG‑систем и LLM‑моделей,
- создание корпоративной базы знаний по геологии.

---

## 🔧 Стек технологий

### Извлечение текста
- PyMuPDF  
- pdfplumber  
- pdf2image  
- PaddleOCR, EasyOCR, Tesseract  
- python-docx, mammoth  
- openpyxl, xlrd  
- Pillow, OpenCV  

### Нормализация и обработка текста
- chardet  
- langdetect  
- regex‑модуль (118 геологических паттернов)  
- Levenshtein  
- spaCy  

### ML / NLP
- scikit‑learn (TF‑IDF, LogisticRegression, LinearSVC)  
- SentenceTransformers (MiniLM‑L12‑v2)  
- FAISS (IndexFlatIP)  
- KMeans, HDBSCAN  

### Метрики
- CER, WER  
- Precision, Recall, F1  
- Hit@3  

### API
- FastAPI  
- Uvicorn  

### Визуализация
- Matplotlib  
- Seaborn  

---

## 📊 Данные

Проект использует:

- PDF (text-based + scanned)  
- DOCX/DOC  
- XLSX/XLS  
- TXT/RTF  
- Изображения (карты, разрезы)  
- Golden Set (22 документа с ручной разметкой)

Пайплайн формирует:

- очищенные текстовые блоки,  
- нормализованные таблицы,  
- извлечённые геологические признаки,  
- эмбеддинги,  
- FAISS‑индекс,  
- структурированный JSON для API.

---

## 🧩 Ключевые этапы проекта

### Этап 1 — EDA геологических документов
- анализ форматов,  
- оценка качества PDF и изображений,  
- формирование Golden Set.

### Этап 2 — Извлечение текста
- PyMuPDF для text‑PDF,  
- PaddleOCR для scanned PDF и изображений,  
- DOCX → Mammoth,  
- XLSX → pandas/openpyxl,  
- единый формат результата.

### Этап 3 — OCR‑эксперименты
- сравнение Tesseract, EasyOCR, PaddleOCR,  
- CER/WER по Golden Set,  
- выбор PaddleOCR как основного OCR.

### Этап 4 — Сегментация документа
- rule‑based сегментация,  
- fuzzy‑matching с Golden Set,  
- F1 по типам блоков,  
- формирование чанков.

### Этап 5 — Нормализация и извлечение признаков
- исправление OCR‑ошибок,  
- очистка текста,  
- regex‑matching (118 геологических параметров),  
- GT‑оценка (precision = 1.0, recall ≈ 0.77).

### Этап 6 — Классификация документа
- TF‑IDF + LogisticRegression,  
- accuracy ≈ 0.83,  
- fallback‑логика.

### Этап 7 — Semantic Search
- эмбеддинги MiniLM‑L12‑v2,  
- FAISS‑индекс,  
- Hit@3 = 0.84–1.0,  
- Query Suggestion,  
- t‑SNE визуализация.

### Этап 8 — Полный ETL‑конвейер
- объединение всех шагов,  
- формирование финального JSON.

### Этап 9 — REST API
- загрузка документа,  
- просмотр meta / blocks / regex / chunks,  
- semantic search,  
- Demo‑ноутбук.

---

## 📈 Результаты

- OCR PaddleOCR:  
  - CER ≈ 0.14 (PDF scanned)  
  - CER ≈ 0.07 (images)

- Сегментация:  
  - Weighted F1 = 0.60  
  - F1 paragraph = 0.64  
  - F1 header = 0.70  

- Извлечение признаков:  
  - precision = 1.0  
  - recall ≈ 0.77  

- Классификация:  
  - accuracy ≈ 0.83  

- Semantic Search:  
  - Hit@3 = 0.84–1.0  
  - MiniLM‑L12‑v2 — лучшая модель  

- API:  
  - полностью рабочий REST‑сервис  
  - поддержка всех форматов  
  - интеграция FAISS  

---

## 📁 Структура репозитория

```text
project/
│
├── api_results/  
│   └── результаты работы API (ответы, JSON, логи запросов)
│
├── api_test_docs/
│   └── тестовые документы для проверки API
│
├── data/                                                                   — исходные данные
│   ├── golden_set/                                                         — вручную размеченный Golden Set
│   │   ├── annotations/                                                    — разметка блоков
│   │   ├── gs_data/                                                        — исходные документы GS
│   │   ├── for_metadata_gs_features.txt                                    — признаки для метаданных
│   │   ├── metadata_gs_features.csv                                        — таблица метаданных GS
│   │   ├── doc_labels.txt                                                  — метки документов
│   │   └── doc_labels_all.txt                                              — расширенные метки
│   │
│   └── raw/                                                                — необработанные данные
│       ├── pdf_text/                                                       — PDF с текстом
│       ├── pdf_scans/                                                      — PDF-сканы
│       ├── doc_Word/                                                       — DOC/DOCX файлы
│       ├── tables/                                                         — таблицы (XLS/XLSX/CSV)
│       ├── images/                                                         — изображения
│       └── txt/                                                            — текстовые файлы
│
├── log/                                                                    — логи пайплайна
│
├── results/                                                                — результаты всех шагов ETL
│   ├── classification/                                                     — результаты классификации
│   ├── metadata/                                                           — извлечённые метаданные
│   ├── ocr/                                                                — результаты OCR
│   ├── segmentation/                                                       — сегментация документов
│   ├── step1/                                                              — результаты шага 1
│   ├── step2/                                                              — результаты шага 2
│   ├── step3/
│   ├── step4/
│   ├── step5/
│   ├── step6/
│   ├── step7/
│   └── step8/
│
├── src/                                                                    — Python модули проекта
│   ├── extractors/                                                         — извлечение текста
│   │   ├── base.py
│   │   ├── docx_extractor.py
│   │   ├── excel_extractor.py
│   │   ├── image_extractor.py
│   │   ├── pdf_scan_extractor.py
│   │   ├── pdf_text_extractor.py
│   │   ├── rtf_extractor.py
│   │   ├── table_image_analyzer.py
│   │   └── txt_extractor.py
│   │
│   ├── segmentation/                                                       — сегментация документов
│   │   ├── headers.py
│   │   ├── normalization.py
│   │   ├── postprocess.py
│   │   ├── rule_based.py
│   │   ├── segment_doc.py
│   │   ├── segment_docx.py
│   │   ├── segment_images.py
│   │   ├── segment_pdf_scans.py
│   │   ├── segment_pdf_text.py
│   │   ├── segment_txt.py
│   │   ├── segment_xlsx.py
│   │   ├── utils.py
│   │   └── well_log.py
│   │
│   ├── semantic_search/                                                    — глобальный semantic search
│   │   ├── chunks.py
│   │   ├── embeddings.py
│   │   ├── faiss.py
│   │   ├── loaders.py
│   │   ├── prepare.py
│   │   ├── qs_table.py
│   │   ├── query_suggestions.py
│   │   ├── search.py
│   │   └── suggestions.py
│   │
│   ├── classifier.py                                                       — классификация документов
│   ├── extract_text.py                                                     — универсальный текстовый экстрактор
│   ├── features.py                                                         — признаки для моделей
│   ├── final_json.py                                                       — финальная структура JSON
│   ├── normalization.py                                                    — нормализация данных
│   └── structuring.py                                                      — структурирование документа
│
├── plan_prj_ETL-serv.pdf                                                   — план проекта на русском языке
├── plan_prj_ETL-serv_en.pdf                                                — план проекта на английском языке
│
├── 01_research_and_pipeline.ipynb                                          — Шаги 1–7 + 10: исследования, EDA, модели на русском языке
├── 01_research_and_pipeline.pdf                                            — экспорт ноутбука на русском языке
├── 02_ETL.ipynb                                                            — Шаг 8: ETL-пайплайн на русском языке
├── 02_ETL.pdf                                                              — экспорт ноутбука на русском языке
├── 03_DEMO_API.ipynb                                                       — Шаг 9: API на русском языке
├── 03_DEMO_API.pdf                                                         — экспорт ноутбука на русском языке
│
├── 01_research_and_pipeline_en.ipynb                                       — Шаги 1–7 + 10: исследования, EDA, модели на русском языке на английском языке
├── 01_research_and_pipeline_en.pdf                                         — экспорт ноутбука на русском языке на английском языке
├── 02_ETL_en.ipynb                                                         — Шаг 8: ETL-пайплайн на русском языке на английском языке
├── 02_ETL_en.pdf                                                           — экспорт ноутбука на русском языке на английском языке
├── 03_DEMO_API_en.ipynb                                                    — Шаг 9: API на русском языке на английском языке
├── 03_DEMO_API_en.pdf                                                      — экспорт ноутбука на русском языке на английском языке
│
├── api.py                                                                  — FastAPI сервер
├── requirements.txt                                                        — зависимости проекта
└── README.md                                                               — документация проекта
```

---

## 🚀 Как запустить
1. Склонировать репозиторий:  
   ```bash
   git clone https://github.com/aspozd-DA-DS/Pet-projects.git
   ```
2. Перейти в папку проекта:
   ```bash
   cd Pet-projects/03_GeoExtract_ETL
   ```
3. Установить зависимости:
   ```bash
   pip install -r requirements.txt
   ```
4. Запустить ноутбук с ресёрчем:
   ```bash
   jupyter notebook 01_research_and_pipeline.ipynb
   ```
5. Запустить ноутбук с ETL:
   ```bash
   jupyter notebook 02_ETL.ipynb
   ```
6. Запустить API:
   ```bash
   uvicorn api:app --reload
   ```
7. Открыть Demo‑ноутбук:
   ```bash
   jupyter notebook 03_DEMO_API.ipynb
   ```

## 🏷 Topics
`ETL` `OCR` `PyMuPDF` `PaddleOCR` `Semantic Search` `Segmentation`
`FAISS` `MiniLM` `Regex Extraction` `Geology` `Python`
`Document Processing` `NLP` `Machine Learning`
`FastAPI` `Data Science` `Oil & Gas`

<p align="right"><a href="#top">⬆ наверх</a></p>

---

<a id="en"></a>

# **GeoExtract ETL: an intelligent system for analyzing and structuring geological documentation (Oil & Gas)**

## 📌 Description

GeoExtract ETL is a large pet project building a **complete industrial ETL pipeline** for geological documents: seismic survey reports, well data, geological maps, interpretations, and archive materials.

The system automatically:

- extracts text from PDF, DOCX, XLSX, TXT, and images (native + OCR),
- classifies the document type (scientific_paper / seismic_geology_study / technical_report),
- segments a document into logical blocks (header, paragraph, list, table, figure),
- normalizes text and corrects OCR errors,
- extracts key geological parameters (depth, porosity, formation, lithology, horizon, wavelet),
- builds embeddings (MiniLM),
- builds a FAISS index,
- performs semantic search (Hit@3 = 0.84–1.0),
- generates search queries (Query Suggestion),
- provides a REST API for integration into corporate systems.

Practical value:

- automating the analysis of geological reports,
- speeding up data interpretation (time savings ≈ 99%),
- preparing data for RAG systems and LLM models,
- building a corporate knowledge base in geology.

---

## 🔧 Tech stack

### Text extraction
- PyMuPDF  
- pdfplumber  
- pdf2image  
- PaddleOCR, EasyOCR, Tesseract  
- python-docx, mammoth  
- openpyxl, xlrd  
- Pillow, OpenCV  

### Normalization and text processing
- chardet  
- langdetect  
- regex module (118 geological patterns)  
- Levenshtein  
- spaCy  

### ML / NLP
- scikit‑learn (TF‑IDF, LogisticRegression, LinearSVC)  
- SentenceTransformers (MiniLM‑L12‑v2)  
- FAISS (IndexFlatIP)  
- KMeans, HDBSCAN  

### Metrics
- CER, WER  
- Precision, Recall, F1  
- Hit@3  

### API
- FastAPI  
- Uvicorn  

### Visualization
- Matplotlib  
- Seaborn  

---

## 📊 Data

The project uses:

- PDF (text-based + scanned)  
- DOCX/DOC  
- XLSX/XLS  
- TXT/RTF  
- Images (maps, cross-sections)  
- Golden Set (22 documents with manual annotation)

The pipeline produces:

- cleaned text blocks,  
- normalized tables,  
- extracted geological features,  
- embeddings,  
- a FAISS index,  
- structured JSON for the API.

---

## 🧩 Key project stages

### Stage 1 — EDA of geological documents
- analysis of formats,  
- assessment of PDF and image quality,  
- building the Golden Set.

### Stage 2 — Text extraction
- PyMuPDF for text PDFs,  
- PaddleOCR for scanned PDFs and images,  
- DOCX → Mammoth,  
- XLSX → pandas/openpyxl,  
- a unified result format.

### Stage 3 — OCR experiments
- comparison of Tesseract, EasyOCR, PaddleOCR,  
- CER/WER on the Golden Set,  
- PaddleOCR selected as the main OCR.

### Stage 4 — Document segmentation
- rule-based segmentation,  
- fuzzy matching with the Golden Set,  
- F1 by block type,  
- building chunks.

### Stage 5 — Normalization and feature extraction
- correction of OCR errors,  
- text cleaning,  
- regex matching (118 geological parameters),  
- GT evaluation (precision = 1.0, recall ≈ 0.77).

### Stage 6 — Document classification
- TF‑IDF + LogisticRegression,  
- accuracy ≈ 0.83,  
- fallback logic.

### Stage 7 — Semantic search
- MiniLM‑L12‑v2 embeddings,  
- FAISS index,  
- Hit@3 = 0.84–1.0,  
- Query Suggestion,  
- t‑SNE visualization.

### Stage 8 — Full ETL pipeline
- combining all steps,  
- building the final JSON.

### Stage 9 — REST API
- document upload,  
- viewing meta / blocks / regex / chunks,  
- semantic search,  
- Demo notebook.

---

## 📈 Results

- PaddleOCR OCR:  
  - CER ≈ 0.14 (scanned PDF)  
  - CER ≈ 0.07 (images)

- Segmentation:  
  - Weighted F1 = 0.60  
  - F1 paragraph = 0.64  
  - F1 header = 0.70  

- Feature extraction:  
  - precision = 1.0  
  - recall ≈ 0.77  

- Classification:  
  - accuracy ≈ 0.83  

- Semantic search:  
  - Hit@3 = 0.84–1.0  
  - MiniLM‑L12‑v2 is the best model  

- API:  
  - fully working REST service  
  - support for all formats  
  - FAISS integration  

---

## 📁 Repository structure

```text
project/
│
├── api_results/  
│   └── API results (responses, JSON, request logs)
│
├── api_test_docs/
│   └── test documents for checking the API
│
├── data/                                                                   — source data
│   ├── golden_set/                                                         — manually annotated Golden Set
│   │   ├── annotations/                                                    — block annotations
│   │   ├── gs_data/                                                        — source GS documents
│   │   ├── for_metadata_gs_features.txt                                    — features for metadata
│   │   ├── metadata_gs_features.csv                                        — GS metadata table
│   │   ├── doc_labels.txt                                                  — document labels
│   │   └── doc_labels_all.txt                                              — extended labels
│   │
│   └── raw/                                                                — raw data
│       ├── pdf_text/                                                       — text PDFs
│       ├── pdf_scans/                                                      — scanned PDFs
│       ├── doc_Word/                                                       — DOC/DOCX files
│       ├── tables/                                                         — tables (XLS/XLSX/CSV)
│       ├── images/                                                         — images
│       └── txt/                                                            — text files
│
├── log/                                                                    — pipeline logs
│
├── results/                                                                — results of all ETL steps
│   ├── classification/                                                     — classification results
│   ├── metadata/                                                           — extracted metadata
│   ├── ocr/                                                                — OCR results
│   ├── segmentation/                                                       — document segmentation
│   ├── step1/                                                              — step 1 results
│   ├── step2/                                                              — step 2 results
│   ├── step3/
│   ├── step4/
│   ├── step5/
│   ├── step6/
│   ├── step7/
│   └── step8/
│
├── src/                                                                    — Python project modules
│   ├── extractors/                                                         — text extraction
│   │   ├── base.py
│   │   ├── docx_extractor.py
│   │   ├── excel_extractor.py
│   │   ├── image_extractor.py
│   │   ├── pdf_scan_extractor.py
│   │   ├── pdf_text_extractor.py
│   │   ├── rtf_extractor.py
│   │   ├── table_image_analyzer.py
│   │   └── txt_extractor.py
│   │
│   ├── segmentation/                                                       — document segmentation
│   │   ├── headers.py
│   │   ├── normalization.py
│   │   ├── postprocess.py
│   │   ├── rule_based.py
│   │   ├── segment_doc.py
│   │   ├── segment_docx.py
│   │   ├── segment_images.py
│   │   ├── segment_pdf_scans.py
│   │   ├── segment_pdf_text.py
│   │   ├── segment_txt.py
│   │   ├── segment_xlsx.py
│   │   ├── utils.py
│   │   └── well_log.py
│   │
│   ├── semantic_search/                                                    — global semantic search
│   │   ├── chunks.py
│   │   ├── embeddings.py
│   │   ├── faiss.py
│   │   ├── loaders.py
│   │   ├── prepare.py
│   │   ├── qs_table.py
│   │   ├── query_suggestions.py
│   │   ├── search.py
│   │   └── suggestions.py
│   │
│   ├── classifier.py                                                       — document classification
│   ├── extract_text.py                                                     — universal text extractor
│   ├── features.py                                                         — features for models
│   ├── final_json.py                                                       — final JSON structure
│   ├── normalization.py                                                    — data normalization
│   └── structuring.py                                                      — document structuring
│
├── plan_prj_ETL-serv.pdf                                                   — project plan in Russian
├── plan_prj_ETL-serv_en.pdf                                                — project plan in English
│
├── 01_research_and_pipeline.ipynb                                          — Steps 1–7 + 10: research, EDA, models in Russian
├── 01_research_and_pipeline.pdf                                            — PDF export of the Russian notebook
├── 02_ETL.ipynb                                                            — Step 8: ETL pipeline in Russian
├── 02_ETL.pdf                                                              — PDF export of the Russian notebook
├── 03_DEMO_API.ipynb                                                       — Step 9: API in Russian
├── 03_DEMO_API.pdf                                                         — PDF export of the Russian notebook
│
├── 01_research_and_pipeline_en.ipynb                                       — Steps 1–7 + 10: research, EDA, models in English
├── 01_research_and_pipeline_en.pdf                                         — PDF export of the English notebook
├── 02_ETL_en.ipynb                                                         — Step 8: ETL pipeline in English
├── 02_ETL_en.pdf                                                           — PDF export of the English notebook
├── 03_DEMO_API_en.ipynb                                                    — Step 9: API in English
├── 03_DEMO_API_en.pdf                                                      — PDF export of the English notebook
│
├── api.py                                                                  — FastAPI server
├── requirements.txt                                                        — project dependencies
└── README.md                                                               — project documentation
```

---

## 🚀 How to run
1. Clone the repository:  
   ```bash
   git clone https://github.com/aspozd-DA-DS/Pet-projects.git
   ```
2. Go to the project folder:
   ```bash
   cd Pet-projects/03_GeoExtract_ETL
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the research notebook:
   ```bash
   jupyter notebook 01_research_and_pipeline.ipynb
   ```
5. Run the ETL notebook:
   ```bash
   jupyter notebook 02_ETL.ipynb
   ```
6. Start the API:
   ```bash
   uvicorn api:app --reload
   ```
7. Open the Demo notebook:
   ```bash
   jupyter notebook 03_DEMO_API.ipynb
   ```

## 🏷 Topics
`ETL` `OCR` `PyMuPDF` `PaddleOCR` `Semantic Search` `Segmentation`
`FAISS` `MiniLM` `Regex Extraction` `Geology` `Python`
`Document Processing` `NLP` `Machine Learning`
`FastAPI` `Data Science` `Oil & Gas`

<p align="right"><a href="#top">⬆ back to top</a></p>
