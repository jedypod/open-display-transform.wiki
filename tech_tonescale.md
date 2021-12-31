# Tonescale

![Plot Ramp Arri LogC2Video Semi-Log](images/plot_ramp_arrilogc2video-semilog.png)  

![Plot Ramp Arri LogC2Video](images/plot_ramp_arrilogc2video.png)  
This shape is something close to a [hyperbola](https://en.wikipedia.org/wiki/Hyperbola) (More about this in the [tonescale page](tech_tonescale.md)).  

Say we take a linear ramp left to right going from 0 to 1, and we plot it so that the pixel values are represented as height. So X-axis is pixel x position, Y-axis is pixel value.  
![Plot ramp linear](images/plot_ramp_linear.png)  
<img src=images/plot_ramp_linear.png width=50%/>

The red dotted lines are zero and one.  

Now say we multiply up the ramp so that the maximum value is 6. If we don't change the range of our plot it might look something like this.  
![Plot ramp linear to 6](images/plot_ramp_linear_to6.png)  


# Outline
- remember about scene-referred, display referred
- tonescale compresses values down
  - increase contrast in toe, reduce in shoulder
- MM function, response of primate cells
- 