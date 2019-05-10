Welcome to the NRSimulations-git wiki!

This project works with the NR simulations of binary neutron star mergers generated and kept in the [CoRe Database](http://computational-relativity.org/database.html).

Current Parameter Distribution in CoRe Database (as of August 2018): 
![](https://github.com/Huxford/NRSimulations-git/blob/master/figures/COREParamDist.png)

**F Star Relation**\
Using this data, we calculated the value of f*, or the frequency at maximum amplitude before merger, for each simulation listed in the database. We then compared this against the tidal deformability values of each star via Tilde Lambda. The results are compared below against the results in [this](https://arxiv.org/pdf/1306.4065.pdf) paper by Read et. al.

![](https://github.com/Huxford/NRSimulations-git/blob/master/Plots/Final_ResultPlots/LambdavFreq_NS_varied.png)

Note that this data shows more scatter than that demonstrated in Read et. al.

An investigation was also done to see if there might be pre-existing surfaces in parameter space not being shown in a lambda_tilda by fstar plot. The results are show below for spin and mass ratio both as a color contour plot and 3D surface plot. 

![](https://github.com/Huxford/NRSimulations-git/blob/master/Plots/Final_ResultPlots/LambdaFreqSpinContour.png)
![](https://github.com/Huxford/NRSimulations-git/blob/master/Plots/Final_ResultPlots/LambdavFreqvqNS.png)
![](https://github.com/Huxford/NRSimulations-git/blob/master/Plots/3DPlots/NRSurfacePlot.png)
Note: the axes missing from the surface plot are Lambda1 and Lambda2 in x and y by fstar in z.

Additionally, the same parameter sets used to generate the NR waveforms were used to generate SEOBNRv4T and TEOBResumROM waveforms. Fstar was then calculated from these and plotted with the NR results as shown below. Please note the the NR data shown below includes duplicity in extraction radius and resolution of the files. 

![](https://github.com/Huxford/NRSimulations-git/blob/master/Plots/Final_ResultPlots/ReadEOBNR_Fpeak.png)
