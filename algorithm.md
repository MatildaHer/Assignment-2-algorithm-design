## Pseudocode

```
Print "Welcome! Let's find a playlist that fits your venue!"  // simple greeting, more description could be added if ported to a website
Read spotify_clean_dataset_v2.csv into song_list  // already cleaned

Repeat:  // lets the user make several playlists
    Ask user to pick a venue: a) family  b) gym  c) café  d) study  e) store
    If the answer is not a, b, c, d or e:  // input check
        Print "Unknown venue"
        Stop
    Ask user how many songs for the playlist (song_count)
    Create empty lists: song_matches and playlist

    For every song in song_list:
        Set fits to false  // to reset each song
        If venue is a) family:
            fits = not explicit AND bpm >= 90 AND bpm <= 130 AND valence >= 0.5
        Else if venue is b) gym:
            fits = bpm >= 115 AND energy >= 0.7 AND valence >= 0.5
        Else if venue is c) café:
            fits = bpm >= 80 AND bpm <= 115 AND valence > 0.5
        Else if venue is d) study:
            fits = not explicit AND bpm < 110 AND energy < 0.5 AND acousticness > 0.2
        Else if venue is e) store:
            fits = not explicit AND alltime_rank <= 30
        If fits is true:
            Add the song to song_matches

    Sort song_matches by alltime_rank, lowest number first  // rank 1 = most streamed song

    For every song in song_matches:
        If the playlist has song_count songs:  // to follow requested playlist length
            Stop
        Else:
            Add the song to the playlist

    If the playlist is empty:
        Print "No songs matched the criteria"
    Else:
        If song_count > number of song_matches:  // only when there are fewer matches than requested
            Print number of song_matches + " songs matched, change venue or criteria for more"
        Print venue + " playlist:"  // heading
        Print each title and artist

    Print "Enjoy your playlist!"
    Ask "Make another playlist? (yes/no)"
Until the answer is "no"
