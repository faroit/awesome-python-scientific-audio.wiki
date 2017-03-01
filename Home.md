# Python in Audio Research

The python ecosystem [is huge](http://anvaka.github.io/pm/#/galaxy/python?cx=-2700&cy=377&cz=5622&lx=-0.0869&ly=-0.2315&lz=-0.0338&lw=0.9684&ml=150&s=1.75&l=1&v=2015-09-27T13-00-00Z)

The idea of this repository is to create a comprehensive, curated list of python software and packages related to scientific research in audio. 

## Related lists
 
There is already [this list](https://wiki.python.org/moin/PythonInMusic), but it not up to date and includes too many packages of special interest that are mostly not relevant for scientific applications. [Awesome-Python](https://github.com/vinta/awesome-python) is large curated list of python packages. However the audio section is very small. 

## Python Workflows

### Spyder a.k.a the thing that looks like Matlab

[Spyder](https://github.com/spyder-ide/spyder) is an Open Source Python IDE that comes with feautures like variable explorer and a builtin iPython/jupyter kernel view. Sometimes a bit buggy, but if you really rely on the MATLAB workflow this is the way to go. ⚠️ painful to install without anaconda.

## IO

* [beets](http://beets.io/) - A music library manager and [MusicBrainz](https://musicbrainz.org/) tagger.
* [dejavu](https://github.com/worldveil/dejavu) - Audio fingerprinting and recognition.
* [pydub](https://github.com/jiaaro/pydub) - Manipulate audio with a simple and easy high level interface.
* [TimeSide](https://github.com/Parisson/TimeSide) - Open web audio processing framework.

## Packages to access public APIs

* [Youtube-Downloader](https://github.com/rg3/youtube-dl) Download youtube videos (and the audio)
* [Soundcloud API](https://github.com/soundcloud/soundcloud-python) A Python wrapper around the Soundcloud API

### Basic Audio Packages

#### Read/Write

* [(Py)Soundfile](https://github.com/bastibe/PySoundFile) - is an audio library based on libsndfile, CFFI, and NumPy
* [(Py)Soundcard](https://github.com/bastibe/PySoundCard) - is an audio library based on PortAudio for realtime audio processing
* [pySox](https://github.com/rabitt/pysox)
* [pyAV](https://mikeboers.github.io/PyAV)
* [tinytag](https://github.com/devsnd/tinytag) - A library for reading music meta data of MP3, OGG, FLAC and Wave files.
* [audiolazy](https://github.com/danilobellini/audiolazy) - Expressive Digital Signal Processing (DSP) package for Python.
* [audioread](https://github.com/beetbox/audioread) - Cross-library (GStreamer + Core Audio + MAD + FFmpeg) audio decoding.
* [python-sounddevice](https://github.com/spatialaudio/python-sounddevice) another portaudio wrapper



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
* [mir_eval](https://github.com/craffel/mir_eval) common heuristic accuracy scores for various MIR tasks.

#### 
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

#### Speech Processing

### Visualisation/Plotting

* matplotlib
* seaborn
* bokeh

### Statistics

* Pandas
* Statsmodels
* Scipy.stats

### Symbolic Music / MIDI

* [Music21](http://web.mit.edu/music21/) - a Toolkit for Computer-Aided Musicology
* [Mido](https://mido.readthedocs.io/en/latest/) - Realtime MIDI wrapper 
* [Pretty-MIDI](https://github.com/craffel/pretty-midi) Utility functions for handling MIDI data in a nice/intuitive way
* [mingus](http://bspaans.github.io/python-mingus/) - An advanced music theory and notation package with MIDI file and playback support.

### Speed up your code

* Numba
* PyCUDA (FFT)

### Bindings/Wrappers to other languages

* [rpy2](http://rpy2.bitbucket.org/) call R from python
* [Matlab_Wrapper](https://github.com/mrkrd/matlab_wrapper) runs code in matlab and returns results to python
* [CFFI]() - easily interface c libraries
* [pybind11](https://pypi.python.org/pypi/pybind11) - interface c++ code
* [VamPy Host](https://code.soundsoftware.ac.uk/projects/vampy-host) - interface compiled vamp plugins

## Tutorials/Books

* [Python Data Science Handbook](https://github.com/jakevdp/PythonDataScienceHandbook) Excellent Book, look for the Tutorial notebooks
* [MIR Notebooks](http://musicinformationretrieval.com/)
* [http://www.scipy-lectures.org/index.html](Deep Introduction to Numpy and Scipy)
* [From Python to Numpy](http://www.labri.fr/perso/nrougier/from-python-to-numpy/)
* https://github.com/spatialaudio/selected-topics-in-audio-signal-processing-exercises
* https://github.com/unpingco/Python-for-Signal-Processing

