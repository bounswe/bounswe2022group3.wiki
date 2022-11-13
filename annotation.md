# Annotation

## Definitions

1. Associations between different pieces of information.<sup>[1](https://www.w3.org/TR/annotation-model/)</sup>
2. Extra information associated with a particular point in a document.<sup>[2](https://en.wikipedia.org/wiki/Annotation)</sup>

## Web Annotation

### Definition

Annotations of web documents.

### Examples

1. Comments on an Instagram post
2. Amazon reviews
3. Tweets with links

There's [a data model](https://www.w3.org/TR/annotation-model/) for web annotation. The learning platform project in this repository should abide by this model.

### Web Annotation Data Model

The model's specification can be found [here](https://www.w3.org/TR/annotation-model/). This specification "describes a structured model" for annotations to be reused in different platforms. "The specification provides a specific JSON format" to enable creation of annotations easily.

An annotation usually includes a body and a target and indicates that the body is related to the target.[1](https://www.w3.org/TR/annotation-model/)

#### Example Model Image

<img width="500" src="https://www.w3.org/TR/annotation-model/images/intro_model.png">

The model does not require any specific transfer protocols.* It provides a serialization of the structure

\* There's also [an annotation protocol](https://www.w3.org/TR/annotation-protocol/) for transfer but this project will not take it into consideration.

## References

1. https://www.w3.org/TR/annotation-model/
2. https://en.wikipedia.org/wiki/Annotation
