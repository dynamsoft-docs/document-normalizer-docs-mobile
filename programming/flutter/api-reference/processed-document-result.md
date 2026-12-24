---
layout: default-layout
title: ProcessedDocumentResult - Dynamsoft Capture Vision Flutter SDK API Reference
description: "Learn what ProcessedDocumentResult does in Dynamsoft Document Normalizer Flutter API, including its purpose, key data, and how it supports capture workflows."
keywords: detected boundaries, deskewed images, enhanced images, dart
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
---

# ProcessedDocumentResult

The class `ProcessedDocumentResult` represents a collection of captured result items whose types are detected boundaries, deskewed images or enhanced images.

## Definition

*Assembly:* dynamsoft_capture_vision_flutter

```dart
class ProcessedDocumentResult extends CapturedResultBase
```

## Properties

| Property | Types | Description |
| -------- | ----- | ----------- |
| [`deskewedImageResultItems`](#deskewedimageresultitems) | *List\<DeskewedImageResultItem\>?* | An array of [`DeskewedImageResultItem`](deskewed-image-result-item.md) objects, where each `DeskewedImageResultItem` represents a single deskewed image. |
| [`detectedQuadResultItems`](#detectedquadresultitems) | *List\<DetectedQuadResultItem\>?* | An array of [`DetectedQuadResultItem`](detected-quad-result-item.md) objects, where each `DetectedQuadResultItem` represents a single detected boundary. |
| [`enhancedImageResultItems`](#enhancedimageresultitems) | *List\<EnhancedImageResultItem\>?* | An array of [`EnhancedImageResultItem`](enhanced-image-result-item.md) objects, where each `EnhancedImageResultItem` represents a single enhanced image. |

The following properties are inherited from [`CapturedResultBase`]({{ site.dcv_flutter_api }}core/captured-result-base.html):

| Property | Types | Description |
| -------- | ----- | ----------- |
| [`originalImageHashId`]({{ site.dcv_flutter_api }}core/captured-result-base.html#originalimagehashid) | *String* | The hash id of the original image. |
| [`originalImageTag`]({{ site.dcv_flutter_api }}core/captured-result-base.html#originalimagetag) | [*ImageTag?*]({{ site.dcv_flutter_api }}core/image-tag.html) | The tag of the original image that produced this result. |
| [`rotationTransformMatrix`]({{ site.dcv_flutter_api }}core/captured-result-base.html#rotationtransformmatrix) | *Matrix4* | The rotation transformation matrix of the original image relative to the rotated image. |
| [`errorCode`]({{ site.dcv_flutter_api }}core/captured-result-base.html#errorcode) | *int* | The error code of this result. |
| [`errorMessage`]({{ site.dcv_flutter_api }}core/captured-result-base.html#errormessage) | *String?* | The error message of this result. |

### deskewedImageResultItems

An array of [`DeskewedImageResultItem`](deskewed-image-result-item.md) objects, where each `DeskewedImageResultItem` represents a single deskewed image.

```dart
List<DeskewedImageResultItem>? deskewedImageResultItems;
```

### detectedQuadResultItems

An array of [`DetectedQuadResultItem`](detected-quad-result-item.md) objects, where each `DetectedQuadResultItem` represents a single detected boundary.

```dart
List<DetectedQuadResultItem>? detectedQuadResultItems;
```

### enhancedImageResultItems

An array of [`EnhancedImageResultItem`](enhanced-image-result-item.md) objects, where each `EnhancedImageResultItem` represents a single enhanced image.

```dart
List<EnhancedImageResultItem>? enhancedImageResultItems;
```
