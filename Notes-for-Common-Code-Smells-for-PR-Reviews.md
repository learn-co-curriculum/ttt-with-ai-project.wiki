# Common Code Smells in TTT with AI Project

## 1. Missing CLI Class

Problem: Student implements CLI logic directly in executable without encapsulating into class.

### Comment: 

<pre>
Prefer to encapsulate CLI logic into a class. For example the only code in your bin executable should be:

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

The code in your bin would generally just go in call.
</pre>

## 2. Instantiating `board` with `Array.new`

Problem: 

Student uses `board = [" ", " ", etc] to create the board array in the `#reset!` method.

Comment: 

<pre>
Another way to instantiate an Array with `i` values is `Array.new(9, " ")` ([Array.new](http://ruby-doc.org/core-2.2.0/Array.html#method-c-new)) where `9` is the amount of elements in the array and `" "` is the value for the elements. It's more concise and will prevent errors from typing `" "`.
</pre>

Note: Pay attention to a student not using `self.reset!` in `Board#initialize` and reimplemting their logic as demonstrated below

![Not using self.reset](https://dl.dropboxusercontent.com/s/a3izf0787j7bzow/2016-01-18%20at%2012.03%20PM.png)

## 3. Not using implicit return values

  Problem: 

    Student explicitly returns the truthyness of a boolean expression.

    `return cells.detect {|cell| cell == " " || cell == nil}`

  Comment: 

    Prefer implicit return values of boolean statements.

## 4. Boolean ternary return values

  Problem:

    Student constructs a ternary that returns true or false.

    `cells.none? {|cell| cell == " " || cell == nil} ? true : false`

  Comment:

    Use the implicit boolean return value of the expression instead of adding the ternary. 

    `cells.none? {|cell| cell == " " || cell == nil}`

## 5. Use `!` negation to control the boolean return value.

  Problem:

    Student writes an expression that returns true when they want false and false when they want true and negates it with ternary or if statements.

    `cells.detect? {|cell| cell == " " || cell == nil} ? false : true`

  Comment:

    Reverse (or negate) the boolean with the `!` (bang) operator.

    `!cells.detect? {|cell| cell == " " || cell == nil}`

## 6. Not using `all?` for `#full?`

  Problem: 

    Student implements `Board#full?` with anything besides the `all?` iterator.

    `!cells.detect? {|cell| cell == " " || cell == nil}`

  Comment:

    Use the most expressive and efficient iterator for a problem. `Board#full?` is asking if all elements are not empty strings. You can use logic that is symmetrical to those semantics with the [`#all?`](http://ruby-doc.org/core-2.2.3/Enumerable.html#method-i-all-3F) iterator.

    `cells.all? {|cell| cell != " "}`

    This is also more efficient in that the loop will stop after the iteration for which a cell is not empty.

## 7. Not using `#count?` for `Board#turn_count`

  Problem:

    Student uses anything besides `Array#count?` to implement `Board#turn_count`

    `cells.select {|cell| cell == "O" || cell == "X"}.count`

  Solution:

    Use the highest level and most expressive iterator possible to solve a problem. [`count`](http://ruby-doc.org/core-2.2.0/Array.html#method-i-count) on the cells is perfect and the rest of this method is not needed. Entire body could read:

    ```ruby
    def turn_count
      cells.count {|cell| cell == "O" || cell == "X"}
    end
    ```

## 8. Using `%` for `Game#current_player`

  Problem:

    Student uses modulo for odd or even calculation.

    `@board.turn_count % 2 == 0 ? @player_1 : @player_2`

  Comment:

    Use [`Integer#even?`](http://ruby-doc.org/core-1.8.7/Integer.html#method-i-even-3F) or [`Integer#odd?`](http://ruby-doc.org/core-1.8.7/Integer.html#method-i-odd-3F)

    `@board.turn_count.even? ? @player_1 : @player_2`