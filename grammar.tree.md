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

# [Online sandbox](https://tree.hyoo.ru/#source=tree%20.optional%20.list_of%20line%0A%0Aline%20.sequence%0A%09.optional%20indent%0A%09.optional%20nodes%0A%09new_line%0A%0Anodes%20.sequence%0A%09.optional%20.list_of%20struct%0A%09.optional%20data%0A%09.with_delimiter%20space%0A%0Astruct%20.list_of%20.byte%0A%09.except%20special%0A%0Adata%20.sequence%0A%09data_prefix%0A%09.optional%20.list_of%20.byte%0A%09%09.except%20new_line%0A%0Aspecial%20.any_of%0A%09new_line%0A%09data_prefix%0A%09indent%0A%09space%0A%0Anew_line%20.byte%20%5C0A%0Aindent%20.list_of%20.byte%20%5C09%0Adata_prefix%20.byte%20%5C5C%0Aspace%20.byte%20%5C20%0A/pipeline=%24mol_tree2_from_string~%24mol_tree2_grammar_check)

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

Unordered sequence of sub patterns. Example:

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