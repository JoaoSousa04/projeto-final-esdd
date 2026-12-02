# Sorting and Data Structure Analysis Platform

Compare six sorting algorithms on the same input, measure their costs in native C, and watch their operations side by side in a web browser. The project demonstrates dynamic allocation, linked structures, FIFO batch scheduling, and LIFO undo.

- **Algorithms** — Bubble Sort, Heap Sort, Insertion Sort, Merge Sort, Quick Sort, and Selection Sort.
- **Structures** — Dynamic vector, singly linked list, doubly linked list, and circular linked list.
- **Interactive runs** — Enter signed integers or generate a sequence, preview the input, and run one or more algorithms on a shared structure.
- **Playback** — Each selected algorithm gets its own animated plot. The plots share Play/Pause, Next, Undo, Restart, and a 0.5×–4× speed control. Wide screens display the plots side by side, and narrower screens wrap the grid.
- **Metrics** — Compare median sorting time, value comparisons, and estimated structure, auxiliary, and peak memory in a chart and table.

## Run locally

Use GCC and GNU Make to build the C11 executable. The browser comparison and integration tests require Node.js 18 or newer.

### Windows

With GCC and GNU Make from MSYS2 UCRT64 on your PATH, run these commands in PowerShell from the project root:

~~~powershell
mingw32-make
node web/serve.mjs
~~~

### Linux or macOS

Run these commands from the project root:

~~~sh
make
node web/serve.mjs
~~~

Open [the local platform](http://127.0.0.1:8080) and leave the server terminal running. Press **Ctrl+C** to stop it. Rebuild after changing the C code. If you build into a different directory, pass the executable path to the server, for example `node web/serve.mjs build-race/platform.exe` on Windows or `node web/serve.mjs build-race/platform` on Linux.

### Try a comparison

1. Choose **Vector**, enter size **7**, and set the values to `4, -2, 4, 0, -3, 1, 0`.
2. Select **Insertion Sort** and **Merge Sort**, then click **Compare**. Both plots start with the same values and finish at `[-3, -2, 0, 0, 1, 4, 4]`.
3. Choose **Comparisons** in the metric chart. This input produces **16** comparisons for Insertion Sort and **12** for Merge Sort.
4. Click **Restart**, step forward twice, and use **Undo** to reverse the first movement in the Insertion Sort plot.

The interactive comparison accepts 0–256 signed 32-bit integers and 1–100 timed repetitions. Each timed run starts with a fresh copy of the input. The C engine measures sorting with tracing disabled and validates results against a reference outside the timed section. It runs each algorithm again to produce the animation trace. Estimated memory includes the data structure and auxiliary heap allocations used by the sort. The estimate excludes allocator overhead and the call stack.

## Native CLI and offline playback

The native CLI runs independently of Node.js. The examples below use the Linux executable path. On Windows, use `./build/platform.exe`.

~~~sh
./build/platform --help
./build/platform benchmark 1000 random 42 5
./build/platform batch examples/batch.txt
./build/platform compare vector 5 insertion,merge 4 -2 4 0 -3 1 0
./build/platform step insertion vector 4 2 3
./build/platform trace merge vector merge.json 4 -2 4 0 -3 1 0
~~~

- `benchmark` covers all **24** algorithm–structure combinations. Profiles are `random`, `sorted`, `reverse`, and `duplicates`. Use small inputs for quadratic sorts.
- `batch` reads one task per line in the format `ALGORITHM STRUCTURE SIZE PROFILE SEED REPETITIONS`. The FIFO queue preserves task order. The example file covers the original eight Insertion Sort and Merge Sort combinations.
- `compare` accepts an explicit input and a comma-separated selection of one or more algorithms. It returns native metrics and trace v1 data as JSON.
- `step` lets you enter `n` to advance, `u` to undo, or `q` to quit. This is the mode that demonstrates the C history stack.
- `trace` writes a standalone JSON file. To present without Node.js, open `web/index.html` directly in the browser and use **Open a saved JSON trace**. This mode plays one trace at a time. Keep the entire `web/` folder with the JSON files for an offline demonstration.

CLI algorithm names are `bubble`, `heap`, `insertion`, `merge`, `quick`, and `selection`. Structure names are `vector`, `singly`, `doubly`, and `circular`.

## Project map

| Path | Responsibility |
| --- | --- |
| [src/structures/](src/structures/) | Dynamic storage, linked-list invariants, FIFO batch queue, and LIFO history in C |
| [src/sorting/](src/sorting/) | Six native sorting algorithms, relinking, and comparison and movement instrumentation |
| [src/benchmark/](src/benchmark/) | Reproducible inputs, native timing, memory accounting, and result validation |
| [src/trace/](src/trace/) | Trace generation, replay validation, and JSON export |
| [web/](web/) | Local Node.js bridge, metric chart, and synchronized trace playback |
| [tests/](tests/) | C, CLI integration, local API, and browser tests |

## Tests

~~~sh
make test
make test-integration
~~~

On Windows, use `mingw32-make` for the same targets. To run the browser suite separately, install Playwright with Chromium available and run `node tests/test_browser.mjs build/platform`. On Windows, pass `build/platform.exe`. The script also accepts the path to an installed Chromium-based browser as a second argument.

For more context, see the [requirements](plan.md), [architecture](docs/architecture.md), [validation and debugging notes](docs/validation.md), and [AI log](AI_LOG.md).
