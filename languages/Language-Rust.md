### Versions

- 1.33
- 1.36 (Rust 2018)

### Test Frameworks

Rust kata uses builtin `#[test]`.

```rust
pub fn add(x: i32, y: i32) -> i32 { x + y }
```
tests will be a child module.
```rust
#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn adds_i32() {
        assert_eq!(add(1, 1), 2);
    }
}
```

### Timeout
12 seconds

### Packages

#### 1.33

- `rand`: `0.6.5`
- `num`: `0.2.0`
- `chrono`: `0.4.6`
- `itertools`: `0.8.0`
- `lazy_static`: `1.2.0`
- `regex`: `1.1.0`
- `text_io`: `0.1.7`
- `serde`: `1.0.88`
- `serde_json`: `1.0.38`
- `serde_derive`: `1.0.88`

#### 1.36

- `rand`: `0.7.0`
- `num`: `0.2.0`
- `chrono`: `0.4.6`
- `regex`: `1.1.0`
- `text_io`: `0.1.7`
- `serde`: `1.0.88`
- `serde_json`: `1.0.38`
- `serde_derive`: `1.0.88`
- `itertools`: `0.8.0`
- `lazy_static`: `1.2.0`
- `quickcheck`: `0.8`
- `quickcheck_macros`: `0.8`


### Services

None
