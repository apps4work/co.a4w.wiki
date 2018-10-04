The intended purpose of the `Part` interface, and in particular, Part Wrappers, is that programming will work on Parts whose origin and constitution is opaque. To put it another way, any method invocation on a Part could go wrong in any way that any thing can go wrong.  For example, there is always a possibility that a method invocation will cause I/O and therefore a possibility of an I/O Exception.

Rather than pepper every method with a long list of possible exceptions, or with a blanket "throws Exception", the `Part` exception handling rules are:

1. No method in the `Part Interface` shall have a Checked Exception

2. All Part implementations SHOULD catch any checked exception that might arise within their implementation, and wrap the execution in a `PartException` and throw that. `PartException extends RuntimeException` and therefore is not checked.

3. Any `Part` implementation that detects an exceptional condition SHOULD throw a `PartException` such as `throw new PartException("I cant do that")`, or `throw new PartException(new ArrayIndexOutOfBoundsException())`.

4. Any `Part` or `Part` client can catch `PartException` and extract the underlying cause, and do what it wants to handle the exception. A `Part` implementation might re-throw the Part exception. A `Part` Client might re-throw the underlying Exception.

###Examples
```
 class PartFromDatabase implements Part {
   ...
   public boolean has(String name) {
      try{
           ... // check my database for the requested part name
           return whatever;
      } catch (DatabaseConnectionException e) {
           throw new PartException(e);
      }
   }
  ...
```
A service routine might:
```
   Whatever service_routine(...) {
       try{
           ... // do various work with Parts 
           return whatever;
      } catch (PartException e) {
          throw e.getCause();     
      }
  }
```    
A client might:
```
  public static void main(String[] args) {
       try{
           Whatever w = service_routine(...)
      } catch (DatabaseConnectionException e) {
           System.out.println("cant connect to database");
      }
 }
```

 




















































































***
[Prev: JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface) \| Exception-Handling \| [Next: Extending-Parts](Extending-Parts)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface)  

