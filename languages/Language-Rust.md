### Versions

- 1.15
- 1.25

### Test Frameworks

Rust kata uses builtin `#[test]`.

#### 1.15

```rust
// pub is optional
pub fn add(x: i32, y: i32) -> i32 { x + y }
```

```rust
#[test]
fn adds_i32() {
  assert_eq!(add(1, 1), 2);
}
```

#### 1.25

```rust
// pub is required. avoids "warning: function is never used:"
pub fn add(x: i32, y: i32) -> i32 { x + y }
```
tests will be a child module.
```rust
#[cfg(test)]
mod tests {
  use add; // or use super::*;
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

#### 1.25
- rand
- num
- chrono
- regex
- text_io
- serde
- serde_json
- serde_derive

### Services
None
