- [JS syntax](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Operators)
- [Parser API](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Parser_API)

# Number

	1.2
	NaN
	Infinity

# Boolean

	true
	false

# Void

	null
	undefined

# String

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

# Object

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

# Variable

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

# Group

	// ( 1 )
	() 1

	// { debugger }
	{;} debugger

# Label

	// foo: debugger
	@: foo .debugger

	// continue foo
	continue foo

	// break foo
	break foo

# Funtion

	// function lol( foo, bar = 123 ) { debugger }
	function
		\lol
		(,)
			foo
			= bar 123
		{;} debugger

	// async function*() { debugger }
	async* {;} debugger

	// async ()=> 1
	async=> {;} return 1

# Class

	// class Foo extends Zag {
	//   static bar() {}
	//   static get pup() {}
	//   set kop( tip ) {}
	// }
	class
		\Foo
		extends Zag
		static function
			\bar
			(,)
			{;}
		static get function
			\pup
			(,)
			{;}
		set function
			\kop
			(,) tip
			{;}

# Condition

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

# Call

	// (foo['bar']( 1, 2 ))
	()
		foo
		\bar
		(,)
			1
			2

# Unary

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

# Binary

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
