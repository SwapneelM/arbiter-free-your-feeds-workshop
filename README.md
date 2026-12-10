# Free your feeds: a workshop with Arbiter

A two-hour workshop for beginners. You study a social media feed with Python and work
out what an advertiser would conclude about its owner. By SimPPL, the nonprofit team
behind Arbiter.

This repository holds one file to run: `feed-workshop.ipynb`.

## 1. Get the data

The class data is a zip of real public posts and ads. It lives on Google Drive, not in
this repository:

**[Class folder on Google Drive](https://drive.google.com/drive/folders/1bKpPl8p_D0MIdW1LtPKU_335HfPzHM_Z)** → download `feed-sample.zip`

The slides for the session are in the same folder.

## 2. Run the notebook

1. Go to https://colab.research.google.com and sign in with a Google account.
2. Choose File, Upload notebook, and pick `feed-workshop.ipynb` from this repository.
3. Click the folder icon on the left of Colab and upload `feed-sample.zip`.
4. Run the first code cell, "Setup for Colab". It takes about two minutes and prints which data it will read.
5. Choose Runtime, Run all, or run the cells one at a time with Shift+Enter as we go.

The first time, the photo and video steps download their models and take a few minutes.

## Using your own feed

Zip the `Arbiter Scroll Data` folder that the Arbiter Data Donation extension saved, and
upload that zip in step 3 instead of the class sample.

If you upload no zip, the setup cell tries to fetch the class sample from the Drive folder
itself. If that fails, it uses a small made-up practice feed packed inside the notebook,
so every cell still runs.

## Your data stays yours

A zip you upload goes to your own Colab session and nowhere else. It is deleted when the
session ends, or sooner if you choose Runtime, Disconnect and delete runtime.
