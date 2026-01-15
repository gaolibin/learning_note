[go back context](../context.md)  
Go code is grouped into packages, and packages are grouped into modules. Your module specifies dependencies needed to run your code, including the Go version and the set of other modules it requires.

for local module: go.work can be used instead of adding replace directives to work across multiple modules.

for local package: can access through modname + packagename 

