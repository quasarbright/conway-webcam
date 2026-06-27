# Conway Webcam

Conway's Game of Life running on your webcam feed.

Edge detection (Sobel filter) runs on the webcam every frame and forces edge pixels alive, so you appear in the automaton as a silhouette that keeps seeding new life. The rest is standard B3/S23 Conway running on the GPU.

**[Live demo](https://quasarbright.github.io/conway-webcam/)**

## Controls

| Control | Description |
|---|---|
| Edge threshold | How sensitive the edge detector is — lower shows more of you, higher shows only sharp outlines |
| Steps / frame | How many Conway generations advance per frame — higher means the automaton evolves faster |
| Color | Webcam (your actual colors), Classic green, or White |
| ↺ Restart | Clear all live cells and start fresh |
