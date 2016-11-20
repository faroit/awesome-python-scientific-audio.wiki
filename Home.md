# Python in Audio Research

this is made to be comprehensive, curated list of audio libraries. 
There is already [this list](https://wiki.python.org/moin/PythonInMusic), but it not up to date and includes too much packages of special interest.

[The Ecosystem](http://anvaka.github.io/pm/#/galaxy/python?cx=-2700&cy=377&cz=5622&lx=-0.0869&ly=-0.2315&lz=-0.0338&lw=0.9684&ml=150&s=1.75&l=1&v=2015-09-27T13-00-00Z)

## Start Python Audio in 3 Minutes

```sh
pip install soundfile
```

```python
def process_audio(signal, factor=1.0):
    return signal * multiplier

# read wavfile into numpy array of shape (nb_channels, nb_samples)
audio, fs = sf.read("input.wav")
# Process audio
processed_audio = process_audio(audio, factor=0.5)
# write out processed audio to file
sf.write("out.wav", processed_audio, fs)
```

## Graphical Dev Environments

* [Atom](https://atom.io) + [Flake8](https://atom.io/packages/linter-flake8)
* [Spyder](https://github.com/spyder-ide/spyder)
* [pyCharm]
* [Eclipse]

## Tutorials/Books

* [Python Data Science Handbook](https://github.com/jakevdp/PythonDataScienceHandbook) Excellent Book, look for the Tutorial notebooks
* [http://www.scipy-lectures.org/index.html](Deep Introduction to Numpy and Scipy)

## Basic Audio Packages

## Read/Write

* [pySox](https://github.com/rabitt/pysox)

Do not use scipy.io.wavfile, because it doesn't scale the data to [0, 1] also it doesn't

### Courses/Notebooks

* https://github.com/spatialaudio/selected-topics-in-audio-signal-processing-exercises
* [Sound Field Synthesis Toolbox](Sound Field Synthesis Toolbox for Python)
* [BrianHears, Auditory Models](http://www.briansimulator.org/docs/index.html)
* FFT (use scipy.fftpack.fft instead of np.fft)
* pyFFTW3
* [pyAV](https://mikeboers.github.io/PyAV)
* [Audioread](https://github.com/beetbox/audioread) general purpose audio decoder
* [NSGT](https://github.com/grrrr/nsgt)
* [MDCT](https://github.com/nils-werner/mdct)
* [STFT](https://github.com/nils-werner/stft)
* [Gammatone](https://github.com/detly/gammatone)
* [Loudness](https://github.com/deeuu/loudness)
* (Py)Soundfile
* (Py)Soundcard
* [python-sounddevice = another portaudio wrapper](https://github.com/spatialaudio/python-sounddevice)
* PyRubberband
* Resampy
* [https://github.com/stitchfix/NTFLib](https://github.com/stitchfix/NTFLib)
* [librosa](https://github.com/librosa/librosa)
* [Madmom](https://github.com/CPJKU/madmom)
* [essentia](http://essentia.upf.edu) C++ feature extractor + general purpose audio/MIR related dsp algorithms like pitch tracking, beat detection
* [aubio](http://aubio.org/) feature extractor, written in C, python interface
* [audiolazy](https://github.com/danilobellini/audiolazy) Realtime Audio Processing lib, general purpose
* [VamPy Host](https://code.soundsoftware.ac.uk/projects/vampy-host)

### Machine-Learning / Deep Neural Networks

* Scikit-LEarn
* Keras
* Lasagne
* Tensorflow

#### Optimization

* [Scipy Optimize](https://docs.scipy.org/doc/scipy-0.18.1/reference/optimize.html)
* [BayesPy - Bayesian Python](https://github.com/bayespy/bayespy)
* [lmfit-py](http://lmfit.github.io/lmfit-py/) Non-Linear Least-Square Minimization and Curve-Fitting for Python

* mir_eval
* [pyAudioAnalysis](https://github.com/tyiannak/pyAudioAnalysis) Feature Extraction + Classification
* [pyYAAFE](http://yaafe.sourceforge.net) Python bindings for YAAFE
* [PYO](https://github.com/belangeo/pyo) C++ lib with python bindings for realtime audio (like supercollider)

#### Source Separation

* [pyFASST](https://github.com/wslihgt/pyfasst)
* [dsdtools](https://github.com/faroit/dsdtools)
* [commonfate](https://github.com/aliutkus/commonfate)
* beta_ntf
* [NUSSL](https://github.com/interactiveaudiolab/nussl)
* [Simfa, NMF flavors](http://nimfa.biolab.si)

### Visualisation/Plotting

* matplotlib
* seaborn
* bokeh

### Statistics

* Pandas
* Statsmodels
* Scipy.stats

### Symbolic Music

* Music21
* MIDO Realtime MIDI
* [Pretty-MIDI](https://github.com/craffel/pretty-midi) Utility functions for handling MIDI data in a nice/intuitive way
* [Mingus](http://bspaans.github.io/python-mingus/)

### Speed

* Numba

### Bind Existing Libs

* [rpy2](http://rpy2.bitbucket.org/) call R from python
* [Matlab_Wrapper](https://github.com/mrkrd/matlab_wrapper) runs code in matlab and returns results to python
* [CFFI]()
* [pybind11](https://pypi.python.org/pypi/pybind11)
* PyCUDA (FFT)