# Development Guidelines

This document provides guidance for working with code in this repository.

## Test Conventions

### Libraries

Use the following testing libraries consistently across all tests:

- **github.com/stretchr/testify** - For assertions (`assert`, `require`)
- **github.com/google/go-cmp** - For comparing complex objects with readable diffs

### Assertions

Use `assert` for non-fatal assertions and `require` for fatal assertions:

```go
import (
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestExample(t *testing.T) {
    // Use require when the test cannot continue if the assertion fails
    result, err := doSomething()
    require.NoError(t, err)
    require.NotNil(t, result)

    // Use assert for non-fatal checks
    assert.Equal(t, expected, result.Value)
    assert.Len(t, result.Items, 3)
}
```

### Object Comparison

Use `cmp.Diff` from go-cmp for comparing complex objects:

```go
import "github.com/google/go-cmp/cmp"

func TestObjectComparison(t *testing.T) {
    want := SomeStruct{...}
    got := computeResult()

    if diff := cmp.Diff(want, got); diff != "" {
        t.Errorf("Result mismatch (-want +got):\n%s", diff)
    }
}
```

### Table-Driven Tests

Use table-driven tests with descriptive test names:

```go
func TestFeature(t *testing.T) {
    tests := []struct {
        name    string
        input   Input
        want    Output
        wantErr bool
    }{
        {
            name:  "valid input produces expected output",
            input: Input{...},
            want:  Output{...},
        },
        {
            name:    "invalid input returns error",
            input:   Input{...},
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := Process(tt.input)
            if tt.wantErr {
                assert.Error(t, err)
                return
            }
            require.NoError(t, err)
            assert.Equal(t, tt.want, got)
        })
    }
}
```

## Commit Conventions

**MUST: Before any commit, review all changes and deeply analyze whether anything can be simplified and clarified.** Write simple, normalized code. A function name must describe what it returns or does - a "patch" is a patch, a "patched object" is not a patch.

Follow the commit message format:

```
area/subarea: short description

Longer description if needed.

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>
```

## Testing Requirements

**CRITICAL: Tests MUST be green before marking any task complete. NO EXCEPTIONS.**

A task involving code or test changes is NOT done until:
1. All relevant tests pass (unit, envtest, or e2e as appropriate)
2. You have actually run the tests and seen them pass
3. Never mark a task complete based on "should work" - verify it works

**You MUST run tests before committing any code changes.** There is no value in adding or changing tests without verifying they pass.

- **Unit tests**: Run `make test` for any code changes
  ```

Never commit test changes without running them first.

## Code Style

- Keep functions focused and small
- Prefer explicit over implicit
- Avoid over-engineering - implement what's needed now
- Add comments only where the logic isn't self-evident
- Preserve existing formatting unless changing semantics
- Reading from a nil map returns zero value (no panic) - only initialize before writing
- Wire context through function calls - only top-level functions (main, CLI commands) should use `context.Background()`; all other functions must accept and propagate context from callers
