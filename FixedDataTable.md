# fixed-data-table
   * http://facebook.github.io/fixed-data-table/

# fixed-data-table alternative
https://github.com/bvaughn/react-virtualized/

# Take a note
## how fixed table handle cell
   * https://github.com/facebook/fixed-data-table/blob/5373535d98b08b270edd84d7ce12833a4478c6b6/src/FixedDataTableCell.react.js#L152

```
    if (React.isValidElement(props.cell)) {
      content = React.cloneElement(props.cell, cellProps);
    } else if (typeof props.cell === 'function') {
      content = props.cell(cellProps);
    } else {
      content = (
        <FixedDataTableCellDefault
          {...cellProps}>
          {props.cell}
        </FixedDataTableCellDefault>
      );
    }
```