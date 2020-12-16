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

```tree
html
	head
		title
	body
		div
```

```xml
<html>
	<head>
		<title></title>
	</head>
	<body>
		<div />
	</body>
</html>
</html>
```

## Attributes

Subtree inside `@` struct node. Example:

```tree
link
	@ href \web.css
	@ rel \stylesheet
```

```xml
<link href="web.css" rel="stylesheet" />
```

## Sub languages

Subtree inside `%` struct node followed by name of language. Example:

```tree
iframe
	@ data % uri
		path \/article
		query
			id \5
			author \jin
    @ dataset % json *
        author \jin
        article \5
```

```xml
<iframe
    data="/article?id=5&amp;author=jin"
    dataset="{\"author\": \"jin\", \"article\": \"5\"}"
></iframe>
```

## Comments

Subtree inside `--` struct node. Example:

```tree
-- a
	@ href \/
	\home page
```

```xml
<!-- <a href="/">home page</a> -->
```

## Processing instructions

```tree
? xml
	version \1.0
	standalone \yes
	\etcetera
```

```xml
<?xml version="1.0" standalone="yes" etcetera ?>
```

## Document types

```tree
! doctype svg
	public \-//W3C//DTD SVG 1.1//EN
	system \http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd
```

```xml
<!DOCTYPE svg
	PUBLIC "-//W3C//DTD SVG 1.1//EN"
	"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"
>
```