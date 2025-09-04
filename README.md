Music Generation System using Long Short-Term Memory (LSTM)
===========================================================

This project showcases a music generation system that uses a Long Short-Term Memory (LSTM) neural network to compose new musical pieces. By training on existing MIDI files, the model learns the patterns, melodies, and rhythms of the music and can then generate a new, original MIDI file in a similar style. The project also includes functionality to convert the generated MIDI into an audio file for easy listening.

Overview
--------

The core of this project is a deep learning model built with TensorFlow and Keras that is trained on a dataset of musical notes extracted from MIDI files. The LSTM architecture is particularly well-suited for this task due to its ability to remember long-term dependencies in sequential data, which is essential for creating coherent and pleasant-sounding music. After training, the model can predict a sequence of notes to create a new musical composition.

Workflow
--------

The project is structured into a clear and logical workflow, from data preparation to the final audio output:

1.  **Data Preparation**:
    
    *   MIDI files (in this case, songs by Michael Jackson) are parsed using the music21 library to extract all the notes and rests.
        
    *   These musical elements are converted into a string representation.
        
2.  **Data Preprocessing**:
    
    *   A vocabulary of all unique notes and rests is created.
        
    *   Each unique element is mapped to an integer, and vice versa.
        
    *   The entire sequence of notes is then transformed into a sequence of integers.
        
    *   The data is prepared for the LSTM model by creating input sequences of a fixed length (e.g., 100 notes) and a corresponding output note.
        
    *   The input data is normalized and reshaped to be compatible with the LSTM layers.
        
3.  **LSTM Model Building**:
    
    *   A sequential model is built using TensorFlow's Keras API.
        
    *   The model consists of two LSTM layers with dropout for regularization, followed by a dense layer and a final softmax output layer that predicts the probability of the next note.
        
    *   The model is compiled with the categorical\_crossentropy loss function and the adam optimizer.
        
4.  **Model Training**:
    
    *   The model is trained on the prepared input sequences and output notes for a specified number of epochs (200 in this case).
        
5.  **Music Generation**:
    
    *   A random sequence of notes is chosen as a "seed" to start the generation process.
        
    *   The model then iteratively predicts the next note in the sequence.
        
    *   The predicted note is added to the generated music, and the seed sequence is updated to include the new note.
        
    *   This process is repeated to generate a new musical piece of a desired length (500 notes in this implementation).
        
6.  **MIDI and Audio Output**:
    
    *   The generated sequence of note strings is converted back into music21 note and rest objects.
        
    *   These objects are assembled into a musical stream, which is then saved as a MIDI file (generated\_music.mid).
        
    *   Finally, the project uses fluidsynth and midi2audio to synthesize the MIDI file into a WAV audio file (output\_audio.wav), which can be played directly in the notebook.
        

Prerequisites
-------------

*   A Python environment (such as Google Colab or Kaggle).
    
*   An internet connection to download dependencies.
    
*   For audio playback in a local environment, you may need to install fluidsynth separately.
    

Dependencies
------------

The project requires the following Python libraries, which are installed in the notebook:

*   numpy
    
*   tensorflow
    
*   music21
    
*   midi2audio
    

The notebook also installs the fluidsynth system package, which is necessary for audio synthesis.

How to Use
----------

1.  Open the code.ipynb notebook.
    
2.  Make sure you have your MIDI files (e.g., Michael\_Jackson\_-\_Bad.mid and Michael\_Jackson\_-\_Smooth\_Criminal.mid) uploaded to your environment.
    
3.  Run the cells of the notebook in order. The script will:
    
    *   Prepare the dataset from the MIDI files.
        
    *   Build and train the LSTM model.
        
    *   Generate a new music sequence.
        
    *   Save the new music as a MIDI file.
        
    *   Convert the MIDI to a WAV file and provide an audio player to listen to the generated music.
        

I'm ready for the next project whenever you are!