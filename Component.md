Back to [[Components]]

## Type Component

Base-Type for Pipe-Class Components

### Attributes and Elements
| Kind      | Name        | Type            | Description                      |
| --------- | ----------- | --------------- | -------------------------------- |
| Element   | Material    | [[Material]]    | Definition of Material           |
| Attribute | ComponentId | guid            | Unique Id of the Component       |
| Attribute | Desc        | string          | Description of the Component     |
| Attribute | Standard    | [[StandardDef]] | Definition of Component-Standard |
| Attribute | Length      | decimal         | Length of component              |
| Attribute | V           | decimal         | Welding-factor                   |
| Attribute | GroupId     | guid            | [[Group]] ID of this Component.  |
| Attribute | CalcBase     | string            | Calculation Base for this Component. One of [[CalcBase]] |
| Attribute | Dimension        | string          | Dimension name for identification     |
| Attribute | Dimension        | string          | Dimension name for identification     |
| Attribue  | Schedule_Row         | string          | Actual Schedule of the Component |

## Extension Types

| Type        | Comment            |
| ----------- | ------------------ |
| [[Pipe]]    |                    |
| [[Bend]]    | (extends [[Pipe]]) |
| [[Tee]]     |                    |
| [[Reducer]] |                    |
| [[Cap]]     |                    |
| [[Blank]]   |                    |
| [[Flange]]   |                    |