# Welcome to the processing-phtoz-catalogs wiki

Here are some information and physical features extracted from the catalogs in Zou+ 2022 <https://ui.adsabs.harvard.edu/abs/2022RAA....22f5001Z/abstract> & Siudek et al 2024 value-added DESI catalog: <https://www.aanda.org/articles/aa/pdf/2024/11/aa51761-24.pdf>

The main purpose of this project is to correct the stellar masses in Zou's catalog with those in Siudek's value-added-catalog and assign the central blackhole masses to them.

## Fundamental Properties

We check some properties described in the paper.

phtoz Distribution:![alt text](<Photoz Distribution.png>)
![alt text](<Number of photoz's.png>)

specz Distribution:![alt text](<Specz Distribution.png>)
![alt text](<Number of specz's.png>)

It's clearly shown here that HSC is the deepest survey among all three.

Mass Distribution:![alt text](<Stellar Mass Distribution.png>)

## Details for DESI

Then we focus on the DESI catalog for some detailed features

### Redshifts

photoz accuracy:![alt text](<photo_z vs spec_z.png>)
![alt text](<photo_z vs spec_z (filtered).png>)
![alt text](<photo_z vs spec_z (discarded).png>)

As is described in the paper, photoz's with an error over 0.1(z_photo+1) are removed when they make the scattter plot. The plot labled with 'discarded' here shows these points that has been removed. Since the points with such large errors are only a small fraction of the total data (18,393/2,712,683), hardly any difference can be seen before/after filtering.

### Stellar Mass

Overall stellar mass distribution:
![alt text](<Stellar Mass Distribution (galaxies with z_spec vs all galaxies).png>)

Spectroscopic redshifts tend to look at more massive galaxies. The reason might be that more massive means brighter, and easier to obtain spectra. There should always be more galaxies in the lower mass region, so the catalog is actually incomplete.

### Relation between mass and redshifts

We divide $0<z<1$ into 10 subsets, each with a length of 0.1. Then we plot the mass distribution in each subsets to see how the redshifts (we do this to both photoz and specz) influences the mass distribution:
![alt text](<Stellar Mass Distribution classified with z_photo.png>)
![alt text](<Stellar Mass Distribution classified with z_spec.png>)
Here we can see that higher redshifts generally means more mass. A possible explanation is that galaxies with higher redshifts are farther away from us, and have to be brighter to be seen, which also means more massive.

To examine individual galaxies in details, we pick out top 100 massive galaxies in $0<z<0.1$ and plot their stellar mass and redshift distribution:
![alt text](<masses of top100 massive galaxies.png>)
![alt text](<redshifts of top100 massive galaxies.png>)
Since the galaxies with specz's are a subset of those with photoz's, the top 100 massive galaxies with specz's are less heavy than those with photoz's, as is shown in the first histogram.

## Value-added catalog from Siudek et al. 2024

The Siudek et al. 2024 paper provided a new catalog which revised the way of estimating the stellar mass. So we cross compared the mass in this value-added catalog (hereinafter referred to as vad) and catalogs from Zou+ 2022.

Before that, we also examine the distribution in redshift and stellar mass for galaxies in this value-added catalog

![alt text](<Redshift Distribution of vad.png>)
![alt text](<Stellar Mass Distribution of vad.png>)

We did this with a matching radius of 1'', and the result shows 743544 out of 1337250 objects (Later I added the condition that m_matched>0, and reduce the matching radius to 0.01, this number declines to 679125) in vad are also in zou's catalog. This is actually very close to the table in Siudek et al. paper, and the reason for this difference might be that they were comparing with Zou et al. 2024, not 2022.
![alt text](<number of matched objects in the cross compare.png>)
![alt text](<table in Siudek et al. 2024.png>)
![alt text](<Cross Compare Result.png>)

To look into the details regarding the bias between Zou's catalog and this vad, we divide the matched data into 10 redshift bins again. The redshifts in Zou's catalog are used to determine which bin this object is in. By doing this, we plot 10 scatter plots in all, and we also compute the statistical properties (best linear fit, pearson's r, median difference). When we focus on only those galaxies with M>10^10, the linear fit shows considerable bias, but the median differance and NMAD are still acceptable. This is because the linear fit and the expected y=x intersects at approximately x=10, where our data lies in.
![alt text](<plot_cross match/mass-mass plot/All bins.png>)
![alt text](<plot_cross match/difference-mass plot/All bins.png>)

I also plotted the statistical properties including the median difference, nmad and the number of pairs of data as a function of redshift and mass. Here are the results:
![alt text](<plot_cross match/Statistical Properties.png>)

The result basically shows that at lower redshifts and larger masses, the difference between two catalogs are smaller.

To understand what caused these differences, I examined the difference in redshifts in both catalogs and the correlation between the difference in redshift and the difference in mass.

![alt text](<plot_cross match/z/z compare.png>)
![alt text](<plot_cross match/z/delta z.png>)
![alt text](<plot_cross match/delta z-delta m correlation.png>)

The correlation plot has r=0.53.

It seems that the stellar mass is influenced by the redshift. Siudek's method is to use COSMOS result, which is reliable but small in size, while Zou's method is to fit the SED  to get the photoz.

The questions right now are:

1. how to measure "how good" our correction for these masses in Zou's catalog is?

2. how to estimate the blackhole mass based on the galaxy stellar mass in different redshift ranges? And how to visualize it? (George 2023 <https://doi.org/10.1051/0004-6361/202345924> Amy & Marta 2015 <https://iopscience.iop.org/article/10.1088/0004-637X/813/2/82>): Draw a random blackhole mass from the empirical relation(Mc.Connell & Ma 2013 <https://iopscience.iop.org/article/10.1088/0004-637X/764/2/184>), considering scatter. Synthesize a black hole mass distribution from this. Now the problem for this approach is how to get the bulge mass?

If we simply use the stellar mass as the bulge mass, then we have this histogram:
![alt text](<black hole masses.png>)

To get the bulge mass, we typically need the spatial distribution of radiation, which is not included in the catalogs.

However, in the regime of M_stellar>10^10*M_solar, most of the masses are in the bulge. So this approximation is still reasonable under this condition.

Next we examine the stellar mass distribution, stellar mass and black hole mass scatter plots for comparison.
![alt text](<stellar mass distribution compare.png>)
![alt text](<stellar masses scatter.png>)
![alt text](<black hole masses scatter.png>)

It seems that the intrinsic scatter in M_BH-M_bulge relation has blurred the scatter plot for stellar masses, but has not influenced the statistical properties very much because of the large number of samples.

Even when we are looking at a relatively small bin of mass (here from 11 to 11.1), there are still enough data (9448 galaxies) to make the black hole mass distribution look like a log-normal one. So as long as the average value for both catalogs agree, the black hole mass distribution would agree.

![alt text](<stellar masses (small bin).png>)
![alt text](<black hole masses (small bin).png>)

By checking the non-normalized distribution plot, we can also find that the number inside that bin is close for both catalog, resulting in a similar black hole distribution when we sum up the contribution from all bins.
![alt text](<stellar masses (small bin, not normalized).png>)
![alt text](<black hole masses (small bin, not normalized).png>)

We can also combine the two catalogs by using the best non-biased estimation, assuming no systematic bias (which is justified by the fact that the overall distribution is not off by a large degree):
![alt text](<Stellar Mass Distribution (best non-biased estimation).png>)
