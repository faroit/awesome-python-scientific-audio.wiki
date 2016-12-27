# Python in Audio Research

this is a comprehensive, curated list of python software and packages realted to scientific research in audio.

* signal processing
* music information retrieval
* speech processing
* ...

The python ecosystem [is huge](http://anvaka.github.io/pm/#/galaxy/python?cx=-2700&cy=377&cz=5622&lx=-0.0869&ly=-0.2315&lz=-0.0338&lw=0.9684&ml=150&s=1.75&l=1&v=2015-09-27T13-00-00Z)

## Related lists
 
There is already [this list](https://wiki.python.org/moin/PythonInMusic), but it not up to date and includes too much packages of special interest, mostly not relevant for scientific applications. [Awesome-Python](https://github.com/vinta/awesome-python) is large curated list of python packages. However the audio section is very small. Please contribute.


## Python Workflows


### Spyder a.k.a the thing that looks like Matlab

[Spyder](https://github.com/spyder-ide/spyder) is an Open Source Python IDE that comes with feautures like variable explorer and a builtin iPython/jupyter kernel view. Sometimes a bit buggy, but if you really rely on the MATLAB workflow this is the way to go. ⚠️ painful to install without anaconda.

### Jupyter Notebooks

Best way to generate reports that include code and and results/figures

- 👍 Easy to share. Can be hosted on github.com or [jupyter nbviewer](http://nbviewer.jupyter.org/)
- 👍 Looks great and you can [play audio](http://stackoverflow.com/a/30741861) right from the noteboook.
- ✊ Working is cells works for short code segments, but can become messy, when there are many functions
- 👎 Very limited builtin text editor
- 👎 Native format is binary, so it not working nicely together with git


### Atom

[Atom](https://atom.io) is a relatively new open source text editor which has a great plugin system.

* [Python-Autocomplete](https://atom.io/packages/autocomplete-python) autocompletion powered by Jedi. Also Go-to-definition.
* [Flake8](https://atom.io/packages/linter-flake8)
* ⭐️[Hydrogen](https://atom.io/packages/hydrogen) Jupyter notebook like environment inside Atom. Allows you to run cells similar to Matlab. 

## Graphical Dev Environments

* [pyCharm](https://www.jetbrains.com/pycharm) Commercial Python IDE by JetBrains. Has free community edition available.
* [PyDev](http://www.pydev.org) Eclipse based IDE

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

## from awesome list

* [audiolazy](https://github.com/danilobellini/audiolazy) - Expressive Digital Signal Processing (DSP) package for Python.
* [audioread](https://github.com/beetbox/audioread) - Cross-library (GStreamer + Core Audio + MAD + FFmpeg) audio decoding.
* [beets](http://beets.io/) - A music library manager and [MusicBrainz](https://musicbrainz.org/) tagger.
* [dejavu](https://github.com/worldveil/dejavu) - Audio fingerprinting and recognition.
* [pydub](https://github.com/jiaaro/pydub) - Manipulate audio with a simple and easy high level interface.
* [TimeSide](https://github.com/Parisson/TimeSide) - Open web audio processing framework.
* [tinytag](https://github.com/devsnd/tinytag) - A library for reading music meta data of MP3, OGG, FLAC and Wave files.

## Packages to access public APIs

* [Youtube-Downloader](https://github.com/rg3/youtube-dl) Download youtube videos (and the audio)

## Tutorials/Books

* [Python Data Science Handbook](https://github.com/jakevdp/PythonDataScienceHandbook) Excellent Book, look for the Tutorial notebooks
* [MIR Notebooks](http://musicinformationretrieval.com/)
* [http://www.scipy-lectures.org/index.html](Deep Introduction to Numpy and Scipy)
* [From Python to Numpy](http://www.labri.fr/perso/nrougier/from-python-to-numpy/)

### Basic Audio Packages

#### Read/Write

* [pySox](https://github.com/rabitt/pysox)
* [pyAV](https://mikeboers.github.io/PyAV)
* [Audioread](https://github.com/beetbox/audioread) general purpose audio decoder
* (Py)Soundfile
* (Py)Soundcard
* [python-sounddevice = another portaudio wrapper](https://github.com/spatialaudio/python-sounddevice)

Do not use scipy.io.wavfile, because it doesn't scale the data to [0, 1] also it doesn't support 24bit PCM wavfiles.

#### Courses/Notebooks

* https://github.com/spatialaudio/selected-topics-in-audio-signal-processing-exercises
* https://github.com/unpingco/Python-for-Signal-Processing

#### Transformations, General DSP

* FFT (use scipy.fftpack.fft instead of np.fft)
* pyFFTW3
* [librosa](https://github.com/librosa/librosa)

* [NSGT](https://github.com/grrrr/nsgt)
* [MDCT](https://github.com/nils-werner/mdct)
* [STFT](https://github.com/nils-werner/stft)²³
* [Gammatone](https://github.com/detly/gammatone)
* [Loudness](https://github.com/deeuu/loudness)
* [Sidekit](http://lium.univ-lemans.fr/sidekit)³ Speaker and Language recognition
* [talkbox](http://scikits.appspot.com/talkbox)² General speech/signal processing algorithms. ⚠️ Not maintained. 
* [Resampy](https://github.com/bmcfee/resampy) Efficient, high quality sample rate conversion.

#### Perceptial/Auditory Models

* [Sound Field Synthesis Toolbox](Sound Field Synthesis Toolbox for Python)
* [BrianHears, Auditory Models](http://www.briansimulator.org/docs/index.html)
* [Catchy](https://github.com/jvbalen/catchy)

#### Special Interest

* [PyRubberband](https://github.com/bmcfee/pyrubberband) A python wrapper for [rubberband](http://breakfastquay.com/rubberband/) to do pitch-shifting and time-stretching.

#### Realtime applications

* [PYO](https://github.com/belangeo/pyo) C++ lib with python bindings for realtime audio (like supercollider)

#### Music Information Retrieval

* [essentia](http://essentia.upf.edu) C++ feature extractor + general purpose audio/MIR related DSP algorithms like pitch tracking, beat detection.
* [Madmom](https://github.com/CPJKU/madmom) MIR packages with strong focus on beat detection, onset detection and chord recognition.
* [VamPy Host](https://code.soundsoftware.ac.uk/projects/vampy-host)
* [mir_eval](https://github.com/craffel/mir_eval) common heuristic accuracy scores for various MIR tasks.
* [pyAudioAnalysis](https://github.com/tyiannak/pyAudioAnalysis) Feature Extraction + Classification

* [pyYAAFE](http://yaafe.sourceforge.net) Python bindings for YAAFE

* [aubio](http://aubio.org/) feature extractor, written in C, python interface
* [audiolazy](https://github.com/danilobellini/audiolazy) Realtime Audio Processing lib, general purpose

### Machine-Learning / Deep Neural Networks

* Scikit-Learn
* Keras
* Lasagne
* Tensorflow

#### Optimization

* [Scipy Optimize](https://docs.scipy.org/doc/scipy-0.18.1/reference/optimize.html)
* [BayesPy - Bayesian Python](https://github.com/bayespy/bayespy)
* [lmfit-py](http://lmfit.github.io/lmfit-py/) Non-Linear Least-Square Minimization and Curve-Fitting for Python

#### Source Separation

* [pyFASST](https://github.com/wslihgt/pyfasst)
* [dsdtools](https://github.com/faroit/dsdtools)
* [commonfate](https://github.com/aliutkus/commonfate)
* beta_ntf
* [NUSSL](https://github.com/interactiveaudiolab/nussl)
* [Simfa, NMF flavors](http://nimfa.biolab.si)
* [NTFLib](https://github.com/stitchfix/NTFLib)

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
* [mingus](http://bspaans.github.io/python-mingus/) - An advanced music theory and notation package with MIDI file and playback support.

### Speed

* Numba

### Bindings/Wrappers to other languages

* [rpy2](http://rpy2.bitbucket.org/) call R from python
* [Matlab_Wrapper](https://github.com/mrkrd/matlab_wrapper) runs code in matlab and returns results to python
* [CFFI]()
* [pybind11](https://pypi.python.org/pypi/pybind11)
* PyCUDA (FFT)