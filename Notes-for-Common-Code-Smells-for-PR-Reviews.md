# Common Code Smells in TTT with AI Project

## bin/tictactoe

### Missing CLI Class

#### Problem: 

Student implements CLI logic directly in executable without encapsulating into class.

#### Comment: 

<pre>
Prefer to encapsulate CLI logic into a class. For example, the only code in your bin executable should be:

```ruby
#!/usr/bin/env ruby
       
require_relative '../config/environment'

TicTacToeCLI.new.call
```

And then you'd have a file: `lib/tic_tac_toe_cli.rb` with:

```ruby
class TicTacToeCLI
  def initialize
  end

  def call
   # Your game logic
  end
end
```

The code in your bin would generally just go in `call`.
</pre>

---

### CLI code co-mingled with project

#### Problem:

Student has appropriately short bin file, but calls places CLI logic in Game class


#### Comment:
<pre>
Great bin file, short length is ideal. However, we would prefer to see the CLI logic separated from the game logic in its own class (e.g. TicTacToeCLI). Splitting the interface from the implementation of the game allows for multiple interfaces (e.g. a web app) without requiring changes to the game code.
</pre>

---

## board.rb

### Reimplementing `reset!` method in `Board#new`

#### Problem

Student reimplements same logic already present in `reset!` method to initialize board

#### Comment:

<pre>
I would just call `self.reset!` here and delegate to that method to create the default empty board.
</pre>

---

### Instantiating `board` with `Array.new` in `Board#reset!`

#### Problem: 

Student uses `board = [" ", " ", etc] to create the board array in the `#reset!` method.

#### Comment: 

