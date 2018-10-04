> fixme: the examples, recheck them, see PartFromStructureTest, check and correct _name, _valuetype etc. in or not in the examples)

## PartFromStructure

This is designed to be useful when you know ("in your head") the content of a Part, you just need to write it done so that it appears as a `Part`

This example creates a Part with name "my_address" that whose value is an object with name values 
"street_address"="123 My St.", "city"="MyTown",   "state"="AL",  "priority"=1.
```
import PartFromStructure.object;
...

Part addressPart = new PartFromStructure("my_address").from(
        
                        object("street_address", "123 My St.",
                                "city", "MyTown",
                                "state", "AL",
                                "priority", 1
                        )
             
);
```
The values can be any Java expression.
```
Part birthday = new PartFromStructure("birthday").from(
        
                        object("day", 11,
                                "month", "September",
                                "year", "2001"
                        )
             
);
```
You can create arrays using `array()`. 
You can include a `Part` in a object by using a name of `null` (see 'birthday', below). 
You can include a `Part` n an array (see 'addressPart', below) 
```
import PartFromStructure.array;
...
Part personPart = new PartFromStructure("person").from(
        object(
                "full_name","John Smith",
                "male", true,
                "favorite_numbers", array(42,911),
                "favorite_things", array(42, "Hitchhiker's guide to the Galaxy"),
                null , birthday,
                "addresses", array(addressPart, object("street","321 Work Place","city","Workton"))

        )
);
```
Here's a complex example
```
Part part1 = new PartFromStructure("it").from(
        object("type", "object",
                "properties",
                object("first_name", "dave\npullin",
                        "numbers", array("1", 2, 42, 3.14159, object("this", "is that"))),
                "last_name", object("type", "string"),
                "birthday", object("type", "string", "format", "date-time","comment","he said \"great\""),
                "empty", object(),
                "zero", array(),
                "nullvalued",null,
                "trueValued",true,
                "falseValued",false,
                "bignumber",12345678876543210l,
                "bigfloat",12345678876543210.1234,
                
                "address",
                object("type", "object",
                        "properties",
                        object("street_address", object("type", "string"),
                                "city", object("type", "string"),
                                "state", object("type", "string"),
                                null, new ValuePart("country", "USA") // long winded way of saying "country", "USA"
                        )
                )
        )
);
```
...

You may notice that this structure is essentially JSON, with "{" replaced by "object(", "[" replaced by "array(", "}" and "]" replaced by ")", and ":" replaced by ",". if you write `System.out.println(JSON.stringify(personPart)); you get
```
{
  "_name": "person",
  "full_name": "John Smith",
  "male": true,
  "favorite_numbers": [
    42,
    911
  ],
  "favorite_things": [
    42,
    "Hitchhiker's guide to the Galaxy"
  ],
  "birthday": {
    "day": 11,
    "month": "September",
    "year": "2001"
  },
  "addresses": [
    {
      "street_address": "123 My St.",
      "city": "MyTown",
      "state": "AL",
      "priority": 1
    },
    {
      "street": "321 Work Place",
      "city": "Workton"
    }
  ]
}
```
And if you wrote `Part PersonPart = JSON.parse(json_string);` where `String json_string` equals the above String, then you will get the same `Part` as created above.
(`PartFromStructure` avoids the runtime overhead of parsing the string.)



































































***
[Prev: Writing-a-Mutable-Part](Writing-a-Mutable-Part) \| Writing-a-Part-From-Scratch \| [Next: Writing-a-Part](Writing-a-Part)  
Referenced by  [Contents](Contents) | [index](index) | [Writing-a-Mutable-Part](Writing-a-Mutable-Part) | [Writing-a-Part](Writing-a-Part)  


Edit message

Write a small message here explaining this change. (Optional)
© 2018 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About
Press h to open a hovercard with more details.
















***
[Prev: Writing-a-Mutable-Part](Writing-a-Mutable-Part) \| Writing-a-Part-From-Scratch \| [Next: Writing-a-Part](Writing-a-Part)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [Writing-a-Mutable-Part](Writing-a-Mutable-Part) | [Writing-a-Part](Writing-a-Part)  

