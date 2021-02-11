# Command System 
The command system in Ships Core takes a page out of the Sponge API 1-7 command system in that you specify your arguments and then in the run function you can get the object you wish to use instead of needing to parse every string argument in the command. 

## CommandArgument<?>

A command argument is only part of a command. Simply only a single argument that is expected for the command.

The command argument is designed to parse the argument into a object for use on the actual command as well as provide the suggestions for the end user. 

### Parsing 

Parsing a argument is the main part of a command argument. Parsing is the idea of converting a word (or multiple words) into a data format that makes it easier for working with. 

So for example, if the command expects a Integer and the user type `2` the command would see this as a String which isn't useful for mathematics. Therefore the Integer Argument converts the string into a integer automatically before the command code is executed. Therefore the command gets the integer data format when requesting this argument. 

Integers may sound simple, so whats the point? Well when it comes to more advanced data points such as a array of Ships in the middle of the command then command arguments come in really handy. Plus its also a lot neater not to have all the code conversation directly in the command code. 

####Example 
In this example we use the example of parsing a Integer. 

When implementing the command argument you will get a function similar to the following. 

```java
public Map<T, Integer> parse(CommandContext command, CommandArgumentContext<T> argumentContext) {
    
}
```

The return type is a `Map<T, Integer>` with the key being the object with the Integer being how many words you have used. 

For the mean time, we will keep the value at 1 as we are only handling a single word (or in this case number). 

If you are unable to parse the argument then you should throw a IOException with the message provided in the Exception being a friendly way on what went wrong. 

The CommandContext is all known information about the command including the results of previous command arguments and the original string variant of the command. 

CommandArgumentContext<T> is all known information about the argument you are attempting to handle. 

```java
public Map<T, Integer> parse(CommandContext command, CommandArgumentContext<T> argumentContext) { 

    String word = context.getCommand()[argument.getFirstArgument()];
    try{
        return new AbstractMap.SimpleImmutableEntry<>(Integer.parseInt(word), 1);
    }catch (NumberFormatException e){
        throw new IOException("'" + word + "' is not a number");
    }
}
```

## Suggestions

Suggestions are handled within the argument itself. This is similar to Bukkit's and Sponge's (API 7) way of handling suggestions. 

You are given the same parameters as the run function, however instead of returning the value, you are required to return a list of strings. 

The CommandContext even when in suggesting mode will attempt to parse the arguments within the command and therefore you can get the values of the arguments before. 

Before writing your implementation of suggestions, please note that if two commands have the same arguments until your argument, the suggestions of your argument and the other argument will be combined and therefore if the other argument has lots of argument suggestions then your argument suggestions may not be shown as Minecraft client can only show a limited amount on screen at once. 


```java
public List<String> suggest(CommandContext context, CommandArgumentContext<T>) {
}
```

Note how you must return a list of strings, no exceptions can be thrown to get out of this one. 

If you know that you can not suggest anything then return a `Collections.emptyList()`. 

In the following example, I will be using the example of a boolean state and therefore the only acceptable arguments is either `true` or `false` and therefore we should suggest these. 

```java
public List<String> suggest(CommandContext context, CommandArgumentContext<Boolean>) {
    String word = context.getCommand()[argument.getFirstArgument()].toLowerCase();
    List<String> suggestions = new ArrayList<>();
    if("true".startsWith(word)){
      suggestions.add("true");
    }
    if("false".startsWith(word)){
      suggestions.add("false");    
    }
    return suggestions;
}
```

In this example if the user has not provided any text, the variable of `word` would be a empty string and therefore both if statements would pass resulting in the end result being a array with both `true` and `false` in. However if the variable word is `tr` then only the first if statement would pass, resulting in the only suggestion being `true`. 

## Provided arguments 
Ships Core isn't mean and expects you to design multiple command arguments even for arguments such as boolean and integer. Instead its nice and provides you with them free of charge. 

### Integer argument 

```java
new IntegerArgument(String id);
```

The integer argument does not provide any suggestions, but simply converts a single word into a whole number. 

#### Boolean Argument 

```java
new BooleanArgument(String id);
```
Simply converts a single argument into a Boolean and suggests true or false. 

#### ENUM Argument 

```java
new EnumArgument(String id, class<T extends Enum> class);
```

Converts a single argument into a enum value with all entries within the enum being suggested. 

#### Optional Argument

```java
new OptionalArgument(CommandArgument<T> argument, T defaultValue);
```

By default, all arguments must be satisfied within a command for it to be executed. The Optional argument is a exception to that rule whereby if the argument is not satisfied, it instead uses the default value as its parsed value. 

####Remaining arguments 

```java
new RemainingArguments(CommandArgument<T>... arguments);
new RemainingArguments (Collection<CommandArgument<T>> arguments);
```

Remaining arguments parses every single word left by using any of the provided command arguments to parse the value. The limitation is that the parsed value must be the same in all arguments. 

#### Mapped Argument 

```java
new MappedArgument(CommandArgument<J> argument, Function<J, T> mapper);
```
If you require an argument to return a value similar to what it actually returns then you can use the Mapped argument which simply parses and suggests using the provided argument however then maps the parsed argument to the datatype that you require. This solves the issue of all values being the same with the Remaining Argument 

#### ExactArgument 

```java
new ExactArgument(String id);
new ExactArgument (String id, boolean caseSensitive, String... toMatch);
```

The exact argument is used to seperate out your command from another command. If any of the `toMatch` values is typed as the argument then it passes (if created using the id only, this means that its not case sensitive and the to match is the id itself). 

The parsed value is the string that was used to pass the argument with the suggestions being the `toMatch`. 

#### Block Type Arguments

The Block Type argument has 3 different types of arguments depending on your use case. 

If you just want a single block type then its very simple. 

```java
 new BlockTypeArgument(String id);
```

However if your wanting multiple block types, then we would recommend BlockTypesArgument as this combines both the single BlockType argument (only for multiple entries) and block groups (which is below). 

```java
    new BlockTypesArgument(String id);
```

In Bukkit there are groups of materials, this is not actually part of Minecraft code, its just something Bukkit has added as they have the benefit of knowing all the materials. As Ships Core is designed for vanilla Minecraft but can run on a Forge server some blocks have been grouped together. We have allowed for implementation groups to be received too. To get a block group in command argument is very simple. It only accepts a single Block Group so it can be combined with the Remaining Arguments argument for multiple. 

```java
    new BlockGroupArgument(String id)
```

