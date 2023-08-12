manages a vertex buffer that lives on the GPU

data is ordered in the vertex buffer in the order the data is declared within the template. 
the order of the data also determines the atribute location within shaders.

**in order for the template to work properly, all template arguments must meet these requirements**
1. all dataTypes must contain no private members or pointers
2. they must only contain float values
3. the datatypes must be indicative of the amount of values within said atribute (ie a single float will be indicative of one value while a struct holding 2 floats will atribute to 2 values)

# private members
todo
# public members
todo