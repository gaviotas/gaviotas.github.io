# Research image sources

Web-sized JPEG previews of figures from the author-maintained repositories for Minhyun Lee’s publications. Original figures and underlying example images retain their respective attribution and rights. Accessed 2026-10-09.

- `biased2grounded.jpg`: https://raw.githubusercontent.com/kaist-cvml/Biased2Grounded/main/assets/b2g_overview.png
- `part-catseg.jpg`: https://raw.githubusercontent.com/kaist-cvml/part-catseg/main/assets/part_catseg_teaser.png
- `part-clipseg.jpg`: https://raw.githubusercontent.com/kaist-cvml/part-clipseg/main/assets/part_clipseg_teaser.png
- `amn.jpg`: https://raw.githubusercontent.com/gaviotas/AMN/voc12/figure/AMN.png
- `eps.jpg`: https://raw.githubusercontent.com/halbielee/EPS/main/figure/figure_EPS.png
- `psynet.jpg`: https://raw.githubusercontent.com/FriedRonaldo/PsyNet/master/resrc/qualitative_comp.png

Previews preserve the full figure without cropping. Each preview links to the original paper.

## Additional previews (2026-10-09)

- `calm.png`: Original thumbnail from NaHyeon Park’s homepage, https://nahyeonkaty.github.io/images/publications/calm.png, confirmed by https://nahyeonkaty.github.io/data/publications.json. Replaced the PDF-derived illustration at the user’s request on 2026-10-10. Preserves the source image and its existing sensitive-region masks.
- `maskris.jpg`: Figure 1, page 2, https://arxiv.org/pdf/2411.19067.
- `seit.jpg`: Figure 1, page 2, https://arxiv.org/pdf/2312.10105.
- `hybridmatch.jpg`: Figure 3, page 5, DOI https://doi.org/10.1109/ACCESS.2023.3257180. Rendered from the author's local published-paper copy in `research/scholar_library/minhyun_lee/pdfs/05_2023_hybridmatch_semi_supervised_facial_landmark_detection_via_hybrid_heatmap_representations.pdf`.
- `epspp.png`: Figure 3 (overall EPS++ framework), page 4 of the author-provided `_TPAMI__Railroad_is_not_a_train__EPS.pdf`. Paper: https://ieeexplore.ieee.org/abstract/document/10120949. Added 2026-10-10.
- `ncls.png`: Figure 2 (overall NCLS architecture), page 3 of the author-provided `ssrn-5062471.pdf`. Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5062471. The source preprint watermark is retained. Added 2026-10-10.

PDF-derived previews isolate the complete chosen figure, excluding surrounding prose and captions. Source PDFs are temporary and are not distributed in this website. All previews now use original paper figures or author-maintained homepage/repository images. The two concept overviews were replaced with figures from author-provided PDFs on 2026-10-10.

## Mobile detail panels

At widths below 768px, selected cards use excerpts from the credited figures above. The full figures remain available on larger screens. The WebP names in `mobile/` match the source image stems.

- Biased2Grounded — shuffled and original fruit inputs in the Select panel.
- MaskRIS — input and ground truth from Figure 1(b).
- EPS — the center localization result from the train example.
- Part-CatSeg and Part-CLIPSeg — the bird prediction and final dog part prediction, respectively.
- PsyNet — the upper-left two bird examples across all three comparison columns.
- HybridMatch — input and augmentation examples from Figure 3.
- EPS++ — the input and pseudo-mask panels from the left of Figure 3, placed side by side.

## Featured interactive figures (2026-12-18)

Lossless WebP assets in `figures/` use the following sources. Paired panels follow the aspect ratio in the published layout.

- EPS uses the train panels from the 4276 × 1130 repository PNG linked above.
- EPS++ uses the embedded image and pseudo-mask in Figure 3, page 4 of the author PDF above.
- PsyNet uses row two, columns one and three of the original repository PNG.
- AMN uses the embedded CAM and AMN panels on page 6 of the CVPR paper and the complete repository PNG for the grid.
- MaskRIS uses the Image and Ours panels for “middle zebra” from Figure 6 (RefCOCO), page 9 of the TMLR paper. Each panel is 105 × 105 pixels.
- SeiT++ uses Figures 1 and 2 on pages 2 and 5, rendered directly from the PDF.
- Part-CATSeg and Part-CLIPSeg use the bird and dog examples from the full-resolution repository PNGs linked above. Each heatmap is a separate crop of a published panel.
- Biased2Grounded uses the three stages and complete overview from the repository PNG.
- HybridMatch and NCLS use enlarged views and full diagrams rendered from the same PDF figures listed above, including the NCLS watermark.
- CALM uses only the clinical training row from the author thumbnail above, one crop per method.

Prompt text follows the published panels. Bird and dog part lists transcribe the labels in the final predictions. The separate activation maps cover only the three bird parts and five dog parts illustrated by the authors. The comparison sliders use the source and prediction for Part-CATSeg, panels (b) and (d) for Part-CLIPSeg, and the input image and selected peach mask embedded in Biased2Grounded Figure 2 (page 4, PDF images 1166 and 1162, both 224 × 224). HybridMatch uses the weakly augmented face crop and its 1-D pseudo-label heatmap from Figure 3 (page 5, PDF images 505 and 478). The right panel overlays the heatmap on the same crop at native resolution, with turquoise above intensity 72 and a dark outline from 18 to 72. These are training pseudo-labels, not a benchmark prediction from Figure 4. NCLS pairs the embedded plant image with the rendered final pseudo-mask, preserving the PDF overlays. CALM compares separate base-model and CALM outputs for the same clinical training prompt.
- SeiT++ compares the RGB image and ViT-VQGAN token reconstruction from Figure 3(a), page 7 (PDF images 308 and 310). Dataset storage and ViT-B top-1 accuracy come from Table 1, page 10. The percentages describe ImageNet-1K classification, not a prediction for the example cat.

## Interactive benchmark panels

Numbers are transcribed from the linked papers' tables, not scores for individual thumbnails. Dataset, metric, and table number are stored with each comparison in `_data/research_media.yaml`.

- EPS Table 1 compares boundary scores on SBD. EPS++ Table 3 and AMN Table 1 compare pseudo-mask mIoU under different refinement settings.
- MaskRIS Table 1 uses standard RefCOCO mIoU. Biased2Grounded Table 1 uses validation mIoU with CLIP ViT-B/32 and SAM.
- PartCLIPSeg and PartCATSeg Table 1 use harmonic IoU on Pascal-Part-116. The panels show reported means.
- PsyNet Table 3 compares rotation and rotation plus point symmetry. HybridMatch Table 2 uses full-test NME on 300-W. NCLS Table 4 uses TEL with AMN or WeakTr.
- CALM Table 1 (https://arxiv.org/pdf/2610.02300) reports Ring-A-Bell attack success and toxicity as fractions, converted to percentages here. The thumbnail uses a separate benign prompt.
