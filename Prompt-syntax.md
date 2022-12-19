# Prompt Interpolation

*Original text from [automatic's webui wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#prompt-editing)*

Prompt interpolation makes it possible to interpolate between different prompts over time. The syntax is a list of expressions followed by the step numbers at which each expression is to be found during sampling:

```
[prompt1:prompt2:prompt3:...:when1,when2,when3,...]
```

`prompt1`, `prompt2`, `prompt3` and so on are arbitrary texts, and `when1`, `when2`, `when3` and so on are numbers that indicate how late in the sampling cycle should each prompt be used. A smaller number has a bigger impact on the structure and placement of all objects in the final image. A greater number will have a more fine-grained impact on the whole picture, affecting mainly the specific details and features of all objects.

It is possible to chose one of these interpolation functions when using multiple prompts and step numbers:

- `linear` : interpolate linearly between the embeddings corresponding to each prompt
- `catmull` : sample an embeddings multidimensional curve that passes through the embeddings corresponding to each prompt in order
- `bezier` : use the embedding corresponding to each prompt as a control point of a multidimensional bezier curve.

By default, the interpolation is linear. To specify the function, write its name as an additional argument to the interpolation expression. For example, this is how to interpolate using a `catmull` curve:

```
[a:b:,18:catmull]
```

(note the additional `:catmull` text after the steps)

Corner cases:

- `[to:when]` - adds `to` to the prompt after a fixed number of steps (`when`)
- `[from::last]` - removes `from` from the prompt after a fixed number of steps (`last`)
- `[from:to:when]` - starts with `from` and switches to `to` after a fixed number of steps (`when`)
- `[text:when,last]` - shorthand for `[[text:when]::last]` ; only add `text` to the prompt after `when` and remove it after `last`
- `[a:b:,last]` - same as `[a:b:-1,last]` ; interpolate from `a` to `b` 
- `[a:b:when,]` - same as `[a:b:when,total]` where `total` is the total number of steps
- `[a:b:,]` - same as `[a:b:-1,total]`; interpolate over the whole sampling process from `a` to `b`

Example: `a [fantasy:cyberpunk:12,16] landscape`

- At start, the model will be drawing a fantasy landscape.
- After step 12 (so step 13) the prompt starts including fantasy.
- Between step 13 and step 17, the embeddings corresponding to `fantasy` and `cyberpunk` are interpolated linearly. For example:
    - At step 15, the embeddings corresponding to the interpolation expression will be `.5*embeddings('fantasy') + .75*embeddings('cyberpunk')`.
    - At step 16, the embeddings corresponding to the interpolation expression will be `.25*embeddings('fantasy') + .75*embeddings('cyberpunk')`.
- After step 16 (so at step 17), it will switch to drawing a cyberpunk landscape, continuing from where it stopped with fantasy.

Here's a more complex example with multiple edits: fantasy landscape with a [mountain:lake:0.25] and [an oak:a christmas tree:0.75][ in foreground::0.6][ in background:0.25] [shoddy:masterful:0.5] (sampler has 100 steps)

- at start, fantasy landscape with a mountain and an oak in foreground shoddy
- after step 25, fantasy landscape with a lake and an oak in foreground in background shoddy
- after step 50, fantasy landscape with a lake and an oak in foreground in background masterful
- after step 60, fantasy landscape with a lake and an oak in background masterful
- after step 75, fantasy landscape with a lake and a christmas tree in background masterful

The picture at the top was made with the prompt:

```
Official portrait of a smiling world war ii general, [male:female:0.99], cheerful, happy,
detailed face, 20th century, highly detailed, cinematic lighting, digital art painting by Greg Rutkowski's
```

And the number 0.99 is replaced with whatever you see in column labels on the image.

The last column in the picture is [male:female:0.0], which essentially means that you are asking the model to draw a female from the start, without starting with a male general, and that is why it looks so different from others.