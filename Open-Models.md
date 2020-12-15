# Open Models

The following models have been trained for [Rhasspy](https://github.com/rhasspy/rhasspy) using open datasets.

## Speech to Text

These Kaldi nnet3 models were trained using [ipa2kaldi](https://github.com/rhasspy/ipa2kaldi) on lexicons that use [IPA](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet).
They are suitable for use on lower-end hardware like the Raspberry Pi.

| Name                                                            | Language | Type                 | Data Hours | WER    |
| ----                                                            | -------- | ----                 | ---------- | ---    |
| [cs_kaldi-rhasspy](https://github.com/rhasspy/cs_kaldi-rhasspy) | Czech    | Kaldi nnet3 TDNN-250 | 44         | 11.03% |
| [es_kaldi-rhasspy](https://github.com/rhasspy/es_kaldi-rhasspy) | Spanish  | Kaldi nnet3 TDNN-250 | 508        | 2.03%  |
| [fr_kaldi-rhasspy](https://github.com/rhasspy/fr_kaldi-rhasspy) | French   | Kaldi nnet3 TDNN-250 | 805        | 3.23%  |
| [it_kaldi-rhasspy](https://github.com/rhasspy/it_kaldi-rhasspy) | Italian  | Kaldi nnet3 TDNN-250 | 280        | 2.86%  |
| [ru_kaldi-rhasspy](https://github.com/rhasspy/ru_kaldi-rhasspy) | Russian  | Kaldi nnet3 TDNN-250 | 1855       |        |


## Text to Speech

These [MozillaTTS](https://github.com/mozilla/TTS) models were trained using [Larynx](https://github.com/rhasspy/larynx) with [IPA](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet) phonemes.
They are suitable for use on lower-end hardware like the Raspberry Pi.

| Name                                                                | Language | Type    | Dataset                                                                         |                                                                              |
| ----                                                                | -------- | ----    | ----------                                                                      | ---                                                                          |
| [de_larynx-thorsten](https://github.com/rhasspy/de_larynx-thorsten) | German   | GlowTTS | [thorsten](https://github.com/thorstenMueller/deep-learning-german-tts/)        | [Samples](https://github.com/rhasspy/de_larynx-thorsten/tree/master/samples) |
| [es_larynx-css10](https://github.com/rhasspy/es_larynx-css10)       | Spanish  | GlowTTS | [css10](https://www.kaggle.com/bryanpark/spanish-single-speaker-speech-dataset) | [Samples](https://github.com/rhasspy/es_larynx-css10/blob/master/samples)    |
| [fr_larynx-siwis](https://github.com/rhasspy/fr_larynx-siwis)       | French   | GlowTTS | [SIWIS](https://datashare.is.ed.ac.uk/handle/10283/2353)                        | [Samples](https://github.com/rhasspy/fr_larynx-siwis/blob/master/samples)    |
| [nl_larynx-rdh](https://github.com/rhasspy/nl_larynx-rdh)           | Dutch    | GlowTTS | [rdh](https://github.com/r-dh/dutch-vl-tts)                                     | [Samples](https://github.com/rhasspy/nl_larynx-rdh/blob/master/samples)      |
| [ru_larynx-nikolaev](https://github.com/rhasspy/ru_larynx-nikolaev) | Russian  | GlowTTS | [M-AI Labs](https://www.caito.de/2019/01/the-m-ailabs-speech-dataset/)          | [Samples](https://github.com/rhasspy/ru_larynx-nikolaev/blob/master/samples) |
