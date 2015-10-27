# Accessibility Metadata

## Problem statement

[EPUB Publications](http://www.idpf.org/epub/301/spec/epub-publications.html) are traditionally based on text. With [Media Overlays](http://www.idpf.org/epub/301/spec/epub-mediaoverlays.html), EPUB 3 enables the synchronization of alternative media tracks with text-based content. This allows various kind of publications, for instance where the entire content is available both as text and audio ("full text / full audio"), or where a fraction of the text is also available as audio ("full text / partial audio"), or even where the primary content is only available as audio while text is only used for the table of content ("audio-only"). Other accessible tracks could be used too, such as sign-language video or braille text.

The print-disabled community would like that the various modes in which a user can access the **primary content** of a publication are exposed through metadata. Knowing this information upfront is essential to discover if a publication will be accessible before acquiring it.

Initial work will focus on coming up with metadata to describe the following types of publication:
  * text-only
  * full text / full audio
  * full text / partial audio
  * audio-only

## Existing metadata approaches

### Schema.org `accessibilityFeature`

Schema.org's [a11y metadata project](http://www.a11ymetadata.org/the-specification/) defines the [`accessibilityFeature` property](http://www.w3.org/wiki/WebSchemas/Accessibility) to describe the "content features of the resource, such as accessible media and alternatives".

This property accepts a wide list of values like `audioDescription`, `alternativeText`, `braille`, indicating to some extent that content is accessible in a certain mode. However, this property is not specifically about the mode of access but is rather intended to describe the various features of a publication.

[Details about the `accessibilityFeature` property](http://www.w3.org/wiki/WebSchemas/Accessibility#accessibilityFeature_in_detail) is available on the W3C WebSchemas wiki.

### IMS Global Access for All `accessMode`

The [Access for All Digital Resource Description Specification Information Model](http://www.imsglobal.org/accessibility/afav3p0pd//AfA3p0_DRDinfoModel_v1p0pd.html#_Toc323213634) from IMS Global defines an `accessMode` property that describes "an access mode through which the intellectual content of a described resource or adaptation is communicated". The allowed values for the property include _textual_, _visual_, _auditory_, _tactile_. The `accessMode` property of a single digital resource can have multiple values.

The main drawback of using `accessMode` in our context is that it does not describe to the **primary** mode of access. For instance, a text-based publication which happen to also contain a few images and one audio sample would have an `accessMode` property with values `textual visual auditory`, with no indication of which mode is primary, or whether the entire content is accessible with a certain mode.

### accessMode in EPUB Multiple Rendition

The [EPUB Multiple-Rendition Publications](http://www.idpf.org/epub/renditions/multiple/) specification defines metadata that is intended to be used by Reading Systems to select a representation of a publication that best matches the reading environment or user preferences; this is called _rendition selection_.
One of the rendition selection attribute defined in the specification is [`rendition:accessMode`](http://www.idpf.org/epub/renditions/multiple/#sec-3.4.4); it identifies "the way in which intellectual content is communicated in a Rendition", and is **based** on the `accessMode` attribute defined in th [ISO/IEC version of the Access for All Digital Resource Description](http://www.iso.org/iso/catalogue_detail?csnumber=43604).

The `rendition:accessMode` attribute identifies the **primary** access mode for a given rendition, and may have multiple values. However, it is not clear how to tag a publication that would contain the full content as text but also have a partial equivalent audio track. Such a publication would have an access mode of either `textual` or `textual auditory`, but in either case the information is incomplete for our use case.

In addition, the `rendition:accessMode` is an attribute on `rootfile` elements in the `container.xml` file of EPUB Publications, which lists the Publication Documents of an EPUB. It is really designed as a mechanism for use by Reading Systems rather than as general user-oriented metadata for the publication.

## Solutions and open questions

### Metadata property

Our basic requirements is to come up with a (set of) metadata property(ies) that:
- Differentiate the multimedia controlled by Media Overlays from the multimedia clips in general 
- describe the various **modes of access** (visual, auditory, etc) in which the primary content is communicated
- describe whether the **entire content** is available in a given mode, or if only a (significant) **fraction** of it is available.
- allow modes to be **combined**, in order to reduce the risk of having a list growing exponentially with the number of possible combinations (given two modes 'text' and 'audio', there are already five combinations to start with: 'text-only', 'audio-only', 'full-text/full-audio', 'full-text/partial-audio', 'partial-text/full-audio'). The combinations would also include videos in the future.

### Metadata location

In EPUB, metadata can stand in several places: in the `metadata` element in the Package Document (OPF), in a separates `metadata.xml` file, directly in the XHTML Content Documents as RDFa, linked as an external record.

Simplifying the general metadata approach recommended in EPUB is one of the objective of the general metadata working group. We should make sure that the decision of the general WG satisfies our requirements for the accessibility metadata.

### Referencing public drafts?

IMS Access for All version 3 is currently a public draft. The EPUB 3.1 roadmap is to publish a final specification in late 2016. Is there an incompatibility in the roadmaps? Can EPUB reference public drafts?

### Possible solutions (Madeleine)  
1. accessMode could be given optional refinements of "primary" and "secondary". The different cases would then be:  
  
* 'text-only': accessMode = textual/primary (Note primary seems unnecessary when only one accessMode exists.)   
* 'audio-only': accessMode = auditory/primary (Note same as above)   
* 'full-text/full-audio': accessMode = textual/primary, auditory/primary (Note need to indicate they are duplicative)   
* 'full-text/partial-audio': accessMode = textual/primary, auditory/secondary 
* 'partial-text/full-audio': accessMode = textual/secondary, auditory/primary   

2. accessFeature could be given additional vocabulary of 'text-only', 'audio-only', 'full-text/full-audio', 'full-text/partial-audio', and 'partial-text/full-audio'. This is a precise match for the terms in current use in the industry but risks a long list of options as more modes are introduced. If these use cases are by far the majority of uses expected, however, this is a straightforward solution. 

3. Either of these could be combined with a newly suggested property tentatively called "accessModeSufficient". This is explained in the accompanying [accessModes wiki page](https://github.com/daisy/epub-revision-a11y/wiki/AccessMode).