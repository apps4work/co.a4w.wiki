A `Part` can be remote from the program that uses it, and that includes a [`Function Part`](Function-Parts-and-Apps-For-Work). ie, The data contained in the part can contained in a Server, typically a different computer, rather the consuming Part. The operation operation of the function can be done in a Server, remote from the client.

The following mechanism (Using `com.smarttechpack.remote.` classes `RemotePartServer`, `RemotePart`, `RemoteFunctionServer`, and `RemoteFunction`) uses java's RMI mechanism, while hiding all the RMI details from the Part supplier and the Part client. _Other remoting mechanisms can be written_.

### Making a Part remote
1. Make the Part in a server (say "stp.mycompany.com"), and make it available over the network:
```
        Part part = ...// create the Part

       // fyi this is the name used to access the part remotely
       String name_of_part = part.name(); 

       RemotePartServer remotePartServer = new RemotePartServer(part);
       remotePartServer.start(); // make it available
       ...
       remotePartServer.stop(); // stop it being available
```

2. Use the Part
```
   Part part = new RemotePart("stp.mycompany.com", 0,"name_of_part");
```
The part can then be used as just like any other part.

### Making a Function Part remote
1. Write the Function
```
public class MyFunction implements FunctionPart {
   public static Part apply(Part... parts){ 
      // do something
      return result_part;
   };
}   
```

2. Make it available (say in "stp.mycompany.com") remotely
```
     RemoteFunctionServer  = new RemoteFunctionServer(MyFunction.class);
     remoteFunctionServer.start();// make it available
       ...
     remoteFunctionServer.stop(); // stop it being available
```
3. Make the remote function available in the Client by writing the class that the client uses:
```
public static class MyFunctionRemote implements FunctionPart {      
   public static Part apply(Part... parts) {
      return RemoteFunction.apply("stp.mycompany.com", 0, "MyFunction", parts);
   }
}
```



















































































***
[Prev: Instantiating-a-Part-Using-the-Part-Factory](Instantiating-a-Part-Using-the-Part-Factory) \| Remote-Parts-and-Remote-Functions \| [Next: Types-and-Schemas](Types-and-Schemas)  
Referenced by  [_book](_book) | [Breaking-the-Chain](Breaking-the-Chain) | [Contents](Contents) | [Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work) | [index](index) | [Instantiating-a-Part-Using-the-Part-Factory](Instantiating-a-Part-Using-the-Part-Factory)  

