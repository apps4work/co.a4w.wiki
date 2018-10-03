<div>

JavaScript is disabled on your browser.

</div>

::: {.topNav}
[]{#navbar.top}

::: {.skipNav}
[Skip navigation links](#skip.navbar.top "Skip navigation links")
:::

[]{#navbar.top.firstrow}

-   [Overview](../../../overview-summary.html)
-   [Package](package-summary.html)
-   Class
-   [Use](class-use/Part.html)
-   [Tree](package-tree.html)
-   [Deprecated](../../../deprecated-list.html)
-   [Index](../../../index-files/index-1.html)
-   [Help](../../../help-doc.html)
:::

::: {.subNav}
-   [[Prev Class]{.typeNameLink}](../../../co/a4w/api/ImmutablePartException.html "class in co.a4w.api")
-   [[Next Class]{.typeNameLink}](../../../co/a4w/api/PartException.html "class in co.a4w.api")

<!-- -->

-   [Frames](../../../index.html?co/a4w/api/Part.html)
-   [No Frames](Part.html)

<!-- -->

-   [All Classes](../../../allclasses-noframe.html)

<div>

</div>

<div>

-   Summary: 
-   Nested \| 
-   [Field](#field.summary) \| 
-   Constr \| 
-   [Method](#method.summary)

<!-- -->

-   Detail: 
-   [Field](#field.detail) \| 
-   Constr \| 
-   [Method](#method.detail)

</div>

[]{#skip.navbar.top}
:::

::: {.header}
::: {.subTitle}
co.a4w.api
:::

Interface Part {#interface-part .title title="Interface Part"}
--------------
:::

::: {.contentContainer}
::: {.description}
-   

    All Superinterfaces:
    :   java.io.Serializable

    <!-- -->

    All Known Subinterfaces:
    :   [PartFunction](../../../co/a4w/api/PartFunction.html "interface in co.a4w.api"),
        [PartLibrary](../../../co/a4w/api/PartLibrary.html "interface in co.a4w.api"),
        [ValueType](../../../co/a4w/api/ValueType.html "interface in co.a4w.api")\<T\>

    <!-- -->

    All Known Implementing Classes:
    :   [AbstractPart](../../../co/a4w/parts/AbstractPart.html "class in co.a4w.parts"),
        [AbstractPartObject](../../../co/a4w/parts/AbstractPartObject.html "class in co.a4w.parts"),
        [AbstractPropertyType](../../../co/a4w/types/AbstractPropertyType.html "class in co.a4w.types"),
        [Apart](../../../co/a4w/parts/Apart.html "class in co.a4w.parts"),
        [BaseType](../../../co/a4w/types/BaseType.html "class in co.a4w.types"),
        [BasicConstCollectionPart](../../../co/a4w/wrappers/BasicConstCollectionPart.html "class in co.a4w.wrappers"),
        [BytesPart](../../../co/a4w/parts/BytesPart.html "class in co.a4w.parts"),
        [ClassType](../../../co/a4w/types/ClassType.html "class in co.a4w.types"),
        [CombinedPiece](../../../co/a4w/wrappers/CombinedPiece.html "class in co.a4w.wrappers"),
        [EmptyType](../../../co/a4w/types/EmptyType.html "class in co.a4w.types"),
        [Fpart](../../../co/a4w/parts/Fpart.html "class in co.a4w.parts"),
        [FunctionType](../../../co/a4w/types/FunctionType.html "class in co.a4w.types"),
        [ImmutablePart](../../../co/a4w/parts/ImmutablePart.html "class in co.a4w.parts"),
        [ImmutablePartMap](../../../co/a4w/parts/advanced/ImmutablePartMap.html "class in co.a4w.parts.advanced"),
        [LazyPart](../../../co/a4w/parts/LazyPart.html "class in co.a4w.parts"),
        [Lpart](../../../co/a4w/parts/Lpart.html "class in co.a4w.parts"),
        [MutablePartWrapper](../../../co/a4w/wrappers/MutablePartWrapper.html "class in co.a4w.wrappers"),
        [NullPart](../../../co/a4w/parts/NullPart.html "class in co.a4w.parts"),
        [Opart](../../../co/a4w/parts/Opart.html "class in co.a4w.parts"),
        [ParametrizedType](../../../co/a4w/types/ParametrizedType.html "class in co.a4w.types"),
        [PartFixer](../../../co/a4w/wrappers/PartFixer.html "class in co.a4w.wrappers"),
        [PartFromFolder](../../../co/a4w/parts/PartFromFolder.html "class in co.a4w.parts"),
        [PartFromStream](../../../co/a4w/parts/PartFromStream.html "class in co.a4w.parts"),
        [PartListType](../../../co/a4w/types/PartListType.html "class in co.a4w.types"),
        [PartObjectType](../../../co/a4w/types/PartObjectType.html "class in co.a4w.types"),
        [PartType](../../../co/a4w/types/PartType.html "class in co.a4w.types"),
        [PartWrapper](../../../co/a4w/wrappers/PartWrapper.html "class in co.a4w.wrappers"),
        [StyleWrapper](../../../co/a4w/wrappers/StyleWrapper.html "class in co.a4w.wrappers"),
        [TextPart](../../../co/a4w/parts/TextPart.html "class in co.a4w.parts"),
        [TextPart.TextPartType](../../../co/a4w/parts/TextPart.TextPartType.html "class in co.a4w.parts"),
        [Tpart](../../../co/a4w/parts/Tpart.html "class in co.a4w.parts"),
        [TransparentWrapper](../../../co/a4w/wrappers/TransparentWrapper.html "class in co.a4w.wrappers"),
        [Upart](../../../co/a4w/parts/Upart.html "class in co.a4w.parts"),
        [ValuePart](../../../co/a4w/parts/ValuePart.html "class in co.a4w.parts"),
        [ValueTypeType](../../../co/a4w/types/ValueTypeType.html "class in co.a4w.types"),
        [WildcardValueType](../../../co/a4w/types/WildcardValueType.html "class in co.a4w.types"),
        [WrappedPartType](../../../co/a4w/types/WrappedPartType.html "class in co.a4w.types")

    ------------------------------------------------------------------------

    \

        public interface Part
        extends java.io.Serializable

    ::: {.block}
    This is the necessary and sufficient interface to make an Object be
    a Part.You should not write dependencies on any Part supporting any
    interface except this interface. Following this rule enables you to
    accept any Part.
         A Part is fundamentally a connection between a name and a typed value.

         in pseudo BNF (because this isn't a syntax)

         part := name valueType value

         value := primitive | smartPrimitive | part | array | map

         array := value ...

         map := part ...

         The 'valueType' is an Object that tells the client about the value and to
         which many operations on the value can be delegated.

         'primitive' := String | Number | boolean | null (The JSON primitives)

         A Number can be represented as more specific Java primitives. (Integer Double
         ...)

         'smartPrimitive' is any Object that someone has provided a valueType
         implementation to support. The enables a complex object to be treated as the
         java Object -- without decomposing into name/value pairs -- when the client
         and the part recognize the same valueType. But also for it to be decomposed
         into name/value pairs, without loss of information, when circumstances
         require it, and possibly be re-instantiated as the smartPrimitive java object
         later.

         'part' as a value, makes the 'part' a potentially infinite hierarchy.

         array permits multiple values for the same name (An array with 0 and 1 value
         are also permitted)
         

    The default methods delegate to the corresponding method of the
    Part\'s ValueType. There is no default for name(), value() and
    valueType() as these are the core methods that must be implemented
    by the Part.
    :::
:::

::: {.summary}
-   -   []{#field.summary}

        ### Field Summary

          Modifier and Type           Field and Description
          --------------------------- ------------------------------
          `static java.lang.String`   `PART_ATTRIBUTION_PROPERTY` 
          `static long`               `serialVersionUID` 
          `static java.lang.String`   `WRAPPED_PART_PROPERTY` 

          : Fields[ ]{.tabEnd}

    <!-- -->

    -   []{#method.summary}

        ### Method Summary

        +-----------------------------------+-----------------------------------+
        | Modifier and Type                 | Method and Description            |
        +===================================+===================================+
        | `default void`                    | `append(Part property)`           |
        |                                   | ::: {.block}                      |
        |                                   | Appends a property Part to this   |
        |                                   | part.                             |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `has(java.lang.String property)`  |
        |                                   | ::: {.block}                      |
        |                                   | Is a property with the given name |
        |                                   | defined in this part?             |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `isEmpty()`                       |
        |                                   | ::: {.block}                      |
        |                                   | Is this part empty?               |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `isIterable()`                    |
        |                                   | ::: {.block}                      |
        |                                   | Is it possible to iterate over    |
        |                                   | this part?                        |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `isMany()`                        |
        |                                   | ::: {.block}                      |
        |                                   | Return true if you have to (and   |
        |                                   | can) deal with the part as        |
        |                                   | iterable.                         |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `isMutablePart()`                 |
        |                                   | ::: {.block}                      |
        |                                   | Is this part mutable? (which      |
        |                                   | means does it allow its value to  |
        |                                   | be changed to a different value.) |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `isPrimitive()`                   |
        +-----------------------------------+-----------------------------------+
        | `java.lang.String`                | `name()`                          |
        +-----------------------------------+-----------------------------------+
        | `default Part`                    | `part(java.lang.String property)` |
        |                                   | ::: {.block}                      |
        |                                   | Get a Part that is a property of  |
        |                                   | this part with the referenced     |
        |                                   | name                              |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default java.lang.Iterable<Part> | `parts()`                         |
        | `                                 | ::: {.block}                      |
        |                                   | Returns an Iterable over the      |
        |                                   | properties (subparts) of this     |
        |                                   | Part, which will iterate zero     |
        |                                   | times if there are no subparts.   |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `remove(Part property)`           |
        |                                   | ::: {.block}                      |
        |                                   | Removes a property Part from this |
        |                                   | part if there is an existing      |
        |                                   | property equals to this.The       |
        |                                   | implementing Part might not       |
        |                                   | permit removal.                   |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default boolean`                 | `remove(java.lang.String property |
        |                                   | Name)`                            |
        |                                   | ::: {.block}                      |
        |                                   | Removes a property Part from this |
        |                                   | part if there is an existing      |
        |                                   | property with this name.          |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default void`                    | `set(Part property)`              |
        |                                   | ::: {.block}                      |
        |                                   | Set a property of this part.      |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default <T> void`                | `set(ValueType<T> valueType,    T |
        |                                   |  value)`                          |
        |                                   | ::: {.block}                      |
        |                                   | change the value associated with  |
        |                                   | this name                         |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `java.lang.Object`                | `value()`                         |
        |                                   | ::: {.block}                      |
        |                                   | Return the value for the part     |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `default <T> T`                   | `value(ValueType<T> valueType)`   |
        |                                   | ::: {.block}                      |
        |                                   | Get the part\'s value.            |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+
        | `ValueType`                       | `valueType()`                     |
        |                                   | ::: {.block}                      |
        |                                   | Returns the valueType Object that |
        |                                   | represents the current ValueType  |
        |                                   | of the current value of the Part  |
        |                                   | :::                               |
        +-----------------------------------+-----------------------------------+

        : [All Methods[ ]{.tabEnd}]{#t0 .activeTableTab}[[Instance
        Methods](javascript:show(2);)[ ]{.tabEnd}]{#t2
        .tableTab}[[Abstract
        Methods](javascript:show(4);)[ ]{.tabEnd}]{#t3
        .tableTab}[[Default
        Methods](javascript:show(16);)[ ]{.tabEnd}]{#t5 .tableTab}
:::

::: {.details}
-   -   []{#field.detail}

        ### Field Detail

        []{#serialVersionUID}

        -   #### serialVersionUID

                static final long serialVersionUID

            [See Also:]{.seeLabel}
            :   [Constant Field
                Values](../../../constant-values.html#co.a4w.api.Part.serialVersionUID)

        []{#WRAPPED_PART_PROPERTY}

        -   #### WRAPPED\_PART\_PROPERTY

                static final java.lang.String WRAPPED_PART_PROPERTY

            [See Also:]{.seeLabel}
            :   [Constant Field
                Values](../../../constant-values.html#co.a4w.api.Part.WRAPPED_PART_PROPERTY)

        []{#PART_ATTRIBUTION_PROPERTY}

        -   #### PART\_ATTRIBUTION\_PROPERTY

                static final java.lang.String PART_ATTRIBUTION_PROPERTY

            [See Also:]{.seeLabel}
            :   [Constant Field
                Values](../../../constant-values.html#co.a4w.api.Part.PART_ATTRIBUTION_PROPERTY)

    <!-- -->

    -   []{#method.detail}

        ### Method Detail

        []{#name--}

        -   #### name

                java.lang.String name()

            [Returns:]{.returnLabel}
            :   the name of the Part

        []{#valueType--}

        -   #### valueType

                ValueType valueType()

            ::: {.block}
            Returns the valueType Object that represents the current
            ValueType of the current value of the Part
            :::

            [Returns:]{.returnLabel}
            :   the valueType Object that represents the current
                ValueType of the current value of the Part

        []{#value--}

        -   #### value

                java.lang.Object value()

            ::: {.block}
            Return the value for the part
            :::

            [Returns:]{.returnLabel}
            :   the value for the part as Object

        []{#value-co.a4w.api.ValueType-}

        -   #### value

                default <T> T value(ValueType<T> valueType)

            ::: {.block}
            Get the part\'s value. if you ask for a valueType that does
            not match the Part\'s valueType the Part\'s value may be
            coerced into the Type that requested or may result in a
            ClassCast Exception or may return null
            :::

            [Type Parameters:]{.paramLabel}

            `T` -

            [Parameters:]{.paramLabel}

            `valueType` -

            [Returns:]{.returnLabel}

        []{#has-java.lang.String-}

        -   #### has

                default boolean has(java.lang.String property)

            ::: {.block}
            Is a property with the given name defined in this part?
            :::

            [Parameters:]{.paramLabel}
            :   `property` - The name of the property

            [Returns:]{.returnLabel}
            :   `true`: there is a part with the given name\
                `false`: there is no part with the given name

        []{#part-java.lang.String-}

        -   #### part

                default Part part(java.lang.String property)

            ::: {.block}
            Get a Part that is a property of this part with the
            referenced name
            :::

            [Parameters:]{.paramLabel}
            :   `property` - The name of the Property

            [Returns:]{.returnLabel}
            :   a part - possibly an empty part which may be added to
                the Part Object or will cause an ImmutablePart
                exception. If you dont want dont call it if
                has(property)==false

        []{#parts--}

        -   #### parts

                default java.lang.Iterable<Part> parts()

            ::: {.block}
            Returns an Iterable over the properties (subparts) of this
            Part, which will iterate zero times if there are no
            subparts.
            :::

            [Returns:]{.returnLabel}
            :   an Iterable over the properties (subparts) of this Part

        []{#set-co.a4w.api.ValueType-java.lang.Object-}
        []{#set-co.a4w.api.ValueType-T-}

        -   #### set

                default <T> void set(ValueType<T> valueType,
                                     T value)

            ::: {.block}
            change the value associated with this name
            :::

            [Type Parameters:]{.paramLabel}
            :   `T` -

            [Parameters:]{.paramLabel}
            :   `valueType` - the value of valueType
            :   `value` - the value of value

        []{#set-co.a4w.api.Part-}

        -   #### set

                default void set(Part property)

            ::: {.block}
            Set a property of this part. If there is an existing
            property with this property\'s name (with one or many
            values) all of the values are replaced with this part.
            :::

            [Parameters:]{.paramLabel}
            :   `property` - part to set

            [Throws:]{.throwsLabel}
            :   `ImmutablePartException` - if this part map is immutable

        []{#append-co.a4w.api.Part-}

        -   #### append

                default void append(Part property)

            ::: {.block}
            Appends a property Part to this part. If there is an
            existing property with the same name the property becomes
            multi-valued (isMany==true) The implementing Part might not
            permit changes or additions. Part should not do the append
            or change is it has isMutablePart()=false
            :::

            [Parameters:]{.paramLabel}
            :   `property` - part to append

            [Throws:]{.throwsLabel}
            :   `PartException` - if this part cannot accept the child
                part, eg because it is immutable

        []{#remove-java.lang.String-}

        -   #### remove

                default boolean remove(java.lang.String propertyName)

            ::: {.block}
            Removes a property Part from this part if there is an
            existing property with this name. The implementing Part
            might not permit removal. Part should not do the remove if
            has isMutablePart()=false
            :::

            [Parameters:]{.paramLabel}
            :   `propertyName` -

            [Returns:]{.returnLabel}\
            [Throws:]{.throwsLabel}
            :   `PartException` - if this part cannot remove the child
                part, eg because it is immutable

        []{#remove-co.a4w.api.Part-}

        -   #### remove

                default boolean remove(Part property)

            ::: {.block}
            Removes a property Part from this part if there is an
            existing property equals to this.The implementing Part might
            not permit removal. Part should not do the remove if has
            isMutablePart()=false
            :::

            [Parameters:]{.paramLabel}
            :   `property` - part to remove

            [Returns:]{.returnLabel}\
            [Throws:]{.throwsLabel}
            :   `PartException` - if this part cannot remove the child
                part, eg because it is immutable

        []{#isEmpty--}

        -   #### isEmpty

                default boolean isEmpty()

            ::: {.block}
            Is this part empty?
            :::

            [Returns:]{.returnLabel}
            :   `true` if this Part does not contain any subparts or a
                non null value. `false` if this Part contains subparts
                or a non null value.

        []{#isPrimitive--}

        -   #### isPrimitive

                default boolean isPrimitive()

            [Returns:]{.returnLabel}
            :   true if this part only has a primitive value and no
                parts(). If false, it is an object but that object is
                also completely described by iterating through the parts

        []{#isIterable--}

        -   #### isIterable

                default boolean isIterable()

            ::: {.block}
            Is it possible to iterate over this part?
            :::

            [Returns:]{.returnLabel}
            :   `true`: this part has sub parts and can be used as an
                iterable\
                `false`: this part does not have sub parts ( part() will
                return an iterable that iterates zero times)

        []{#isMany--}

        -   #### isMany

                default boolean isMany()

            ::: {.block}
            Return true if you have to (and can) deal with the part as
            iterable. Does not exclude the possibility that it has zero
            or one iterations. It promises that the parts returned by
            parts() will have the same name and type as this part.
            :::

            [Returns:]{.returnLabel}
            :   true if you have to (and can) deal with the part as
                iterable.

        []{#isMutablePart--}

        -   #### isMutablePart

                default boolean isMutablePart()

            ::: {.block}
            Is this part mutable? (which means does it allow its value
            to be changed to a different value.)
            :::

            [Returns:]{.returnLabel}
            :   true if at least one action is permitted that changes
                the Part\
                false if all attempts to change the Part will fail
:::
:::

::: {.bottomNav}
[]{#navbar.bottom}

::: {.skipNav}
[Skip navigation links](#skip.navbar.bottom "Skip navigation links")
:::

[]{#navbar.bottom.firstrow}

-   [Overview](../../../overview-summary.html)
-   [Package](package-summary.html)
-   Class
-   [Use](class-use/Part.html)
-   [Tree](package-tree.html)
-   [Deprecated](../../../deprecated-list.html)
-   [Index](../../../index-files/index-1.html)
-   [Help](../../../help-doc.html)
:::

::: {.subNav}
-   [[Prev Class]{.typeNameLink}](../../../co/a4w/api/ImmutablePartException.html "class in co.a4w.api")
-   [[Next Class]{.typeNameLink}](../../../co/a4w/api/PartException.html "class in co.a4w.api")

<!-- -->

-   [Frames](../../../index.html?co/a4w/api/Part.html)
-   [No Frames](Part.html)

<!-- -->

-   [All Classes](../../../allclasses-noframe.html)

<div>

</div>

<div>

-   Summary: 
-   Nested \| 
-   [Field](#field.summary) \| 
-   Constr \| 
-   [Method](#method.summary)

<!-- -->

-   Detail: 
-   [Field](#field.detail) \| 
-   Constr \| 
-   [Method](#method.detail)

</div>

[]{#skip.navbar.bottom}
:::
