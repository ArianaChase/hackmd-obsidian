# Leveraging Allophony in Self-Supervised Speech Models for Atypical Pronunciation Assessment

## Paper Info

**Link:** https://arxiv.org/abs/2502.07029
**Github:** https://github.com/juice500ml/acoustic-units-for-ood

**Summary:** The paper identifies two main limitations of typical GoP (Goodness of Pronunciation) assessment models:

## Definitions

![image](https://hackmd.io/_uploads/Bygpt80Gbe.png)

## 1. Direct phoneme classification

The audio input is commonly split into different sounds and each classified as a phoneme, then that phoneme is evaluated against its canon, typical pronunciation and given a score. However, this fails to account for allophones - different phones that correspond to the same phoneme because the sounds all have the same semantic meaning. This may lead to phonemes classified as badly pronounced when in reality, the speaker may have used an allophone of the phoneme not present in typical, in-distribution data (from native speakers trained for self-supervised speech models).

**SOLUTION:** Not using single clusters for phoneme classifying but instead using a Gausian Mixture Model (GMM) to find multiple clusters to represent multiple allophones for a single phoneme.
![image](https://hackmd.io/_uploads/SJdRz8CGZx.png)

## 2. Assumed In-distribution

Traditional GOP models use softmax in the phoneme classifier to find the likelihood of the segment being matched up with the phoneme it is labeled as ("What is the probability that the segment I just heard (s) belongs to the intended phoneme category (p)"?). 

However, this assumes that the speech segment extracted is similar to any phoneme in the model's prior knowledge. OOD (Out-of-distribution) audio inputs would produce unproductive results as they may be so far from typical pronunciation that no phoneme truly matches.

**SOLUTION:** Remove the softmax layer, rely only on the likelihood output by the GMM.

## Limitations

- Inputs MUST be pre-processed into the structure that MixGOP accepts - phonemes in each speech segment must be pre-labeled. Cannot input random speech audio and evaluate pronunciation.