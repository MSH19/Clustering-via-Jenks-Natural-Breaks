
# Clustering via Jenks Natural Breaks (JNB)

Jenks Natural Breaks (JNB) clustering for changepoint detection, signal segmentation, and analysis of streaming sensor data.

This repository provides MATLAB and embedded implementations of the JNB algorithm, together with experimental datasets, evaluation scripts, and results.

The application of JNB clustering to streaming sensor data is presented in the associated [IEEE Sensors Letters article](https://doi.org/10.1109/LSENS.2024.3456292).

---

## 📂 Repository Structure

| Folder | Description |
|---|---|
| `Matlab_1D/` | One-dimensional JNB clustering and changepoint detection in MATLAB. |
| `Matlab_2D/` | Extension to two-dimensional signals, demonstrated using accelerometer data from the UCI Human Activity Recognition (HAR) dataset. |
| `Arduino/` | JNB implementation for Arduino-based microcontrollers. |
| `nRF52832/` | C-based JNB implementation for Nordic nRF52832 SoC devices. |
| `Evaluation/` | Comparative evaluation of JNB and maximum-derivative methods, including MATLAB scripts, datasets, and experimental results. |
| `Dataset/` | Dataset provided for algorithm evaluation. |
| `Detect_First_Stable_Data_Matlab/` | MATLAB utility for identifying the first stable data region. |
| `JNB_Matlab/` | Additional MATLAB implementation. |
| `JNB_Arduino/` | Additional Arduino implementation. |

---

## Getting Started

For a basic demonstration of JNB clustering and changepoint detection in one-dimensional data:

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the `Matlab_1D/` folder.
4. Run `main.m`.

For multidimensional signal analysis, run `jenks_2d_demo.m` in the `Matlab_2D/` folder.

---

## Experimental Evaluation

The `Evaluation/` folder contains MATLAB scripts and results for comparing JNB-based changepoint identification with the maximum-derivative method using sliding and non-overlapping data windows.

These resources are provided to support further evaluation, comparison, and research on changepoint detection in streaming sensor data.

---

## 📄 Citation

If you use this software, algorithm implementation, or evaluation resources in your research, please cite the associated journal article:

**Mahdi Saleh**, “Evaluation of Jenks Natural Breaks Clustering Algorithm for Changepoint Identification in Streaming Sensor Data,” *IEEE Sensors Letters*, vol. 8, no. 10, pp. 1–4, Oct. 2024.

**DOI:** [10.1109/LSENS.2024.3456292](https://doi.org/10.1109/LSENS.2024.3456292)

### BibTeX

```bibtex
@article{Saleh2024JNB,
  author  = {Saleh, Mahdi},
  title   = {Evaluation of Jenks Natural Breaks Clustering Algorithm for Changepoint Identification in Streaming Sensor Data},
  journal = {IEEE Sensors Letters},
  year    = {2024},
  volume  = {8},
  number  = {10},
  pages   = {1--4},
  doi     = {10.1109/LSENS.2024.3456292}
}
```

### Additional References

**Preprint**

Mahdi Saleh, “Evaluation of Jenks Natural Breaks Clustering Algorithm for Changepoint Identification in Streaming Sensor Data,” TechRxiv, 2024.

DOI: [10.36227/techrxiv.172418179.94289204/v1](https://doi.org/10.36227/techrxiv.172418179.94289204/v1)

**Original Code**

Mahdi Saleh, “Clustering via Jenks Natural Breaks,” 2020.

DOI: [10.13140/RG.2.2.14166.68167](https://doi.org/10.13140/RG.2.2.14166.68167)

---

## 🔗 Related Resources

- [IEEE Sensors Letters Paper](https://ieeexplore.ieee.org/document/10669784)
- [TechRxiv Preprint](https://doi.org/10.36227/techrxiv.172418179.94289204/v1)
- [MATLAB Central File Exchange](https://www.mathworks.com/matlabcentral/fileexchange/129994)
- [GitHub Repository](https://github.com/MSH19/Clustering-via-Jenks-Natural-Breaks)

---

## License

This repository is distributed under the [MIT License](LICENSE).
