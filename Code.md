Starting out this page will have commands for CLI and Git, it should progress to show other things such as HTML, CSS, JS and... you know, other stuff.

# CLI and GIT

### cat oceans.txt > continents.txt
`>`takes the standard output of the command on the left, and redirects it to the file on the right.
### cat oceans.txt >> continents.txt
`>>` takes the standard output of the command on the left and **appends** it to the file on the right.
### cat < lakes.txt
 `<` takes the standard input from the file on the right and inputs it into the program on the left.
### cat volcanoes.txt | wc
`|` is a "pipe". It takes the standard output of the command on the left and **pipes** it as a standard input to the command on the right. You can think of this as "command to command" redirection.
### alias pd="pwd"
`alias` command allows you to create keyboard shortcuts for commonly used commands
### cd Desktop/
`cd` takes you to a specified directory
### cd ..
The `..` takes you up a directory, the more periods the more directories up you go
### cp ada_lovelace.txt historical/
`cp` copies files or directories. In the above example we copy the file ada_lovelace.text and place it in the historical/ directory
### cp * satire/
The `*` selects all the files in the **current** directory. 
### cp m*.txt scifi
The `m*.txt` selects all files in the current directory starting with "m" and ending with ".txt" and then copies them to scifi/
### env
The `env` command stands for "environment", and returns a list of the environment variables for the current user.
### env | grep PATH
This is a command that displays the value of a single environment variable
### export USER="Jane Doe"
`export` makes the variable to be available to all child sessions initiated from the session you are in. This is a way to make the variable persist across programs.

#HTML
<p>Hyperlink &lt;a href="URL"> TEXT &lt;/a&gt; </p>
   <p> as a test <a href=https://github.com/Piglacquer/wiki/wiki> HOME </a><p> 

## Classes

### Multiple classes on the same item: 
`<div class="top grid">` can be accessed in CSS as `.top.grid{}` or if there were multiple `top` classes you could select all classes with `.top{}`

# JAVASCRIPT

## DATA TYPES
`Boolean` True or false
`Number` Any number, integer or floating point
`String` Any text
`Undefined` A space in memory that has nothing in it...yet
`Null` A space in memory that has been explicitly set to be empty
`Symbol`

###primitive data are data pieces that cannot be changed.

##WRITING CODE
`//` makes a single line comment
/* */ single or multiple line comment

