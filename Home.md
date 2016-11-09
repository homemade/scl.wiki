SCL (Sepia Configuration Language; sometimes pronounced 'shizzle') is a configuration language that extends HashiCorp's [HCL](https://github.com/hashicorp/hcl). The syntax of SCL is concise, intuitive and extremely forgiving. Critically, it also validates much of your configuration by design, so it's harder to configure an application that seems like it should work, but doesn't. It's also something close to a functional programming language, and it's pretty fun to play with.

## Why?

HCL is a really nice thing. It's well structured, friendly to humans and machines, and it's interoperable with JSON. It's reasonably intuitive, tolerant of inconsistent syntax, and well tested in the wild. There are [text editor support packages](https://github.com/fatih/vim-hclfmt) emerging, and some helpful tools as well.

The problems with using HCL for modern web apps are threefold:

Firstly, it's really verbose. At times it can be annoying, even. The number of lines required to define something relatively simple feels excessive, and all the powerful language features have to be typed longhand. There are good reasons for this (mostly to do with JSON interoperability) but it does make the language less engaging. 

Secondly, it's a completely static language which expects to load a single input – usually a file – only. Some HCL-based projects, like [Terraform](https://www.terraform.io/docs/configuration/syntax.html) have extended HCL to use multiple files, simple functions, and basic variable interpolation; but those features are more of a tacked-on afterthought than a well-planned concept. It isn't difficult to pre-parse your HCL and add those sorts of features, but problems quickly arise: line numbers are wrong in error messages, and syntax errors in variable statements would produce baffling errors because the underlying HCL system wasn't expecting them, and so forth.

Thirdly, although HCL is tightly structured by its underlying Go types, declarations are freeform in terms of their organisation. Any kind of object declaration can go in any other kind of object declaration without causing an error. Any improperly nested objects would be ignored by the HCL parser, because that's how HCL handles unexpected-but-valid
declarations, and you'd be left wondering why you didn't get any configuration in your application _or_ an error.

Depending on what you're trying to do, none of these things may be an issue. If, however, your application needs finer control, or you aren't tolerant of _weirdness_ in software, then you may find HCL wanting for improvement.

## Enter SCL

SCL is a simple, declarative, semi-functional language that extends HCL in the
same way that [Sass](http://sass-lang.com/) extends CSS. What that means is, any
[properly formatted](https://github.com/fatih/hclfmt) HCL is valid SCL. If you
really enjoy HCL, you can keep using it exclusively: under the hood, SCL
'compiles' to HCL. The difference is that now you can explicitly include files,
use 'mixins' to quickly inject boilerplate code, organise your code, and use properly scoped,
natural variables.

In addition to the language itself, there is a useful command-line tool than can compile your .scl files and write the output to the terminal, run gold standard tests against you code, and even fetch libraries of code from public version control systems. The syntax of SCL has been carefully designed to promote use in real world projects, and is clearly described in this wiki.