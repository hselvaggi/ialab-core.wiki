# Processor

This is the basic processing unit for this framework. Each Processor must implement the __call__ magic method and a constructor calling the super class. If the Processor is not intended to be the last in the chain it must receive a list containing what can be the following Processors int the chain.

```python
class MyProcessor(Processor):
    def __init__(self, outputs=[]):
        Processor.__init__(self, outputs=outputs)

    def __call__(input):
        # Do something
```

The Processor constructor must receive any number of parameters needed for initialization.

# Built in Processors

## YoloV3

Uses YoloV3 network to do object recognition. Receives an input image and outputs the image together with a list
of detections with the following structure (image, [(x,y,w,h,class_name), . . .]). The constructor need the
path to the configuration, weights and class names to initialize the network. Those files are not included with
the project but need to be manually downloaded by the user.

## FaceRecognition

Uses face_recognition to detect faces in the image. It receives a path with image files for each face that you want to be able to recognize. The result of this Processor is (image, [(x,y,w,h,image_name), . . .]).

## FaceExtractor

Given an output as the one for FaceRecognition generate a list of cropped images for each of the regions.

## RegionInPainter

Draws a rectangle around a region and writes down the label on the region.

## ImageWriter

Given an input image writes it to disk.

ShowImage

Given an input image shows it on an OpenCV window.


# Helper functions

Given a Processor that receives a single parameter instead of a tuple with more than one entry you may need to extract one parameter to flow into a Processor. This can be for example the output of YoloV3 into ShowImage.
To solve this you can do something as:

```python
   YoloV3(cfg, weights, names, outputs=[
      extract_paramter(0, ShowImage(title))
   ])
```


