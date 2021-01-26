# Example

`source`

```tree
foo
	bar
		\https://github.com/nin-jin/tree.d/wiki/span.tree
```

`span.tree`

```tree
source \
	\foo
	\	bar
	\		\https://github.com/nin-jin/tree.d/wiki/span.tree
	\
\
	foo
		\source#1:1/3
		bar
			\source#2:2/3
			\https://github.com/nin-jin/tree.d/wiki/span.tree
				\source#3:3/48
```

# [Online playground](https://tree.hyoo.ru/#source=foo%0A%09bar%0A%09%09%5Chttps%3A%2F%2Fgithub.com%2Fnin-jin%2Ftree.d%2Fwiki%2Fspan.tree%0A/pipeline=%24mol_tree2_from_string~%24mol_tree2_span_imprint~%24mol_tree2_span_reuse~%24mol_tree2_span_imprint)

# Description

Struct node at top level - mapping `uri` to source code.

Data node at tol level - tree with spans. First kid of every node - span in format `uri#row:col/length`. Other kids - kids in unspan tree.