# Best Practices for Authoring MathML

## Introduction
MathML has been around for many years, but the support for MathML in user agents was sub-optimal. On the other hand reading Math is essential for students with disabilities who want to grow in field of science, technology, engineering and mathematics. Therefore the objective of the working group was to come up with potential best practices for MathML and evaluate the user experience in different combination of EPUB reading systems, operating systems, browsers and assistive technologies, and then figure out the recommendations for the publishers. The working group came up with 15 different techniques and tested them with 25 reading environments. Some of these techniques were quite successful on browsers, but EPUB reading systems override the browser behavior, therefore it was important to test on EPUB reading systems.

It is important to highlight that the reading systems, underlying browsers in reading systems and assistive technologies are making rapid progress for supporting MathML. In next 6 to 12 months we expect revolutionary positive change in MathML reading experience. Therefore it is very much possible that the recommendations of this report become out of date very soon. Due to this reason we would like to provide interim recommendations at this time. The readers of this report should consider the recommendations as temporary or interim, the reading environments will be tested again after some months for providing concrete recommendations.

## Evaluation Process

The following techniques were developed for testing:
* PNG image with alttext is supported: Very basic test to have an image showing MathML along with img alttext with description of Math equation.
* Javascript workaround for image+alttext along with hidden MathML: By default an image of Math equation with equivalent alttext is shown, if java script is enabled then it places visually hidden MathML for assistive technology and removes the alttext of image to prevent duplicated reading., 
* Image+alttext along with hidden MathML (no java script: The same as above test, but java script is not used, assistive technology will come across both hidden MathML as well as image alttext.
* HTML details based tests.
* image and alttext in annotation XML 
* aria-label: MathML using m:namespacing:
* MathML using the role=math:
* Read aloud feature reads alttext in MathML: 

Different configurations of reading environments were tested. Different combinations of the following reading systems, operating systems, browsers and assistive technologies were used:
* Reading systems: Vital Source bookshelf online, Vital Source bookshelf desktop, Redshelf, Thorium desktop, 
* Operating systems: Windows 10, Mac 10, iOS and Android.
* Browsers: Chrome, Firefox, Edge.
* Assistive technologies: JAWS, NVDA, Voiceover, Talkback.

## Future Prospects

With the efforts of Math refresh CG in W3C, Chrome has implemented MathML, which is now available in the test builds. It is expected that it will start shipping in Chrome releases within 6 to 12 months. Microsoft Edge is also based on Chrome, this means that Edge would start supporting MathML almost simultaneously.

The two main players in U.S. higher education, Vital Source and Redshelf have committed to improve MathML support in their reading systems in time frame of 3 to 6 months.

## Analysis and Recommendations

Based on test results and future prospects, the following techniques are recommended as interim solution.

Native MathML:

.. need to describe it ..

HTML Details based technique:

.. need to list limitations and caveats ..