<pre>
Another way to instantiate an Array with `i` values is `Array.new(9, " ")` (see [Array.new](http://ruby-doc.org/core-2.2.0/Array.html#method-c-new)), where `9` is the number of elements in the array and `" "` is the default value for the elements. It's more concise and will prevent errors from repeatedly typing `" "`.
</pre>

---

### Not using `#all?` for `Board#full?`

#### Problem: 

Student implements `Board#full?` with anything besides the `all?` iterator.

`!cells.detect? {|cell| cell == " " || cell == nil}`

#### Comment:

<pre>
Use the most expressive and efficient iterator for a problem. `Board#full?` is asking if all elements are not empty strings. You can use logic that is symmetrical to those semantics with the [`#all?`](http://ruby-doc.org/core-2.2.3/Enumerable.html#method-i-all-3F) iterator.

`cells.all? {|cell| cell != " "}`

This is also more efficient in that the loop will stop after the iteration for which a cell is not empty.
</pre>

---

### Not using `#count` for `Board#turn_count`

#### Problem:

Student uses anything besides `Array#count?` to implement `Board#turn_count`

`cells.select { |cell| cell == "X" || cell == "O" }.count`

#### Comment:

<pre>
Use the highest level and most expressive iterator possible to solve a problem. [`count`](http://ruby-doc.org/core-2.2.0/Array.html#method-i-count) on the cells is perfect and the rest of this method is not needed. Entire body could read:

```ruby
def turn_count
  cells.count { |cell| cell == "X" || cell == "O" }
end
```
</pre>

---

### Student checks criteria for `Board#valid_move?` separately

#### Problem:

Student uses `if` statement, possibly with explicit boolean returns, to check the criteria for `#valid_move?`

#### Comment:
<pre>
Use 'and' operator (`&&`) to combine multiple logical expressions and utilize their implicit return value.
```
input.to_i.between?(1,9) && !taken(input)
```
</pre>

---

### Using two separate conditions for integer range in `Board#valid_move?`

#### Problem: 

In `#valid_move?`, student checks validity of selected position using two different integer checks:
`position.to_i > 0 && position.to_i < 10`

#### Comment:
<pre>
You can simplify checking the valid integer range, and make it more semantic, by using [`Comparable#between?`](http://ruby-doc.org/core-2.2.3/Comparable.html#method-i-between-3F).
`position.between?(1,9)`
</pre>

---

### attr_accessor duplicate methods `Board#cells` or `Board#cells=`

#### Problem:

Student uses attr_accessor, but redefines the methods in the class.

#### Comment:
<pre>
With `attr_accessor :cells`, this method is not needed. `attr_accessor` is a macro that automatically adds both the setter method and the getter method to your class for the selected attribute. In this case, both
```
def cells
  @cells
end
```
and
```
def cells=(cells)
  @cells = cells
end
```
have been included in your class through the `attr_accessor`.
</pre>

---

## game.rb

### Using `%` for `Game#current_player`

#### Problem:

Student uses modulo for odd or even calculation.

`@board.turn_count % 2 == 0 ? @player_1 : @player_2`

#### Comment:

<pre>
Use [`Integer#even?`](http://ruby-doc.org/core-1.8.7/Integer.html#method-i-even-3F) or [`Integer#odd?`](http://ruby-doc.org/core-1.8.7/Integer.html#method-i-odd-3F)

`@board.turn_count.even? ? @player_1 : @player_2`
</pre>

---

### Not using `detect` or returning out of `Game#won?` loop.

#### Problem:

Student will use `each` or any other iterator but then `return` based on an `if` statement within the loop to find who has won. For example:

```ruby
def won?
  winning_combo = nil
  WIN_COMBINATIONS.each do |combo|
    position_1 = @board.cells[combo[0]]
    position_2 = @board.cells[combo[1]]
    position_3 = @board.cells[combo[2]]

    if(position_1 == "X" && position_2 == "X" && position_3 == "X" || position_1 == "O" && position_2 == "O" && position_3 == "O")
      winning_combo = combo
    end
  end
  winning_combo 
end
```

#### Comment:

<pre>
You should never `return` from within a loop. If you need a return value from within a loop you need to use a higher level iterator or some sort of local variable. 

Consider this solution to a simpler problem of finding the even number in an array.

```ruby
the_even_number = nil
[1,2,3].each do |i|
  if i.even?
    the_even_number = i
  end
end
the_even_number
```

Instead of returning from within that loop, we flip the switch local variable `the_even_number` to the element in the array that made the if statement true. Then we leave `the_even_number` as the last line to ensure the return value. If no even numbers are present, `the_even_number` will remain nil.

But better, let's just use [`Enumerable#detect`](http://ruby-doc.org/core-2.2.3/Enumerable.html#method-i-detect)

```ruby
the_even_number = [1,2,3].detect do |i|
  i.even?
end
```
</pre>

---

### Avoid calling `Game#won?` twice in `Game#winner`

#### Problem:

Students will make two calls to `Game#won?`, once to figure out if the game has been won, and once to get the winning combination to order to return the token or player in that position.

```ruby
def winner
  !won? || draw? ? nil : @board.cells[won?.first]
end
```

#### Comment:

<pre>
Instead of calling `Game#won?` twice, consider using an if statement assignment. For example:

```ruby
if won = won?
  board.cells[won.first]
end
```

If `won?` returns true, then and only then will the local variable `won` be assigned, otherwise, the method will just abort with a false return value. But if `won` is assigned, we can use that variable instead of calling `won?` again within the if statement.
</pre>

---

## player.rb

### Using local variables to store return values in `Player#move`

#### Problem:

Student uses intermediate local variable (esp `#move` method) to store return value instead of just return implicit value of expression.

#### Comment:

<pre>
You don't need to store your return value in a local variable; just utilize the implicit return value of the expression.
```
def move(board)
  puts "Where would you like to move?"
  gets.chomp
end
```
</pre>

---

## General

### Including `.bundle` directory

#### Problem:

Student submits pull request with over 500 files changed because the `.bundle` directory was included.

#### Comment:
__Be sure to change both references to 'student' to the correct username.__
<pre>
Hi @student. Unfortunately, there were some extra files included in your submission that make it impossible to review your code. Could you please remove the `.bundle` directory and resubmit?
</pre>

---

### Not using implicit return values

#### Problem: 

Student explicitly returns the truthyness of a boolean expression.

`taken?(input) == true`

#### Comment: 

<pre>
Avoid equality comparisons with boolean literals, relying instead on the implicit return value of the boolean expression.
</pre>

OR

<pre>
Avoid returning boolean literals from `if` statements, relying instead on the implicit return value of the boolean expression.
</pre>

---

### Boolean ternary return values

#### Problem:

Student constructs a ternary that returns `true` or `false`.

`cells.none? {|cell| cell == " " || cell == nil} ? true : false`

#### Comment:

<pre>
Avoid using the ternary operator to return `true` and `false`. Instead, rely on the implicit boolean return value of the expression. 

`cells.none? {|cell| cell == " " || cell == nil}`
</pre>

---

### Use `!` negation to control the boolean return value.

#### Problem:

Student writes an expression that returns true when they want false and false when they want true and negates it with ternary or if statements.

`cells.detect? {|cell| cell == " " || cell == nil} ? false : true`

#### Comment:

<pre>
Reverse (or negate) the boolean with the `!` (bang) operator.

`!cells.detect? {|cell| cell == " " || cell == nil}`
</pre>

---

### Excessive whitespace

#### Problem:

Student leaves excessive whitespace at the end of a file

#### Comment:

<pre>
Look at all this whitespace... ![So much room for activities!](http://i.giphy.com/yrFrXTTTcHIY0.gif)
</pre>

---

### Explaining distributing negation

#### Problem:

Student writes code utilizing bang operator that would be clearer if negation was distributed.

#### Comment:
<pre>
We can simplify this method by distributing the negation. This might be a little confusing, but `!(a || b)` <=> `!a && !b` (this property is one of [DeMorgan's Laws](https://en.wikipedia.org/wiki/De_Morgan%27s_laws)).
</pre>
Also provide a code example.

---

### Class instance variables

#### Problem:

Student initializes an instance variable with class-level scope.

<pre>
class Board
  attr_accessor :cells
  @cells=[]
  def initialize
    reset!
  end
  ...
end
</pre>

#### Comment:
<pre>
Initializing `@cells` outside of an instance method context makes this a 'class instance variable' instead of a typical instance variable, which is probably not what you intended here. Class instance variables are only accessible through class methods. Instead, initialize your variable in the `initialize` or `reset` method.

See this [Ruby Monk explanation](https://rubymonk.com/learning/books/4-ruby-primer-ascent/chapters/45-more-classes/lessons/113-class-variables#magic_block-4477) for more details.
</pre>