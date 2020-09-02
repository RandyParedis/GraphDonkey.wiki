_Lindenmayer Systems_ or _L-Systems_ are a parallel rewriting system and
formal grammar. Given an alphabet, a set of production rules and an axiom (or
initializer), a string of symbols can be generated. Such a string can then be
transformed to a line plot. They were invented by Astrid Lindenmayer to
describe the behaviour of plant cells and model the growth processes of plant
development.

## Documentation
In `GraphDonkey`, L-Systems can be created by enabling the _Drawing_ plugin
and selecting the "Lindenmayer" file type. `*.l`, `*.l2`, `*.lm` and
`*.lindenmayer` are automatically recognized as lindenmayer specification
files.

### Generic Overview
In general, L-Systems can be seen as a turtle that moves around in a 2D
space (3D L-Systems will not be discussed). This turtle can now move forward,
skip forward, rotate to the left over a certain angle, or rotate to the right
over a certain angle. All this is defined by the string that is obtained from
the L-System.

##### Construction of the string
The system starts from its axiom string and iteratively replaces symbols in
this string w.r.t. the production rules This process continues until there
are no possible replacements, or until a certain depth is reached.

For instance, let's assume the alphabet consists of `F` and `G`, the axiom
is `F` and the rules are as follows:
  * `F -> FG`
  * `G -> GF`

Now, for the following depths (identified with `depth`), we get the following
results:
```
depth = 0  :   F
depth = 1  :   FG
depth = 2  :   FGGF
depth = 3  :   FGGFGFFG
depth = 4  :   FGGFGFFGGFFGFGGF
depth = 5  :   FGGFGFFGGFFGFGGFGFFGFGGFFGGFGFFG
...
```

##### Drawing the turtle
The movement of the turtle in the space can be seen as a set of line
segments and, therefore, it can be drawn. All capital letters represent
the turtle moving forward (a line). All other symbols (in standard L-Systems,
usually only the lowercase letters are used) represent a jump to the next
location (a gap).

##### Rotating the turtle
When the string contains a `+`, the turtle rotates to the left
(counter-clockwise) over a specified angle. When a `-` is found, it rotates to
the right (clockwise). Additionally, it is possible to rotate the turtle over
an angle of 180 degrees by using a pipe (`|`).

##### Jumping back
Often, it is a good idea to remember a previous position and angle, so we can
return here once done with a subbranch. This can be done with the `[` and `]`
symbols. The former indicates that the position and angle needs to be pushed
onto a stack, whereas the latter identifies a pop from that stack.

#### Comments
Any popular programming language allows the usage of comments to denote
additional information with the models. C-style comments are therefore
allowed to be used. Single line comments are preceded with two slashes
(`//...`) and multiline comments are enclosed in `/*` and `*/`.

#### Statements
Each file consists of a set of statements that end in a semicolon (`;`).
We distinguish two kinds: _setup_ and _rule_ statements. The former contains
all setup information for the system. This includes the alphabet, the axiom,
the angle, the seed and the depth. They follow the generic structure of:
```
KIND SET VALUE;
```
With `KIND` the kind of setup you're doing, `SET` one of `is`, `:`, `:=` or
`=` and value the value that is to be assigned. Furthermore, `KIND` and `SET`
are case-insensitive. For instance, the following statements all mean the
same (setting the angle to 36 degrees):
```
angle is 36 d;
Angle := 36 degrees;
AnGLe : 36 dEg;  // While accepted, this kind of casing should be frowned upon
ANGLE = 36 d;
ANGLE IS 36 DEGREES;
```

The differend `KIND`s and their accepted `VALUE`s will be discussed below.
Additionally, the _rule_ statements will also be discussed.

##### Alphabets
An alphabet is the set of symbols that are used in the rules and the axiom.
Anything but `<`, `>`, `,`, `;`, `[`, `]`, `+`, `-` and `|` may become part
of the alphabet (with the latter five being implicitly part of the alphabet).
All characters (separated with commas) that need to be used, must appear in
the alphabet. All symbols that appear in the alphabet, but don't appear in
the heads of the production rules are implicitly marked as "constant", meaning
that they represent a leaf in the produced string.

The `KIND` of the alphabet is either `alpha` or `alphabet` (case-insenitive).
For instance, the alphabet that uses only the symbols `F` and `G` can be
created as follows:
```
alphabet is F, G;
```

Note that the order of the symbols does not matter. The alphabet **must be
the first rule of the specification**.

