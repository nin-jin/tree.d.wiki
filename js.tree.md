- [JS syntax](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Operators)
- [Parser API](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Parser_API)

# [Online sandbox](https://tree.hyoo.ru/#source=function%0A%09main%0A%09%28%2C%29%0A%09%09one%0A%09%09%3D%0A%09%09%09two%0A%09%09%092%0A%09%7B%3B%7D%0A%09%09const%0A%09%09%09%5B%2C%5D%0A%09%09%09%09self%0A%09%09%09%09samples%0A%09%09%09%5B%2C%5D%0A%09%09%09%09this%0A%09%09%09%09%7B%2C%7D%0A%09%09%09%09%09%3A%0A%09%09%09%09%09%09%5Cvoid%0A%09%09%09%09%09%09%5B%2C%5D%0A%09%09%09%09%09%09%09null%0A%09%09%09%09%09%09%09undefined%0A%09%09%09%09%09%3A%0A%09%09%09%09%09%09%5Cboolean%0A%09%09%09%09%09%09%5B%2C%5D%0A%09%09%09%09%09%09%09true%0A%09%09%09%09%09%09%09false%0A%09%09%09%09%09%3A%0A%09%09%09%09%09%09777%0A%09%09%09%09%09%09%5B%2C%5D%0A%09%09%09%09%09%09%091e%2B5%0A%09%09%09%09%09%09%09NaN%0A%09%09%09%09%09%09%09Infinity%0A%09%09%09%09%09%3A%0A%09%09%09%09%09%09%28%29%0A%09%09%09%09%09%09%09Symbol%0A%09%09%09%09%09%09%09%5B%5D%20%5CtoStringTag%0A%09%09%09%09%09%09%5Chttps%3A%2F%2Fgithub.com%2Fnin-jin%2Ftree.d%2Fwiki%2Fjs.tree%0A%09%09%09%09%09%3A%0A%09%09%09%09%09%09%5Ctemplate%0A%09%09%09%09%09%09%60%60%0A%09%09%09%09%09%09%09%5Cfoo%3D%20%0A%09%09%09%09%09%09%09foo%0A%09%09%09%09%09%09%09%5C!%0A%09%09%09%09%09%3A%0A%09%09%09%09%09%09%5Cregexp%0A%09%09%09%09%09%09%2F.%2F%0A%09%09%09%09%09%09%09.source%20%5C%5Ct%0A%09%09%09%09%09%09%09.multiline%0A%09%09%09%09%09%09%09.ignoreCase%0A%09%09%09%09%09%09%09.global%0A%09%09%09%09%09...%20foo%0A%09%09%2B%3D%0A%09%09%09two%0A%09%09%09%28*%29%0A%09%09%09%092%0A%09%09%09%093%0A%09%09%09%09%28%29%0A%09%09%09%09%09Math%0A%09%09%09%09%09%5B%5D%20%5Csin%0A%09%09%09%09%09%28%2C%29%200%0A%09%09delete%20samples%0A/pipeline=%24mol_tree2_from_string~%24mol_tree2_js_to_text~%24mol_tree2_text_to_string)

# Idioms

## Number

	1.2
	NaN
	Infinity

## Boolean

	true
	false

## Void

	null
	undefined

## String

	// "foo" `foo${bar}foo`
	\foo
	``
		\foo
		bar
		\foo

	// /foo\\n/mig
	/./
		.source \foo\n
		.multiline
		.ignoreCase
		.global

## Object

	// { a: 1, [ Symbol.iterate ]: 2 }
	{,}
		:
			\a
			1
		:
			()
				Symbol
				[] \iterate
			val 2

	// [ 1, 2 ]
	[,]
		1
		2

## Variable

	// this
	this

	// foo = bar
	=
		foo
		bar

	// foo += bar
	+=
		foo
		bar

	// [ foo ] = [ bar ]
	=
		[,] foo
		[,] bar

	// const foo
	const foo

## Group

	// ( 1 )
	() 1

	// { debugger }
	{;} debugger

## Label

	// foo: debugger
	@: foo .debugger

	// continue foo
	continue foo

	// break foo
	break foo

## Funtion

	// function lol( foo, bar = 123 ) { debugger }
	function
		lol
		(,)
			foo
			= bar 123
		{;} debugger

	// async function*() { debugger }
	async* {;} debugger

	// async ()=> 1
	async=> {;} return 1

## Class

	// class Foo extends Zag {
	//   static bar() {}
	//   static get pup() {}
	//   set kop( tip ) {}
	// }
	class
		Foo
		extends Zag
		static function
			bar
			(,)
			{;}
		static get function
			pup
			(,)
			{;}
		set function
			kop
			(,) tip
			{;}

## Condition

	// foo ? bar : mig
	?:
		foo
		bar
		mig

	// if( foo ){ bar }else{ mig }
	if
		() foo
		{;} bar
		{;} mig

## Call

	// (foo['bar']( 1, 2 ))
	()
		foo
		\bar
		(,)
			1
			2

## Unary

	// -1
	- 1

	// +1
	+ 1

	// ~1
	~ 1

	// !true
	! true

	// yield 1
	yield 1

	// yield* [1]
	yield* [,] 1

	// void 1
	void 1

	// delete foo.bar
	delete ()
		foo
		[,] \bar

	// typeof foo
	typeof foo

	// new Foo( 1, 2 )
	new Foo (,)
		1
		2

	// foo ++
	@++ foo

	// foo --
	@-- foo

## Binary

	+
		1
		2

	in
	instanceof
	+
	-
	*
	/
	%
	**
	<
	<=
	>
	>=
	==
	===
	<<
	>>
	>>>
	&
	|
	^
	&&
	||
