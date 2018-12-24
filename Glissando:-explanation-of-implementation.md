Explanation of the complicated formula/algorithm present in the code for calculating glissando.

What we want to know at the end of this explanation:

![latex](https://latex.codecogs.com/png.latex?%5C%5C%20w%20-%20%5Ctext%7Bwaveform%20value%7D%20%5C%5C%20t%20-%20%5Ctext%7Btime%7D%20%5C%5C%20t_g%20-%20%5Ctext%7Btime%20of%20glissando%7D%20%5C%5C%20n_s%20-%20%5Ctext%7BMIDI%20note%20index%20to%20start%20glissando%7D%20%5C%5C%20n_e%20-%20%5Ctext%7BMIDI%20note%20index%20to%20end%20glissando%7D%20%5C%5C%20w%28n_s%2C%20n_e%2C%20t_g%2C%20t%29%20%3D%20%3F)

Let's start by looking at the desired note index change over time:

![latex](https://latex.codecogs.com/gif.latex?%5C%5C%20n%20-%20%5Ctext%7BMIDI%20note%20index%7D%20%5C%5C%20n%28t%29%20%3D%20n_s%20&plus;%20%28n_e%20-%20n_s%29%5Cfrac%7Bt%7D%7Bt_g%7D)

Next, we need a formula for relationship between MIDI note index and frequency:

![latex](https://latex.codecogs.com/gif.latex?%5C%5C%20f%20-%20%5Ctext%7Bfrequency%7D%20%5C%5C%20f%28n%29%20%3D%202%5E%5Cfrac%7Bn%20-%2069%7D%7B12%7D%20%5Ccdot%20440)

Now we can substitute one into another, to know the frequency over time:

![latex](https://latex.codecogs.com/gif.latex?%5CLARGE%20f%28t%29%20%3D%202%5E%5Cfrac%7Bn_s%20&plus;%20%28n_e%20-%20n_s%29%5Cfrac%7Bt%7D%7Bt_g%7D%20-%2069%7D%7B12%7D%20%5Ccdot%20440)

Now, the approach I took to get the waveform value is the following: get the waveform of a given instrument for frequency of 1 Hz, and instead of passing a value of linearly flowing time, modify ("stretch") this time to reflect the smooth change. For this to work, we need to calculate a definite integral from 0 to `t` from the above function.

To make it easier, let's first substitute some constant expressions with letters. Ideally we want such form that should be easier to integrate:

![latex](https://latex.codecogs.com/gif.latex?f%28t%29%20%3D%202%5E%7Bat%20&plus;%20b%7D%20%5Ccdot%20c)
and in such case, the letters correspond to:

![latex](https://latex.codecogs.com/gif.latex?%5C%5C%20a%20%3D%20%5Cfrac%7Bn_e%20-%20n_s%7D%7B12t_g%7D%20%5C%5C%20b%20%3D%20%5Cfrac%7Bn_s%20-%2069%7D%7B12%7D%20%5C%5C%20c%20%3D%20440)

The indefinite integral would be equal to:

![latex](https://latex.codecogs.com/gif.latex?%5Cint%20f%28t%29%20dt%20%3D%20%5Cfrac%7Bc%202%5E%7Bat%20&plus;%20b%7D%7D%7Baln2%7D%20&plus;%20C)

What we actually need is time elapsed from moment 0 to the current moment `t`, so it would be the following definite integral:

![latex](https://latex.codecogs.com/gif.latex?%5Cint%20_0%20%5Et%20f%28t%29%20dt%20%3D%20%5Cfrac%7Bc%202%5E%7Bat%20&plus;%20b%7D%7D%7Baln2%7D%20-%20%5Cfrac%7Bc%202%5Eb%7D%7Baln2%7D%20%3D%20%5Cfrac%7Bc%282%5E%7Bat&plus;b%7D-2%5Eb%29%7D%7Baln2%7D)

which concludes the explanation of the convoluted implementation of glissando in fsynth.