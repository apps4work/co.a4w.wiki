

The purpose of a A4W Manager is to permit many A4W's to inter-operate in a server. (Actually "in the internet"?).

An A4W Manager shows a human (via a browser) many A4W's and permits the user to operate on them, with actions including:

1. Install an A4W. (i.e. get it from somewhere and make it appear to be "here")
2. Choose an A4W. and, may be "Open it". ie. get it to show itself, and do whatever it does for a user.
3. Choose more than one A4W and make a relationship between them. The simple case being "choose _this_ (function) A4W and apply it to _that_ (data) A4W".

The way that the A4W Manager shows that choices of A4Ws and the way that it permits the human to manipulate the A4W's (eg. point and click, drag and drop, cut and paste, hand gestures, voice control, line commands, scripting, etc) is entirely up to the particular A4W implementation.

An A4W Manager is a specialized form of A4W Function.
The implementation of an A4W Manager is an A4W that contains a Part that is a specialized Part Function. That is to say it is that function that this particular Part has that makes it special; there is nothing special about how it is made into an A4W or used as an A4W. [fixme. the exception is the first manager which has to be bootstrapped in the creation process.] Therefore an A4W manager might be acquired, installed and opened just like any other A4W. Since this typically involves using an A4W Manager, there is the "bootstrap" exception. The first A4W manager on a server must be installed without an A4W manager, so the Web Application Server's WAR deployment mechanism must be used. This gives the Server owner control of the system; for example by deploying an A4W Manager that does or does not permit the installation of 'user' A4W Managers.
























































































***
[Prev: Technical-details-for-A4W-registration](Technical-details-for-A4W-registration) \| A4W-Managers \| [Next: co-a4w-create-A4wCreator](co-a4w-create-A4wCreator)  
Referenced by  [_book](_book) | [Chapter-x-Apps-For-Work](Chapter-x-Apps-For-Work) | [Contents](Contents) | [FAQs-Big-Picture](FAQs-Big-Picture) | [Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work) | [index](index) | [OPM-Ingestion-Process](OPM-Ingestion-Process) | [Technical-details-for-A4W-registration](Technical-details-for-A4W-registration) | [The-Digital-Product](The-Digital-Product) | [The-Production-Process-diagram](The-Production-Process-diagram)  

