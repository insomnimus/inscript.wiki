# What Is It?

Inscript is a command configuration language that has features similar to make and cron. 
It has its own easy to learn syntax, which will be covered in this document.

## Features

-	Have several commands running at once.
-	Redirect standard error/output/input of any command.
-	Have any command run at specified intervals.
-	Run any command specified amount of times.
-	Set the directory where the command will be ran.

Sounds dull or uninteresting? Thats probably because i'm not good at writing wiki pages but bear with me, inscript can be very useful.
Also; you should be aware that inscript is not a programming language (or rather, not a turing complete language), but a markup language.

# Getting Started

If you haven't already, install inscript by following one of the steps below:

	go get -u -v github.com/insomnimus/inscript

or

	git clone https://www.github.com/insomnimus/inscript.git
	cd inscript
	# if you have gnu make
	make all
	# or you can just do:
	# go install

After these steps, you should have inscript binary located under $GOPATH/bin or $GOBIN, depending on if you set the go bin env variable.

# Syntax

An inscript file, _lets call it an inscription_, basically tells inscript how to run commands.
Inscript doesn't have any built-in commands so these commands will be executables such as ls, awk, sed etc.

### Note for the Windows Users

Windows does not have many tools that do one thing but do it well, so most of the commands are built into the shell (powershell, cmd.exe).
For that reason i suggest you install some UNIX tools, [scoop](https://github.com/lukesampson/scoop) has you covered.

## Commands

Inscript has two kinds of commands:

-	Inline commands, these are ran with no configuration (you can have prefix modifiers, we'll get to them later).
-	Command blocks, these are commands you can configure.

An inline command follows the syntax `<command> [arguments...]`.
They can have prefixes that modify the behaviour such as setting the stdout to the scripts stdout etc.

A command block has the syntax below:

```
@ <command> [arguments...] {
	[field1]:= [value1]
	[field2]:= [value2]
}
```

Command blocks must start with the '@' character, then a command, and then a block that is wrapped by '{' and '}'.
Inline commands shouldn't contain those characters without quotation marks (if the @ character occurs inside a text, it's okay. i.e. example@domain.com).

Commands in inscript are asynchronous by default, meaning that they will be ran at the same time unless specified otherwise.

#### Example Inline Command

`go run main.go`

The command above is a perfectly valid inscript line.
Here're some things to be aware of:

-	By default, every command is asynchronous.
-	By default, every command is silent, meaning the stdin/stdout/stderr are not connected to anything.

#### Example Command Block

```
@ echo "hello" {
	stdout:= hello.txt
	every:= 1m
}
```

All the defaults that apply to inline commands also apply to command blocks.

## Command Block Fields

As of now, inscript command blocks support the following fields:

-	dir: the working directory where the command will be ran. Relative paths should be avoided, although they work. Defaults to the working directory of the calling process.
-	sync: a boolean value indicating if the command should be ran synchronously. Defaults to false.
-	stdout: The standard output stream of the command. Can be set to `!stdout` or `!stderr`for the scripts output/error streams. Values other than those two will be considered a file. Defaults to none.
-	stderr: The standard error stream of the command. Can be set to `!stderr` or `!stdout` for the scripts stderr/stdout. Values other than those two are considered to be a file. Defaults to none.
-	stdin: The commands input stream. Can be set to `!stdin` for the scripts input stream. Values other than `!stdin` will be treated as files. Defaults to none.
-	every: a duration longer than 30 seconds to run the command periodically. Defaults to 0 (no period). The format is `<integer><unit first letter>`, for example `100m`.
-	times: A positive integer specifying how many times the command should be ran. 0 means once. Defaults to 0.

Some of the fields may be set using prefixes.

## Command Prefixes

You can set some defaults to a command without having to use a command block for every configuration.
This can be accomplished by using command prefixes.
There're three prefixes available for now:

-	':' # wait for the command to complete, same as `sync:=true`.
-	'!' # set the commands stdout and stderr to the scripts stdout and stderr.
-	'+' # set the commands stdin to the scripts stdin, same as `stdin:=!stdin`.

Prefixes may be used with any command, including block commands.
Prefixes must be attached to the command, as in, do not put spaces between the prefix and the command.

#### Example Command With Prefixes

Lets say you need the script to sleep a while before continuing to the next command, you could use the `sleep` command (provided with any UNIX-like system).
It's important to tell inscript to wait for the command to exit here, because, again, the default behaviour is to launch any command concurrently.
Now you could accomplish this by doing it like this:

```
@ sleep 90 {
	sync:= true
}
```

But this is unnecessarily verbose and not practical.
Instead, you could accomplish the same by using a prefix:

`:sleep 90`

Both commands do the same.

Another scenario: you want to print some status message after completing a time consuming job.
Since, by default, all commands are silent, you may do it like this:

```
# <time consuming command>

@ echo "<time consuming command> is done!" {
	stdout:= !stdout
}
```

I don't have to tell you how stupid it looks at this point. Lets do it properly!

```
# <time consuming job>

!echo "<time consuming job> is done!"
```

There, much more concise and clean.

You can set the same thing with the standard input field by using '+' prefix.

## Strings

Inscript has 2 kinds of strings:

-	Quoted strings: single, double or backtick quoted strings.
-	Regular text: anything else that is not a special character.

So you have 4 different options in total.

### Regular Strings

A regular string is just a text, for example `asdf`.
Variable expansion is done to the strings in this form.

```
!echo $PATH # prints the value of the PATH env variable
```

Spaces and new lines may be escaped to not break the string:

```
!echo multi\
line
# echoes: "multiline"
```

### Single and Backtick Quoted Strings

A string wrapped with a single quote ('') or a backtick (\`) is taken literally.

These strings may span multiple lines but escape sequences are not parsed (except the quote, which you can escape with a \\).

```
!echo `this is
a multiline
string`
```

Outputs:

```
this is
a multiline
string
```

Variable expansion is not applied to single/backtick quoted strings.

```
!echo '$PATH' # output: $PATH
```

### Double Quoted Strings

A double quoted string is any text wrapped with double quotes (").

A double quoted string may span multiple lines, have escape sequences and variable expansion.

```
!echo "this is
\t a double quoted (\")
\t string"
```

Output:

```
this is
	 a double quoted (")
	 string
```

Recognized escape sequences are;

```
\a # alert (bell)
\b # backspace
\f # form feed
\n # new line (lf)
\r # carriage return
\t # horizontal tab
\v # vertical tab
\\ # backslash (\)
\0NNN # the character whose ASCII code is NNN (octal)
\xHH # the character whose ASCII code is HH (hex)
\uHHHH # the character whose unicode code is HHHH (hex)
\" # a double quote
```

## Variables

You can set some variables, later to be used as if they were environment variables with the `name:=value` syntax.

```
interval:= 25m # 25 minutes

@ !echo "$interval has passed!" {
	every:= $interval
}
```

Command line arguments past to inscript are passed down to the script, available as `$0, $1... $n` where $0 is the scripts name.

A caveat:

Variables are treated as temporary env variables for the script and every command within, so it's possible to shadow actual environment variables and the variables set will be passed to the child processes as an environment variable.
So, don't do this unless you want the $PATH to be modified:

`PATH:=/path/to/some/file`

Note that these only affect the script, variables don't really modify actual environment variables so they are safe to use.

## Directives

Inscript recognizes directives in the form of special comments.
The syntax for a directive is this:

`# <field=val>`

And the '<' and '>' are required to be at the beginning and the end of the text to be considered a directive.
A line must only contain a directive comment in order to be recognized as a directive.

Directives are an alternative way to set default fields for the rest of the script.
Perhaps the best way to describe them would be through an example, so lets see one!

```
# have every command run linearly
# <sync=true>

!echo "going to sleep, good night!"
sleep 2880 # 8 hours
!echo "good morning!"
```

You can set any field with directives except the 'every' and the 'times' fields.

You can reset a directive by setting it to "" or simply not setting it to anything like so:
`# <dir=>`
