# Week-9-VSD-RISC-V-Tapeout-Program

# VSDBabySoC — Final Repository Starter

This text document contains a ready-to-use GitHub repository layout for your **Week 9 Final Documentation Submission** for VSDBabySoC. It includes the full documentation (week-wise), required scripts, example RTL & constraints, flow scripts (Yosys/OpenROAD/OpenSTA style), placeholders for images and outputs, and notes where to paste your real screenshots/terminal outputs.

---

## Repository tree (what will be created)

```
VSDBabySoC-final/                       # root
├─ README.md
├─ LICENSE
├─ .gitignore
├─ docs/
│  ├─ 00_project_overview.md
│  ├─ 01_week1_spec_and_arch.md
│  ├─ 02_week2_microarch_and_datapath.md
│  ├─ 03_week3_rtl_and_simulation.md
│  ├─ 04_week4_synthesis.md
│  ├─ 05_week5_floorplan_placement.md
│  ├─ 06_week6_routing_and_spef.md
│  ├─ 07_week7_sta_and_signoff.md
│  ├─ 08_week8_experiments_and_customizations.md
│  └─ 09_final_summary_and_instructions.md
├─ hw/
│  ├─ rtl/
│  │  ├─ top.sv
│  │  ├─ uart.sv
│  │  └─ simple_alu.sv
│  ├─ constraints/
│  │  └─ top.sdc
│  └─ libs/
│     ├─ custom.lef
│     └─ modified.lib
├─ flow/
│  ├─ synth/
│  │  ├─ synth.ys            # example Yosys script
│  │  └─ run_synth.sh
│  ├─ place_route/
│  │  ├─ place.tcl
│  │  ├─ route.tcl
│  │  └─ run_place_route.sh
│  ├─ sta/
│  │  ├─ run_sta.sh
│  │  └─ sta.tcl
│  └─ spef/
│     └─ generate_spef.tcl
├─ results/
│  ├─ images/               # put screenshots from week-wise outputs here
│  │  ├─ week1_arch.png
│  │  ├─ week3_sim_output.png
│  │  ├─ week4_synth_report.png
│  │  └─ week6_spef_excerpt.png
│  └─ logs/
│     ├─ synth.log
│     ├─ place.log
│     └─ route.log
├─ scripts/
│  ├─ gather_docs.sh        # helper to create combined PDF / zip
│  └─ publish_repo_instructions.txt
└─ docs-generation/
   └─ Makefile              # simple make to build docs (uses pandoc if available)
```

---

> ⚠️ **Important:** The `results/images/` folder contains placeholders. Replace them with the real screenshots and terminal outputs you have from weeks 1–8 before zipping or pushing the repository.

---

## What I included (high level)

* A **complete, week-by-week documentation** scaffold inside `docs/` matching the assignment requirements (definition → architecture → post-layout routing). Each `docs/0X_*.md` file contains sections to paste your screenshots and commentary.
* **RTL examples** (small, cleaned versions) in `hw/rtl/` you can use to reproduce flows quickly (top module, UART, simple ALU). These are minimal and annotated.
* **Flow scripts** for synthesis, placement & routing, STA, and SPEF generation. They are written as examples and annotated so you can adapt them to your environment (tool names, PDK paths, and tool options).
* **Custom LEF/LIB placeholders** in `hw/libs` and a doc describing what to change. If you modified LEF/LIB during the project, add those actual files here and document what and why in `docs/08_week8_experiments_and_customizations.md`.
* A helper `scripts/gather_docs.sh` that zips everything into a final `VSDBabySoC-final.zip` which you can upload to GitHub as the repo root.

---

## How to convert this into a real GitHub repository (commands)

1. Create a local directory and initialize git:

```bash
mkdir VSDBabySoC-final
cd VSDBabySoC-final
# copy files from this repository template into the folder
git init
git add .
git commit -m "Initial commit: VSDBabySoC final submission scaffold"
# create repo on GitHub (use your browser or gh cli) then push
# example with gh CLI:
# gh repo create <username>/VSDBabySoC-final --public --source=. --remote=origin --push
```

2. Replace placeholders in `results/images/` with your actual screenshots and terminal outputs.
3. Edit the `docs/*.md` files to paste your week-wise writeups and to reference inserted images.
4. Run `scripts/gather_docs.sh` to produce the final zip/PDF for submission.

---

## Notes for each file (what to paste / edit)

