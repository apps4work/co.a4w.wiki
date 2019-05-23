### Making your algorithm remote

Making your algorithm execute in your server on behalf of a Part client running in some other computer, you need 
1. a decision on the name of the function as a remote function
2. a port for the function to be served on
2. a Server, with code below:
4. And your must start the server, eg as in the main() method.

```
public static class Server extends RemoteFunctionServer {

        static int port = 0;
        static String name_of_function = ApplyMirroring.class.getCanonicalName(); //anything that's agreed between client and server
         public Server() {
            super(name_of_function, port, ApplyMirroring.class);
        }

        /**
         *
         * @param args
         */
        public static void main(String[] args) {
            new Server().start();
        }

    }
```
To access the server the client needs a stub, which encodes the name and port, and the URL of the host that you are running the function on. This stub is used as the Part Function, instead of the one we created above.
(Fixme: make the remote example use the same cutlines algorithm)
```
public static class Remote extends RemoteFunction {

        static String host = null; // server where function is located
        static int port = 0;
        static String name_of_function = ApplyMirroring.class.getCanonicalName(); //anything thats agreed between client and server

        /**
         *
         */
        public Remote() {
            super(host, port, name_of_function);
        }

        public static Part wrap(Part part) {
            return new Remote().apply(part);
        }
    }
```

