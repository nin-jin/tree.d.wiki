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

# [Online sandbox](https://tree.hyoo.ru/#source=!%20doctype%20html%0A%3F%20xml%20version%20%5C1.0%0A--%20%5Centry%20point%0Ahtml%0A%09meta%20%40%20charset%20%5Cutf-8%0A%09link%0A%09%09%40%20href%20%5Cweb.css%0A%09%09%40%20rel%20%5Cstylesheet%0A%09script%20%40%20src%20%5Cweb.js%0A%09body%0A%09%09div%20%40%20mol_view_root%20%5C%24my_app%0A/pipeline=%24mol_tree2_from_string~%24mol_tree2_xml_to_text~%24mol_tree2_text_to_string)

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
	@ data-config % json *
		author \jin
		article \5
```

```xml
<iframe
    data="/article?id=5&amp;author=jin"
    data-config="{&quot;author&quot;: &quot;jin&quot;, &quot;article&quot;: &quot;5&quot;}"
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