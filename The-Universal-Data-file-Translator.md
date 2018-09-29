
There is no such thing as a universal translator. 
If I claimed that Apps For Work and the Part Interface perform such magic, technical people would rightly call BS.

What our solution does is breakdown the problem into parts that are individual practical to do, and individual valuable to do, and compound into a reasonable, pragmatic, solution to the total problem.

There is also a short-cut. The short-cut is attractive - in that it is short (smaller initial investment), but it is also a dead end (lower later returns). The returns on the short are linear with the investment; the returns on the A4W solution are exponential with the investment.

The Apps For Work solution is a multi-lateral translator. 
The short cut is a bi-lateral translator. Suppose, for example, that there are 6 data file formats, L, G, H, B, M, and X for containing substantially the same information -  sewn product specification for example. A bilateral translator would be a translator from one of them, say G, to another, say H. Note that this is different from a translator from H to G, and that there are 60 bi-lateral translators, for these 6 formats. If you need only only of these 60 translators it is definitely cheaper to create in unique bi-lateral translator, than it is to do anything to solve the full problem.

The ASTM DXF file is a example of an attempt solve the general problem without 60 bi-lateral translations, that dates back several decades. This multi-lateral solution requires 12 translators for the example scenario, as does the Apps For Work solution.

This is from [https://www.astm.org/Standards/D6673.htm](https://www.astm.org/Standards/D6673.htm), the Standards source:

> Significance and Use

> This standard practice is designed to facilitate two-dimensional, sewn pattern piece data exchange between CAD systems at the level of pattern design. It also facilitates grade rule table data exchange for sewn products in the apparel industry. It uses the DXF file format for pattern piece data exchange and a specially formatted ASCII file format for grade rule tables. It is limited to the transfer of pattern pieces within a style and the associated pattern piece and style information. It does not support the transfer of numerical cutter instructions; plotter instructions, complete marker-laying or spreading information, or product data specification information.

> 1. Scope

> 1.1 This standard is designed to facilitate communication between CAD/CAM systems that represent two-dimensional flat pattern pieces. This standard also provides conventions for representing related information such as grade rule tables. This standard is not intended to represent the relationships between pattern pieces or the correspondence between 2D or 3D sewn product pattern piece geometries.

> 1.2 The file format for the pattern data exchange file defined by this standard (Practice D6673) complies with the Drawing Interchange File (DXF) format. Autodesk, Inc. developed the DXF format for transferring data between their AutoCAD(r) product and other software applications. This standard documents the manner in which pattern data should be represented within the DXF format. Users of this standard should have Autodesk, Inc.'s documentation on Drawing Interchange Files, found in the AutoCAD Reference Manual, in order to assure compatibility to all DXF format specifications. The AutoCAD Version 13 DXF specification is to be used. The file format for the grade rule table exchange file is an ASCII text file.


The paragraphs speak eloquently to why this should be considered an anachronism, not only in details, but also in the general principle of a "standard data file". 
> fixme

1. The Computer Science information representation as advanced greatly since DXF was originally introduced in December 1982 as part of AutoCAD 1.0. In particular the million fold improvement in price-performance of memory and storage has afforded the luxury of a more self-descriptive syntax, which makes extensibility much easier. And there is no need of a specialist syntax; JSON or XML is good enough.

2. There's no way a dxf file is "a digital product specification". The limitations are spelt out in the description above. Those things is expressly says it does not do, need to be done. While the information contained in DXF file is part of information required, it is a disconnected from the other information. Construction information is the most obvious missing data. But in general it needs to be extensible for content not concieved of at the time of its definition, including those not conceived of now.

3. But the condemning factor is that it _is_ a file format. Consider how the web works in practice. Servers send files, in the HTML format, to browsers. Currently the leading edge is HTML5 - although the numbering system is quirky and includes, for example, quirk-mode HTML. Servers and browsers are engaged in  a literally non-stop evolution. Nobody says "Stop the Internet; everyone must upgrade to the next level of HTML". Servers have to deal with browsers that are behind or ahead in their support and browsers have to deal with servers that are behind or ahead of them.

Sometimes the answer is that "It wont work" ... crank up a copy of Netscape, if you can find one, and point it at the latest SPA Website. It wont work. Sometimes it will degrade gracefully, but most often, if the gulf isn't too wide, it will be do a decent job of operating acceptably correctly.

Invariably this is because some _programming_ has been inserted in the flow - either on the server-side or the browser side - to handle the differences. Packages such as jQuery are there so that javascript programmers don't have to worry about browser differences. If you look a the source of most leading edge HTML pages they do little more than name the Javascript program should be run that will determine what the page looks like and how it behaves.

I suspect if we re-architected the web with today's knowledge, a webpage would simply be the name of a (javascript) program that is to be downloaded and executed.

Programs solve problems. If there is a problem, we can people it or we can programs fix it. Which is better? It the system is designed to allow programs to fix, then it can also allow people to intervene, if called for, but if we design a system that requires people to intervene, we can't automate it.

> example:  If a light is controlled by a program over TCP/IP (the IoT light), I can put a picture of a switch on your phone so you can control it "manually". I can even put an (IoT) switch on the wall to control the light, just like its a old-fashion switch. But if you have a light switch that requires a human hand to operate it, it's always going to require a human hand.

If a replacement for the DXF file format were invented, perhaps addressing the limitations listed in its description, programs would have to be written and inserted into the flow, to solve the problems created my the new version.

A4W reverses this. It is built on the principle that programs solve problems, that programs are the creators of recipients of data, and that data file formats can be few or many, and are a matter of convenience for programs if and when they need them, but are a distraction - a detour - that should not be force upon the programs. 

As described [here](Canonicalization-of-Data#syntax) programs don't work with data files. They work work with programming objects.
> fixme 



