# World Away

Live radio from places around the world, one at a time. Built for a second monitor.

Each of the 39 places is imagined. The radio is real: every place is played by a professional broadcaster, credited by name and streamed from that station's own servers.

## Using it

- **← / →** move to the previous or next place. If the radio is on, it tunes straight there with a crossfade.
- **Space** play or pause · **↑ / ↓** volume · **M** mute
- **I** opens the index, grouped by sound · **G** opens the map · **F** full screen · **Esc** closes
- Mac media keys also step between places.

The map shows every place where it is, with the night side of the world shaded as it is now; choose a dot to tune in. It loads d3 and Natural Earth coastlines (world-atlas) from jsDelivr the first time it opens.

The dial along the bottom holds every place in order of local time, starting from early evening. After 30 seconds without input the page fades to just the place and the waveform.

## Notes

- A single self-contained `index.html`, served by GitHub Pages.
- Stations carried over from Late Check-Out (`late-check-out-radio`), last tested Dec 2026. Streams belong to their broadcasters and can change without notice; if one stops answering, the page moves to that place's alternative.
- `#/<place-id>` in the address links straight to a place.
