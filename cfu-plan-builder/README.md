# 🧫 CFU Plan Builder

Generate a CFU datasheet workbook from a plating plan, in the browser, with no install.

## 🌟 Highlights

- Describe your plating plan once, get the full workbook with counting columns and averaging formulas
- Live preview and a plate count you can check **before** downloading anything
- Runs offline in any browser. No Python, no install, no internet
- Save and reopen plans as JSON, so the next run starts from the last one
- Handles real protocols, where conditions appear on some agar and timepoint combinations and not others

## ℹ️ Overview

Building a CFU datasheet by hand usually means opening the previous run's workbook, or hunting down a similar experiment, then editing it row by row.

The dilution ranges are the part that has to be right, and also the part that is easiest to get wrong. So it takes close attention for 20 to 45 minutes and still leaves you wondering whether you missed a cell.

This tool takes the plan instead of the spreadsheet. You describe each block of plating, and it writes the workbook.

## 🚀 Usage

> Screenshot goes here: the preview grid and the plate count.

1. Open `index.html` in any browser
2. Load an example preset, or start blank
3. Edit the methods, replicate sets, and plan rows to match your experiment
4. Check the preview and plate count against your protocol
5. Click **Download workbook**

**Save plan** writes the current plan to JSON. **Open plan** reads one back.

## ⬇️ Installation

There isn't one. Download [`index.html`](index.html) and open it, or use the hosted version.

Works in any modern browser. ExcelJS is bundled inline, so it runs with no network access.

## 🧩 How a plan is described

A plan is a **list of plating blocks**, not a grid of every combination.

Real protocols are not factorial. A condition might appear on one agar at one timepoint and nowhere else, and the plating method can change between blocks. A list handles that. A cross product cannot express absence.

Each block carries:

| Field | What it is |
|---|---|
| Experiment, timepoint, agar | Where the block sits |
| Conditions | One or more. Conditions sharing a dilution range go on one row |
| Dilution range | High and low, for example 0 to -5 |
| Plating method | Owns the volume, countable window, and dilutions per plate |
| Technical reps, replicate set | How many plates and which labels |

The **plating method** is what makes the plate math work:

- `drip` puts a whole dilution series on one tilted plate
- `half_plate` puts two dilutions per plate
- `whole_plate` puts one

Getting this wrong is what silently produces the wrong plate count, so it is an explicit field rather than an assumption.

## 🚫 What it does not do

- **Does not read your protocol PDF.** Parsing would save a few minutes and add a failure mode where a misread dilution range produces a normal-looking workbook that you discover 24 hours later at the bench.
- **Does not analyze data.** It writes the empty datasheet you count into.
- **Does not replace reading your protocol.** The plate count is a cross-check, not a substitute.

## 📦 Example presets

The two included presets are illustrations of the data model, not real experiments. Replace them with your own.

[`presets/`](presets/) has the same two as JSON, loadable with **Open plan**.

## ✅ Verification

The preview and the workbook render from the same function, so they cannot drift. That was checked directly by comparing every cell of the on-screen preview against the written workbook, with zero mismatches.

The plate count is an independent check, not a restatement of the input. Protocols usually state their own plate totals, so the generator computing those from the plan and matching is a real correctness test. On the protocol this was built against, every stated total matched.

## ✍️ Author

Built by [Shivam Singhal](https://github.com/ssinghal732) for a microbiology lab that was making these datasheets by hand.

## 💭 Feedback

Found a bug, or have a protocol shape this cannot express? Open an issue.

## 📄 License

MIT. See [LICENSE](../LICENSE).

ExcelJS is bundled into `index.html`. See [THIRD_PARTY.md](THIRD_PARTY.md) for its notice.
