# Enhanced Words Dataset

A high-quality, enriched dataset of 8,741 English words with detailed metadata, designed for language learning applications.

## What's Inside?

This package contains the core vocabulary data used in the "English Buddy" app. Each word entry is enriched with contextual information to help learners understand not just the definition, but also how the word is used in real life.

### Data Formats

- **`data/enhanced_metadata_all.json`**: The complete dataset (approx. 400,000 lines). Contains definitions, explanations, CEFR levels, collocations, mnemonics, synonyms, and usage notes.
- **`data/vocabulary_metadata.csv`**: A spreadsheet-friendly version of the dataset, ideal for research or quick lookups.
- **`data/word_index_10k.json`**: A lightweight index containing only Word IDs and basic info, optimized for high-performance search features.
- **`data/basic_words.json`**: A simplified JSON file containing only the Word, Meaning, Level, and Part of Speech.

## Dataset Schema

Each entry in the full JSON includes:

- `id`: Unique identifier (usually the word itself).
- `word`: The headword.
- `level`: CEFR Level (A1 to C2).
- `partOfSpeech`: noun, verb, adjective, etc.
- `meaning`: Concise definition.
- `explanation`: Nuanced explanation of the word's usage.
- `examples`: Real-world example sentences.
- `contexts`: Usage examples categorized by 'conversation', 'business', and 'academic'.
- `synonyms`: Related words.
- `collocations`: Common word pairings.
- `mnemonics`: Memory aids for learning the word.
- `usageNotes`: Tips on formality or common mistakes.

## Usage

This dataset is perfect for:

- Building Flashcard, Vocabulary or Quiz apps.
- Generating structured content for English teachers.

## Credits

Part of the **English Buddy** project. Optimized for high-performance "Thin-App" architectures using local-first indexing.
