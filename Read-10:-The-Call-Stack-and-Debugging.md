# The Call Stack and Debugging

A call stack is a mechanism for an interpreter:<br>
1. When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function.
2. Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
3. When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing.
4. If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.

# Understanding the JavaScript call stack

```
function firstFunction(){ console.log("Hello from firstFunction");}
function secondFunction(){ firstFunction(); console.log("The end from secondFunction");}
secondFunction();
```

### This is what happens when the code is run:

1. When `secondFunction()` gets executed, an empty stack frame is created. It is the main (anonymous) entry point of the program.
2. `secondFunction()` then calls `firstFunction()` which is pushed into the stack.
3. `firstFunction()` returns and prints “Hello from firstFunction” to the console.
4. `firstFunction()` is pop off the stack.
5. The execution order then move to `secondFunction()`.
6. `secondFunction()` returns and print “The end from secondFunction” to the console.
7. `secondFunction()` is pop off the stack, clearing the memory.

### In summary:

The key takeaways from the call stack are:
1. It is single-threaded. Meaning it can only do one thing at a time.
2. Code execution is synchronous.
3. A function invocation creates a stack frame that occupies a temporary memory.
4. It works as a LIFO — Last In, First Out data structure.