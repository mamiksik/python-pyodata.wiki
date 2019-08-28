# 1. Stage - model parser
1. Reimplement current parser to use visitor pattern. I propose to move all static methods from_etree to V2Visitor. With this name scheme <element>_from_etree. e. g. schema_from_etree. Overload get attribute to raise PyModelException(unsupported tag in _this_ version?) when unimplemented form_etree is called
2. Implement V4 parser. Shared parser implementation with V2 can be moved to mixins.
