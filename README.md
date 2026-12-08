# Smart Bin Challenge

Build an app that looks at a photo of waste and says which bin it belongs to:
**cardboard, glass, metal, paper or plastic**.

You work in pairs. You train a model on a small dataset, put it in a Streamlit app, deploy the app, and send your
predictions to the class leaderboard.

> The app skeleton and the submission instructions will be added here before the session.

## Data

```
data/
├── train/                   500 labelled images, 100 per class
│   ├── cardboard/
│   ├── glass/
│   ├── metal/
│   ├── paper/
│   └── plastic/
├── test/                    1,040 images without labels
└── sample_submission.csv    the format of your predictions
```

All images are 256 × 256 JPEG files. They come from different places (a white table, a waste centre, the street), and
the training set is small on purpose: how you use it matters.

## Your model

Start from one of these pretrained models (all in `torchvision`), then change what you want: the classifier, dropout,
the layers you train, data augmentation, the training settings.

| Model | Good to know |
|---|---|
| MobileNetV3-Small | the fastest on a laptop without a GPU |
| ResNet-18 | the one you used in the transfer learning lab |
| EfficientNet-B0 | slower to train on a CPU |

Keep part of `data/train` for validation, and write down what you tried and what it changed.

## Predictions

One row per test image, with the file name without `.jpg` and the class name in lower case:

```
id,prediction
a1b2c3d4e5,glass
f6a7b8c9d0,paper
```

## Rules

1. Train only on `data/train`. No other images, and no labelling of the test images by hand.
2. Your code must reproduce your predictions: you may be asked to run it again.
3. Never push a password or a token to GitHub.

## Credits

The images are adapted from public datasets: see [CREDITS.md](CREDITS.md).
