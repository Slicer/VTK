# Fix delimited text writing offset bug

`vtkDelimitedTextWriter` now writes each component from the correct table row
when exporting multi-component columns.
