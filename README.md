# Overview

**Title:** Playlist Generator for Commercial Venues

**Project Type:** Music dataset analysis and rule-based playlist generation

**Project Group Number:** 9

**Group Members:** Carmen-Mihaela and Matilda


This project explores how audio features can be used to select songs that suit different venues. We used a dataset of the 100 most-streamed songs on Spotify as of 2025 to develop a rule-based algorithm that builds a playlist for five venue types:

- Family
- Gym
- Café
- Study
- Store

The main objective is to create an algorithm that maps a method for how tempo/bpm, energy, valence, acousticness and explicit content can be used to decide whether a song fits a venue, and how pseudocode can turn those rules into a playlist of the length the user asks for.

**Goal:** How effectively can audio characteristics such as tempo, energy, valence and acousticness be used to match popular songs to different venues? // How effectively can an algorithm be used to curate playlists for specific venues using tailored rules?

## About Our Dataset

The project uses a cleaned dataset (`spotify_clean_dataset_v2.csv`) containing 100 songs by roughly 80 different primary artists. For our algorithm, we selected the following input features:

- `bpm`: tempo of the song in beats per minute
- `energy`: intensity and activity of the song (0–1)
- `valence`: the song's mood from mellow to upbeat (0–1)
- `acousticness`: how acoustic the song sounds (0–1)
- `explicit`: true/false value of whether the song contains explicit content
- `alltime_rank`: position in the all-time most-streamed ranking (1 = most streamed)

Other columns, such as song title and artist, are used only to display the final playlist. Genre is not used in the rules, because genre is a text label that is not easily definable. The selected audio features describe how a song sounds using clear numeric rules.

The dataset was cleaned before use (missing values, misspelt artist names, attributes we did not require and duplicates were removed), so the algorithm reads it directly.

## Credit

- **Dataset:** Spotify Wrapped 2025 | Top Songs & Artists (Kaggle)
- **Source:** [https://www.kaggle.com/datasets/alitaqishah/spotify-wrapped-2025-top-songs-and-artists/data](https://www.kaggle.com/datasets/alitaqishah/spotify-wrapped-2025-top-songs-and-artists/data)
- **Size:** 100 records presented as 3 datasets on the creator's page
- **Data format:** CSV
- **Credit:** Syed Ali Taqi

## Preliminary Findings

The number of songs that fit each venue in the cleaned dataset:

| Venue | Matching songs |
|---|---|
| Family | 33 |
| Gym | 19 |
| Café | 32 |
| Study | 17 |
| Store | 26 |

## Algorithm Set-Up + Methodology

### Lines 1–5: Intro

Print a welcome message and read the cleaned CSV file into a list of songs.

### Lines 6–13: User Input

Ask the user to pick a venue (family, gym, café, study or store). If the answer is not one of the five options, print "Unknown venue" and return to the start. Then ask how many songs the playlist should contain.

### Lines 14–29: Venue Rules

Every song is tested against the rule for the chosen venue. Songs that fit are added to a list of matches.

| Venue | Rule |
|---|---|
| Family | not explicit, bpm 90–130, valence ≥ 0.5 |
| Gym | bpm ≥ 115, energy ≥ 0.7, valence ≥ 0.5 |
| Café | bpm 80–115, valence ≥ 0.5 |
| Study | not explicit, bpm < 110, energy < 0.5, acousticness > 0.2 |
| Store | not explicit, alltime_rank ≤ 30 |

### Line 31: Sorting

The matching songs are sorted by `alltime_rank`, lowest number first, so the most-streamed songs come first.

### Lines 33–37: Playlist Generation

Songs are added from the sorted list until the playlist reaches the requested length. No song is added twice, but if the length of the playlist is too short, the playlist may loop/repeat.

### Lines 39–52: Output

- If no songs match, the algorithm prints "No songs matched the criteria".
- If fewer songs match than requested, the program prints how many matched and suggests changing the venue or criteria.
- Otherwise, the program prints the venue name as a heading, followed by each title and artist.

After each playlist, the program prints "Enjoy your playlist!" and asks whether the user wants to make another one. The program loops until the answer is "no".


## External Files

You can find our shared Google Drive files here:
[https://drive.google.com/drive/folders/1y17xy9PyxSmlFbHBFO-AsQAnDBpsyQ1n?usp=drive_link](https://drive.google.com/drive/folders/1y17xy9PyxSmlFbHBFO-AsQAnDBpsyQ1n?usp=drive_link)

Our planning can be found here:
[https://miro.com/app/board/uXjVEFD_lGs=/?share_link_id=23615846055](https://miro.com/app/board/uXjVEFD_lGs=/?share_link_id=23615846055)
