
# NN based segmentation processor

## Idea

## Literature

- [dhSegment: A generic deep-learning approach for document segmentation](https://arxiv.org/abs/1804.10371): Oliveira & Seguin, 2019

## Existing tools

- https://github.com/ocr-d-modul-2-segmentierung/page-segmentation
- https://github.com/dhlab-epfl/dhSegment
- https://github.com/mjenckel/LAYoutERkennung

## Model

## Interface/Packaging

Maybe the actual work should be done in a separate component reading a (binarized/raw) image and writing a (pixel-classified) image, which merely gets wrapped for OCR-D interfaces and PAGE-XML GT.
