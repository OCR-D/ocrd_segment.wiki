This is about plans to implement a OCR-D processor for OLR evaluation. There are 2 possibilities:

## Options

### pixel-based layout evaluation

Both GT and prediction are presented as images, with (specially coded) color values as (multi-class) classification, e.g. foreground vs background, text vs graphics vs background, line labels vs background etc. 
   
Evaluation calculates statistics of the usual (multi-class) error measures, e.g. precision, recall, F measure, accuracy/success rate, Jaccard index etc.
   
Examples of existing tools:
* [DIVA Layout Analysis Evaluator](https://github.com/DIVA-DIA/DIVA_Layout_Analysis_Evaluator)  
  → probably not worth wrapping, most of the Java logic is [here](https://github.com/DIVA-DIA/DIVA_Layout_Analysis_Evaluator/blob/master/src/main/java/ch/unifr/LayoutAnalysisEvaluator.java)
* [ICDAR HBA evaluation tool](http://hba.litislab.eu/index.php/evaluation/evaluation-metrics/)  
  → specialised on the data format of the competition, only evaluation part (not the image processing / pixel comparison), but already in Python

### geometry-based layout evaluation

Both GT and prediction are represented as PAGE-XML annotation. Specifically, we are using polygon coordinates and the segment and `@type` classification of the elements. We compare segments by extent and class, considering the following _error cases_:
   * Merge of two or more neighbouring segments  
     (predicted segment overlaps multiple GT segments)  
     * Sub-case: Allowable merge.
   * Split of a segment into two or more  
     (GT segment overlaps multiple predicted segments)  
     * Sub-case: Allowable split.
   * Miss of a segment  
     (false negative; GT segment has no overlapping predicted segment)
   * Partial miss of a segment  
     (false negative; GT segment has no overlapping predicted segment without significant gaps)
   * False detection of a segment  
     (false positive; no GT segment overlaps predicted segment)
   * Misclassification of a segment  
     (GT segment overlapping predicted segment do not belong to the same class or type)
  
Evaluation calculates area or foreground pixel error rates for all error cases, aggregated over segment types and/or error cases, and weighted by scenario-specific _evaluation profiles_.
   
Examples of existing tools:
* [PRImA Layout Evaluation Tool](https://www.primaresearch.org/tools/PerformanceEvaluation)  
  → only Windows binary, but...

## Considerations

* PAGE-XML annotated GT can (in general) be converted to image GT – the reverse is not true, that's why PAGE-XML GT is not as easy to come by. 
* Conversion takes some computation time. Image GT takes (much) more space than PAGE-XML GT.
* PAGE-XML GT allows identifying individual segments (distinguishing them from neighbours), while image GT does not (e.g. lines could be labelled incrementally, but that would make comparison difficult).
* We probably have to implement both approaches anyway, to get comparable across different kinds of (new / already published) datasets.
* For the pixel-based evaluation approach, as for the [NN segmentation itself](https://github.com/OCR-D/ocrd_segment/wiki/ModelDrivenSegmentation#interfacepackaging), it is probably best to wrap around an image-only API.
* We should also explicitly support the error metric used by [our NN segmentation](ModelDrivenSegmentation) in its objective function.