### Versions

- 1.15
- 1.25
- 1.33

### Test Frameworks

Rust kata uses builtin `#[test]`.

#### 1.15

```rust
pub fn add(x: i32, y: i32) -> i32 { x + y }
```

```rust
#[test]
fn adds_i32() {
    assert_eq!(add(1, 1), 2);
}
```

#### 1.25/1.33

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

#### 1.15

- `rand`: `0.3`

#### 1.25

- `rand`: `0.4.2`
- `num`: `0.1.42`
- `chrono`: `0.4`
- `itertools`: `0.8.0`
- `lazy_static`: `1.2.0`
- `regex`: `0.2.6`
- `text_io`: `0.1.7`
- `serde`: `1.0.27`
- `serde_json`: `1.0.9`
- `serde_derive`: `1.0.27`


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

### Services

None
