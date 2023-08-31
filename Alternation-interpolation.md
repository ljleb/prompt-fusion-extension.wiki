Alternation interpolation makes it possible to change the pace at which [Alternating Words](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#alternating-words) switches from one alternative prompt to the next:

```
[prompt1|prompt2|prompt3|...:speed]
```

`prompt1`, `prompt2`, `prompt3` and so on are separate alternative prompts, and `speed` is the speed at which to go over the prompts. If speed is not an integer, then prompt interpolation is used to sample between any two consecutive alternative prompts.