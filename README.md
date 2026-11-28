# Copy-Move Image Forgery Detection — Survey and Comparative Study

## Abstract

This project presents a survey and comparative study of techniques used to detect copy-move forgery in digital images. Copy-move forgery occurs when a region of an image is copied and pasted elsewhere within the same image, potentially to conceal, duplicate, or alter visual information.

The study reviews major families of detection approaches and discusses their strengths, limitations, and suitability for image-authentication tasks.

## Topics covered

- **Block-based methods:** Divide an image into blocks and compare image regions to identify duplicated content.
- **Keypoint-based methods:** Detect and match distinctive local image features.
- **Transform-domain methods:** Use transformed image representations to identify similarities.
- **Hybrid methods:** Combine multiple detection strategies.
- **Deep-learning methods:** Learn useful representations from image data.
- **CNN-based approaches:** Use convolutional neural networks for feature learning and forgery-related classification or localization.

## Study objectives

1. Understand the copy-move image forgery problem.
2. Review commonly used detection techniques.
3. Compare the approaches conceptually.
4. Identify strengths, weaknesses, and research challenges.
5. Highlight possible directions for future work.

## Comparison dimensions

A complete experimental comparison can consider:

| Dimension | What to examine |
|---|---|
| Detection approach | Block, keypoint, transform, hybrid, or learning-based |
| Accuracy | Correct detection performance on a defined dataset |
| Robustness | Performance under rotation, scaling, compression, or noise |
| Localization | Ability to identify the manipulated image region |
| Computational cost | Time and resources required |
| Dataset and metrics | Dataset, train/test protocol, and evaluation measures |

> **Research note:** The repository abstract describes a survey and comparative study. It does not provide numerical results, named datasets, or measured performance values. Those should be added only when supported by the project report or experiments.

## Conclusion

Copy-move forgery detection includes several approaches, each with different trade-offs in feature extraction, robustness, localization, and computational cost. Comparing these methods helps explain the current research landscape and identify areas for further investigation.

## Author

**Aruthra V. S**  
MCA Student

## Suggested additions

- Add the full project report or presentation.
- Include a comparison table with cited research papers.
- Mention the datasets and evaluation metrics actually reviewed.
- Add diagrams showing the workflow of each method.
- Include experimental results only if experiments were performed.
