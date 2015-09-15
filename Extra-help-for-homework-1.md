Please make sure the run `git pull origin` on the master branch of your clone repo to update the rspec tests.
* Part 1 Fun With Words and Strings

    * Transform all strings to the same "format" can help identify anagrams: 
    ```ruby
    "Hello World!".downcase.chars.sort.join('') #=> " !dehllloorw"
    ```
    * Add elements to array: 
    ```ruby
    ['one', 'two']<<'three' #=> ["one", "two", "three"]
    ['one', 'two'].push('three') #=> ["one", "two", "three"]
    ```
* Part 3 Rock-Paper-Scissors

    * A player with a strategy, e.g. `['Me', 'P']`, can be treated as a tournament. The winner is the player herself. To test the case you can use `kind_of?` method:
    ```ruby
    ['Me', 'P'].first.kind_of?(Array) #=> false
    [['Me', 'P'], ['You', 'S']].first.kind_of?(Array) #=> true
    ```
    * To raise/throw an exception with a custom message you can use:
    ```ruby
    raise NoSuchStrategyError, "Strategy must be one of R,P,S"
    ```
* Part 4 is challenging, but you can find many solutions posted online. Don't just copy and paste the solutions; try to understand them. Here is [one](http://www.richardshin.com/attr_accessor_with_history/) with a good explanation.