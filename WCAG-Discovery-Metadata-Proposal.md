The proposal to add discovery metadata to WCAG breaks down along the following three lines

## 1. Add optional reporting requirement

The following new bullet will be added to the list of optional reporting requirements in the [Conformance Claims section](https://www.w3.org/TR/WCAG20/#conformance-claims):

<blockquote>
"Machine-readable metadata that allows users to discover specific accessible characteristics of the content that might meet their needs."
</blockquote>

## 2. Explain discovery metadata in understanding document

Add the following new second paragraph to [Use of metadata to report conformance claims](https://www.w3.org/TR/UNDERSTANDING-WCAG20/conformance.html#uc-meta-claims-head):

<blockquote>
Schema.org provides one such option for including discovery metadata within a Web page. A set of descriptive accessibility properties is available under the CreativeWork type which, among other uses, provides the ability to include a summary of the overall accessibility of the page (e.g., the WCAG conformance claim), describe the accessible features of the content (e.g., availability of alternative text, extended descriptions and captions), and alert users to potential hazards (e.g., flashing). This information can be embedded in the page using any of RDFa, JSON and microdata. More information about these properties and their expected values is also available on the Web Schemas wiki.
</blockquote>

Add the following example of a claim enhanced with schema.org metadata:

```
<div typeof="schema:WebPage" about="#" prefix="schema: https://schema.org">
    <p property="schema:accessibilitySummary">On 23 March 2009, all content available on
       the server at <a 
         href="http://www.wondercall.example.com">http://www.wondercall.example.com</a>
       conforms to Web Content Accessibility Guidelines 2.0 at <a 
         href="http://www.w3.org/TR/2008/REC-WCAG20-20081211/"
         >http://www.w3.org/TR/2008/REC-WCAG20-20081211/</a>.
       Single-A conformance.</p>
    <ul>
        <li>The technology that this content "<strong>relies upon/strong>" is: 
            HTML 4.01.<li>
        <li>The technologies that this content "<strong>uses but does not rely 
            upon</strong>" are: CSS2, and gif.</li>
        <li>This content was tested using the following user agents and assistive 
            technologies: Firefox 1.5 on Windows Vista with Screenreader X 4.0, 
            Firefox 1.5 on Windows XP SP 2 with Screenreader X 3.5, IE 6.0 on Windows 
            2000 SP4 with Screenreader Y 5.0, IE 6.0 on Windows 2000 SP4 with
            Screenreader Z 2.0, and Firefox 1.5 on Windows XP SP2 with Screenreader
            X 4.0, Safari 2.0 with OS X 10.4.</li>
    </ul>
    <p>This page includes both <span property="schema:accessMode">visual</span> 
       and <span property="schema:accessMode">textual</span> content. As both
       <span property="schema:accessibilityFeature"
         content="alternativeText">alternative text</span> and <span 
         property="accessibilityFeature" content="longDescription">extended 
         descriptions</span> are included for all image content, the page is 
       sufficient for reading in purely textual form.</p>
</div>
```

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
