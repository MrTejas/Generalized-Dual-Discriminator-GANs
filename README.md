# Generalized Dual Discriminator GANs (D2 α-GANs)

This repository contains the official implementation of the paper:

**"Generalized Dual Discriminator GANs"**  
*Penukonda Naga Chandana*, *Tejas Srivastava*, *Gowtham R. Kurri*, *V. Lalitha*  
International Institute of Information Technology, Hyderabad  
[arXiv:2507.17684](https://arxiv.org/abs/2507.17684)

---

## Abstract

Dual discriminator generative adversarial networks (D2 GANs) were introduced to mitigate the problem of mode collapse in generative adversarial networks. In this work, we first introduce dual discriminator α-GANs (D2 α-GANs), which combines the strengths of dual discriminators with the flexibility of a tunable loss function, α-loss. We further generalize this approach to arbitrary functions defined on positive reals, leading to a broader class of models we refer to as generalized dual discriminator generative adversarial networks. For each of these proposed models, we provide theoretical analysis and show that the associated min-max optimization reduces to the minimization of a linear combination of an f-divergence and a reverse f-divergence. Finally, we perform experiments on 2D synthetic data and use multiple performance metrics to capture various advantages of our GANs.

---

## Features

- Implementation of D2 α-GANs with tunable α-loss
- Generalization to arbitrary functions for dual discriminators
- Theoretical analysis linking the min-max optimization to f-divergences
- Experiments on synthetic 2D Gaussian mixture data
- Comparison with vanilla GANs and D2 GANs

---

## Code Reference

This implementation is based on and improves upon the original D2 GAN code:

- **Original D2 GAN Code**: [tund/D2GAN](https://github.com/tund/D2GAN)

---

## Kaggle Notebook

A complete implementation and experimental setup is also available on Kaggle:

[Generalized D2GANs on Synthetic Dataset](https://www.kaggle.com/code/tejas2srivastava/generalized-d2gans-on-synthetic-dataset)

---

## Contact

For questions or issues, please open an issue in this repository or contact:

- Tejas Srivastava: tejas591995@gmail.com / tejas.srivastava@alumni.iiit.ac.in 

## Citation

If you use this code or our paper in your research, please cite:

```bibtex
@misc{chandana2025generalizeddualdiscriminatorgans,
      title={Generalized Dual Discriminator GANs}, 
      author={Penukonda Naga Chandana and Tejas Srivastava and Gowtham R. Kurri and V. Lalitha},
      year={2025},
      eprint={2507.17684},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2507.17684}, 
}

