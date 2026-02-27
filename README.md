# DUPGT-CDR: Deep User Preference Gating Transfer for Cross-domain Recommendation
This repository is the official implementation of "DUPGT-CDR: Deep User Preference Gating Transfer for Cross-domain Recommendation," a paper accepted for publication in IEEE Access.

Access the full paper: [DOI: 10.1109/ACCESS.2026.3664871](https://doi.org/10.1109/ACCESS.2026.3664871)

## Abstract
Cross-domain recommendation (CDR) seeks to enhance recommendation accuracy in a target domain by utilizing user–item interactions from a source domain, especially in cold-start scenarios. In conventional CDR approaches, user-specific bridge functions generated using only the user’s high-rated interaction history in the source domain are used to map user embeddings from the source domain to the target domain. As a result, these methods cannot effectively leverage both positive and negative feedback. To address this limitation, we propose DUPGT-CDR, a new framework that encodes high (ratings 4–5) and low (ratings 1–3) feedback separately, and then adaptively fuses these signals using a gating network. This gating mechanism enables fine-grained control over transferring high and low feedback. Experiments on three real-world domain pairs with varying overlap ratios demonstrate that DUPGT-CDR consistently outperforms state-of-the-art methods (EMCDR, PTUPCDR, DPTUPCDR, MIMNET), achieving up to 17.9% lower MAE and 20.9% lower RMSE, thereby confirming its robustness across different data partition settings. The code is publicly available at https://github.com/isdlyusukeshimizu/DUPGT-CDR.

## Related Work
CMF: [Relational Learning via Collective Matrix Factorization Categories and Subject Descriptors (KDD 2008)](https://dl.acm.org/doi/pdf/10.1145/1401890.1401969?casa_token=S9kvmlp1bxEAAAAA:v96uHthvspO1ahgCZ1htH8sGl2voMvREqwXVYGf3X4WbvYXaD7tX1OsfXhx4k126HSOOtsbcbf9q)

EMCDR: [Cross-Domain Recommendation: An Embedding and Mapping Approach (IJCAI 2017)](https://www.ijcai.org/Proceedings/2017/0343.pdf)

PTUPCDR: [Personalized Transfer of User Preferences for Cross-domain Recommendation (WSDM 2022)](https://dl.acm.org/doi/pdf/10.1145/3488560.3498392?casa_token=fMj33BdRcdoAAAAA:7iA-ORhh02jV0wY2bPg3keZVcDxAXt5q8hM-9JM8oKrTFj7caBd-HUOICs6gfrIV6tch8NpcYYOC)

DPTUPCDR: [Tackling cold-start with deep personalized transfer of user preferences for cross-domain recommendation (Int J Data Sci Anal 20, 121–130 (2025))](https://doi.org/10.1007/s41060-023-00467-9)

MIMNet: [Multi-interest Meta Network with Multi-granularity Target-guided Attention for cross-domain recommendation (Int J Neurocomputing vol. 620, p. 129208 (2025))](https://doi.org/10.1016/j.neucom.2024.129208)

## Dataset
We used the Movies & TV Shows, CDs & Records, and Books sections of the Amazon-5cores dataset for our experiments.[Amazon Reviews Dataset](http://jmcauley.ucsd.edu/data/amazon/links.html). 

## Requirements
To run this project, you will need the following environment and packages:

- Python 3.6 or higher
- PyTorch 1.0 or higher
- TensorFlow
- Pandas
- NumPy
- Tqdm

## Citation

We kindly ask you to cite our work if it aids or inspires your research:

```bibtex
@article{shimizu2026dupgt,
  author={Shimizu, Yusuke and Ono, Keiko and Futagami, Takuya},
  title={DUPGT-CDR: Deep User Preference Gating Transfer for Cross-Domain Recommendation},
  journal={IEEE Access},
  year={2026},
  volume={14},
  pages={28554-28563}
}
```
