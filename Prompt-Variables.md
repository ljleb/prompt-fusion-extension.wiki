A prompt variable is a syntax construct that allows part of a prompt to be stored under a label. For example, here is the definition of a label:

```
$label_name = here is my prompt! 
```

To use it in your prompt, just write the label name. (Note that you HAVE to define the label before using it in your prompt!) For instance:

```
$cat = cat, fluffy, striped fur

very cute $cat
```

This will be translated into:

```
very cute cat, fluffy, striped fur
```

Here is another example:

```
$subject = a man
$color = blue

superb picture of $subject wearing a $color jacket and $color jeans
```

This will be translated into:

```
superb picture of a man wearing a blue jacket and blue jeans
```

You can nest prompt variable definitions into one another, like so:

```
$head_description = black hair, sunglasses, 
$outfit_description = green coat, white fancy necklace, 

$subject = $head_description $outfit_description

$subject
```

This translates to:

```
black hair, sunglasses, green coat, white fancy necklace, 
```

If you want to define a prompt variable as a prompt that has more than one line, you can add a weight of 1 around it, like so:

```
$cool_prompt_on_multiple_lines = (
chimpanzee,
wearing a necktie,
dancing,
:1)
```