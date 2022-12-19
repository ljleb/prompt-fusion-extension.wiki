# Prompt Interpolation

*Original wiki text from [AUTOMATIC webui wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#prompt-editing)*

Prompt interpolation makes it possible to interpolate between the embeddings of multiple prompts over time. The syntax is a list of texts followed by a list of step numbers after which each text is to be found during the sampling process:

```
[prompt1:prompt2:prompt3:...:when1,when2,when3,...]
```

`prompt1`, `prompt2`, `prompt3` and so on are arbitrary texts, and `when1`, `when2`, `when3` and so on are numbers that indicate how late in the sampling cycle should each prompt be used. A smaller number has a bigger impact on the structure and placement of all objects in the final image. A greater number will have a more fine-grained impact on the whole picture, affecting mainly the specific details and features of all objects.

It is possible to chose one of these interpolation functions when using multiple prompts and step numbers:

- `linear` : interpolate linearly between the embeddings corresponding to each prompt
- `catmull` : sample an embeddings multidimensional curve that passes through the embeddings corresponding to each prompt in order
- `bezier` : use the embeddings corresponding to each prompt as a control point of a multidimensional bezier curve.

By default, the interpolation is linear. To specify the function, write its name as an additional argument to the interpolation expression. For example, this is how to interpolate from `from` to `to` from steps `4` to `9` using a `catmull` curve in embeddings space (note the additional `:catmull` text after the steps list):

```
[from:to:4,9:catmull]
```

**Please note that step numbers are all off by one `n-1` to support integration with existing prompts for [AUTOMATIC webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui).**

Corner cases:

- `[to:when]` - adds `to` to the prompt after a fixed number of steps (`when`)
- `[from::last]` - removes `from` from the prompt after a fixed number of steps (`last`)
- `[from:to:when]` - starts with `from` and switches to `to` after a fixed number of steps (`when`)
- `[text:when,last]` - equivalent to `[[text:when]::last]` ; only add `text` to the prompt after `when` and remove it after `last`
- `[a:b:,last]` - same as `[a:b:-1,last]` ; interpolate from `a` to `b` from the beginning of the sampling process to `last`
- `[a:b:when,]` - same as `[a:b:when,total]` where `total` is the total number of steps of the sampling process
- `[a:b:,]` - same as `[a:b:-1,total]` ; interpolate during the whole sampling process from `a` to `b`

Example: `a [fantasy:cyberpunk:12,16] landscape`

- At start, the model will be drawing a fantasy landscape.
- After step 12 (so at step 13) the prompt starts including fantasy.
- Between step 13 and step 17, the embeddings corresponding to `fantasy` and `cyberpunk` are interpolated linearly. For example:
    - At step 15, the embeddings corresponding to the interpolation expression will be `.5*embeddings('fantasy') + .75*embeddings('cyberpunk')`.
    - At step 16, the embeddings corresponding to the interpolation expression will be `.25*embeddings('fantasy') + .75*embeddings('cyberpunk')`.
- After step 16 (so at step 17), it will switch to drawing a cyberpunk landscape, continuing from where it stopped with fantasy.

Here's a more complex example with multiple texts:

```
[exploding huge bright fire ball in the night sky
:a magical landscape filled with fairies and dragons
:a mysterious and menacing medieval landscape
:-1,0,18
:catmull]
```

(sampler has 20 steps)

- at start (after step -1, so step 0), `exploding huge bright fire ball in the night sky`
- after step 0 (so at step 1), `a magical landscape filled with fairies and dragons`
- between step 1 and step 19 (both excluded), sample the catmull curve passing by all prompt embeddings from `t=1/19` to `t=19/19`
- after step 18 (so at step 19), `a mysterious and menacing medieval landscape`
