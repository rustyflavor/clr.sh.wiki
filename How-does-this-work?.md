# How does this thing work?

Let's start by looking at the current function as of commit [`4d7c081`](https://github.com/rustyflavor/clr.sh/commit/4d7c081c243b3b9870738d68d4a7bac45823c907). 

```bash
[ ${BASH_VERSINFO[0]} -ge 4 ]&&clr(){ local i=$1 l=krgybmcw@ b g c s
while c=${i::1};[ "$c" ]&&((g<11));do i=${i:1};b=30;case $c in +)s+=";1";;
=)s+=";22";;_)s+=";4";;-)s+=";24";;.)((g+=10));;[${l^^}])b=90;;& [${l^^}]|[$l])
x=${l%"${c,}"*};x=${#x};x=$((x<8?x+b+g:39+g));s+=";$x";((g+=10));esac;done;
printf %b "\e[${s#;}m";}||clr(){ :;} 
```

[It's so ugly, I love it!](https://www.youtube.com/watch?v=nStEvyBDNgo)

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

* For any given hue, the bright version is the the normal version plus 10.
* For any foreground color, the background version is the foreground version plus 60. 

## Unfolding

If we ask bash's `type` builtin to show us the function, it will expand it and make it a lot easier to read:

```bash
$ type clr
clr is a function
clr ()
{
    local i=$1 l=krgybmcw@ b g c s;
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

## Play-by-play

### Compatibility Wrapper

Notice that the function isn't declared immediately, instead it's wrapped with a test like this:

```bash
[ ${BASH_VERSINFO[0]} -ge 4 ] && clr(){ ... } || clr(){ :; } 
```

Since the function depends on some syntax and expansions introduced in Bash v4.0 (e.g. `;;&`, `${var^^}`), we don't want declaring it to blow up in incompatible versions (or other shells). 

This test looks at bash's built-in `BASH_VERSINFO` array to make sure we're in a bash shell running major version 4 or higher. 

If we aren't, it skips declaring the function and instead declares a shim (dummy) function instead: 

`clr(){ :; }`

`:` is a synonym for the `true` builtin, which does nothing and tells the shell to be happy about it (returns exit code `0`).

The shim function will neutralize all the `$(clr ...)` calls in your script. In an incompatible shell, instead of throwing errors or corrupting the output, we'll simply go without color codes and run colorlessly. 

And before you start shouting [`cmd1 && cmd2 || cmd3` is not a valid substitute for `if ... then ... else`](https://mywiki.wooledge.org/BashPitfalls#cmd1_.26.26_cmd2_.7C.7C_cmd3)!, yes, I know. In this case, if declaring the real function (`cmd2`) fails, we *want* `cmd3` to execute, so the "pitfall" is the preferred behavior here. 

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

#### `b g c s`

`b` is our `b`rightness value. It will be 30 when we're dealing with normal colors and 60 when we're dealing with bright colors. 

`g` is our `g`round, fore`g`round or back`g`round. It starts `null`. It gets bumped up to `10` after we set a foreground so the next value will be in the background ranges. It is set to `20` after setting a background, so it doubles as a flag telling us we're done with color symbols. 

`c` holds a single `c`haracter from `i`nput at a time as we loop through them all. 

# TO BE CONTINUED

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