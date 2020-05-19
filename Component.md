Back to [[Components]]

## Type Component

Base-Type for Pipe-Class Components

### Attributes and Elements
| Kind      | Name        | Type    | Description                     |
| --------- | ----------- | ------- | ------------------------------- |
| Attribute | ComponentId | guid    | Unique Id of the Component      |
| Attribute | Desc        | string  | Description of the Component    |
| Attribute | Standard    | string  | Name of Component-Standard      |
| Attribute | Material    | string  | Material ID                     |
| Attribute | Length      | decimal | Length of component             |
| Attribute | V           | decimal | Welding-factor                  |
| Attribute | GroupId     | guid    | [[Group]] ID of this Component. |

## Extension Types

| Type        | Comment            |
| ----------- | ------------------ |
| [[Pipe]]    |                    |
| [[Bend]]    | (extends [[Pipe]]) |
| [[Tee]]     |                    |
| [[Reducer]] |                    |