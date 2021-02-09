# IAllowanceTolerance - Interface for Allowances and Tolerances

Types who implement this interface will have the following Attributes and Elements: 

### Attributes and Elements

| Kind      | Name            | Type            | Description                                                 |
| --------- | --------------- | --------------- | ----------------------------------------------------------- |
| Element   | C_Mill_Standard | [[StandardDef]] | Mill-Tolerance Standard Definition                          |
| Attribute | C_Mill          | decimal         | Mill-Tolerance value                                        |
| Attribute | C_Mill_Percent  | decimal         | Switch if C_Mill was calculated from %                      |
| Attribute | C_Allowance     | decimal         | Add. allowance                                              |