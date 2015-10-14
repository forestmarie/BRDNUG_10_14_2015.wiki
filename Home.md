# Arrow functions ()
* One of the quickest of quick wins, arrow functions allow us to write less and achieve more.
* compact syntax 
```
        let add = (x, y) => x + y;
        let square = x => x * x;
        let result = add(2, 3);
        console.log(square(result));
```
```
var programmers = [
    { name: 'Forest', improvement: 'humility' },
    { name: 'Ben', improvement: 'excessive complexity' },
    { name: 'Sarah', improvement: 'analysis paralysis' }
];
console.log(programmers.map(x => x.improvement));

Ask them how much nicer this is!?

var messagesDoubled = programmers.map(x => {
    var message = x.improvement + ' ' + x.improvement;
    return message;
});

console.log(messagesDoubled);

```
# Scoping - Block, Function
> Examples
* lexical binding of this 
```
function UserGroupGreeter() { }

UserGroupGreeter.prototype.get = function () {
  this.data = { 'message' : 'Hello BRDNUG' };
  
  setTimeout(function() {
    console.log('message = ' + this.data);
  }, 100);
};

var greeter = new UserGroupGreeter();
greeter.get();

Now we have to play the var self = this game.
```


# Scoping - Block, Function 
* let allows you to declare variables that are limited in scope to the block, statement, or expression on which it is used. This is unlike the var keyword, which defines a variable globally, or locally to an entire function regardless of block scope.

* Explain hoisting 

* Show example 

```
foo = 2;
var foo;
//console.log(foo);
```

```
function foo() {
    if (true) {
        var bar = 5;
    }
    //console.log(bar); 
}
 
foo();

PAUSE - Engage audience before you TYPE this code.

function foo1() {
    var bar;
 
    if (true) {
         bar = 5;
    }
    //console.log(bar); 
}
 
foo1();
```

```
var funcs = [];

for (var i = 0; i < 3; i++) {          
    funcs[i] = () => {            
        console.log("i = " + i); 
    };
}

for (var j = 0; j < 3; j++) {
    funcs[j]();                        
}

PAUSE HERE and prompt audience

var funcs = [];
for (var i = 0; i < 3; i++) {     
    (function(index) {
        funcs[i] = () => {  
          console.log("i = " + index); 
        };
    })(i)
}

for (var j = 0; j < 3; j++) {
    funcs[j]();                        
}
```
# Templating 

```
    let audience = 'BRDNUG Ninjas';
    let message = `Hello ${audience}!`; 
    console.log(message);
```
```
    let category = "requisitions";
    let id = 2112;
    let url = `http://apiserver/${category}/${id}`;
        
    console.log(url);
```

A LOT TO TYPE HERE - MAYBE COPY THIS FROM YOUR
CODE BASE
```
  let upper = (strings, ...values) => {
            let result = "";
            for (var i = 0; i < strings.length; i++) {
                result += strings[i];
                if (i < values.length) {
                    result += values[i];
                }
            }
            return result.toUpperCase();
        };

        var x = 1;
        var y = 3;
        var result = upper `${x} + ${y} is ${x + y}`;
        // strings = ["", " + ", " is ", ""]
        // values = [1, 3, 4]
        console.log("1 + 3 IS 4");
```

# Rest and Spread parameters
```
// REST
let doWork = function (name, ...numbers) {
            let result = 0;
            numbers.forEach((n) => {
                result += n;
            });
            return result;
        };
        let result = doWork("Scott", 1, 2, 3);
```

// SPREAD
```
     let doWork = (x, y, z) => {
        return x + y + z;
    };

    let result = doWork(...[1, 2, 3]);
    var arr = [1, 2, 3];
    let result2 = doWork(...arr);
    
    console.log(result);
    console.log(result2);
```
// SPREAD 
```
var a = [4, 5, 6];
var b = [1, 2, 3, ...a, 7, 8, 9];
console.log(b);
````

# Default parameters to functions 

```
  let doWork = (a = 1, b = 2, c = 3) => {
          return [a, b, c];
      };

      var [a, b, c] = doWork(5);
      
      console.log(a);
      console.log(b);
      console.log(c);
```
Also - show it works with undefined.  


# Object.is and Object.assign 
```
console.log(-0 === 0);
console.log(Object.is(-0, 0));

console.log(NaN === NaN);
console.log(Object.is(NaN, NaN));
```

REFERENCE mixins and the underscore library.
```
var shark = { 
   bite: function(target) {
     target.hurt = true;
     console.log('target hurt');
   } 
}

var person = {};

var laser = {
 
  pewpew: function(target) {
    target.exploded = true;
    console.log('target exploded');
  }
}

Object.assign(shark, laser);
shark.pewpew(person);
```

# Object.is
```
console.log(-0 === 0);
console.log(Object.is(-0, 0));

console.log(NaN === NaN);
console.log(Object.is(NaN, NaN));
```

# Object.assign
REFERENCE mixins and the underscore library.
```
var shark = { 
   bite: function(target) {
     target.hurt = true;
     console.log('target hurt');
   } 
}

var person = {};

var laser = {
 
  pewpew: function(target) {
    target.exploded = true;
    console.log('target exploded');
  }
}

Object.assign(shark, laser);
shark.pewpew(person);
```

# Property initializer shorthand

```
var group = 'BRDNUG User Group';
var date = '10/14/2015';
var topic = 'Fire up your transpilers';

var meetup = {
      group: group,
      date: date,
      topic: topic
};

console.log(meetup.group);
console.log(meetup.date);
console.log(meetup.topic);
```

# Method initializer shorthand 

```
var officeTips = {
  getTip: function() { return 'Whatever the issue, the problem is most likely management'; }  
}; 

console.log(officeTips.getTip());

NEXT SHORT HAND 

var officeTips = {
  getTip: () => { return 'Whatever the issue, the problem is most likely management'; }  
}; 

FINAL SHORT HAND

var officeTips = {
  getTip() { return 'Whatever the issue, the problem is most likely management'; }  
}; 

console.log(officeTips.getTip());
```

# Classes

```
var Employee = function() {}

Employee.prototype = { 
  doWork: function() {
    console.log('complete');
  }
};

var employee = new Employee();
employee.doWork();
```

```
class Employee2 {
   doWork() {
        console.log('complete');
   }
}

var employee2 = new Employee2();
employee2.doWork();

// SECOND EXAMPLE

class Employee2 {
     constructor(name) {
     this.name = name; 
   }
   doWork() {
        console.log(this.name);
   }
 }
 
 // THIRD EXAMPLE 
class Employee2 {
  
   constructor(name) {
     this._name = name; 
   }
   doWork() {
        console.log(this.name);
   }
   
   get name() {
     return this._name;
   }
   
   set name(value) {
     this._name = value;
   }
}

INHERITANCE 

var employee2 = new Employee2('Bob');
employee2.doWork();

 class BetterEmployee extends Employee2 {
   
   constructor(name, msg) {
     super(name);
     this.msg = msg;
   }
   
   display() {
     console.log(`${super.name} ${this.msg}`);
   }
 }
 
 var employee = new BetterEmployee('Bob', 'is better');
employee.doWork();
employee.display();
```

# Destructuring  

```
let x = 3;
let y = 4;
[x, y] = [y, x];

console.log(x + '' + y);
```

```
let doWork = () => {
    return [1, 3, 2];
};

let [, x, y, z] = doWork();

console.log(`${x} ${y} ${z}`);

// More in VS.
```
