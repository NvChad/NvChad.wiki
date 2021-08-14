- The lua/themes folder contains the theme files , each theme file has a table ( lua table ) containing some hex colors.
- Default theme is onedark.  
- use space + t + h to switch themes!

# Submitting your own themes 

- NvChad is depended on 2 things for the themes : 

1. The nvim-base16 plugin's colorschemes for syntax highlighting only.
2. The theme files in lua/themes folder (These manage overall UI colors except syntax for NvChad like statusline , bufferline , file tree colors etc)

## (PART 1)
- Making your own theme is very very easy. You have to check the lua/themes folder.
- create another file in the themes folder example - chad.lua .
- copy all content from any theme in the themes folder to chad.lua
- Now change all the 29 hex colors in the colors table , dont change the variable names in the table or you'll break everything!
- Use a [tool](https://siduck76.github.io/hex-tools/) to lighten or darken hex colors.
- For example : from black to light_grey ( in your colors table of chad.lua ) black color is the main color here , and the rest of the colors are just its lightened ( like lighten a color by 10 ) colors!.
- Those hex colors must match the theme you want like nordish color palettes etc.

- If you dont understand the variables under the colors table of your theme , just cd into your nvim config and search the variable ( space + f + w ) and check wherever its used! 

<img src="https://user-images.githubusercontent.com/59060246/124415092-b5702280-dd71-11eb-8cd6-48555e5baedd.png">
<br>

## (PART 2)
- Go to [repo](https://github.com/siduck76/nvim-base16.lua/tree/master/lua/themes)
- Create chad.lua with proper colors!
