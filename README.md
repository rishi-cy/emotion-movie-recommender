# Emotion-Based Movie Scene Recommendation System 🎬

## Overview
This project recommends movie scenes based on user emotions expressed in text. Instead of relying on genres or ratings, it understands how a user feels and suggests emotionally similar scenes.

## Features
- Emotion detection using a Bi-LSTM model
- Scene-level recommendation from movie dialogues
- Hybrid similarity approach:
  - Emotion similarity
  - Text similarity (TF-IDF)
- Real-time inference using saved model (no retraining required)

## How It Works
1. User enters a sentence expressing emotion
2. Model converts it into an emotion embedding
3. System compares it with precomputed scene embeddings
4. Returns top matching scenes along with movie names

## Example

**Input:**
I think I'm falling in love

**Output:**
🎬 10 things i hate about you
🎭 I teach her French, get to know her, dazzle her with charm and she falls in love with me. Unlikely, but even so, she still can't go out with you.  So what's the point?

🎬 friday the 13th part viii: jason takes manhattan
🎭 There's always a chance they'll confess. Really?  I don't work with violent cases, I work with children.  But even a kid lies.  They love it when they get you to believe something that isn't true.  Don't you think Stargher would do the same? Sometimes... Once they've been caught they feel a need for disclosure.  They have so much they want to tell. But they've never had a sympathetic ear. They need someone to understand why.  Stargher used to hide the bodies very carefully.  It was part of the ritual. Some weren't found for weeks and any physical evidence had been meticulously wiped clean.  But these last three... They were still in water - always in water - but  Listen, he wasn't just careless.  It went beyond that... Okay.  Let's assume he wanted you to find him, that some part of him hated what he was doing... Most likely, that part is dead.  Schizophrenics with Whalen's Infraction sever all ties with the real world.  I'm sorry, I really am.

🎬 charade
🎭 Dad? I love this guy! Dad?? What? The money? Ahh, maybe next summer.

## Tech Stack
- Python
- PyTorch
- Natural Language Processing (NLP)
- TF-IDF

## How to Run

```bash
pip install -r requirements.txt