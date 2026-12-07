<div align="center">

# PAVInter

### State-Space and Attention-Aware Audio-Visual Continuous Interaction Modeling for Efficient Speech Separation

**Debang Liu<sup>†</sup>, Tianqi Zhang, and Mads Christensen**

[Our Method](#our-method) • [Demo](#demo) • [Network Architecture](#network-architecture) • [Results](#results) • [Code](#code-availability) • [Citation](#citation)

</div>

---

## Our Method

We propose **PAVInter**, a framework that progressively combines speech features with visual cues from the target speakers to separate their voices in a mixture.

The **Interactive State-Aware Module (ISAM)** models interactions between speech and visual features across successive layers. The **Multi-Scale Attentive State-Space Network (MASS)** models local details, channel relationships, and long-range temporal dependencies within each feature sequence.

Experiments on GRID-Mix, LRS2-Mix, and LRS3-Mix demonstrate a favorable balance between separation performance, model size, computational cost, and training memory consumption.

---

## Demo

The following video demonstrates the effectiveness of PAVInter for speech separation on selected real-world recordings.

https://github.com/user-attachments/assets/bf8b7764-7fbd-4866-8d99-ea22ac9cfd66

---

## Network Architecture

### Main Framework

The audio encoder maps the mixture waveform to a feature sequence, and a pretrained lip-reading network extracts mouth embeddings for each target speaker. Separate audio and visual MASS branches feed features from successive layers to ISAM. After gated fusion, AV-MASS refines the fused features for mask estimation, and the multi-scale decoder reconstructs the separated waveforms.

<p align="center">
  <img src="Pic/ContinInter12_low.jpg" alt="Overall architecture of PAVInter" width="100%">
</p>

<p align="center">
  <em>Overall architecture of PAVInter.</em>
</p>

### Interactive State-Aware Module

The **Interactive State-Aware Module (ISAM)** stacks **Cross-DWTC-SSM Blocks (CDSBs)** and combines their final audio and visual representations through **adaptive gated fusion (AGF)**.

Within each CDSB, cross-attention first associates speech features with visual cues. Cross-DWTC-SSM (CDS) then propagates the attended information over time through recurrent state updates. After the last block, AGF weights the two streams to form the fused representation.

### Multi-Scale Attentive State-Space Network

The **Multi-Scale Attentive State-Space Network (MASS)** combines a temporal-channel enhancement block (TCEB), a dual-branch DWTC-SSM module, and global self-attention through residual connections.

TCEB combines pooled responses to emphasize target-relevant features. In DWTC-SSM, depthwise separable temporal convolution captures local patterns at multiple scales, while the state-space branch models long-range temporal dependencies. Global self-attention then relates features at different time steps.

<p align="center">
  <img src="Pic/MREB2.jpg" alt="Detailed architecture of a PAVInter network component" width="60%">
</p>

---

## Results

We evaluate PAVInter on three audio-visual speech separation benchmarks: **GRID-Mix**, **LRS2-Mix**, and **LRS3-Mix**.

PAVInter achieves competitive separation performance with a compact architecture and low computational cost. The experimental comparisons also demonstrate reduced training memory consumption, supporting a favorable balance between separation quality and resource requirements.

### Performance–Efficiency Comparison

The following bubble chart compares separation performance, computational cost, and model size. The horizontal axis denotes MACs, the vertical axis denotes SI-SNRi, and bubble size represents the number of model parameters.

<p align="center">
  <img src="Pic/macs_si_snri_model_size_bubble-v12.jpg" alt="Bubble chart comparing SI-SNRi, MACs, and model size" width="70%">
</p>

<p align="center">
  <em>Comparison of separation performance, computational cost, and model size.</em>
</p>

### Lip Embedding Visualization

The following figure visualizes lip embeddings from the evaluation datasets.

<p align="center">
  <img src="Pic/Dataset%20visualization1.png" alt="Visualization of lip embeddings across datasets" width="100%">
</p>

<p align="center">
  <em>Visualization of lip embeddings across datasets.</em>
</p>

### Spectrogram Visualization

The following figure provides a qualitative comparison of speech separation results through spectrogram visualization.

<p align="center">
  <img src="Pic/spectrogram%20visualization.png" alt="Spectrogram visualization of speech separation results" width="100%">
</p>

<p align="center">
  <em>Spectrogram visualization of speech separation results.</em>
</p>

---

## Code Availability

The source code will be released soon.

---

## Citation

If you find PAVInter useful for your research, please cite our work:

```bibtex
@misc{liu2026pavinter,
  title  = {PAVInter: State-Space and Attention-Aware Audio-Visual
            Continuous Interaction Modeling for Efficient Speech Separation},
  author = {Liu, Debang and Zhang, Tianqi and Christensen, Mads},
  year   = {2026},
  note   = {Manuscript}
}
```

The citation information will be updated after publication.

---

<div align="center">

If you find this project useful, please consider giving it a ⭐.

</div>
