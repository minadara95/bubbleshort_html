# Bubble Sort — Learning HTML by Playing

An interactive bubble sort visualizer built while learning HTML, CSS, and JavaScript.

## What this is

A single-file HTML page that animates the bubble sort algorithm step by step. You can step through it manually, watch it run automatically, or skip straight to the result.

## What I learned building this

- **HTML structure** — how to lay out a page with divs, buttons, and canvas elements
- **CSS fundamentals** — flexbox for bar alignment, grid for metric cards, transitions for smooth animations, and CSS variables for dark mode support
- **JavaScript basics** — manipulating the DOM, using `setTimeout` for animation, array destructuring for swaps `[a, b] = [b, a]`, and event-driven interactivity with `onclick`
- **Algorithm thinking** — translating the bubble sort concept into step-by-step code with pass/comparison/swap tracking

## How bubble sort works

1. Walk through the array left to right, comparing each adjacent pair
2. If the left element is greater than the right, swap them
3. After each full pass, the largest unsorted element has "bubbled" to its correct position at the right
4. Repeat until a full pass produces zero swaps

**Time complexity:** O(n²) average/worst, O(n) best (already sorted)  
**Space complexity:** O(1) — sorts in place

## How to run

Just open `bubble_sort.html` in any browser — no build step, no dependencies, no server needed.

## Features

- Step-by-step or auto-play mode with adjustable speed
- Color-coded bars: blue (unsorted), orange (comparing), red (swapping), green (sorted)
- Live metrics: comparisons, swaps, and passes counted in real time
- Pass progress indicator
- Dark mode support via `prefers-color-scheme`
- Random array generated each run (7–10 elements)
