# Zeto

Is it a real exoplanet or a false alarm? Zeto is a web app that helps answer that. Our team of six built it in 24 hours at the NASA Space Apps hackathon in October 2025, for the challenge *A World Away: Hunting for Exoplanets with AI*.

<img src="images/zeto.png" width="600" alt="Zeto welcome screen">

## What it does

- **Chat with Zeto:** it asks for nine measurements, one at a time, like the orbital period, transit depth and planet radius. Then it tells you what it thinks you found
- **Habitability score:** confirmed planets also get a score from 0 to 100%
- **CSV upload:** got a lot of observations? Upload them together and download the same file with a prediction for every row

## How it looks

| Answer Zeto's questions | Wait while it works |
| --- | --- |
| <img src="images/zeto-chat.png" alt="The chat asking for the last of nine measurements"> | <img src="images/zeto-analyzing.png" alt="The analysis screen, 46% done"> |
| **Get the verdict** | **Or check a whole file at once** |
| <img src="images/zeto-result.png" alt="The result: exoplanet candidate, 65.6% confidence"> | <img src="images/zeto-csv.png" alt="Results for a CSV file: 1000 rows, 403 confirmed, 401 candidates and 196 false positives"> |

These four are from our demo video, back when the model was online.

## Status

The hackathon servers are offline now. The interface still runs, but it can't make predictions without the API.

This repo has the frontend only. The model and its API were hosted separately.

## Run it

You need [Node.js](https://nodejs.org).

```bash
npm install
npm run dev
```

To connect your own API, change the endpoints in `src/components/AnalysisPage.tsx` and `src/components/ChatbotPage.tsx`.

## Built with

React, TypeScript and Vite for the interface, and Python for the model.

## My part

I worked on the machine learning side, from training the model to the prediction flow for new observations. In my notebook, XGBoost reached 70.2% accuracy and 0.707 macro F1 on 4,129 examples it hadn't seen.

This is my fork. The original is [David-Amir-18/ZETO](https://github.com/David-Amir-18/ZETO).
