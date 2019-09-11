List of all `from_etree` methods

| Class                  | Method signature                                                  | Accepts etree | Standart format | Note      |
|------------------------|-------------------------------------------------------------------|---------------|-----------------|-----------|
| Schema                 | def from\_etree\(schema\_nodes, config: Config\):                 | Yes           | Yes             |           |
| StructType             | def from\_etree\(cls, type\_node, config: Config\):               | Yes           | No              |           |
| EnumType               | def from\_etree\(type\_node, namespace, config: Config\):         | Yes           | No              |           |
| EntityType             | def from\_etree\(cls, type\_node, config: Config\):               | Yes           | No              | Should be |
| EntitySet              | def from\_etree\(entity\_set\_node\):                             | No            | Yes             |           |
| StructTypeProperty     | def from\_etree\(entity\_type\_property\_node\):                  | No            | Yes             |           |
| NavigationTypeProperty | def from\_etree\(node\):                                          | No            | Yes             |           |
| EndRole                | def from\_etree\(end\_role\_node\):                               | No            | Yes             |           |
| ReferentialConstraint  | def from\_etree\(referential\_constraint\_node, config: Config\): | Yes           | Yes             |           |
| Association            | def from\_etree\(association\_node, config: Config\):             | Yes           | Yes             |           |
| AssociationSetEndRole  | def from\_etree\(end\_node\):                                     | No            | Yes             |           |
| AssociationSet         | def from\_etree\(association\_set\_node, config: Config\):        | Yes           | Yes             |           |
| Annotation             | def from\_etree\(target, annotation\_node\):                      | Yes           | No              |           |
| ExternalAnnotation     | def from\_etree\(annotations\_node\):                             | Yes           | Yes             |           |
| ValueHelper            | def from\_etree\(target, annotation\_node\):                      | Yes           | No              |           |
| ValueHelperParameter   | def from\_etree\(value\_help\_parameter\_node\):                  | Yes           | Yes             |           |
| FunctionImport         | def from\_etree\(function\_import\_node, config: Config\):        | Yes           | Yes             |           |