##### Axioms
The axiom is the initializer of the system. It defines the starting point
for all production rules. This can either be a single symbol, or a set of
symbols, as if it were a tail in a production rule. Additionally, the
initial angle may be specified (defaults to the right, following the unit
circle). The `KIND` for the axiom is one of `start`, `init`, `initial`,
`initializer` or `axiom` (case-insensitive). Hence, the following statements
are viable axiom definitions:
```
axiom is [N]+[N]-F, 90 deg;   // first line moves upwards
start := F++G-F;
Init: F;

// Note that the first statement is logically equivalent to:
axiom is S, 90 deg;
depth is 2;                  // must be one more than before
S -> [N]+[N]-F;
```

There must be **exactly one** axiom per file.

##### Angles
There are two positions where an angle can be defined. The first is the
starting angle, as discussed for the axiom. The second is as the angle that
belongs to the `+` and `-` signs, where `KIND` equals `angle+` or `angle-`
respectively.  Alternatively, both angles can be set to the same value by
simply using `angle` instead. They follow the unit circle definition, meaning
the `+` angle acts as a leftwise rotation (counter-clockwise) and the `-`
angle is a rightwise rotation (clockwise).

An angle is either defined in degrees, or in radians.
(_Note: there is currently no cocept of "pi" in the specification._) For
degrees, the value must be followed by one of `d`, `deg` or `degrees`
(case-insensitive). For radians, this must be one of `r`, `rad` or `radians`
(case-insensitive).

By default, the angle for both values is 90 degrees. There can be **at most
one** full angle definition per file (where both the positive and the negative
angles are defined).

##### Depth
The depth of a system is the amount of iterations of replacements the axiom
must undergo (w.r.t. the production rules). By default, this value is 1. The
`KIND` for the depth is `depth` (case-insensitive). Only a **single**
depth can be defined per file.

##### Rules
The production rules follow a slightly different syntax to the other
statements. We have a `HEAD`, an arrow (`->`) and a `TAIL`:
```
HEAD -> TAIL;
```
Such a production rule identifies that the `HEAD` is to be replaced with the
`TAIL`. The `HEAD` is a single symbol that appears in the alphabet and the
`TAIL` can be any sequence of characters that appear in the alphabet
(including `+`, `-`, `|`, `[` and `]`). Not all symbols from the provided
alphabet must be identified by the set of all `HEADS`. By default, no two
`HEAD`s can be the same (see _'Stochastic Systems'_ below).

The `TAIL` can be omitted when the head is to be removed from the generating
stream. This is the same as using `+-` as a `TAIL`.

#### Stochastic Systems
A stochastic system introduces randomness. If the head of a production rule
is followed by a decimal in (0, 1], placed between parentheses, this rule
has a certain probability of occuring. For instance, the following rules
have the probabilities `0.6`, `0.3` and `0.4`, respectively:
```
F (.6) -> G-F;
G (.3) -> F+;
F (0.4) -> F+F;
```

Notice that `G` only identifies a rule with a probability of `0.3`. In this
case, the probability will be ignored, seeing that it is the only rule for
the provided head. The sum of the probabilities for any distinct head may not
exceed 1. A probability of `0` is also not allowed.

##### Seeds
Because stachastic systems introduce randomness, we require a random number
generator that is able to choose the rules w.r.t. their probabilities. Hence,
the seed for this generator may be set by the user. By default, this is 0.
The seed _setup_ statement's `KIND` is `seed`, case-insensitive. A seed must
be an integer.

## Examples
To illustrate the L-Systems in `GraphDonkey`, let's take a look at some
examples. Note that the definition of `+` and `-` may cause other angles
than other tools use.

##### Koch Curve
```
alphabet is F;
axiom is F;
depth is 3;

F -> F+F-F-F+F;
```
![koch](koch.png)

##### Sierpinski Triangle
```
alphabet is F, G, S;
axiom is F-G-G;
angle is -120 d;
depth is 6;

F -> F-G+F+G-F;
G -> GG;
```
![sierpinski](sierpinski.png)

##### Fractal Plant
```
alphabet is X, F;
axiom is X, 70 d;
angle is 25 d;
depth is 5;

X (0.3) -> F+[[X]-X]-F[-FX]+X;
X (0.3) -> F-[[X]+X]+F[+FX]-X;
X (0.4) -> F+[[X]-X]F[-FX]-X;
F -> FF;
```
![plant](plant.png)


##### Penrose Tiling
```
alphabet is A, O, P, M, N, S;
axiom is S;
angle is 36 d;
depth is 5;

S -> [N]++[N]++[N]++[N]++[N];
M -> OA++PA----NA[-OA----MA]++;
N -> +OA--PA[---MA--NA]+;
O -> -MA++NA[+++OA++PA]-;
P -> --OA++++MA[+PA++++NA]--NA;
A->;
```
![penrose](penrose.png)
