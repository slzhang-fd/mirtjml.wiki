## OpenMP enabled compiler for Mac
Mac users will also additionally need OpenMP enabled compiler, but currently El Capitan v10.11.4 comes installed with clang, which is not.

### Step 1
Install the command line tools. From the terminal, type:
`xcode-select --install`

### Step 2
Then, install [homebrew](http://brew.sh/) if you have not already. After that, we can install the OpenMP enabled `clang` from the terminal by typing:

```bash
brew update && brew install llvm
```

### Step 3
Add the following lines to the file ~/.R/Makevars using your favourite text editor. It's likely you need to create the .R directory and the file Makevars in it if it doesn't already exist.

```bash
# if you downloaded llvm manually above, replace with your chosen NEW_PATH/clang
LLVM_LOC = /usr/local/opt/llvm
CC=$(LLVM_LOC)/bin/clang -fopenmp
CXX=$(LLVM_LOC)/bin/clang++ -fopenmp
# -O3 should be faster than -O2 (default) level optimisation ..
CFLAGS=-g -O3 -Wall -pedantic -std=gnu99 -mtune=native -pipe
CXXFLAGS=-g -O3 -Wall -pedantic -std=c++11 -mtune=native -pipe
LDFLAGS=-L/usr/local/opt/gettext/lib -L$(LLVM_LOC)/lib -Wl,-rpath,$(LLVM_LOC)/lib
CPPFLAGS=-I/usr/local/opt/gettext/include -I$(LLVM_LOC)/include
```

For macOS 10.14.5+ you may need to supplement the last line as follows

```bash
CPPFLAGS=-I/usr/local/opt/gettext/include -I$(LLVM_LOC)/include -I/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include`
```

Save and close the file. Then you should be all set on Mac.

### Note
The `-fopenmp` tag on CC and CXX lines might cause compile problems for other packages, notably stringi. Simply remove `-fopenmp` or comment # after compiling data.table.