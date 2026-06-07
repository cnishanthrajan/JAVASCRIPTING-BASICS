
1. Using "//" within your IDE or text editor are considered comments, use this to take notes directly in your JS file. Always take notes!
2. You can easily link your JavaScript file by using a Script element. You can see an example here:

```
<body>

  <script src="script.js"></script>

</body>
```

Remember to put the script tag right before the closing body tag. This way our HTML code will execute before our external JavaScript document.

## **Variables**

There are 3 types of variables in JavaScript: 
1. var, 
2. let, and 
3. const

## let
**`let`** — A box with a **lid you can open and swap** the contents. Use this when the value needs to change.
If a variable is going to be reassigned later within the application, this is the ideal variable type to use.


## const
`Const` - A box that's **sealed shut**. Once you put something in, it stays forever.
If the variable will never change or won't be reassigned anywhere else in the application, this keyword is the best option.

## var
`var` -An **older style** box that works similarly to `let`


--------------------------------------------------------------------------
## global scope 
If you declare a variable outside of any curly brackets `{ }`, it is global.


## block scope 
Curly brackets `{ }` in JavaScript.
Think of a block as a locked bedroom. What happens in the bedroom stays in the bedroom.

--------------------------------------------------------------------------

## Case A: The `var` Problem (No Boundaries)
`var` does **not** care about block scope (locked bedrooms). It escapes.

Example: 
```
if (true) {
   var partyGuest = "Alice"; 
}

// Can we see Alice outside the if-statement?
console.log(partyGuest); // Output: "Alice"

```

⚠️ **Why this is bad:** `var` escaped the block! If you accidentally reuse the name `partyGuest` later in a huge application, you will overwrite Alice without realizing it. This causes massive bugs.


## Case B: The `let` Solution (Respects Boundaries)
`let` strictly respects block scope. It cannot escape the bedroom.

```
if (true) {
    let secretGuest = "Bob";
}

// Can we see Bob outside the if-statement?
console.log(secretGuest); // ❌ Uncaught ReferenceError: secretGuest is not defined

```
💡 **Why this is great:** Bob only exists inside that specific block. Once the block finishes running, Bob is safely wiped from memory, and the rest of your app stays clean.



## Case C: Re-declaring (The "Oops" Test)

Imagine you are writing thousands of lines of code. You forget you already created a variable named `user`. 

1. **With `var` (Dangerous):**

JavaScript

```
var user = "John";
var user = "Sarah"; // JavaScript says: "Sure, no problem!" (John is gone forever)
```

2. **With `let` (Safe)**:
```
let user = "John";
let user = "Sarah"; // ❌ Uncaught SyntaxError: Identifier 'user' has already been declared
```

## Case D: `const` (The Concrete Wall)

`const` is short for **constant**. It is exactly like `let` (block-scoped), but with one golden rule: **You cannot change its value.**

```
const birthYear = 1995;

birthYear = 2000; // ❌ Uncaught TypeError: Assignment to constant variable.
```

