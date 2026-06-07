

## Variables — Labeled Boxes

Imagine you have a box. You write a name on the outside of the box, and you put something inside it. That's a variable.

```javascript

var x = 1;

````

```javascript

var myname = "joe";

```

---
## Objects — A Contact Card

If you want to store one data inside the variable we use variables. But what if we want to store several things together? This is where Objects come in.
Think of it like a **contact card**. One card, but it has multiple fields — name, phone number, email, etc.

```javascript

var person = {

name: "joe",
age: 35,
city: grid09

}
```

`person` is the name of the contact card (the object)
`name`, `age`, and `city` are the **fields** (called _properties_)
`"joe"`, `35`, `"grid09"` are the **values** stored in those fields

To read one field, you'd write: `person.name` — which gives you `"joe"`. The dot `.` is like saying _"open this card and look at this field."_


---
## Functions

A **function** is a set of instructions you write once, and then you can run them whenever you want.

```javascript

function myfunction(x, y){
return x + y;

}

//to call the function
myfunction(3, 4);
//gives result 7
```

Breaking this down:
`function` — "I'm writing a recipe"
`myfunction` — that's the name of the recipe
`(x, y)` — the recipe needs two ingredients (called _parameters_). You provide them when you use it
`return x + y` — the recipe's result: add the two ingredients together and hand back the answer


---
## Methods — A Button on the Object

A **method** is just a function that lives _inside_ an object. It's like a button on a remote control — the button belongs to that specific remote, and it does something related to it.

```javascript
var book = {
  title: "Moby-Dick",
  author: "Herman Melville",
  myFunction: function() {
    return this.title + " by " + this.author;
  }
};
```

Here, `book` is an object (a contact card for a book). It has three fields:

- `title` → `"Moby-Dick"`
- `author` → `"Herman Melville"`
- `myFunction` → this one is special — instead of a simple value, it's a _function_ (a button!)
The word **`this`** means _"use the values from this same card."_

When you press the button:

```javascript
// and you call it like this: 

book.myFunction(); 

// "Moby-Dick by Herman Melville"
```

