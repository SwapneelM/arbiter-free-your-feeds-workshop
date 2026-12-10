# Free your feeds: a workshop with Arbiter

A two-hour workshop for beginners. You study a social media feed with Python and work
out what an advertiser would conclude about its owner. By SimPPL, the nonprofit team
behind Arbiter.

This repository holds one file to run: `feed-workshop.ipynb`. The same file runs in
Google Colab, in a GitHub Codespace and on a laptop.

## 1. Get the data

The class data is a zip of real public posts and ads. It lives on Google Drive, not in
this repository:

**[Class folder on Google Drive](https://drive.google.com/drive/folders/1bKpPl8p_D0MIdW1LtPKU_335HfPzHM_Z)** → download `feed-sample.zip`

The slides for the session are in the same folder.

## 2. Run the notebook

### In Google Colab

1. Go to https://colab.research.google.com and sign in with a Google account.
2. Choose File, Upload notebook, and pick `feed-workshop.ipynb` from this repository.
3. Click the folder icon on the left of Colab and upload `feed-sample.zip`.
4. Run the first code cell, "Setup". It takes about two minutes and prints which data it will read.
5. Choose Runtime, Run all, or run the cells one at a time with Shift+Enter as we go.

### In a GitHub Codespace or on a laptop

1. Put `feed-workshop.ipynb` in a folder, and put `feed-sample.zip` in a folder called `data` next to it.
2. Open the notebook and run the first code cell, "Setup". The first time it installs the libraries, which takes several minutes in a Codespace. It unpacks the zip into `data/sample` and prints which data it will read.
3. Run the rest from top to bottom.

The first time, the photo and video steps download their models and take a few minutes.

## What the notebook covers

1. Where the posts came from, and how collecting from inside your own browser differs from scraping and from an API.
2. Reading the words in photos and the speech in videos.
3. How the feed feels: a word list, then a model with seven emotions.
4. Which sentences make a claim someone could check, with a hand check of the model.
5. A network of the accounts in the feed.
6. The interest profile an advertiser would build, and who paid to reach you.
7. Which of these steps you would hand to a large language model such as Claude or ChatGPT, weighed in privacy, money, time and how you check the answer.

The claims step scores 30 sentences so that it finishes in two to three minutes in a
Codespace. The setting is called `how_many`. Raise it when you can leave the cell running.

## Using your own feed

Zip the `Arbiter Scroll Data` folder that the Arbiter Data Donation extension saved. In
Colab, upload that zip in step 3 instead of the class sample. In a Codespace or on a
laptop, put it at `data/my-feed.zip`. Keep your own feed out of any public repository.

If the setup cell finds no feed of yours, it looks for the class sample in `data/`, then
tries to fetch it from the Drive folder itself. If that fails, it uses a small made-up
practice feed packed inside the notebook, so every cell still runs.

## Your data stays yours

The notebook reads your posts on the computer it runs on and sends them nowhere else. A
zip you upload to Colab goes to your own Colab session. It is deleted when the session
ends, or sooner if you choose Runtime, Disconnect and delete runtime. In a Codespace the
zip sits on the machine GitHub runs for you until you delete the Codespace.
