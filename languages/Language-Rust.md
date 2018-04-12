### Versions

- 1.15
- 1.23 (might be updated to 1.25 soon)

### Test Frameworks
Rust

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

#### 1.23

```rust
// pub is required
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

#### 1.23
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
