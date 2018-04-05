matrix_spec is one of the top level objects in the keyboard.json file.
Here is a sample:

```json
"matrix_spec": {
      "rows": 2,
      "cols": 3,
      "row_pins": [ "D0", "D5" ],
      "col_pins": [ "F1", "F0", "B0" ]
}
```

rows and cols are just that, the number of pins used for the rows and columns respectively. 
row_pins are ordered top-to-bottom, col_pins are ordered left-to-right.