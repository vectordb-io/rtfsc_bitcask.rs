# overview
rtfsc of bitcask.rs

# build
```
cargo build
cargo build --release

```

# run
```
mkdir -p ./data
cargo run ./data
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.06s
     Running `target/debug/bitcask ./data`
> put k v
Successfully set key value pair
> put kk vv
Successfully set key value pair
> list keys
Keys: ["kk", "k"]
> get k
v
> get kk
vv
> exit
Bye for now...
```