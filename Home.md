## Modules

## Prototype

## Makefile

## Header

1. identify header recursivly
	1. it should search for header in the system
	1. make a dependency tree
		1. identify function
		1. types
		1. defines
		1. typedef
1. merge depency tree (DSF)
1. search for function, types, and other defines in each source file and
check if the header is needed, according to the dependency tree
