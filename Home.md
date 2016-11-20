# Python in Audio Research

## Start Python Audio in 3 Minutes

```sh
pip install soundfile
pip install numpy
```


## Graphical Dev Environments

* [Atom](https://atom.io) + Plugins
* [Spyder]
* [pyCharm]
* [Eclipse]

## Tutorials/Books

* [Python Data Science Handbook](https://github.com/jakevdp/PythonDataScienceHandbook) Excellent Book, look for the Tutorial notebooks
* [http://www.scipy-lectures.org/index.html](Deep Introduction to Numpy and Scipy)

## Basic Audio Packages

## Read/Write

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
* [essentia](http://essentia.upf.edu)
* [VamPy Host](https://code.soundsoftware.ac.uk/projects/vampy-host)
* [NUSSL](https://github.com/interactiveaudiolab/nussl)
* Scikit-LEarn
* Keras
* mir_eval
* [pyAudioAnalysis](https://github.com/tyiannak/pyAudioAnalysis) Feature Extraction + Classification
* [pyYAAFE](http://yaafe.sourceforge.net) Python bindings for YAAFE
* [PYO](https://github.com/belangeo/pyo) C++ lib with python bindings for realtime audio (like supercollider)
* dsdtools
* commonfate
* beta_ntf

### Visualisation/Plotting

* matplotlib
* seaborn
* bokeh

### Statistics

* Statsmodels
* Scipy.stats
* 

### Symbolic Music

* Music21
* MIDO
* [Mingus](http://bspaans.github.io/python-mingus/)

### Speed

* Numba
* CFFI
* PyCUDA (FFT)