### Versions

- 1.36 (Rust 2018)
- 1.44 (Rust 2018)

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

#### 1.36

- `chrono`: `0.4.6`
- `itertools`: `0.8.0`
- `lazy_static`: `1.2.0`
- `num`: `0.2.0`
- `quickcheck`: `0.8`
  - `quickcheck_macros`: `0.8`
- `rand`: `0.7.0`
- `regex`: `1.1.0`
- `serde`: `1.0.88`
  - `serde_derive`: `1.0.88`
  - `serde_json`: `1.0.38`
- `text_io`: `0.1.7`

#### 1.44

- `bit-set`: `0.5.2`
- `chrono`: `0.4.11`
- `itertools`: `0.9.0`
- `lazy_static`: `1.4.0`
- `num`: `0.2.1`
- `quickcheck`: `0.9.2`
  - `quickcheck_macros`: `0.9.1`
- `rand`: `0.7.3`
- `regex`: `1.3.9`
- `serde`: `1.0.111`
  - `serde_derive`: `1.0.111`
  - `serde_json`: `1.0.53`
- `text_io`: `0.1.8`


### Services

None
