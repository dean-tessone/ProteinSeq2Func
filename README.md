# Protein Function Prediction from Amino Acid Sequence

This project implements a deep learning model that predicts protein function from its amino acid sequence. The approach, methodology, and inspiration for this repository are derived from the "Deep Learning for Biology" book.

## Overview

Proteins are essential biomolecules whose functions are determined by their sequences of amino acids. Predicting protein function from these sequences is a challenging problem with important applications in biology and medicine. This project uses neural networks to learn the relationships between amino acid sequences and protein function.

## Features

- Processes raw amino acid sequences as input
- Utilizes modern deep learning architectures
- Trained and evaluated on curated protein datasets
- Reproducible code and training pipeline

## Getting Started

1. **Clone the repository**
2. **Prepare the data:** Place your protein sequence and label datasets in the `data/` directory.
3. **Install dependencies:** See `requirements.txt`.
4. **Train the model:**
    ```
    python train.py
    ```

## Usage

After training, use the `predict.py` script to predict the function of new protein sequences.

```bash
python predict.py --sequence "MVKVYAPASSANMSVGFDVLGAAVTPVDGALLGDVVTVEAAETFSLNNLGQK"
```

## Reference

The code and methodology are adapted from the "Deep Learning for Biology" book. Please consult the book for in-depth explanations and further reading.

## License

This project is for educational and research purposes only. Please refer to the LICENSE file for details.

## Acknowledgments

- [Deep Learning for Biology](https://github.com/deep-learning-for-biology/notebooks/blob/main/notebooks/chapter_2_proteins.ipynb) — source of original project
