Developing support for a new image format can be a significant undertaking. It is also an opportunity to contribute to the imaging community, and can have widespread impact - especially in the context of extensibile frameworks like Bio-Formats and SCIFIO, coupled with distribution systems as available in Fiji.

Before developing a new image format, there are several core choices that need to be made. This page is designed to explain the options for these choices:

* [Implementation](#implementation)
* [Licensing](#licensing)
* [Maintainership](#maintainership)

## <a name="implementation"></a>Decision: Implementation

This is likely the most fundamental decision to make, as it will decide the technical basis for your format, and thus what code you will actually be writing.

### SCIFIO

SCIFIO is a flexible foundation for scientific image I/O. It is designed to accommodate all image formats, facilitating their use and conversion, with a focus on converting proprietary to open formats (allowing sharing within the scientific community). A strong emphasis is placed on ease of implementation, to minimize the development costs of new formats and metadata models. 

In SCIFIO, image formats are represented by a single [Format](https://github.com/scifio/scifio/blob/scifio-0.9.2/scifio/src/main/java/io/scif/Format.java) class, with inner component classes implemented as needed.

A [tutorials project](https://github.com/scifio/scifio-tutorials) was created to familiarize developers with the SCIFIO API. In particular, the [custom format tutorial](https://github.com/scifio/scifio-tutorials/blob/621fa144d1347cdc61b20267b0a90547c0b5979c/core/src/main/java/io/scif/tutorials/core/T3aCustomFormats.java) should be studied. 

Any questions about the API use or development can be directed to the SCIFIO mailing list: [scifio@scif.io](mailto: scifio@scif.io).

Pros:
* Designed with developer extensibility in mind. Developers can lean heavily on the interface-driven, encapsulated API, to guide them through the format implementation process.
* I/O core for future image processing projects (e.g. [ImageJ2](http://developer.imagej.net/about)). Formats developed by SCIFIO should have wide impact for years to come.
* Fundamental component of the [SciJava software stack](http://www.scijava.org/). Ensures compatibility with all SciJava projects.
* Pluggable formats. SCIFIO and the SciJava-common framework provide a highly flexible discovery mechanism. This keeps the SCIFIO core lightweight while making it as simple as possible to get format plugins into the hands of users. Furthermore, this discovery is universal - if a format works in one SCIFIO application, it will work consistently in all SCIFIO applications.
* Designed to be extensible. For example, [SCIFIO-BF-Compat](https://github.com/scifio/scifio-bf-compat) - which will provide bi-directional adapters between SCIFIO and Bio-Formats, ensuring formats developed in either are developed in both. Expect similar adapter layers for other image I/O libraries (e.g. [ITK](http://itk.org/)).

Cons:
* SCIFIO releases before 1.0.0 may break backwards compatibility. This could lead to a higher maintenance cost compared to other options.

### Bio-Formats

Bio-Formats is the original java library designed to unify scientific image I/O. It is an excellent library, with a significant established user base. It is currently in use in applications such as Fiji/ImageJ and OMERO.

Formats are represented as [Reader](https://github.com/openmicroscopy/bioformats/blob/v5.0.0/components/formats-api/src/loci/formats/IFormatReader.java) classes, and potentially [Writers](https://github.com/openmicroscopy/bioformats/blob/v5.0.0/components/formats-api/src/loci/formats/IFormatWriter.java) (for open formats). Implicit in every Reader is conversion to the [OME metadata model](https://www.openmicroscopy.org/site/support/ome-model/). To develop a new Bio-Formats reader or writer, a good starting point is the [contribution documentation](http://www.openmicroscopy.org/site/support/contributing/), and the [creating a new reader guide](http://www.openmicroscopy.org/site/support/bio-formats5/developers/reader-guide.html).

Development questions about Bio-Formats can be sent to the [ome-devel@lists.openmicroscopy.org.uk](mailto:ome-devel@lists.openmicroscopy.org.uk) mailing list.

Pros:
* Stable, well-established API with a large user base.
* [SCIFIO-BF-Compat](https://github.com/scifio/scifio-bf-compat) project ensures that, even if only a Bio-Formats format is developed, it will still be available to SCIFIO applications.

Cons:
* Restricted to OME-XML data model. Not necessarily appropriate for image formats that do not adhere to this model.
* Restricted to 5-D. OME-XML has a strict XY[ZCT] dimensionality.
* Requires extra code to register Readers/Writers. Discovery is handled by configuration files. Runtime configuration requires additional static manipulation.
* Narrower scope. While its implementation ties Bio-Formats to the OME-XML model, its branding is geared towards microscopy/life sciences. Furthermore, Bio-Formats is designed in lockstep with [OMERO](http://www.openmicroscopy.org/site/products/omero) and thus it may not be the correct choice for developers looking to integrate their formats to a wide variety of software projects. 

### Application-specific

Often, the motivation for creating a new imaging format is driven by use in a specific application (for example, [ImageJ](http://imagej.nih.gov/ij/)). If these applications have [their own plugin frameworks](http://fiji.sc/Introduction_into_Developing_Plugins), it can be relatively simple to put together a plugin that adds support for your imaging format.

Pros:
* Typically the easiest and fastest option. This is ideal when you need to support a format with a quick turnaround time, for a targeted audience.

Cons:
* No external standardization. Your format may be driven by convention instead of interfaces, and it may be very hard for any other application to take advantage of your plugin - which can represent a significant opportunity cost.
* If not backed by a robust framework, it can be very easy to hack together a format that works, but will be challenging to maintain. It is tempting to avoid paying the time cost to learn a new API, such as SCIFIO or Bio-Formats, but in reality you may just be accruing technical debt (or inflicting that debt upon others) by not structuring your format properly and taking advantage of existing frameworks.

## <a name="licensing"></a>Decision: Licensing

The question of which license to choose for a format (or any project) is easy to overlook, as it's typically not as exciting as actually coding the project itself. However, it is a critical consideration as it will determine how easy it is to use your software, how it can be distributed, extended, and so on.

Both SCIFIO and Bio-Formats have mechanisms in place to support permissive and copyleft formats.

In SCIFIO, the [core](https://github.com/scifio/scifio) is permissively licensed so that it can be used, unrestricted, in any software that so desires. Because of the plugin mechanism used by SCIFIO, consuming libraries can choose to license themselves as desired (for example, the [SCIFIO-BF-Compat](https://github.com/scifio/scifio-bf-compat) project is copyleft).

Bio-Formats has a similar [permissive core](https://github.com/openmicroscopy/bioformats/tree/v5.0.0/components/formats-api). Its copyleft component is [formats-gpl](https://github.com/openmicroscopy/bioformats/tree/v5.0.0/components/formats-gpl) where proprietary readers are implemented.

### Permissive

In SCIFIO and Bio-Formats, the [BSD](http://opensource.org/licenses/BSD-2-Clause) licenses are used. This is the license choice if you want to freely contribute your code for the benefit of the community.

### Copyleft

If you want to ensure your format can not be used in commercial software, the [GPL](https://www.gnu.org/copyleft/gpl.html) license spawned the "copyleft" concept. Essentially, GPL is purely open source, and only other GPL projects can use a GPL library.

If you are interested in a dual commercial/open license for your software, GPL is probably the appropriate choice for the open license.

## <a name="maintainership"></a>Decision: Maintainership

Creating a new format is not a one-time deal - it is a commitment to improving software. But that commitment doesn't necessarily have to be the original developer's. Open source projects are open because they believe in, and rely on, the community to support their development over time. Maintaining your own software can be a deeply satisfying experience; but even if you just want to contribute a new format and let someone else maintain it, you have strengthened the imaging community and lightened the load for your fellow developers.

### Contribute upstream

Bio-Formats has extensive [contribution documentation](http://www.openmicroscopy.org/site/support/contributing/).

For SCIFIO, it just entails [forking the repository](https://github.com/scifio/scifio/fork), making the changes you want, and [submitting a pull request](https://help.github.com/articles/using-pull-requests).

In either case, ensure that the licensing of your new code is compatible with the repository you're contributing to. It is also good to strive to maintain the coding style of the source repository - for example, via the [Eclipse templates](https://github.com/scifio/scifio/tree/scifio-0.9.2/config) provided in SCIFIO.

### Maintain yourself

The primary question you need to answer if you plan on maintaining your own plugin is "how are users going to get my code?"

For both SCIFIO and Bio-Formats, it is possible to have users just put your jar in the appropriate location and have things work. However, depending on your target audience and application, there may be options that can make your life much easier.

For example, SCIFIO and Bio-Formats both have I/O uses in the ImageJ/ImageJ2 frameworks. Fiji is a distribution of ImageJ that bundles a significant number of plugins, fixes and improvements. So if you want your format to be used by Fiji users, you can follow the [tutorial on creating an update site](http://fiji.sc/How_to_set_up_and_populate_an_update_site). This will allow users to simply enable your site and automatically get the latest version of your plugin.

But again, such functionality is application-specific.