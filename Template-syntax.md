 A couple of examples:

- returning a variable called `item` defined in a context. Its value is "foo":

  `{{ .item }}` will evaluate to `foo`

- running a function to generate string with two `item`s next to each other

  `{{ printf "%s%s" .item }}`

- returning the first item in a list called `lst`

  `{{ index .lst 0 }}`

- returning the value under key `foo` from a map `someMap`

  `{{ index .someMap "foo" }}`
