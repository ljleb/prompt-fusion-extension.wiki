Using `()` in the prompt increases the model's attention to enclosed words, and `[]` decreases it. You can combine multiple modifiers:

Cheat sheet (assuming 20 sampler steps):

    `a (word:1.0,2.0)` - interpolate between attention of 1.0 and 2.0 for 20 steps. at step 0, weight is 1.0 and at step 19, it is 2.0
    `a [(word:1.0,2.0)::4]` - same as above but for 5 steps instead (steps 0 to 4). weight will be 1.0 at step 0 and 2.0 at step 4
    `a [[(word:1.0,2.0):4]::9]` - same as above, but start at step 5 and span 5 steps in total. at step 5, weight is 1.0 and at step 9, it is 2.0
    `a [[(word:1.0,2.0):4]::14]` - same as above, but span 10 steps instead. `word` will weight 2.0 at step 14 instead of 9
