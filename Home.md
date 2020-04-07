### Welcome to the wiki for Vocal participation In multiparty iNterActions (VINA)!
![VINA logo](images/vina1.png)

VINA has been developed for the purposes of making state-of-the-art neural network models for multimedia applications available to the public for robust, accurate and automated analysis of multiparty interactions. 
Vocal participation analysis in decision-making meetings can give a preliminary insight into diversity and inclusion in highly influential interactions. Such analysis can be carried out along various demographics such as gender (male vs female vs other), age (child vs adult) and even race.

In VINA, we focus on gendered analysis of vocal participation by providing percentage female speaking time estimates during the course of a meeting. 

### Description of the VINA pipeline:
<p align="center"> 
<img src="images/spte2.jpg">
</p>

The pipeline consists of two main technical components for audio processing of the multimedia inputs:

1. #### Speech Activity Detection - [github](https://github.com/usc-sail/mica-speech-activity-detection)

   Speech Activity Detection (SAD) is the process of classifying a given audio-segment as speech or non-speech. SAD is often a preliminary step to most other end-goal tasks such as speaker recognition, gender identification and speech recognition. 

   For VINA, we use a state-of-the-art SAD model developed for the domain of movies. The model uses a convolutional architecture which takes in 64-dimensional log-mel filterbank features as audio input. For more details about the model training/benchmarking, please refer to the [ICASSP publication](http://150.162.46.34:8080/icassp2019/ICASSP2019/pdfs/0004105.pdf).

2. #### Gender Identification - [github](https://github.com/usc-sail/mica-gender-from-audio)

   After SAD, each detected speech segment is then processed to identify the corresponding speaker's gender from audio. For this purpose, we use a model developed for identifying gender from movie audio (state-of-the-art). The gender ID system uses audioset *[vggish](https://github.com/tensorflow/models/tree/master/research/audioset/vggish)* features as input. For details about the model training, refer to the [InterSpeech publication](https://sail.usc.edu/~mica/pubs/hebbar2018improving.pdf)

### Disclaimers:
1. This application has been developed for research purposes only and holds further scope for improvement.
2. We recognize that gender is a social construct and is non-binary. This application identifies two presentations of gender based on the development data.
3. We acknowledge that automatically identifying gender is a culturally sensitive topic. Our research and development is carried out respectfully and in the ultimate interest of promoting diversity and inclusion of persons in meetings.

## Acknowledgements
Project collaborators: *Fernando Rivera* and *Tracy Tuplin* from [International Telecommunication Union](www.itu.int)

Website and Logo design: *Swarna Hebbar* (incl. website)
