# Matthias Tichy

I’m pursuing two master’s degrees at TU Darmstadt, one in Cognitive Science and one in Artificial Intelligence and Machine Learning. I’m interested in how computational models can help us understand the brain and behavior.

At PEASEC, I work on the Python and Django backend for [Privacy Buddy](https://privacybuddy.peasec.de), including REST APIs and data analysis workflows.

## Selected projects

### [Vision Transformer Pruning with Learnable Activations](https://github.com/MaTichy/harnessing-the-power-of-pruning-and-learnable-activations-in-transformer-networks)

In my 2023 bachelor’s thesis, I asked how far I could shrink a vision transformer’s feed-forward layers while preserving accuracy. With rational activations, the compact SimpleViT L had 52.2M parameters, down from 101M. After 80 extra training epochs, it reached 76.1% validation accuracy on Imagenette, close to the original 76.2%.

### [Publication Analyzer](https://github.com/MaTichy/TU-Darmstadt-publication-App)

I built this tool at TU Darmstadt’s Telecooperation Lab to find papers missing from the university’s annual publication records. The Python app now uses Flask and SQLite to compare BibTeX entries with external sources and save review decisions.

## Further research

**Lottery Tickets as Dense Networks**

At TU Darmstadt’s AI/ML Lab, I extended structured pruning to attention layers. I later tested whether converting a pruned model into a smaller dense network preserved its predictions.

**Rational Activations in CUDA**

I wrote CUDA kernels for the forward and backward passes of the lab’s learnable rational activations in PyTorch.

**Pruning in Language Transformers**

On Tiny Shakespeare, I compared two ways to train a pruned language model. I either rewound the surviving weights to their initial values or kept their trained values.

[LinkedIn](https://www.linkedin.com/in/matthias-tichy-43439017b/)
