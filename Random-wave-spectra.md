This section describes the random wave spectra generation capabilities and associated parameters. 

## Bretschneider

The Bretschneider spectrum is defined as [[1](http://ocw.mit.edu/courses/mechanical-engineering/2-017j-design-of-electromechanical-robotic-systems-fall-2009/assignments/MIT2_017JF09_p04.pdf)]

![](http://mathurl.com/render.cgi?S%28%5Comega%29%20%3D%20%5Cfrac%7B5%7D%7B16%7D%20%5Cfrac%7B%5Comega_m%5E4%7D%7B%5Comega%5E5%7DH_%7B1/3%7D%5E2%20e%5E%7B-5%5Comega_m%5E4/4%5Comega%5E4%7D%2C%5Cnocache)

where ![\omega](http://mathurl.com/3f7l42h.png) is the radian frequency, ![\omega_m](http://mathurl.com/jt64gcf.png) is the modal (most likely) frequency ![](http://mathurl.com/z2adsm8.png), and ![H_{1/3}](http://mathurl.com/jfnu6jl.png) is the [significant wave height]([http://en.wikipedia.org/wiki/Significant_wave_height).

An alternative representation is

![S(f) = \frac{5 H_{1/3}^2}{16 f_0} \frac{1}{\left(\frac{f}{f_0}\right)^5} e^{\frac{-5}{4} \left(\frac{f}{f_0}\right)^{-4}},](http://mathurl.com/gufy6zf.png)

where ![f_0](http://mathurl.com/hqlh9hq.png) is peak frequency, ![f](http://mathurl.com/3h8nd9p.png) is frequency, and ![H_{1/3}](http://mathurl.com/jfnu6jl.png) is the significant wave height [2].


## JONSWAP

The Joint North Sea Wave Project (JONSWAP) spectrum is defined as [[3](http://www.wikiwaves.org/Ocean-Wave_Spectra#JONSWAP_Spectrum)]


![S_j(\omega)=\frac{\alpha g^2}{\omega^5}\exp\left[-\frac{5}{4}\left(\frac{\omega_p}{\omega}\right)^4\right]\gamma^r,](http://mathurl.com/zdpaqfq.png)

where

![r=\exp\left[-\frac{(\omega-\omega_p)^2}{2\sigma^2\omega_p^2}\right],](http://mathurl.com/nkvzauy.png)

or

<math>
S(f) = \alpha (H_{1/3})^2 (T_p)^{-4} f^{-5} e^{-1.25 (T_p f)^{-4}} \gamma^{e^{\frac{(-T_p f -1)^2}{2 \sigma^2}}},
</math>

where

<math>
\alpha=\frac{0.0624}{0.230+0.0336 \gamma-0.185 (1.9+\gamma)^{-1}},
</math>

<math>H_{1/3}</math> is the significant wave height, and <math>T_p</math> is the peak period.

<math>\sigma_a</math> and <math>\sigma_b</math> indicate the width to the left and right side of the spectral peak, with typical values 0.07 and 0.09, respectively. For <math>f \leq f_p</math>, <math>\sigma=\sigma_a</math> and for <math>f \gt f_p</math>, <math>\sigma = \sigma_b</math>.

<math>\gamma</math> is the peak enhancement factor, defined as the ratio of maximum spectral density to the maximum of a corresponding Pierson-Moskowitz spectrum. Values can range from 1--7 with a typical value of 3.3 <ref>Goda (1985)</ref>.


## Pierson-Moskowitz

The Pierson-Moskowitz spectrum is defined as
<math>
S(f) = \frac{\alpha g^2}{(2 \pi)^4 f^5} e^{-B/f^4},
</math>

where the Phillips Constant <math>\alpha = 8.1 \times 10^{-3}</math>, <math>g</math> is the gravitational constant, <math>B=0.74 \left(\frac{g}{2 \pi U}\right)^4</math>, and <math>U</math> is wind speed <ref>Sarpkaya (1981)</ref>.

## References

1. http://ocw.mit.edu/courses/mechanical-engineering/2-017j-design-of-electromechanical-robotic-systems-fall-2009/assignments/MIT2_017JF09_p04.pdf
2. Sarpkaya (1981)
3. http://www.wikiwaves.org/Ocean-Wave_Spectra#JONSWAP_Spectrum