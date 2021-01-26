Back to [[Component]]

## Type Pipe
Type to describe input values for straight Pipes, extends [[Component]].

### Attributes and Elements

| Kind      | Name            | Type            | Description                                                 |
| --------- | --------------- | --------------- | ----------------------------------------------------------- |
| Element   | C_Mill_Standard | [[StandardDef]] | Mill-Tolerance Standard Definition                          |
| Attribute | S               | decimal         | Wall-Thickness                                              |
| Attribute | Dimension       | string          | Pipe dimension Name for identification                      |
| Attribute | Do              | decimal         | Outside-Diameter                                            |
| Attribute | DoNo            | string          | Outer-diameter standard row or bending radius standard row. |
| Attribute | C_Mill          | decimal         | Mill-Tolerance value                                        |
| Attribute | C_Mill_Percent  | decimal         | Switch if C_Mill was calculated from %                      |
| Attribute | C_Allowance     | decimal         | Add. allowance                                              |
| Attribute | MaxStressBetrieb| decimal         | Max. allowable Stress in Calculation                        |
| Attribute | MaxStressProbe  | decimal         | Max. allowable Stress in Test                               |

## Extension Types
| Name     | Use                                         |
| -------- | ------------------------------------------- |
| [[Bend]] | Describes input values for Bends and Elbows |

