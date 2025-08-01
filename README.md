# Spelling Corrector

A Java implementation of an intelligent spelling correction system using Trie data structures and edit distance algorithms. This project demonstrates efficient string processing and spell-checking capabilities.

## Features

### Core Functionality
- **Dictionary Loading**: Reads and processes large dictionary files for spell checking
- **Trie Data Structure**: Efficient storage and retrieval of dictionary words
- **Edit Distance Algorithm**: Implements Levenshtein distance for finding similar words
- **Multi-level Correction**: Attempts corrections at increasing edit distances
- **Frequency-based Selection**: Chooses most common word when multiple corrections exist

### Algorithm Details
- **Edit Distance 1**: Single character insertions, deletions, substitutions, and transpositions
- **Edit Distance 2**: Extended search for words requiring two character changes
- **Candidate Ranking**: Prioritizes corrections based on word frequency in dictionary
- **Case Handling**: Maintains case consistency in corrections

## Technical Implementation

### Data Structures
- **Trie**: Custom trie implementation for efficient word storage and prefix matching
- **Node Interface**: Clean abstraction for trie node operations
- **TreeSet**: Maintains sorted candidate lists for deterministic output

### Core Classes
- `SpellCorrector.java` - Main correction engine implementing edit distance algorithms
- `Trie.java` - Custom trie data structure for dictionary storage
- `Node.java` - Trie node implementation with frequency tracking
- `Main.java` - Command-line interface for spell checking operations

## Algorithm Strategy

1. **Exact Match Check**: First verifies if input word exists in dictionary
2. **Edit Distance 1**: Generates all possible single-character modifications
3. **Candidate Filtering**: Filters generated words against dictionary
4. **Frequency Ranking**: Selects highest frequency word if multiple candidates
5. **Edit Distance 2**: Extends search if no single-edit candidates found

## Usage

```bash
java spell.Main <dictionary_file> <input_word>
```

**Parameters:**
- `dictionary_file`: Text file containing valid dictionary words
- `input_word`: Word to be spell-checked and potentially corrected

**Example:**
```bash
java spell.Main words.txt "speling"
# Output: "spelling"
```

## Performance Characteristics

- **Time Complexity**: O(n) for dictionary loading, O(m²) for correction where m is word length
- **Space Complexity**: O(k) where k is total characters in dictionary
- **Memory Efficient**: Trie structure provides optimal memory usage for large dictionaries

## Applications

- Text editors and word processors
- Search engines with "did you mean" functionality
- Educational tools for language learning
- Data cleaning and text preprocessing
- Autocomplete and suggestion systems

This implementation showcases fundamental computer science concepts including tries, string algorithms, and efficient data structure design while solving a practical real-world problem.
