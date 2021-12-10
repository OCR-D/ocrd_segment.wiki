This is about plans to implement a OCR-D processor for OLR evaluation. There are 2 possibilities:

## Options

### pixel-based layout evaluation

Both GT and prediction are presented as images, with (specially coded) color values as (multi-class) classification, e.g. foreground vs background, text vs graphics vs background, line labels vs background etc. 
   
Evaluation calculates statistics of the usual (multi-class) error measures, e.g. precision, recall, F measure, class-averaged accuracy/success rate (mACC), frequency-weighted Jaccard index (fwIoU), average precision over confidence levels ([mAP](https://medium.com/@jonathan_hui/map-mean-average-precision-for-object-detection-45c121a31173)) etc.
   
Examples of existing tools:
* [DIVA Layout Analysis Evaluator](https://github.com/DIVA-DIA/DIVA_Layout_Analysis_Evaluator)  
  → probably not worth wrapping, most of the Java logic is [here](https://github.com/DIVA-DIA/DIVA_Layout_Analysis_Evaluator/blob/master/src/main/java/ch/unifr/LayoutAnalysisEvaluator.java)
* [ICDAR HBA evaluation tool](http://hba.litislab.eu/index.php/evaluation/evaluation-metrics/)  
  → specialised on the data format of the competition, only evaluation part (not the image processing / pixel comparison), but already in Python

### geometry-based layout evaluation

Both GT and prediction are represented as PAGE-XML annotation. Specifically, we are using polygon coordinates and the segment and `@type` classification of the elements. We compare segments by extent and class, considering the following __error cases__:
   * _Merge_ of two or more neighbouring segments  
     (predicted segment overlaps multiple GT segments)  
     * Sub-case: _Allowable Merge_  
       (predicted segment equals GT segments if concatenated by reading-order / textline-order, e.g. 2 left-to-right top-to-bottom blocks above each other)
   * _Split_ of a segment into two or more  
     (GT segment overlaps multiple predicted segments)  
     * Sub-case: _Allowable Split_  
       (GT segment equals predicted segments if concatenated by reading-order / textline-order, e.g. 2 left-to-right top-to-bottom blocks above each other)
   * _Miss_ of a segment  
     (false negative; GT segment has no overlapping predicted segment)
   * _Partial Miss_ of a segment  
     (false negative; GT segment has no overlapping predicted segment without significant gaps)
   * _False Detection_ of a segment  
     (false positive; no GT segment overlaps predicted segment)
   * _Misclassification_ of a segment  
     (GT segment overlapping predicted segment do not belong to the same class or type)
  
Evaluation calculates error rates for all error cases relative to segment full area or segment foreground area, aggregated over segment types and/or error cases, and weighted by scenario-specific __evaluation profiles__. In addition, pixel-based precision/recall/F-measure are also given, either _strict_ (with classification) or _non-strict_ (only geometry).
   
Examples of existing tools:
* [PRImA Layout Evaluation Tool](https://www.primaresearch.org/tools/PerformanceEvaluation)  
  → only Windows binary, but... [partial sources](https://github.com/PRImA-Research-Lab/prima-layout-eval)
* [Transkribus baseline evaluation](https://github.com/Transkribus/TranskribusBaseLineEvaluationScheme/tree/master/src/main/java/eu/transkribus/baselineevaluationscheme)

## Considerations

* PAGE-XML annotated GT can (in general, provided that segments of the same hierarchy level do not overlap) be converted to image GT (i.e. colour-coded label maps). The reverse is not true, that's why PAGE-XML GT is not as easy to come by. 
* Conversion takes some computation time. Image GT takes (much) more space than PAGE-XML GT.
* PAGE-XML GT allows identifying individual segments (distinguishing them from neighbours, even if they touch or overlap), while image GT does not (e.g. lines could be labelled incrementally, but that would make comparison difficult).
* We probably have to implement both approaches anyway, to get comparable across different kinds of (new / already published) datasets.
* For the pixel-based evaluation approach, as for the [NN segmentation itself](https://github.com/OCR-D/ocrd_segment/wiki/ModelDrivenSegmentation#interfacepackaging), it is probably best to wrap around an image-only API.
* We should also explicitly support the error metric used by our [NN segmentation](ModelDrivenSegmentation) in its objective function.
* Computing overlaps between each pair of segments can take a lot of time (needs to be implemented efficiently).
* Evaluation results should not only contain metrics/measures, but also the actual matches. PRImA's [layout evaluation schema](http://schema.primaresearch.org/PAGE/eval/layout/2019-07-15) seems most suited for this (but the only GUI so far is LayoutEval itself).