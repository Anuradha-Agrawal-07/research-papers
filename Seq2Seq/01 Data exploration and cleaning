### Data exploration and cleaning

- Loaded the Europarl French-English dataset in Colab. Both files had 2,007,723 lines.
- Checked some sentence pairs to make sure the French and English sentences were aligned.
- Calculated sentence length statistics (mean, median, minimum and maximum) for both languages.
- Plotted histograms to understand the sentence length distribution.
- Found 2,932 empty French sentences and 2,035 empty English sentences.
- Compared the indices of empty sentences and found no common indices.
- Removed sentence pairs where either the French or English sentence was empty.
- Used `strip()` to remove newline characters and extra spaces.
- Checked unique sentences in both languages and also checked duplicate French-English pairs.
- Found 54 duplicate pairs still remaining after the first cleaning attempt and removed them using `drop_duplicates()`.
- Final dataset contains **1,963,197 unique sentence pairs**, with no empty sentences or duplicate pairs.
- Saved the cleaned dataset as a CSV file for reuse in the next notebook.

**Next:** Tokenization and vocabulary building.
