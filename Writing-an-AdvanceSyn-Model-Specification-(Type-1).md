AdvanceSyn Model (ASM) Specification is based on [INI file](https://en.wikipedia.org/wiki/INI_file), which is commonly used for software configuration. 

In the simplest sense, a ASM file is a set of key-value pairs in the format of "`key : value`". For example, `ip_address : 100.0.0.1` means that the IP address (ip_address) is set to 100.0.0.1. The main thing to note is that key must be a single string (no spaces in between). For organization purposes, key-value pairs can be grouped into sections. In this case, each key within a section must be unique.

Six sections are defined in ASM (Type 1):
1. [Specification](#Specification): Defining the ASM version.
1. [Identifiers](#Identifiers): Providing metadata about the model.
1. [Objects](#Objects): Defining the objects / entities in the model.
1. [Initials](#Initials): Defining the initial values of each object / entity.
1. [Variables](#Variables): Defining changeable variables used in the model.
1. [Reactions](#Reactions): Defining the reactions / flows between each object / entity in the model.

## Example Reaction
As an example, we will define a chemical reaction `A + B = P + Q` where the rate term can be defined as `bAB`. This means that the rate where substrates A and B forms products P and Q is `bAB/second` - b(concentration of A)(concentration of B).

Written in ordinary differential equations (ODEs), 
* `dA/dt = -bAB`
* `dB/dt = -bAB`
* `dP/dt = bAB`
* `dQ/dt = bAB`

In another words, coefficient `b` is a rate variable.

## <a name="Specification">Specification Section</a>
Specification section is used to tell AdvanceSyn Toolkit what specification type or version this ASM file is written under. Yes, it is very likely that we will have different specification versions in future. For example,

```
[Specification]
type: 1
```

defines this file as ASM specification type 1.

## <a name="Identifiers">Identifiers Section</a>
Identifiers section is for the author(s) to put in descriptions and sp

```
[Identifiers]
name: glycolysis
author: Maurice Ling
```

## <a name="Objects">Objects Section</a>

## <a name="Initials">Initials Section</a>

## <a name="Variables">Variables Section</a>

## <a name="Reactions">Reactions Section</a>

## Full Resulting Model
