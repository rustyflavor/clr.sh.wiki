You'd be crazy to paste an inscrutable mess like this in one of your scripts without evaluating it, so let's do that together. 

I've spent two or three mornings a week on this for the past three weeks, so like 15 cups of coffee have gone into five lines of bash. I feel like it's pretty bulletproof, but see for yourself! 

We'll start by looking at the current function as of commit [`0391803`](https://github.com/rustyflavor/clr.sh/blob/03918039f05bd4a141a099f9a6144be97cdd1e15/clr.sh). 

```bash
((BASH_VERSINFO[0]>3))&&clr(){ local i=$1 l=krgybmcw@ b g c s x
while c=${i::1};[ "$c" ]&&((g<11));do i=${i:1};b=30;case $c in +)s+=";1";;
=)s+=";22";;_)s+=";4";;-)s+=";24";;.)((g+=10));;[${l^^}])b=90;;& [${l^^}]|[$l])
x=${l%"${c,}"*};x=${#x};x=$((x<8?x+b+g:39+g));s+=";$x";((g+=10));esac;done;
printf %b "\e[${s#;}m";}||clr(){ :;} 
```

[It's so ugly, I love it!](https://www.youtube.com/watch?v=nStEvyBDNgo)

It doesn't look like it should work, does it?

Would you believe it has only one [shellcheck](https://www.shellcheck.net/) warning? The function itself passes in whole, but the outer compatibility check gives an [SC2015](https://www.shellcheck.net/wiki/SC2015) warning. (SC2015 is a "you might be confusing this with something else" warning, [but we are not](#compatibility-wrapper).)

## Some context

Before we dive into a line-by-line explanation, let's consider some properties of the standard 4-bit ANSI color parameters:

|                    | Black | Red | Green | Yellow | Blue | Magenta | Cyan | White | --- | Term Default
|--------------------|----:|----:|----:|----:|----:|----:|----:|----:|-|---:|
|clr.sh abbreviation | k   | r   | g   | y   | b   | m   | c   | w   | | @
|ANSI foreground     | 30  | 31  | 32  | 33  | 34  | 35  | 36  | 37  | | 39
|ANSI background     | 40  | 41  | 42  | 43  | 44  | 45  | 46  | 47  | | 49
|ANSI bright fg      | 90  | 91  | 92  | 93  | 94  | 95  | 96  | 97  | |
|ANSI bright bg      | 100 | 101 | 102 | 103 | 104 | 105 | 106 | 107 | |

The main shortcuts used in this function are inspired by two observations here:

* For any foreground color, the background version is the foreground version plus 10. 
* For any given hue, the bright version is the the normal version plus 60.

## Unfolding

If we ask bash's `type` builtin to show us the function, it will expand it and make it a lot easier to read:

```bash
$ type clr
clr is a function
clr ()
{
    local i=$1 l=krgybmcw@ b g c s x;
    while c=${i::1};
    [ "$c" ] && ((g<11)); do
        i=${i:1};
        b=30;
        case $c in
            +)
                s+=";1"
            ;;
            =)
                s+=";22"
            ;;
            _)
                s+=";4"
            ;;
            -)
                s+=";24"
            ;;
            .)
                ((g+=10))
            ;;
            [${l^^}])
                b=90
            ;;&
            [${l^^}] | [$l])
                x=${l%"${c,}"*};
                x=${#x};
                x=$((x<8?x+b+g:39+g));
                s+=";$x";
                ((g+=10))
            ;;
        esac;
    done;
    printf %b "\e[${s#;}m"
}
```

That is a lot easier to read, but the obscured variable names still might leave it quite hard to follow. 

It's a good illustration of the importance of descriptive variable names when you're not doing a wild minification experiment. 

So, let's take it on one command at a time.

## Line-by-line

### Compatibility Wrapper

Notice that the function isn't declared immediately, instead it's wrapped with a test like this:

```bash
(( BASH_VERSINFO[0] > 3 )) && clr(){ ... } || clr(){ :; } 
```

Since the function depends on some syntax and expansions introduced in Bash v4.0 (e.g. `;;&`, `${var^^}`), we don't want declaring it to blow up in incompatible versions. 

This test looks at bash's built-in `BASH_VERSINFO` array to make sure we're in a bash shell running major version 4 or higher. 

If we aren't, it skips declaring the function and instead declares a shim (dummy) function instead: 

`clr(){ :; }`

`:` is a synonym for the `true` builtin, which does nothing and tells the shell it should be satisfied with that (by returning exit code `0`).

The shim function will neutralize all the `$(clr ...)` calls in your script. In an incompatible version, instead of throwing errors or corrupting the output, we'll simply go without color codes and run colorlessly. 

And before you start shouting [`cmd1 && cmd2 || cmd3` is not a valid substitute for `if ... then ... else`](https://mywiki.wooledge.org/BashPitfalls#cmd1_.26.26_cmd2_.7C.7C_cmd3), yes, I know. In this case, if declaring the real function (`cmd2`) fails, we *want* `cmd3` to execute, so the "pitfall" is preferred over the `if`/`then`/`else` behavior here. 

### The Function Itself

```bash
clr ()
{
    local i=$1 l=krgybmcw@ b g c s;
```

Here we declare all our variables as local, so we don't inherit values for similarly-named variables from the calling script, or pollute its values with ours. 

The variables represent the following:

#### `i=$1`

`i` is our `i`nput, the first argument passed to the function. Why not `$*` or `$@`? Because we only need one argument, and we don't need to think about all the word splitting and expansions that come with those special parameters, useful as they may be for other purposes. 

#### `l=krgybmcw@`

`l` is our `l`ist of acceptable color symbols, in order of the ANSI color value. The ordering lets us do a neat trick later. 

#### `b g c s x`

`b` is our `b`rightness value. It will be 30 when we're dealing with normal colors and 90 when we're dealing with bright colors. 

`g` is our `g`round, fore`g`round or back`g`round. It starts `null`. It gets bumped up to `10` after we set a foreground so the next value will be in one of the background ranges. It is bumped up again to `20` after setting a background, so it doubles as a flag telling us we're done with color symbols. 

`c` holds a single `c`haracter from `i`nput at a time as we loop through them all. 

`s` will be filled with the part of the control `s`equence that will be placed between `\e[`...`m` after all the `i`nput is processed. 

`x` will be used to find the offset of the `c`haracter within the `l`ist for [dark magic](#xx8xbg39g). 

```bash
    while c=${i::1};
    [ "$c" ] && ((g<11)); do
```

Set `c` to the first character of `i`. Only loop while `$c` is not empty (otherwise no symbols left to process) and also `$g` is less than 11 (otherwise we've already set both foreground and background). 

```bash
        i=${i:1};
```

Remove the first character (the one we just stored in `$c`) from `$i`. 

```bash
        b=30;
```

Restore the base brightness increment in case we previously changed it to 90 while processing a bright color symbol. 

```bash
        case $c in
            +)
                s+=";1"
            ;;
            =)
                s+=";22"
            ;;
            _)
                s+=";4"
            ;;
            -)
                s+=";24"
            ;;
```

Add `;1` `;22` `;4` or `;24` to the `$s` control sequence for bold, un-bold, underline, and un-underline symbols respectively. 

```bash
            .)
                ((g+=10))
            ;;
```

If the symbol is `.`, increment the `$g` background indicator for the color value without adding anything to the control sequence. 

This allows skipping a foreground parameter when you want to change the background only in a control sequence and leave the foreground color unchanged.  

```bash
            [${l^^}])
                b=90
            ;;&
```

`${l^^}` is the `l`ist of color symbols, with all letters uppercased. In brackets as a case match, `[${l^^}]` tests whether `c` is in the set of capitalized letters from the `l`ist. 

It will also match `@` (uppercase @ is @) from the list, but that symbol gets special handling below.   

(Note that this is the only clause in the case statement with the `;;&` operator, so when we find a match we continue processing it against the next test.)

So, if the `c`haracter is an uppercase color symbol, we push the `b`rightness value up into the bright range. 

```bash
            [${l^^}] | [$l])
                x=${l%"${c,}"*};
                x=${#x};
                x=$((x<8?x+b+g:39+g));
                s+=";$x";
                ((g+=10))
            ;;
```

This is where the dark magic happens. 

#### [${l^^}] | [$l])

If the character is in either the uppercase version of the `l`ist, or the normal (lowercase) version of the `l`ist, we do the following.

#### x=${l%"${c,}"*};

Set `x` to the `l`ist (`krgybmcw@`) with lower case `$c` and everything after it chopped off. 

(Those quotes are necessary, without them the `${c,}` variable reference would be treated as a pattern instead of expanded.) 

For example, if the symbol in `$c` is `K` or `k`, we are left with an empty string. 

If `$c` is `B` or `b`, we are left with `krgy`.

If `$c` is `W` or `w`, we are left with `krgybmc`.

If `$c` is `@`, we are left with `krgybmcw`.

#### x=${#x};

Set `x` to the length of `x`. We don't actually want the partial list, we want its length, which gives us the offset of `$c` within `$l`. 

```
krgybmcw@
012345678
```

So our empty `$x` string when `$c` is `k`/`K` becomes `0`, the hue offset for black. 

Our `krgy` when `$c` is `b`/`B` becomes `4`, the hue offset for blue.

Our `krgybmc` when `$c` is `w`/`W` becomes `7`, the hue offset for white.

Our `krgybmcw` when `$c` is `@` becomes `8`, which gets special treatment in the next test.

#### x=$((x<8?x+b+g:39+g));

This is a ternary operation. `$((x<8?x+b+g:39+g))` returns the value of x+b+g if `x` is less than 8, and it returns the value of 39+g if `x` is 8 or more. 

So for the 8 valid colors (0 through 7), `x` is set to (color + brightness + background increment).

For example, when we are processing a `b` we'd get ( 4 + 30 + empty|10 ) for 34 or 44. When we are processing a `B` we'd get ( 4 + 90 + empty|10 ) for 94 or 104. Whether the background increment `$g` is empty or 10 is determined by whether we've set a foreground color already, as you'll see [below](#g10). 

For the `@` symbol, `x` is set to ( 39 + background increment ). (Remember, `\e[39m` is the code for setting the terminal default foreground color and `\e[49m` for the background.) Any other characters would return the same if they had made it through the `[${l^^}] | [$l])` test, but they didn't.

#### s+=";$x";

Finally, we have a color value, so we add it to the control sequence `$s`.

> **Update:** 
>
> ```
> x=$((x<8?x+b+g:39+g)); s+=";$x";
> ```
>
> has the same result as:
>
> ```
> s+=";$((x<8?x+b+g:39+g))";
> ```
>
> ... so I've collapsed them. 


#### ((g+=10))

Now we increment the `$g` background increment. 

If we just finished processing a foreground symbol, the next symbol will become a background color by adding 10. 

If we just finished processing a background symbol, `$g` will become 20 and fail the `((g<11))` test on the `while` loop so we can finish up.  

```bash
        esac;
```

End the case tests. 

Notice without a `*) ... ;;` clause, we don't have any handling for unrecognized characters. That's fine, we just want to discard them, which happened when we did `i=${i:1}` to chop it off before the case statement began. 

#### Final output

```
    done;
    printf %b "\e[${s#;}m"
}
```

Finally, return the `$s` string we've been building, sandwiched between `\e[` and `m`. The `%b` argument tells bash's native `printf` to convert that `\e` into a proper escape for us. 

Since bash doesn't have a native `join`-like function for putting a set of characters together separated by a delimiter like `;`, we've been putting a `;` at the start of every parameter we added. We'll end up here with `$s` set to something like `;1;34;104` which is one too many semicolons, so by using `${s#;}` we strip off the first one. 

What if we made it through the whole while loop without ever seeing a valid formatting or color symbol? Then `$s` will be empty, and we output `\e[m`. That's perfect, we get the ANSI reset-formatting signal for free!

## In closing

Big thanks to [/r/bash](https://old.reddit.com/r/bash/) for [lots of great tips and feedback](https://old.reddit.com/r/bash/comments/11sjtcu/ansi_coloring_function_for_bash_scripts_absurdly/).

I doubt many people will read this far, but even if nobody ever does it was a worthwhile effort. [Rubber duck debugging...](https://en.wikipedia.org/wiki/Rubber_duck_debugging) in the course of explaining how this thing works, I realized a bunch of ways to improve it (basically all [the commits](https://github.com/rustyflavor/clr.sh/commits/main/clr.sh) up to 20 March) and taught myself a lot about bash. 