Variables in SCL are represented as a series of numbers, letters and underscores
prefixed with a `$`. Variable names (the bit after the `$`) cannot start with a
number, but they can start with an underscore. Variables are case sensitive.

Even though SCL looks like a bit like functional language, the value of
variables is mutable. You can assign one value in one place and then re-assign
it in another. Variables will hold their value throughout their [block
scope](/scl/blocksAndScope).
