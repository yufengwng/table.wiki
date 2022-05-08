# source

input text must be in utf-8

# whitespace

* whitespace sensitive but not indentation sensitive
* whitespace within and around tokens ignored
* newline to separate items or expressions

| character | description |
| --------- | ----------- |
| `'\t'` | horizontal tab |
| `'\v'` | vertical tab |
| `'\f'` | form feed |
| `'\n'` | line feed (newline) |
| `'\r'` | carriage return |
| `' '` | space |

# comments

line comment:
```
# hello world
```

block comment:
```
# no multi-line syntax
# just a series of
# line comments
```

shebang is just a comment:
```
#!/usr/bin/env lite
```

# attributes

attach to next item:
```
%[attr_key = attr_val]
```

attach to enclosing item:
```
%[[attr_key = attr_val]]
```

doc attribute:
```
%[doc = "hello world"]
%[[doc = "hello world"]]
```

# documentation

doc comment (up/enclosing):
```
%| hello world
```

doc comment (next):
```
%/ hello world
```

doc comment (prev):
```
%< hello world
```

# constants

```
const PI = 3.14
```

# varibles

```
let foo = 123
```

# functions

one-liner:
```
fn identity(x) = x
```

block function:
```
fn add(a: int, b: int) -> int:
    a + b
end
```

default arguments:
```
fn range(start: int, stop: int, stride = 1):
    pass
end
```

# closures

one-liner:
```
let identity = |x| x
```

block closure:
```
let add = |a: int, b: int| -> int {
    a + b    
}
```

no arguments:
```
let foo = || 1 + 2
```

# pipelines

```
foo()
|> bar($)
|> baz(arg, $, || {
    a() |> b($) |> c()
})
```

# expressions

if:
```
let val = if a == b:
    123
else:
    456
end

if a:
    pass
elif b:
    pass
end

if opt |val|
    foo(val)
else:
    pass
end

if res |ok|
    foo(ok)
else |err|
    bar(err)
end
```

loop:
```
loop:
    foo()
    bar()
    baz()
end
```

while:
```
while a == b:
    pass
end

while opt_expr |val|
    foo(val)
else:
    pass
end

while res_expr |ok|
    foo(ok)
else |err|
    bar(err)
end
```

for:
```
for iter |i|
    foo(i)
end
```

case:
```
case expr:
| a { foo() }
| b { bar() }
| _ { baz() }
end
```

operators:
```
-a
a + b
a - b
a * b
a / b
a % b
a ^ b

a < b
a > b
a <= b
a >= b
a == b
a != b

~a
a ~& b
a ~| b
a ~^ b
a << n
a >> n

not a
a and b
a or b
```

unwrap operator:
```
opt?
```

concat operator:
```
str1 // str2
vec1 // vec2
```

compose operator:
```
tensor @ matrix
```

dot-math operators:
```
arr .+ scalar
arr .- scalar
arr .* scalar
arr ./ scalar
arr .% scalar
arr .^ scalar
```

currying operator:
```
fn foo(a: int, b: int, c: int):
    pass
end

let bar = foo.(123)
bar(456, 789)

let bar = foo.(123)
let bar = bar.(b=456, c=789)
bar()
```

# type defines

user defined types (ADTs)

## unit types

```
def Inch ()
```

## tuple types

```
def Id (nat)
def Point (int, int)
```

## struct types

```
def Shape {
    name: str,
    size: nat,
}
```

## enum types

```
def Month [
    Jan = 1,
    Feb,
    May = 5,
    June,
]

def Color [
    Dark,
    Light,
    RGB(nat, nat, nat),
    Other {
        name: str,
    },
]
```

# type aliases

does not introduce new concrete type

```
alias Foo[T] = Opt[Res[T, str]]
```

# traits

```
trait Foo:
    fn self bar()
    fn self baz() -> str
    fn default():
        pass
    end
end
```

# implementations

inline impls:
```
def Cube {
    side: nat,
}

with fn new() -> Self:
    Cube { side = 0 }
end

with fn self area() -> nat:
    self.side ^ 3
end
```

explicit impls:
```
def Cube (nat)

impl Cube:
    fn new() -> Self:
        Cube(0)
    end
    fn self area() -> nat:
        self.0 ^ 3
    end
end
```

trait impls:
```
def Cube (nat)

impl Cube as Foo:
    fn self bar():
        pass
    end
    fn self baz() -> str:
        pass
    end
end
```

# random notes

```
#{}     map literal
${}     set literal
[]      vec literal
()      tup literal
""      str literal
0b      binary literal
0c      octal literal
0x      hex literal

{}      block expression
()      function call
->      return type
=>      yield type
<=      accept type

:       type annotation
[]      type parameters
()      type tuple
%       type result
?       type option
|       type union
as      type cast
is      type test, also `is not`

.       power of the dot
_       placeholder
in      membership, also `not in`

~~      bit compliment
&&      bit and
||      bit or
^^      bit xor
<<      bit shift left
>>      bit shift right
>>>     bit unsigned shift right

=       assignment
+=      assign add
-=      assign sub
*=      assign mul
^=      assign exp
/=      assign div
%=      assign rem

!       macro
?       unwrap
|>      function piping
..      range exclusive
...     range inclusive

#{for ... end}      map comprehension
${for ... end}      set comprehension
[for ... end]       list comprehension
(for ... end)       generator comprehension

panic!()
unreachable!()
unimplemented!()
print!()
println!()
eprint!()
eprintln!()
import!()
type!()
go!()

.apply!()
.fmt!()
```
