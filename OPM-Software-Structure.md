> fixme: YES I intend that his level of technical gorp be in the main body of the book.
 
The core of the software that runs the OPM factory manufacturing operation is this:
```
SELECT destination_code
FROM
     [tables that describe the state of the factory]
WHERE barcode=barcode_just_read
 and  [rules-for-what-is-allowed]
ORDER BY
      [a expression for the priority for what is best
            to do next if there is a choice]
LIMIT 1
```

You will notice that the Factory logic is written in SQL, and, apart from a whole bunch of housekeeping, comes down to a single statement.
That statement is executed when a tote passes under the Brain Barcode reader and the barcode is reported to the PLC, which reports it to the server,  "where shall I send this Tote".

The server then has of the order of 1 second to respond with a destination code, that PLC will use to route the tote to a destination position in the factory - typically a sewing machine. 

Our destination codes are simple minded. A destination code of 321 means "take the third exit(3), then take the second exit(2) turning right(1).


But I'm getting ahead of myself.

The factory is run by a Server. (Actually a small server farm for redundancy and backup).
One of the jobs of the Server is to give the humans the illusion that they are running the Factory, but they aren't. The server is running the factory.

The server has Agents all over the factory that are its eyes and its hands. 

All agents are in a poll loop reporting to the Server what has happened (including 'nothing') and asking the Server what to do next (which might be 'nothing').

* Where the agent is acting for the server to control a human, the agent is a Javascript program running in a browser in a SetTimer/Ajax loop reporting to the server. The same is true if it is controlling a projected display.

* Where the agent is acting for the server to control program that has no API but a GUI intended for a human, the agent is a Javascript program running in a browser in a SetTimer/Ajax loop reporting to the server, and handshaking with an AutoHotKey program that controls and observes the GUI.

* Where the agent is acting for the server to control the Allen-Bradley PLC, the agent is a C program running in the server that chats with the PLC using an Allen-Bradley private protocol, and to JNI interface to a Java daemon. 

* Where the agent is acting for the server to control the Zund Cutter, the agent is a Java daemon that chats using HPGL over TCP/IP to the cutter.

In all cases the agents activity is canonicalized to to "this happened; what shall I do now?". We use the power of Java to act as the Traffic cop and to talk to anything it needs.

Therefore the operation of the Server in response to an Agent Poll is

1. Record what happened in it 'state of the factory'
2. Decide what to do next, giiven the now current state of the factory
3. Record the decision of what to do next, into the state of the factory so that appropriate agent will know what to do in due course.
4. Construct the instructions for the agent that asked, for it to do what the server want done next.

All of the four steps are  writing to or reading from the Server's record of the State of The Factory.

The server may, at times, have to be rebooted, or the application software may get restarted, but the physical Factory cannot be re-booted. We don't the luxury of switching it off and switching it on again, even if the power goes down. The pieces of cloth that are in totes, perhaps partially sewn, and totes on the conveyors, will still be in their positions after the power outage, or a server reboot or an application restart. We don't scrap the work-in-progress nor send them all back to their starting positions, un-sewing the seams and joining back the pieces into a whole roll.

Therefore it is obvious that the Server's state of the Factory is maintained in non-volatile storage.

As the SQL statement at the beginning of this section makes clear, the database engine's native functionality is incredibly powerful in executing the operational decisions for the factory, with great flexibility and real-time optimization.

An early version of this software used Java to walk through the processing of an Agent poll. It rapidly become obvious that the Java code was almost exclusively marshalling and unmarshalling of java variables into SQL values. Therefore we move the entire processing into a SQL Procedure, which executes the 4 steps enumerated above. 

And so the entire manufacturing operation software is described by this:

> fixme: draw a picture.

However, this is the process for manufacturing garments. Before we can do that we have [to work out what we should manufacturer](OPM-Ingestion-Process), which is where [Apps For Work](Apps-For-Work) quite literally come into the process.









***
[Prev: Autototes](Autototes) \| OPM-Software-Structure \| [Next: Chapter-6-The-Part-Interface](Chapter-6-The-Part-Interface)  
Referenced by  [Autototes](Autototes) | [Contents](Contents) | [index](index) | [The-Part-Interface](The-Part-Interface) | [Why-Java](Why-Java)  

