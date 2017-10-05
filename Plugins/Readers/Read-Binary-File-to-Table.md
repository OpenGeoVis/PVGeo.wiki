More to come!

This filter reads in float data that is packed into a binary file fomrat. It will treat the data as one long array and make a vtkTable with one column of that data. The reader uses big endian and defaults to import as floats. Use the Table to ImageData or the Reshape Table filters to reshape the data. We chose to make a vtkTable object as the output of this reader because it gives us more flexibility in the filters we can apply to this data down the pipeline. If you simply want the VTK data array we imported, then use the Extract Column filter.
