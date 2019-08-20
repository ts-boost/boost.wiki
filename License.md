## Introduction

The MIT License specifies the terms and conditions of use for those Boost libraries that
it covers.

To avoid that TS-Boost becomes unmanageable, we provide a common license under which all TS-Boost libraries and
files are covered.

```
MIT Licenses

Copyright (c) 2017 Frederik Krautwald

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice (including the next
paragraph) shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## FAQ

### How should TS-Boost programmers apply this license to source files?

Add a comment based on the following template substituting appropriate text for the text in angle brackets ("< >"):

```
// Copyright (c) <2017> <Joe Coder>.
// Distributed under the MIT License.
// (See accompanying file LICENSE or copy at 
// https://github.com/ts-boost/boost/wiki/License)
```

Please leave an empty line before and after the above comment block. It is fine if the copyright and license
messages are not on different lines; in no case, there should be other intervening text. Do not include "All
rights reserved" anywhere.

Creativity in license reference language is strongly discouraged, but judicious changes in the use of whitespace
are fine.

### How should the license be applied to documentation files, instead?

Very similarly to the way it is applied to source files: the user should see the very same text indicated in
the template above, with the only difference that both the local and the web copy of `LICENSE.md` should be
linked to.

Note that the location of the local `LICENSE` needs to be indicated relative to the position of your
documentation file (`../LICENSE`, `../../LICENSE_1_0`, etc.)

### Why is the "disclaimer" paragraph of the license entirely in uppercase?

Capitalization of these particular provisions is a US legal mandate for consumer protection.

### Does the copyright and license cover interfaces too?

The conceptual interface to a library isn't covered. The particular representation expressed in type definitions
is covered, as is the documentation, examples, test programs, and all the other material that goes into the
library. A different implementation is free to use the same logical interface, however. Interface issues have
been fought out in court several times; ask a lawyer for details.

### Why doesn't the license prohibit the copyright holder from patenting the covered software?

No one who distributes their code under the terms of this license could turn around and sue a user for
patent infringement.

### Why doesn't the copyright message say "All rights reserved"?

It doesn't belong in the copyright notice for anything (software, electronic documentation, etc.) that is being licensed. It belongs in books that are sold where, in fact, all rights (e.g., to reproduce the book, etc.) are being reserved by the publisher or author.

### Do I have to copyright/license trivial files?

Even a test file that just contains an empty `main()` should have a copyright. Files without copyrights make
corporate lawyers nervous, and that's a barrier to adoption. The more of Boost is uniformly copyrighted and licensed, the fewer problems people will have.

### Can I use the MIT license for my own projects outside TS-Boost?

Sure; there are no restrictions on the use of the license itself.

### Is the MIT license ["Open Source"][1]?

Yes.

[1]: https://opensource.org/docs/osd