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
- rand

#### 1.25/1.33
- rand (1.25 has `0.4`, 1.33 has `0.6`)
- num
- chrono
- itertools
- lazy_static
- regex
- text_io
- serde
- serde_json
- serde_derive

### Services
None
