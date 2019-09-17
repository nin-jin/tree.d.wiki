# Example

```tree
! doctype html
html
	meta @ charset \utf-8
	link
		@ href \web.css
		@ rel \stylesheet
	script @ src \web.js
	body
		div @ mol_view_root \$my_app
```

```xml
<!doctype html>
<html>

	<meta charset="utf-8" />
	<link href="web.css" rel="stylesheet" />
	<script src="web.js"></script>

	<body>
		<div mol_view_root="$my_app"></div>
	</body>

</html>
```

# Vocabulary

## Elements

Struct nodes with type names that conforms to [QName](http://en.wikipedia.org/wiki/QName). Example:

```
html
	head
		title
	body
		div
```

## Attributes

Subtree inside `@` struct node. Example:

```
link
	@ href \web.css
	@ rel \stylesheet
```

## Sub languages

Subtree inside `%` struct node followed by name of language. Example:

```
iframe
	@ data % uri
		path \/article
		query
```