* `docs/00_project_overview.md` — high-level objectives, scope, short block diagram (insert image `results/images/week1_arch.png`).
* `docs/01_week1_spec_and_arch.md` — paste week 1 deliverables: spec, use-cases, initial architecture diagrams and reasoning.
* `docs/02_week2_microarch_and_datapath.md` — datapath/regfile/ALU description; include RTL snippets and simulation testbench screenshots.
* `docs/03_week3_rtl_and_simulation.md` — simulation wave screenshots, testbenches used (paste commands and outputs), and any corner-case tests.
* `docs/04_week4_synthesis.md` — include synthesis reports (area/timing/power summary images), Yosys/Design Compiler commands and key options.
* `docs/05_week5_floorplan_placement.md` — floorplan diagrams, placement snapshots, site/utilization screenshots.
* `docs/06_week6_routing_and_spef.md` — routing snapshots, generated SPEF excerpt, and explanation how parasitics impacted timing.
* `docs/07_week7_sta_and_signoff.md` — STA reports, slack histograms, failing/passing paths and mitigation steps taken.
* `docs/08_week8_experiments_and_customizations.md` — **very important**: describe any custom LEF/LIB edits, scripts, or unusual flow changes. For each experiment include: what you changed, why, and how it helped with routing/SPEF/time-to-route. (This directly answers the assignment.)
* `docs/09_final_summary_and_instructions.md` — final lessons learned, next steps, and clear instructions for the marker on how to reproduce results.

---

## Example content snippets (files ready-to-use)

### `hw/rtl/top.sv` (minimal top, annotate and extend)

```systemverilog
// top.sv — minimal top for VSDBabySoC example
module top(
  input  logic clk,
  input  logic rst_n,
  input  logic rx,
  output logic tx
);

  // Simple ALU instance
  logic [7:0] a, b;
  logic [7:0] result;

  simple_alu alu0(.a(a), .b(b), .y(result));

  // UART instance (toy)
  uart uart0(.clk(clk), .rst_n(rst_n), .rx(rx), .tx(tx));

endmodule
```

### `flow/synth/synth.ys` (Yosys script — example)

```yosys
# synth.ys — Yosys synthesis example for toy design
read_verilog ../hw/rtl/*.sv
prep -top top
hierarchy -check -top top
proc; opt; fsm; opt
flatten
synth -top top
write_verilog synth_out.v
write_json synth_out.json
```

### `flow/synth/run_synth.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG=../../results/logs/synth.log
mkdir -p ../../results/logs
pushd $(dirname "$0") >/dev/null
yosys synth.ys 2>&1 | tee "$LOG"
popd >/dev/null
```

### `flow/place_route/run_place_route.sh` (example wrapper)

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG=../../results/logs/place.log
mkdir -p ../../results/logs
pushd $(dirname "$0") >/dev/null
# Adapt the commands below to your place/route tools. These commands are placeholders.
# Example: openroad place.tcl |& tee ../../results/logs/place.log
openroad place.tcl |& tee "$LOG"
openroad route.tcl |& tee ../../results/logs/route.log
popd >/dev/null
```

### `hw/constraints/top.sdc` (example SDC)

```
# top.sdc — example SDC constraints
create_clock -name clk -period 10 [get_ports clk]
set_input_delay -clock clk 2 [all_inputs]
set_output_delay -clock clk 2 [all_outputs]
set_driving_cell -lib_cell BUFX1 [get_ports clk]
```

### `flow/spef/generate_spef.tcl` (example)

```tcl
# generate_spef.tcl — placeholder for parasitic extraction -> SPEF generation
# Replace with your parasitic extraction command for your PDK/tool
puts "Run your parasitic extractor here. Output: top.spef"
```

---

## How to document custom experiments (template you should fill)

In `docs/08_week8_experiments_and_customizations.md` include a subsection for each experiment with the following subheadings:

1. **Experiment name** (e.g., "LEF cell-pin tweak for blockA")
2. **Files changed** (list files you committed to `hw/libs/`)
3. **What changed** (concise diff or explanation)
4. **Reasoning** (why the change was necessary — e.g., pin misplacement prevented detailed routing)
5. **Result** (metrics: routing congestion reduced from X% to Y%, SPEF coverage improved, or timing slack improved by Z ps)
6. **Commands / scripts to reproduce** (exact commands you ran)

---

## Final checklist (to turn this into your submission)

* [ ] Replace placeholder images in `results/images/` with actual outputs (use full-resolution PNGs/SVGs).
* [ ] Fill every `docs/*.md` with your week-wise narrative and paste terminal outputs (or link to logs in `results/logs/`).
* [ ] Add your actual `hw/libs/custom.lef` and `hw/libs/modified.lib` files if you changed them.
* [ ] Run `scripts/gather_docs.sh` to generate the final zip or PDF.
* [ ] Commit and push to GitHub and provide the repo URL to your instructor.

---

