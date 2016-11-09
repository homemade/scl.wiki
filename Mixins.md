The purpose of SCL is to compile configuration to HCL format. What that means is structuring [declarations](https://github.com/homemade/scl/wiki/Literals#declarations) declarations (in the form of
`declaration = value`) into [blocks](https://github.com/homemade/scl/wiki/Syntax#basic-block-structure). These basic statements configure and describe all SCL applications, so they're vitally important.

Because SCL compiles to HCL, the examples given here often refer to the HCL output.  If you're developing an application using an external library, your mixins will probably call other mixins from the standard library, and you'll never actually have to write any declaration literals. If you're writing low-level mixins that are designed to interface directly with the HCL, you'll be glad to see the output!

## Declaration

The syntax for declaring a mixin is as follows:

``` scl
@name([$arg1[,$argX...]])
```

That is, an `@` followed by a name (which can be comprised of letters, numbers and underscores) and then some brackets and - optionally - some arguments. A real-world mixin from the a standard library could be declared declared like this:

``` scl
@model($name)
    // ... code omitted for brevity
```

Notice that code 'inside' a mixin has its own block (and hence its own [block scope](https://github.com/homemade/scl/wiki/Blocks-and-scope)).  Any arguments declared can be used in the scope, and they're replace any arguments cloned from the parent scope.  Additionally, [blocks](https://github.com/homemade/scl/wiki/Syntax#basic-block-structure) can be declared in your mixin, which will be added to the resultant HCL naturally.

Consider this SCL code:

``` scl
@myInner($someValue)
    inner
        someValue = $someValue

outer
    myInner(1)
```

Which will generate this HCL:

``` hcl
outer {
  inner {
    someValue = 1
  }
}
```

Notice that although the mixin `myInner` has its own block, that block was not taken into account when compiling the resultant HCL. Mixins declarations are considered _transparent_ when it comes to defining the eventual HCL content, in
that they don't affect nesting.

## Optional arguments

Sometimes you won't want to pass _all_ the arguments for a mixin every time you call it. If the function of some mixin is to provide dynamic content with an argument that almost always has the same argument with a few exceptions, then you can use a default argument.

Consider an MVC module, which is declared as follows:

``` scl
@module($name, $controller="")
    // ...
```

In this case, the `$name` argument is always required, but `$controller` is not.  If the caller doesn't provide a value, then the default value of `""` is assigned at call time.

Because arguments provided in order by the callers, optional arguments cannot precede required arguments. There is no limit to the number of optional arguments.

### Dynamic optional arguments

If you don't want to specify a default value for an optional argument, you can give the value as `_`. When the mixin is called, variables with a default value of `_` will not be injected into the scope unless a value is provided in the
mixin call. This, along with the [conditional assignment or creation](https://github.com/homemade/scl/wiki/Variables#conditional-assignment-or-creation) operator, can allow you to assign a dynamic value to a mixin's argument. This is a rare situation, but it can sometimes prove
useful.

Imagine that you want to define some entity that has a machine name and a friendly name, and you need a mixin to declare it in SCL. If the names are always going to be different, then the solution is simple &mdash; a mixin with two arguments &mdash; but what about when the friendly name must defaultly be the same as the machine name, with an option to override? You could force the user to enter both named in every mixin call, or you could use the `_` operator
like this:

``` scl
@mixin entity($machineName, $friendlyName=_)
    $friendlyName ?= $machineName

	entity
	    machine_name  = $machineName
	    friendly_name = $friendlyName
```

Here, the variable `$friendlyName` is only created in the mixin call scope if it's passed, which means that the `?=` operator can assign a variable of that same name if a value isn't passed. A mixin call like this:

``` scl
entity("some-name")
```

would produce the HCL:

``` hcl
entity {
	machine_name = "some-name"
	friendly_name = "some-name"
}
```

and a call like

``` scl
entity("some-name", "my-friendly-name")
```

would produce

``` hcl
entity {
	machine_name = "some-name"
	friendly_name = "my-friendly-name"
}
```

## Calling mixins

Once a mixin is declared in scope, it can be called by placing its name followed by brackets and any arguments (and comments) on a line in the SCL file. There are two rules that govern the expression of mixin calls:

1. If the mixin features sub-mixins (see below) that you will call in the call block, it should be followed by a `:`
2. The brackets can be omitted if two conditions are met:
	1. The mixin has no required arguments (that is, it either takes no arguments, or all the arguments are optional)
	2. The mixin has sub-mixins that you will call in the call block
	3. The mixin declaration is followed by a `:`.

This becomes intuitive fairly quickly. Given these mixin declarations:

``` scl
@mixin1()
    @submixin()

@mixin2($var="default")
    @submixin()

@mixin3($var)
    @submixin()
```

The following mixin function calls are **valid**:

``` scl
mixin1()

mixin1():
    submixin()

mixin1:
    submixin()

mixin2("something")

mixin2("something"):
    submixin()

mixin2()

mixin2:
    submixin()

mixin3("something")

mixin3("something"):
    submixin()
```

These are **invalid**:

``` scl
mixin1 // SCL will think this is a block literal
    submixin()

mixin3: // missing required argument
    submixin()
```

And these are **technically valid, but non-idiomatic**:

``` scl
mixin1:
	submixin: // submixin has no submixins of its own.

mixin2() // No trailing colon
	submixin()
```

As you can see, SCL is elastic and fairly forgiving. It allows more than it disallows, in terms of syntax.

## Taking call scope declarations as additional input

Often when writing SCL mixins you just want a wrapper; something that declares a block scope container and then allows the caller to pass their own declarations and have then inserted into it. Essentially, you want to provide an input stream beyond that provided by arguments, that's able to call sub-mixins and access mixin-level variables. For that purpose, there's a special built in function called `__body__()`.

`__body__()` can only be declared inside a mixin. When it's encountered it 'jumps' back to the point in the file when the mixin was invoked, and then runs through all the declarations made in that block and all child blocks. When it's
finished, it returns to the point in the mixin just after the `__body__()` call.  It's a bit like the [GOSUB](https://en.wikipedia.org/wiki/GOSUB) command in BASIC, only with scope.

A simple example looks like this:

``` scl
@wrapperWithContent()
    wrapper
        a = 1
        __body__()
        d = 4

wrapperWithContent:
    b = 2
    c = 3
```

Which results in HCL like this:

``` hcl
wrapper {
  a = 1
  b = 2
  c = 3
  d = 4
}
```

The call to `__body__()` can be placed anywhere in the mixin, and can be called any number of times.

As documented in the [blocks and scope](https://github.com/homemade/scl/wiki/Blocks-and-scope) section, the scopes of the caller and the mixin will be merged when the call is made. It therefore possible to create some fairly sophisticated patterns, as illustrated in that section.