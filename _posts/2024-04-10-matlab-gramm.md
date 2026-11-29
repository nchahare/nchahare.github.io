---
layout: post
title: "MATLAB: Making nice plots with gramm"
description: Making publication-quality figures in MATLAB
date: 2024-04-10
tags: resources
---

MATLAB is quite useful for analyzing experimental data. However, making nice figures in MATLAB can sometimes be a tedious job. You might spend more time adjusting the properties of your plots than actually analyzing the data. Well, the figures need to look good!

In R, everybody makes nice plots with [ggplot2](https://ggplot2.tidyverse.org/), while MATLAB plots tend to look ugly unless you put in a lot of work. I wanted something like ggplot2 for MATLAB, and I came across [gramm](https://github.com/piermorel/gramm), a toolbox developed by Pierre Morel, which turned out to be very useful. Gramm stands for grammar of graphics for MATLAB, the same idea that ggplot2 is built on. The nice thing about gramm is that you can make quite complicated figures with relatively few lines of code.

Download the gramm toolbox from the [GitHub repository](https://github.com/piermorel/gramm). You can either download the ZIP file or clone the repository using git. Add the folder containing the `@gramm` class folder to your MATLAB path. You can do this using the [MATLAB GUI](https://mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html) or simply using the `addpath()` command.

```matlab
addpath('path/to/gramm')
```

And you are ready!

The basic idea is to provide the data, specify how you want to represent the data, and then draw the figure.

```matlab
g = gramm('x', x, 'y', y);
g.geom_point();
g.draw();
```

You can also group the data using colors, plot statistical summaries, and make multiple subplots. Quite useful when comparing data from different experimental conditions.

The [Getting Started guide](https://piermorel.github.io/gramm/docs/GettingStarted.html) has some instructions to get started. However, I find [this page of examples](https://piermorel.github.io/gramm/docs/examples/index.html) much more helpful for figuring out the different things one can do with gramm. It has a collection of figures along with the corresponding MATLAB code. Just find something similar to what you want to plot and modify the code accordingly!
