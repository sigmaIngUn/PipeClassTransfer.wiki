Back to [[Component]]

## Type Reducer
Type to describe input values for reducers, extends [[Component]].

### Attributes and Elements

| Kind      | Name            | Type     | Description                                     |
| --------- | --------------- | -------- | ----------------------------------------------- |
| Element   | LargeConnection | [[Pipe]] | Holds the data of the Reducers large connection |
| Element   | SmallConnection | [[Pipe]] | Holds the data of the Reducers small connection |
| Attribute | StrPipeUtil     | integer  | Allowed utilization of straight pipe            |
| Attribute | Alpha           | decimal  | Half Cone-Angle                                 |
| Attribute | Type            | integer  | Type of reducer, Concentric = 1, Excentric = 2  |
| Attribute | HasKnuckle            | integer  | Switch if the Reducer has knuckles  |