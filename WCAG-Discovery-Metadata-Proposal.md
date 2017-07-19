The proposal to add discovery metadata to WCAG breaks down along the following three lines

## 1. Add optional reporting requirement

The following new bullet will be added to the list of optional reporting requirements in the [Conformance Claims section](https://www.w3.org/TR/WCAG20/#conformance-claims):

<blockquote>
"Machine-readable metadata that allows users to discover specific accessible characteristics of the content that might meet their needs."
</blockquote>

## 2. Explain discovery metadata in understanding document

Update the [Understanding Conformance Requirements section](https://www.w3.org/TR/UNDERSTANDING-WCAG20/conformance.html#uc-conformance-requirements-head) as follows:

<blockquote>
The most useful way of attaching conformance claims to content would be to do so in standard machine readable form. When this practice is widespread, search tools or special user agents will be able to make use of this information to find and provide content that is more accessible or so the user agents can adjust to the content. There are a number of metadata based options under development for making claims, and authors and tool developers are encouraged to support them.

In addition, metadata can be used to report conformance to individual Success Criteria once Level A conformance has been achieved.

There are also programmatic reporting formats such as Evaluation and Report Language (EARL) that are being developed that could provide machine readable formats for detailed conformance information. As the reporting formats are formalized and support for them develops, they will be documented here.
</blockquote>

## 3. Explain discovery metadata in the metadata appendix

Update [Appendix c](https://www.w3.org/TR/UNDERSTANDING-WCAG20/conformance.html#uc-conformance-requirements-head) of the understanding document as follows:

> This section discusses metadata techniques that can be employed to satisfy WCAG 2.0 Success Criteria. For more information about metadata see resources below.
>
> At its most basic level, metadata is essentially 'data about data' and is used to both describe and find resources.
> 
> Metadata is a powerful tool that can be used for describing Web pages and accessible components of Web pages as well as associating alternate versions of Web content to each other. These descriptions in turn allows users to locate specific information they need or prefer.
> 
> In conjunction with WCAG, metadata can play a number of roles including:
> 
> Metadata can be used to associate conforming alternate versions of Web pages with Web pages which do not conform, in order to allow users to find the conforming alternate version when they land on a non-conforming page that they cannot use.
> 
> Metadata can be used to locate and also to describe alternate pages where there are multiple versions of a page which have been developed, especially where the alternate pages are optimized for individuals with different disabilities. The user can use the metadata both to locate the alternate versions and to identify characteristics of the versions, so that they can find the one that best meets their needs.
> 
> In addition to being used for whole pages (as in #1 and #2 above), metadata can be used to describe alternate versions of subcomponents of a page. Again, the metadata can be used to find alternate versions of a Web page component as well as to get descriptions of the alternate versions ( if there are several) in order to determine which one would best meet the user's needs.
> 
> Metadata Resources
> 
> Metadata descriptions often provide values from defined, agreed vocabularies such as the resource's subject matter or its date of publication, and are machine readable - software that understands the metadata scheme in use can do useful tasks not feasible otherwise. Typically, an object having metadata may have one or more such metadata descriptions.
> 
> Well-known specifications (schemas) for metadata include:
> 
> - Metadata Encoding and Transmission Standard (METS) scheme
> - Dublin Core Metadata Initiative (DCMI) terms for cross-disciplinary resources
> - IEEE Standards
> 
> There are some tools available to provide resource descriptions, or they can be provided manually. The more easily the metadata can be created and collected at point of creation of a resource or at point of publication, the more efficient the process and the more likely it is to take place.
> 
> Some examples include:
> 
> - DC-dot
> 
> Accessibility metadata implementations include:
> 
> - The Inclusive Learning Exchange (TILE)
