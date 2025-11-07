# TOON-Go Implementation Guide

## Overview
This is a Go implementation of TOON (Token-Oriented Object Notation) v1.4 - a line-oriented, indentation-based text format that encodes JSON data with explicit structure and minimal quoting. The complete specification is in `SPEC.md`.

## Core Architecture Components

### Data Model (§2 in SPEC.md)
- TOON preserves the JSON data model: primitives (string, number, boolean, null), objects, and arrays
- Numbers must use canonical decimal form (no exponent notation in encoding, no leading/trailing zeros)
- Object key order must be preserved as encountered

### Essential Processing Pipeline
1. **Encoding Normalization** (§3): Host types → JSON data model → TOON text
2. **Decoding Interpretation** (§4): TOON text → JSON data model → Host types
3. **Root Form Discovery** (§5): Determine if document is object, array, or single primitive

### Key Implementation Areas

#### Parser Components Needed
- **Header Parser** (§6): Array headers like `users[2]{id,name}:` or `items[#3|]:`
- **String/Key Parser** (§7): Minimal quoting rules, escape sequences (`\\`, `\"`, `\n`, `\r`, `\t` only)
- **Object Parser** (§8): Indentation-based key-value pairs with colons
- **Array Parser** (§9): Three forms - inline primitives, tabular objects, expanded lists
- **Delimiter Handler** (§11): Comma (default), tab, pipe with scoping rules

#### Critical Parsing Rules
- **Indentation**: Fixed-size spaces only (default 2), no tabs for structure
- **Delimiters**: Active delimiter determined by closest array header scope
- **Quoting**: Strings quoted only when containing active delimiter, newlines, or leading/trailing whitespace
- **Array Forms**:
  - Inline: `tags[3]: web,api,go` 
  - Tabular: `users[2]{id,name}: \n  1,Alice\n  2,Bob`
  - Expanded: `items[2]: \n- item1\n- item2`

## Development Patterns

### Package Structure (Suggested)
```go
// Core types matching JSON data model
type Value interface{} // string | float64 | bool | nil | Object | Array
type Object map[string]Value
type Array []Value

// Parser components
type Parser struct {
    lines []string
    pos   int
    depth int
    activeDelimiter rune
}

// Encoder/Decoder interfaces
type Encoder interface { Encode(v Value) (string, error) }
type Decoder interface { Decode(text string) (Value, error) }
```

### Error Handling Conventions
- **Strict mode** (default): Enforce counts, indentation, delimiter consistency
- Return descriptive errors with line/column positions for parsing failures
- Distinguish between encoding normalization errors vs. syntax errors

### Testing Strategy
- Test canonical number formatting extensively (§2)
- Verify round-trip fidelity: `decode(encode(x)) == x`
- Test all three array forms with different delimiters
- Validate strict mode error conditions (§14 has authoritative checklist)
- Cross-reference with TOON spec examples in appendices

## Key Implementation Notes

### Number Handling
```go
// Encoding: canonical decimal form required
// 1e6 → "1000000", 1.5000 → "1.5", -0 → "0"
func formatCanonicalNumber(n float64) string

// Decoding: accept both decimal and exponent forms
// But reject leading zeros: "05" → string, not number
func parseNumber(token string) (float64, bool)
```

### Delimiter Scoping
- Document-level delimiter (default comma) for root scope
- Array headers declare active delimiter for their scope
- Quoting decisions based on active delimiter in current scope

### Root Form Detection
1. Check if first depth-0 line is valid array header with colon
2. If single line and not key-value format → single primitive
3. Otherwise → object (including empty document → `{}`)

## File Organization
- `SPEC.md`: Complete v1.4 specification (1261 lines) - reference this for all implementation details
- `go.mod`: Module declaration for `github.com/connor-davis/toon-go`
- Future structure likely: `parser/`, `encoder/`, `decoder/`, `types/`, `testdata/`

## Critical Conformance Points
- Encoders MUST use LF line endings and canonical number format
- Decoders MUST preserve array order and object key order
- Strict mode MUST validate counts match actual array lengths
- Only 5 escape sequences allowed: `\\`, `\"`, `\n`, `\r`, `\t`
- Indentation MUST use spaces only, consistent sizing per level