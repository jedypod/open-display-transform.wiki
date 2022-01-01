# Tonescale
In this page we will discuss methods for compressing intensity values from a high range into a low range. For this we will need ... math.  
> "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHH!!!"  
> --Angry Reader

Don't be scared Angry Reader! It's not going to be that complicated and scary. I'll do my best to dumb it down to be as accessible as possible.

> "I'm not dumb. Fuck you."  
> --Angry Reader

## Whatscale?
So what is a tonescale exactly? Breaking apart the word you might reasonably conclude that it is the process of scaling or compressing tonality. This is essentially it, but as usual, *the devil is in the details*. 

The goal is to compress scene-referred image data into the reduced range of a display-referred image.

You've probably heard of the term ["Tonemapping"](https://en.wikipedia.org/wiki/Tone_mapping), a thing you did to gaudy-looking HDR images back in the early 2000s. The tonemapped HDR image you probably have in mind is using a "local area contrast" method, where contrast is increased spatially.

But there were other methods of tonemapping as well that worked in a non-spatial per-pixel fashion. (There's a great [summary of various tonemapping methods here](https://64.github.io/tonemapping/)). 

## Interlude - Functions
We'll use a super handy plotting tool called [Desmos](https://www.desmos.com) here for doing some simple graphs of these functions.

Before we get into details let's do a little explanation about functions and graphs so we don't scare away Angry Reader. 

A graph is a mapping of an input value to an output value. If you've used the ColorLookup tool in Nuke, it's the same thing. It's a way of mapping one value to another, through some process that is changing the value. This process is called a function. Let's look at an example.

![desmos linear function y=x](images/desmos_linear_function_yequalsx.png)  
Here is a very simple function. `f(x) = x`. So we have a function of the variable x, which is equal to x. So the input value is x, and the output value is unchanged. The result is a linearly increasing line with a slope of 1. Input values on the X-Axis are equal to output values on the Y-Axis.

Let's add some sort of change to the variable x so that the function does something.  Here is a plot of `y = m * x`, where the constant `m = 0.5` (x is a variable because it is continuously varying, m is a constant because it is set to a value that does not change).
[![desmos linear function y=0.5x](images/desmos_linear_function_half_x.png)](https://www.desmos.com/calculator/sqgek8psyo)  

Here I'm also running another constant `a` through the function by typing `f(a)`. When `a = 0.4`, the output of the function is `0.5 * 0.4 = 0.2`. 

Now we know how a function maps an input value to an output value.

## From Log
There is a long history of colorists grading directly from log footage. When working this way it is possible to craft your own display transform per shot by creating an s-shaped contrast curve directly on the log footage.

ACES, the only other open example of a display transform I am aware of also creates their contrast curve in a log domain. Though they use a pure log base 10 transform and construct a multi-segment bezier spline to create the sigmoid curve. 

Below we will go back to basics and see if there is not a more elegant and simple approach which can achieve the same thing.
## Hyperbola
One tonemapping method is the "Reinhard" function: `y = x / (x + 1)`, where `x` is the input pixel value, and `y` is the output pixel value.

[![desmos hyperbola reinhard](images/desmos_hyperbola_reinhard.png)](https://www.desmos.com/calculator/2pvvj5etmc)

The more math-inclined of you might recognize that this function is a [hyperbolic function](https://en.wikipedia.org/wiki/Hyperbola).

> "This looks awful. I want an S-Shaped tonemapping function! You're stupid!"  
> --Angry Reader

Yes, well what if I told you, dear reader, that this curve *is* actually s-shaped? Let's look again, but change the scale of the X-Axis so that it is on a logarithmic scale instead of a linear scale.  
![Log Plot Reinhard](images/desmos_hyperbola_reinhard_logplot.png)  
Fascinating, it looks like a sigmoid function with the x-axis in log!

Because graphs are boring, we will also look at the effect of the functions on our old friend the Pool Guy Image.

![pool guy linear](images/testimage_pool-guy_luminance_linear.jpg)  

> "This looks like garbage! Look at those clipped highlights!! This tonemapping sucks a donkey di--"  
> --Angry Reader

Calm yourself angry reader! This is just the scene-linear image dumped directly to the display with a gamma 2.2 inverse eotf! Of course it looks wrong. (We are also not looking at color for the moment, so we are viewing the luminance of the image).

Here is the same image with the reinhard hyperbolic tonemap applied.  
![pool guy linear](images/testimage_pool-guy_luminance_reinhard.jpg)  
The midtones and shadows look pretty similar, but the highlights have a nice soft "rolloff" to them.

Let's see what other variables we can change. If we a scale for the input X and a scale for the output Y this could be useful. We could control exposure of both input and output.

`y = s_y * (x / (x + s_x))`

Now we can adjust the constants `s_x` to adjust the scene-linear input exposure, and `s_y` to adjust the display-linear output.

We can also add a power function after the hyperbolic compression is applied, so that we have an additional "gamma" control in display linear. This is useful for surround compensation. A power function in display linear, when combined with the scene-linear exposure control, also allows you to adjust perceived "image contrast". 

[![Desmos Hyperbolic Tonescale Function](images/desmos_plot_hyerbolic_tonescale_function.gif)](https://www.desmos.com/calculator/2pvvj5etmc)  

![Pool guy Hyperbolic tonescale](images/testimage_pool-guy_luminance_hyperbolic_tonescale.jpg)  
This image looks pretty nice. A bit more contrast than the pure hyperbolic curve. And a scene-linear value of 0.18 is mapped to around 0.10, which is pretty close to where the commonly accepted display transforms fall. 
- If we want a bit more contrast we could boost the `p` variable
- If we want to adjust overall exposure, we could adjust the scene-linear scale `sx`
- If we want to set where our scene-linear input clips in display-linear, we can adjust the display-linear output scale `sy`. 

## Primate Cone Cells
I did [a lot of poking around](https://community.acescentral.com/t/output-transform-tone-scale/3498/13) comparing different approaches in the realm of sigmoid functions. Amongst my many dead ends and failed experiments, I did come across [a super interesting bit of research](http://retina.anatomy.upenn.edu/~rob/lance/michaelis.html) describing the behavior of cone cells adapting to changes in stimulus with the [Michaelis-Menten equation](https://en.wikipedia.org/wiki/Michaelis%E2%80%93Menten_kinetics) and its derivations like the [Hill-Langmuir equation](https://en.wikipedia.org/wiki/Hill_equation_(biochemistry)) and the Naka-Rushton equation. These functions are usually used to model biological phenomena like enzyme kinetics, but the shape of the function fits very well the problem at hand. [There are many scientific studies linking these](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C5&q=naka-rushton+cone+cells&btnG=). Of course this equation does not claim to model any of the higher order brightness processing that happens in the human visual system *after* the cone cells.

## Flare Compensation
There is one piece missing though, which is the flare/glare compensation. For displays with less peak luminance, we want to compress more the deep shadows, in addition to compressing more the highlights. The ACES system approaches this problem by clipping shadows below a certain threshold. A scene-linear value of 0.002 is the minimum representable value in the ACES v1.2 SDR Output Transform.

I find this to be quite destructive, and instead we will simply add more compression to the deep shadows. This avoids throwing away image information which might contain useful detail. (Though in an 8-bit display-referred output, these values are in danger of being quantized into non-existance anyway).

To accomplish this we will use a parabolic compression function.
[![Parabolic Shadow Compression Function](images/desmos_parabolic_shadow_compression_function.png)](https://www.desmos.com/calculator/cosuao7aby)

![Pool Guy Parabolic Compress](images/testimage_pool-guy_luminance_parabolic_compress.jpg)  
Here is our pool guy image with a flare compensation of 0.01. You can tell that the shadows are a bit more crunched down.

> [**Nuke Script**](nuke/tonescale_functions.nk)  
> Here is a nuke script with the tonescale functions above.

Full credit for the above math goes to Daniele Siragusano, who [posted a variation on the above functions on acescentral](https://community.acescentral.com/t/output-transform-tone-scale/3498/14). His post indirectly taught me everything I'm presenting here.


## A Note on Lens Cap Black Subtraction
It is common practice for digital cinema camera color pipelines to subtract the average of the grain level from the image, so that the average value of a lens cap black recording averages to zero. This practice results in negative values for shadow grain in the scene-linear image. Most display transforms of the same camera manufacturers maps a negative scene-linear value to a positive display-linear value through the display transform.

The ACES system does the opposite, as hinted at above. It maps a positive scene-linear value (0.002 for SDR) to display-linear 0.0.

With the above tonescale math, a scene-linear value of 0.0 is mapped to display-linear 0.0. Flare compensation is then adjusted based on the viewing condition. This is the only approach that makes sense and works well with HDR in my opinion.

---
Next...

## [HDR](tech_hdr)