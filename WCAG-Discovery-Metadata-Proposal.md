The proposal to add discovery metadata to WCAG breaks down along the following three lines

## 1. Add optional reporting requirement

The following new bullet will be added to the list of optional reporting requirements in the [Conformance Claims section](https://www.w3.org/TR/WCAG20/#conformance-claims):

> A list of specific accessibility characteristics of the content, provided in machine-readable metadata.

## 2. Explain discovery metadata in understanding document

Add the following new second paragraph to [Use of metadata to report conformance claims](https://www.w3.org/TR/UNDERSTANDING-WCAG20/conformance.html#uc-meta-claims-head):

> Schema.org provides one such option for including discovery metadata within a Web page. A set of descriptive accessibility properties is available under the [CreativeWork type](http://schema.org/CreativeWork) which, among other uses, provides the ability to include a summary of the overall accessibility of the page (e.g., the WCAG conformance claim), describe the accessible features of the content (e.g., availability of alternative text, extended descriptions and captions), and alert users to potential hazards (e.g., flashing). This information can be embedded in the page using any of RDFa, JSON and microdata. More information about these properties and their expected values is also available on the [Web Schemas wiki](https://www.w3.org/wiki/WebSchemas/Accessibility).

Add the following example of a claim enhanced with schema.org metadata:

```
<div typeof="WebPage" vocab="http://schema.org/">
    <p property="accessibilitySummary">On 23 March 2009, all content available on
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
    <p>This page includes both <span property="accessMode" content="textual">text</span>
       and <span property="accessMode" content="visual">images</span>.
       <span property="accessibilityFeature" content="alternativeText">Alternative 
       text</span> is included for all image content and <span 
         property="accessibilityFeature" content="longDescription">long 
         descriptions</span> are also provided for images that require more 
       than simple alternate text. All content is available in text, which 
       can be accessed by assistive technology.</p>
</div>
```

## 3. Add schema.org to vocabulary list

Change the second list item in [Appendix C](https://www.w3.org/TR/UNDERSTANDING-WCAG20/conformance.html#uc-conformance-requirements-head) to the following:

> Metadata can be used to locate and also to describe pages. When there are multiple versions of a page, metadata can help describe how pages are optimized for individuals with different disabilities. The user can use the metadata to locate accessible content and identify specific characteristics about the content that best meets their needs.

Also, add schema.org to the list of metadata vocabularies in the resources section.