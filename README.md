# Recognizing Handshapes using Small Datasets

A LaTeX research paper investigating deep learning approaches for sign language handshape recognition under limited data conditions.

## Overview

This work compares several models and training procedures tailored for small datasets to improve handshape recognition performance:

- **DenseNet** — densely connected convolutional networks
- **Prototypical Networks** — few-shot learning with metric embeddings
- **Transfer Learning** — leveraging pre-trained features from larger datasets
- **MAML** — Model-Agnostic Meta-Learning for fast adaptation

The experiments evaluate these approaches across multiple benchmark datasets (LSA16, CIARP, RWTH) with varying numbers of samples per class (5, 10, 30).

## Authors

- Ulises Jeremias Cornejo Fandos
- Gastón Gustavo Rios
- Franco Ronchetti
- Facundo Quiroga
- Waldo Hasperué
- Laura Lanzarini

*Instituto de Investigación en Informática III-LIDI, Facultad de Informática, Universidad Nacional de La Plata*

## Project Structure

```
.
├── main.tex           # Main LaTeX document
├── fcs.cls            # FCS journal class file
├── references.bib     # Bibliography
├── related.bib        # Related work references
├── sections/          # Paper sections
│   ├── abstract.tex
│   ├── intro.tex
│   ├── datasets.tex
│   ├── background.tex
│   ├── experiments.tex
│   ├── analysis.tex
│   └── conclusion.tex
├── images/            # Figures and diagrams
└── todo.md           # Development notes
```

## Building the Paper

To compile the PDF, ensure you have a LaTeX distribution installed (e.g., TeX Live, MiKTeX):

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Or simply use your preferred LaTeX editor (VS Code + LaTeX Workshop, Overleaf, etc.).

## Citation

If you use this work, please cite appropriately. The bibliography file contains all references.

## License

See [LICENSE](LICENSE) for details.