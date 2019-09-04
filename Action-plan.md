# 1. Stage - model parser
1. Separate EDM classes and parser. Reimplement current parser to use visitor pattern. I propose to extract all static methods from_etree to ODataV2Visitor and rename methods to parse. V2Visitor should follow this name scheme <element>_from_etree. e. g. schema_from_etree. Overload get attribute to raise PyModelException(unsupported tag in _this_ version?) when unimplemented parse is called. This way we can either catch the exception and skip given tag or terminate parser. 


Reimplement class Types to accept visitors on methods from_name and parse_type_name. This way we will be able to separate EDM and OData versions. 

![aaa](https://user-images.githubusercontent.com/6180007/64241913-e298e300-cf04-11e9-9670-9d7bb82dbe1b.png)
![aa](https://user-images.githubusercontent.com/6180007/64241932-ea588780-cf04-11e9-90b6-db93a9ba77d8.png)


This is a UML diagram depicting current classes representing EDM tags:
![UML - EDM](https://user-images.githubusercontent.com/6180007/64103666-062c2400-cd73-11e9-8b28-b210907d4d0c.png)

yet, ValueHelperParameter and AssociationSet are missing. Why? (Same for AssociarionSetRole and so on) And also what does method parse on Identifier(line 156, `value.split('.')`)

Let's create mixin `Visitable` which will generate a [correct call](https://github.com/faif/python-patterns/blob/master/patterns/behavioral/visitor.py) for classes that implements it. 

Also, I suggest moving model.py outside V2 folder and add a new file named ODataV2ParserVisitor. This way, EDM and ODATA parsing will be clearly separated. 


2. Implement V4 parser. Shared parser implementation with V2 can be moved to mixins.
This includes:
* Function, Action and ActionImports
* Alias attribute on all tags
* Include -> which can contain new metadata
* Add support for new types and remove deprecated ones -> see [Types table](https://github.com/mamiksik/python-pyodata/wiki/OData-V4#types-table) I also suggest to include this table in documentation. 
* Notable changes will be done to Associations
* Do not forget about EntityType -> BaseType attribute
* Add navigation property to complex type -> To existing class or create a new one for v4?
* let's not do annotations for now


Stage 2. - service for V4
1. reimplement 