# Harmonic Choreography Studio

Compose by moving through harmonic space: a playable, single-file geometric digital audio workstation.

**[Launch the studio (GitHub Pages)](https://aggredicus.github.io/3D-Geometric-Chord-Progressions/)** — intended deployment URL; requires GitHub Pages enabled for the main branch. Alternatively, download `index.html` and open it in a modern browser. No installation, server, account or external dependencies.

## Six musical worlds

| Geometry | Vertices | Edges | Faces | Movement |
|---|---:|---:|---:|---|
| Tetrahedron | 4 | 6 | 4 triangles | Short cadences |
| Cube | 8 | 12 | 6 squares | Four-step loops; independent XYZ voices |
| Octahedron | 6 | 12 | 8 triangles | Triangular turns and opposing poles |
| Dodecahedron | 20 | 30 | 12 pentagons | Five-step cycles and longer tours |
| Icosahedron | 12 | 30 | 20 triangles | Interlocking triangular paths |
| Cube Dance | 28 | 48 | 24 cube faces | Single-semitone voice leading |

Cube Dance connects 12 major, 12 minor and 4 augmented triads. Every edge moves one pitch class by one semitone. The five Platonic solids use original experimental chord mappings; their edges need not be one-semitone moves.

## Play and compose

1. Choose a solid, tonal center and vertex mapping.
2. Drag to orbit, scroll to zoom and tap vertices to audition chords.
3. Draw a path or generate a face orbit, grand tour, edge pendulum, seeded walk or shortest route.
4. Reverse, shift or edit your path and close it into a loop.
5. Set tempo and subdivision. Play to animate the 3D graph, pitch-class mandala, voice-leading history and audio-reactive harmonic field.
6. Choose additive pad, bell, plucked keys, organ or warm ensemble. Adjust common-tone sustain, tuning and pulse percussion.
7. Record a live audio take, export a cycle as MIDI or WAV, or save/load a JSON project.

## Mathematics

Platonic edges are equal shortest-distance pairs and faces are supporting coplanar polygons. Cube Dance instead derives adjacency from minimum circular semitone distance across all six assignments of three voices. Breadth-first search finds shortest routes; grand tours seek Hamiltonian cycles. Seeded walks are repeatable for a given configuration.

The graph uses twelve pitch classes. Alternative fixed-tonic just and Pythagorean tuning change sounding frequencies, not the graph. MIDI exports standard note numbers, not microtonal pitch bends. The harmonic field is an artistic audio visualization, not a physical optical simulation.

## Verification

Initial HTML exercised in headless Chromium with Playwright: all six expected vertex/edge/face counts; all 48 Cube Dance edges have distance one; all 30 geometry/pattern combinations generated valid closed edge-following routes; playback advanced chord history; MIDI, WAV and JSON downloads completed; WAV opened as 44.1 kHz stereo PCM; 390-pixel viewport had no horizontal overflow; no uncaught page errors. This is a prototype browser test, not independent review or a certification of professional audio quality. Cross-browser live recording and physical hardware have not been tested.

## Theory references

- Jack Douthett and Peter Steinbach (1998), *Parsimonious Graphs: A Study in Parsimony, Contextual Transformations, and Modes of Limited Transposition*, Journal of Music Theory 42(2), 241–263.
- Dmitri Tymoczko (2010), [Geometrical Methods in Recent Music Theory](https://www.mtosmt.org/issues/mto.10.16.1/mto.10.16.1.tymoczko.html).
- Dmitri Tymoczko (2011), *A Geometry of Music*.

See the repository LICENSE for licensing terms.
