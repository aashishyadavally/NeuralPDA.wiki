### What does DeepPDA learn? A Case Study.
In the following figure, CFG/PDG predictions for the attached Java program are illustrated for three variants of our model: (a) DeepPDA, (b) DeepPDA w/o Intra-Statement Context Learning, (c) DeepPDA w/o Inter-Statement Context Learning.

<p align="center">
<img width="450" height="500" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/example.jpg">
</p>

Next, find attached the attention maps on the different attention heads (1 -> 4) on different layers (1 -> 6) of the Transformer encoder in the Inter-Statement Context Learning component.

Layer 1, Attention Heads 1 -> 4
<p align="center">
<img width="600" height="300" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/maps/L1_H1-4.png">
</p>

Layer 2, Attention Heads 1 -> 4
<p align="center">
<img width="600" height="300" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/maps/L2_H1-4.png">
</p>

Layer 3, Attention Heads 1 -> 4
<p align="center">
<img width="600" height="300" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/maps/L3_H1-4.png">
</p>

Layer 4, Attention Heads 1 -> 4
<p align="center">
<img width="600" height="300" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/maps/L4_H1-4.png">
</p>

Layer 5, Attention Heads 1 -> 4
<p align="center">
<img width="600" height="300" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/maps/L5_H1-4.png">
</p>

Layer 6, Attention Heads 1 -> 4
<p align="center">
<img width="600" height="300" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/maps/L6_H1-4.png">
</p>