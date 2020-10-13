# Example

Grammar of tree format:

```tree
tree .is .optional .list_of line

line .is .sequence
	.optional indent
	.optional nodes
	new_line

nodes .is .sequence
	.optional .list_of struct
	.optional data
	.with_delimiter space

struct .is .list_of .byte
	.except special

data .is .sequence
	data_prefix
	.optional .list_of .byte
		.except new_line

special .is .any_of
	new_line
	data_prefix
	indent
	space

new_line .is .byte \0A
indent .is .list_of .byte \09
data_prefix .is .byte \5C
space .is .byte \20
```

# Vocabulary

## .is

Predicate marker. Left-side name can be replaced by right-side expression. Example: 

```
buffer .is .list_of byte
```

## .byte

Any byte:

```
bool .is .byte
```

Or concrete byte if has hex-data inside:

```
line_feed .is .byte \0A
```

## .sequence

Fixed sequence of sub patterns. Example:

```
indent .is .sequence
	space
	space
```

## .set_of

Onordered sequence of sub patterns. Example:

```
border_style .is .set_of
	length
	line_style
	color
```

## .optional

Optional sub expression. Example:

```
new_line .is .sequence
	.optional carriage_return
	line_feed
```

## .list_of

One or more repetition of sub pattern. Example:

```
word .is .list_of letter
```

## .any_of

Only one of sub patterns. Example:

```
bool .is .any_of
	true
	false
```

## .except

Exclude sub patter from super pattern. Example:

```
non_space .is .byte .except space
```

## .with_delimiter

Separates sibling patterns by delimiter. Example:

```
classes .is .list_of
	word
	.with_delimiter space
```