Welcome to the Detecting-Spoof-Emails-with-Information-Fusion wiki!

## How to Run
Autamated installation can be done using the start.sh file.
### Step 0: Download Glove Vectors
Due to githubs file size limitation this cannot be included in the repository , so download , unzip and move the
files into the Prototype/loader folder
```
wget http://nlp.stanford.edu/data/glove.6B.zip
unzip glove.6b.zip
```
### Step 1: Easy one liner install depencencies 
```
sudo pip3 install inquirer tqdm colorama nltk pandas autocorrect pympler keras tensorflow keras_metrics sklearn ann_visualizer pyfiglet textblob
```

### Step 2 : Install the punkt NLTK wordlist

```
python3 -m textblob.download_corpora
```

### step 3 : Run the SEA 

```
cd /Prototype/
python3 -W ignore start.py
```

## Options for Naive Bayes

1. Show top 10 most informative Features
2. Test a subject heading and email address without filtering
3. Test a subject heading and email address with filtering

## Options for LSTM

1. Test a subject heading and email address without filtering
2. Test a subject heading and email address with filtering
