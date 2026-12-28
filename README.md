Because I would always forget the `sed` syntax

# Installation
## Using flakes
Add the following to your `flake.nix`:
```nix
{
  inputs.kawaru.url = "github:n0op3/kawaru";
  
  # ...
}
```

## Using `nix profile`
```sh
nix profile add github:n0op3/kawaru
```

## From source
```sh
git clone https://github.com/n0op3/kawaru && cd kawaru && cargo install --path .
```
