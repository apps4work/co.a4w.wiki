
The core of the software that runs the OPM factory manufacturing operation is this:
```
SELECT destination_code
FROM
     [tables that describe the state of the factory]
WHERE barcode=barcode_just_read
 and  [rules-for-what-is-allowed]
ORDER BY
      [a expression for the priority for what is best to do next if there is a choice]
LIMIT 1
```

You will notice that the Factory logic is written in SQL, and, apart from a whole bunch of housekeeping, comes down to a single statement.
That statement is executed when a tote passes under the Brain Barcode reader and the barcode is reported to the PLC, which reports it to the server, "asking where shall I send this Tote".

The server then has of the order of 1 second to respond with a destination code, that PLC will use to route the tote to a destination position in the factory - typically a sewing machine. 

Our destination codes are simple minded. A destination code of 321 means "take the third exit(3), then take the second exit(2) turning right(1).


But I'm getting ahead of myself.

The factory is run by a Server. (Actually a small server farm for redundancy and backup).
One of the jobs over the Server is to give the humans the illusion that they are running the Factory, but they aren't.

The server has Agents all over the factory that are its eyes and its hands. 

All agents are in a poll loop reporting to the Server what has happened (including 'nothing') and asking the Server what to do next (which might be 'nothing').

Where the agent is acting for the server to control a human, the agent is a Javascript program running in a browser in a SetTimer/Ajax loop reporting to the server. The same is true if it is controlling a projected display.

Where the agent is acting for the server to control program that has no API but a GUI intended for a human, the agent is a Javascript program running in a browser in a SetTimer/Ajax loop reporting to the server, and handshaking with an AutoHotKey program that controls and observes the GUI.

Where the agent is acting for the server to control the Allen-Bradley PLC, the agent is a C program running in the server that chats with the PLC using an Allen-Bradley private protocol, and to JNI interface to a Java daemon. 

Where the agent is acting for the server to control the Zund Cutter, the agent is a Java daemon that chats using HPGL over TCP/IP to the cutter.

In all cases the agents activity is canonicalized to to "this happened; what shall I do now?"
> fixme

> describe how the software that runs OPM uses SQL as the main engine to process A4W's (ie Java Parts), and how Java is used as the [traffic cop](Why-Java)








***
[Prev: Autototes](Autototes) \| OPM-Software-Structure \| [Next: Chapter-6-The-Part-Interface](Chapter-6-The-Part-Interface)  
Referenced by  [Autototes](Autototes) | [Contents](Contents) | [index](index) | [The-Part-Interface](The-Part-Interface) | [Why-Java](Why-Java)  

