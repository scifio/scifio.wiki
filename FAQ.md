## How is SCIFIO related to Bio-Formats?

SCIFIO is a project to generalize the [Bio-Formats](http://www.openmicroscopy.org/site/support/bio-formats/about/) concept beyond the life sciences, and beyond the [OME-XML data model](http://www.openmicroscopy.org/site/support/ome-model/). SCIFIO's focus is on extensibility, with the ability to write Format plugins to expand which file formats are supported, Metadata plugins to expand the available data models, and Translator plugins to provide the conversion logic between individual file formats and various metadata models. With this approach, Bio-Formats can be expressed as a "SCIFIO extension" containing a Metadata implementation for OME-XML, Format implementations for supported life sciences file formats, and Translator implementations for conversion of those formats into OME-XML. But other SCIFIO extensions for other data models and scientific fields are equally possible.

SCIFIO and Bio-Formats can interoperate now via the [scifio-bf-compat](https://github.com/scifio/scifio-bf-compat) glue layer. We are in the midst of a lengthy transition period, during which this is the mechanism by which the many Bio-Formats file format readers can be plugged in to SCIFIO, and [soon vice versa](https://github.com/scifio/scifio-bf-compat/issues/4). Once SCIFIO has emerged from beta status, we will work with the Bio-Formats developers to decide on the next steps for Bio-Formats to best harness the many improvements provided by the SCIFIO library.

The SCIFIO core is licensed according to a permissive Simplified BSD license, so that any software can include it and automatically gain access to all file format plugins available on the classpath. The SCIFIO core only provides support for open file formats. Conversely, the Bio-Formats project provides readers for proprietary file formats, and is licensed under the "copyleft" GNU Public License. For details on Bio-Formats licensing, see the [OME licensing page](http://www.openmicroscopy.org/site/about/licensing-attribution).

Lastly, SCIFIO and Bio-Formats are part of the [SciJava](http://scijava.org/) initiative to define a coherent software stack for scientific imaging in Java.

**Please note:** [older versions of Bio-Formats](http://downloads.openmicroscopy.org/bio-formats/4.4.10/) may include a `scifio.jar`. This _is not_ the same product - but a historical artifact that has been corrected in more recent versions of Bio-Formats.

## Why is your software written in Java? Isn't Java too slow?

See the [Why Java?](http://loci.wisc.edu/faq/why-java) and [Isn't Java too slow?](http://loci.wisc.edu/faq/isnt-java-too-slow) FAQ entries on the LOCI web site.

## Are there tutorials available for SCIFIO?

Why [yes there are](https://github.com/scifio/scifio-tutorials)! Please use the [Image.sc Forum](https://forum.image.sc/tag/scifio) with the `scifio` tag if you have any requests or questions.

## What is the image IO workflow in SCIFIO?

SCIFIO contains a set of components, each performing a specific task in the image IO process. Convenience methods are provided to abstract this workflow, but the individual components can also be invoked manually. See the [tutorials](https://github.com/scifio/scifio-tutorials) and [javadocs](http://jenkins.imagej.net/job/SCIFIO-javadoc/javadoc/).

## Do we need MxM translators to convert between M different formats?

Although [Translators](https://github.com/scifio/scifio/blob/master/scifio/src/main/java/io/scif/Translator.java) can be defined arbitrarily between [Metadata](https://github.com/scifio/scifio/blob/master/scifio/src/main/java/io/scif/Metadata.java) types, our approach is as follows:

* Every [Format](https://github.com/scifio/scifio/blob/master/scifio/src/main/java/io/scif/Format.java)-specific [Metadata](https://github.com/scifio/scifio/blob/master/scifio/src/main/java/io/scif/Metadata.java) implementation provides core meta-information such as image dimensions.
* If a `Format` provides a [Writer](https://github.com/scifio/scifio/blob/master/scifio/src/main/java/io/scif/Writer.java), it also defines a `Translator` from `Metadata` to its `Format`-specific `Metadata` implementation. Hence, it will be possible to convert _any_ source `Format` to that destination `Format`. (In this way, core meta-information will be preserved, but not necessarily domain-specific meta-information.)
* Extensions are possible that enable preservation of domain-specific information during translation. The extension defines its own standard `Metadata` implementation (e.g., `OMEMetadata` in the case of the OME data model). The extension also provides `Translator`s from each supported `Format`-specific `Metadata` implementation to that standard. In the case of `Writer`s, the extension may also choose to provide `Translator`s from its `Metadata` standard back to each `Format`-specific `Metadata` implementation. If it does so, all domain-specific meta-information compatible with the defined standard can then be preserved during format conversion.

In short, by converting via standard exchange formats such as OME (or the base `Metadata` interface itself), translation becomes an O(M) problem, rather than an O(M<sup>2</sup>) problem.

Lastly, note that translation is generally automatically by the [TranslatorService](https://github.com/scifio/scifio/blob/master/scifio/src/main/java/io/scif/services/TranslatorService.java) (although it can also be done manually by querying the desired Translator directly). If you ask the TranslatorService to convert from, e.g., `TIFFMetadata` to `APNGMetadata`, it first looks for a direct TIFF-to-APNG `Translator`, and if one is not available, it then looks for a generic `Metadata`-to-APNG `Translator`. In the future, we may extend this logic to recognize `Metadata` implementations such as `OMEMetadata` as intermediary exchange structures, and explicitly look for `Translator`s to and from such intermediaries.
