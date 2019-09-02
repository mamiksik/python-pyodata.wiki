# 1. Stage - model parser
1. Separate EDM classes and parser. Reimplement current parser to use visitor pattern. I propose to extract all static methods from_etree to V2ParserVisitor and rename methods to parse. V2Visitor should follow this name scheme parse_<element>. e. g. parse_schema. Overload get attribute to raise PyModelException(unsupported tag in _this_ version?) when unimplemented parse is called. This way we can either catch the exception and skip given tag or terminate parser. 


Reimplement class Types to accept visitors on methods from_name and parse_type_name. This way we will be able to separate EDM and OData versions. 

```python
class V2ParserVisitor:
    def static supported_types():
        return ['Edm.Bool',...]
    def static schema_parse(etree):
        ...
        Type.from_name(V2Visitor, 'Edm.Bool')
        ...

class Schema:
    def static parse(visitor, etree):
        visitor.schema_parse(etree)

schema = schema.parse(V2ParserVisitor, etree)
schema.parse()
```


This is a UML diagram depicting current classes representing EDM tags:
![UML - EDM](https://user-images.githubusercontent.com/6180007/64103666-062c2400-cd73-11e9-8b28-b210907d4d0c.png)

yet, ValueHelperParameter and AssociationSet is missing. 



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