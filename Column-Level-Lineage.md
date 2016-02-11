## Model
1. We introduce **ColumnLineage** class as a subclass of _Process_
2. This relates an **output Column** to a set of **input Columns** or the **Input Table**
3. The Lineage also captures the kind of _Dependency_: currently the values are `SIMPLE, EXPRESSION, SCRIPT`. 
  - A SIMPLE dependency means the output column has the same value as the input
  - An EXPRESSION dependency means the output column is transformed by some expression in the runtime(for e.g. a Hive SQL expression) on the Input Columns.
  - SCRIPT means that the output column is transformed by a user provided script.
4. In case of EXPRESSION dependency the _expression_ attribute contains the expression in string form.
5. Since _Process_ links input and output DataSets, we make _Column_ a subclass of DataSet.