Kawaru is a simple find-and-replace tool supporting both text and binary files

###### _Because I would always forget the `sed` syntax_

# Usage
```
Usage: kawaru [OPTIONS] <REGEX> <REPLACEMENT> [DIRECTORY]

Arguments:
  <REGEX>        Regex to match
  <REPLACEMENT>  Text to replace with
  [DIRECTORY]    Directory or file to run on, if none, runs in the current one

Options:
      --help
  -b, --binary             Whether to also replace the text in binary files
  -h, --hidden             Whether to alter hidden files
  -g, --git                Respects .gitignore and .git/info/exclude
  -e, --exclude <EXCLUDE>  Regex to exclude files
  -V, --version            Print version
```

# Installation
## Using flakes
Add the following to your `flake.nix`:
```nix
{
  inputs.kawaru.url = "github:typedRem/kawaru";
  
  # ...
}
```

## Using `nix profile`
```sh
nix profile add github:typedRem/kawaru
```

## From source
```sh
git clone https://github.com/typedRem/kawaru && cd kawaru && cargo install --path .
```
