The input is a text file.  The data for each locality is contained in a line.  The line is separated into fields by semi-colons.

| Field | Contents | Description |
|---|---|---|
0 | integer | Locality index
1 | Space separated values | Indices of adjacent localities
2 | floating point number | Land take deficit/surplus.  Note: decimal point represented by a comma
3 | integer | Region id

Sample input line: `01001;01146 01093 01188 01028 01412 01351;2,6759;84`

Input file: https://github.com/JamesBremner/so77307162/blob/main/dat/test1/adjacencies.txt
