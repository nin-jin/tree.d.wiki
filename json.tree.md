# Example

**profile.json.tree**
```tree
user *
	name \Jin
	age 35
	isMale true
	pair null
	hobby /
		\kendo 🐱‍👤
		\dance 🕺🏽
		\role play 🎭
```

**profile.json**
```json
{
	"user": {
		"name": "Jin",
		"age": 35,
		"isMale": true,
		"pair": null,
		"hobby" : [
			"kendo 🐱‍👤",
			"dance 🕺🏽",
			"role play 🎭"
		]
	}
}
```

# Vocabulary

## Null

Struct node with `null` type.

## Boolean

Struct node with `true` or `false` type.

## Number

Struct node with type name like numbers. Examples: `123`, `-23.45`, `Infinity`, `NaN`.

## String

Data node

## Array

Struct node with `/` type that contains list of other json values. Example for `[1,2,3]`:

```
/
	1
	2
	3
```

## Dictionary

Struct node with `*` type that contains list of keys. Every key is struct or data node and contains json value. Examples:

`{ "name" : "Jin" , "age" : 35 }`

```
user *
	name \Jin
	age 35
```

---

`{ "Nin Jin" : "Jin Nin" }`

```
mapping *
	\Nin Jin
		\Jin Nin	
```

---

`{ "Nin\nJin" : "Jin\nNin" }`

```
mapping *
	\
		\Nin
		\Jin
		\
			\Jin
			\Nin	
```
