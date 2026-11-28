# Split 3 on AWS F2: the HBM with Proposal A and the batch engine - the plan

The owner's order (2026-11-03): image 1 = the batch engine on the DDR4 (built, AFI available), image 2 = Proposal A on
the DDR4 (built, AFI available), **image 3 = the HBM with Proposal A and the batch engine (Task A's 15 wide lanes)**,
one HBM port per lane. Asked for on 2026-11-15 ("plan first to reduce money wastage to zero"). This file is the plan;
nothing is built or launched until the owner has decided the points under "Decisions". Like image 2, the design lives on
the local branch `proposals-AB` (it contains Proposal A); this file and the results go on the development branch.

## Rules from the paid runs (images 1 and 2, split 3 attempts 1-5)

Each rule names the run that taught it and what it cost; every later F2 build follows all of them.

**Before paying: the simulation**
1. Do what the vendor's testbench needs, not only what the hardware does. AWS's shell model never starts the DDR4:
   the test must start it over the stats bus (`poke_stat` 0x0C 0/1/0). Size every wait in a paid simulation so a
   failure ends in minutes. (Image 1, 2026-11-03: an 85-minute hang, about $0.90.)
2. The local stand-in powers up exactly as AWS's sh_bfm does: rst_main_n low 5,000 ns, then 1,000 ns, and its power-down
   too. Also run it at 1.5 us and 64 clocks. Judge the test's own verdict, not the simulator's exit code, and count an X
   on a handshake as an error. (Attempt 2, 11-17: A's bridge read X during AWS's longer reset, about $0.17.)
3. A new or stricter rule for a gate runs first on the real logs of earlier runs. (11-18: cf0bde6's G1 rule would have
   failed attempt 1's good log; caught by cancelling the launch, $0.)

**Before paying: the build options and the timing evidence**
4. Copy every build option from the builds that met timing; nothing is left to AWS's defaults by omission.
   (Attempt 1, 11-15: AWS's default placement directive instead of ExtraTimingOpt, one cause of -0.172 ns, about $0.89.)
5. The local KU5P check is informative only (about 1 ns optimistic for the F2: image 1's first build failed at
   placement, -0.88 ns). A local model of a vendor hard block uses its real pin timing and distances, not flip-flops
   (attempt 1). The yardstick is the AWS builds that met timing: routing cost 0.32-0.33 ns in images 1 and 2.

**The gates**
6. A check written against our model of a vendor IP runs on a real vendor checkpoint before it may stop a paid build.
   (Attempt 4, 11-28: G2 read the HBM IP's boundary clock pins; AWS's real IP feeds all 32 ports from AXI_00_ACLK and
   ties the others to 0; stopped after 27 minutes, about $0.44.) During a paid build, try each later gate on the
   instance's first real checkpoint as soon as it exists (attempt 5: the clock check and crossing table on post_place.dcp),
   and dry-run release_record.py and the G4 parser on real logs before launching.
7. A timing gate's stop names the path group that holds the worst slack ("G4 worst of ..."). Physical optimisation does
   not improve timing that is already met, so a gate above 0 after it judges the placement. (Attempt 5: +0.054 ns, all in
   async_default, AWS's wrapper reset to an HBM port; every data path at +0.337 ns or better.) The +0.25 ns rule awaits
   the owner's review before the next build.
8. A stop leaves the whole evidence: every failing endpoint by class and by block, waited for after the
   post-physical-optimisation report (34-52 s to write; 15 s was too short), and the checkpoint fetched
   (`fetch-checkpoint`) before terminating. (Attempts 1 and 3: ten paths per clock were not enough.)

**A hand route (owner-approved exceptions only)**
9. Copy AWS's whole post-route sequence from build_level_1_cl.tcl: `route_design -directive <its directive>
   -tns_cleanup`; `check_timing_path` -> `post_route.dcp` or `post_route.VIOLATED.dcp`; `report_timing ... -file
   post_route_timing.rpt`; **`write_debug_probes -no_partial_ltxfile -force ${TAG}.debug_probes.ltx`**. Use absolute
   paths in every `-file` (Vivado does not expand `~`). (Attempt 5: the probes file was left out, so the tarball had no
   debug_probes.ltx; the report went nowhere.)
10. After AWS's packager (`aws_build_dcp_from_cl.py --package-only`) - or any vendor script that runs shell commands
    without checking them - read its log for `cannot stat` and every other error, not only its exit code; it reported
    success with the probes file missing. Then compare the tarball's members and manifest keys with an accepted one
    (image 1's) and its checkpoint's sha256 with the manifest's `dcp_hash` before uploading.
11. Record the exception in its own file (`split3_release_exception.json`), never by changing release_record.py's policy;
    the routed checks (setup and hold >= 0, route check passed) are not waived.

**Running a paid build**
12. The instance's power-off is set at launch (the cap), and it is read back from the instance. A stage-by-stage time
    estimate from earlier runs comes before asking for a budget (G1 about 6 min, synthesis and link 18-20, placement
    about 50, physical optimisation 5-26, routing about 30, checks, packaging and fetch about 15).
13. Watch with a watcher that ends by itself, monitors re-armed every 30 minutes, and an alarm for the last fetch (15
    minutes before the power-off). Fetch the large tarball as soon as it exists. A state file naming an instance means a
    live run: never launch another.
14. The S3 bucket's name appears in nothing published: AFI descriptions, records, commits, memory.

## What AWS's kit and AMD's IP fix (read 2026-11-15)

Sources: the kit 2.3.5 (c34f88e), AWS's IP repository `aws-fpga-resources` at the commit below, the IP's own simulation
sources (readable SystemVerilog and C++). AMD's PG276 could not be fetched (its site is a script application), so the
rules below cite AMD's model code and AWS's own designs instead.

- **The HBM IP is AWS's `cl_hbm`** (AMD `hbm` 1.0 revision 18, generated in Vivado 2025.2) on branch
  `Vivado_2025.2-hdk/common/ip`, **commit 6d32be97** - the one split 2's instance checked out on 2026-11-11.
  `hdk_setup.sh` takes the branch head, so the head is checked just before the launch and again on the instance.
  Its settings (`cl_hbm.xci`): 16 GB in both stacks, **the switch on** (every port reaches all 16 GB), the predefined
  ROW_BANK_COLUMN map (not the "customer address map", whose aliasing bug is AWS errata 1), **ECC off** (no scrubbing,
  no initialisation: reading memory nobody wrote returns data, not errors), byte masks on, DBI on, 32 AXI3 ports at
  **450 MHz**, the monitor APB enabled.
- **Port rules**: 256-bit data, ARLEN/AWLEN 4 bits (1-16 beats) and no WID (the IP's port template); burst size 32
  bytes only ("HBM IP only supports burst size as 32 Bytes", AMD's model `hbmChannel.cpp`), FIXED bursts unsupported,
  INCR supported; pseudo channel = address bits [33:29], 512 MB each (`hbmModel.cpp`: 8-high stacks). AWS's
  `cl_mem_perf`, measured at about 430 GB/s on the cards, drives every port with INCR bursts of up to 16 x 32 bytes.
- **The monitor.** The shell has two HBM monitor APB interfaces (`hbm_apb_*_0/1`, on clk_hbm_ref) that must be wired to
  the IP's `MON_APB` ports, the resets `hbm_apb_preset_n_*` directly with no logic between: "Failing to connect these HBM
  monitor interfaces ... will result in an AFI creation error". AWS's example wrapper does it.
- **AWS's wrapper** `cl/examples/cl_dram_hbm_dma/design/cl_hbm_wrapper.sv`: the IP, its 450 MHz MMCM `cl_hbm_mmcm` on
  clk_hbm_ref, reset synchronisers, a status register (soft reset, both stacks initialised; its bit 3, documented as
  the MMCM's lock, is a constant 0 in the code) and the monitor wiring; ports 0..N-1 used, the rest tied off;
  `AXI4_INTERFACE = 0` takes AXI3 directly. Used unmodified, read from the kit by path. **Its port w reaches the IP's
  port 15 - w in the first stack** (w < 16; `HBM_STACK_0_MAPPING`) and port w in the second (AWS's `cl_mem_perf` has
  its own wrapper without that reversal), and the IP's port k is next to pseudo channel k (AMD's model,
  `hbmModel.cpp` `getSwitchLatency`: the latency grows with the quad-switch crossings |port - channel| / 4; AWS's
  `cl_mem_perf`, ~430 GB/s on the cards, gives its port k channel k).
- **Start-up needs no host sequence**: the soft-reset bit powers up 0, so after the shell's reset the APB reset, then the
  450 MHz reset, release; the IP initialises both stacks (`apb_complete_0/1`) and the wrapper raises `o_hbm_ready` in
  clk_main_a0. The host polls that bit before the first HBM access. The soft-reset bit is not offered to the host: it
  resets only the HBM side of the bridges, not the lanes.
- **The DONT_TOUCH workaround (AWS errata 9)** in AWS's own build script applies only at the path
  `WRAPPER/CL/CL_HBM/HBM_PRESENT_EQ_1.HBM_WRAPPER_I/HBM_CORE_I/inst`: our CL keeps exactly that hierarchy (an instance
  `CL_HBM`, a generate block `HBM_PRESENT_EQ_1`, AWS's wrapper as `HBM_WRAPPER_I`); otherwise it silently does nothing.
  The synthesis script reads `cl_hbm.xci` and `cl_hbm_mmcm.xci` with the example's `read_ip` lines, copied verbatim.
- **Clocks.** The example's constraints put clk_main_a0, clk_hbm_ref and the 450 MHz clock in asynchronous clock groups;
  we do not copy that (a clock group would also void our FIFOs' max-delay bounds). The IP's fabric logic runs on the
  APB clock only (100 MHz); its AXI ports go straight into the hard HBM block. AWS's wrapper crosses clocks in three
  places: two AMD XPM reset synchronisers (they carry their own constraints), one two-flip-flop synchroniser of
  `apb_complete` (100 -> 250 MHz) and the MMCM's safe start (the example's false path). Those get cell-scoped exceptions
  matching AWS's intent; our own crossings get cell-scoped max-delay bounds of the faster clock's period. Each clock is
  selected by its MMCM's output pin: split 2's `-include_generated_clocks clk_hbm_ref` would now also catch 450 MHz.
- **Several MMCMs on clk_hbm_ref** are AWS's own topology (`cl_mem_perf` feeds AWS_CLK_GEN's MMCMs and its HBM MMCM from
  it; the shell marks the clock for cascading), so split 2's 125 MHz controller MMCM can stay.
- **No DDR4**: AWS requires `sh_ddr` in every CL; without DDR it is instantiated with `DDR_PRESENT(0)`
  (`Supported_DDR_Modes.md`), so no DDR4 controller is built and AWS's XSIM test needs no DDR4 start.
- **Simulation.** AWS's XSIM has no fast HBM model: its HBM tests need VCS or Questa (`Makefile.tests`: "XSIM does not
  support HBM"); AMD's model is the HBM controller primitive with a DRAM responder (see "The real HBM model" below).
  AWS's `cl_mem_perf` keeps the HBM out of its XSIM runs with a define (`DONT_COMPILE_HBM`); split 3 does the same in
  AWS's paid XSIM test, so the instance never elaborates the real model.

## The design (on `proposals-AB`)

- **CL `cl_jpeg_hbm`** (`boards/aws_f2/cl_hbm3/`): `cl_split.sv`'s shell side (OCL and PCIS slices, the credit links
  between the dies, `shreg_extract` off), `sh_ddr` with `DDR_PRESENT(0)`, the core, the HBM block.
- **HBM ports** (17 of 32, decided 2026-11-15 after the advisor's review; the wrapper's port numbers): **0 the host**
  (PCIS: 512-bit AXI4 -> 256-bit AXI3, bursts split to 16 beats, through the switch to every channel - the one port AWS's
  `cl_dram_hbm_dma` uses on the cards), **1-15 the batch lanes** (`mem_lane.sv`, DW 256, bursts of up to 16, inside 4 KB,
  already AXI3-legal), **16 Proposal A's shared reader** (DW 256, at 125 MHz). Through the wrapper's mapping (above) the
  host is on the IP's port 15, lane p on the IP's port 14 - p, A on port 16; so lane p's files and output are in pseudo
  channel **14 - p** (512 MB each, channel-relative offsets: the bridge adds the channel), A's files in channel 16:
  every lane and A in the channel next to their own port, never through the switch (step 6 first had lane p in channel
  p + 1; the CL's HBM model, which keeps every port but the host's in its own channel, caught it).
- **A bridge per port** (`f2h_axi3_bridge.sv`, new): the five AXI channels through `jpeg_cdc_fifo` (split 2's FIFOs),
  250 or 125 MHz on the lane's side, 450 MHz on the HBM side with one register stage at the port; 34-bit addresses
  checked. The 450 MHz side stays in SLR0 next to its port.
- **Clocks**: clk_main_a0 250 MHz (shell ports, lanes), A's controller 125 MHz (split 2's MMCM on clk_hbm_ref), 450 MHz
  (AWS's `cl_hbm_mmcm`), clk_hbm_ref 100 MHz (HBM reference, APB, monitor).
- **Registers (OCL)**: split 2's front (ID, VERSION 4, CLK_MHZ, STATUS with the HBM ready, each stack's initialisation
  from AWS's status register, the 450 MHz side out of reset and A's MMCM locked, COMMIT, XERR, the bridges' flags), then
  windows for image 1's lane registers (`f2_regs.sv`, two engines) and A's registers (split 2's map).
- **Output**: the batch lanes keep both modes per job (image 1): hash only (output area 0 bytes) or every pixel written
  into HBM and read back by the host over PCIS; A hashes only (its lanes have no writer).
- **Floorplan** (from the measured sizes, step 1: one 256-bit lane 8,564 LUTs, Proposal A at 256 bits 93,814 LUTs):
  the whole `CL_HBM` block (AWS's wrapper, the 17 bridges, the host's path) in `pblock_CL_SLR0` as AWS's `cl_mem_perf`
  places its 32-port HBM logic, nothing finer; **two unchanged batch engines** (`jpeg_f2_engine`, each with its own
  register file): 8 lanes in SLR0, 7 in SLR1 (their memory ports cross to the bridges on 256-bit credit links), only
  the AXI-Lite link crossing to their registers; Proposal A in SLR2 (as in split 2), its reader's port crossing to SLR0
  at 125 MHz. Only 250 and 125 MHz signals cross an SLR; nothing at 450 MHz does. The wires crossing each boundary
  are counted against splits 1 and 2 (which routed) before the build.
- **PCIe IDs**: new for image 3 (proposed 0xF0A3/0x1D0F, 0x1D53/0xFEDC).

## Decisions (the owner, 2026-11-15: "defaults" - the bold ones below)

1. Lanes: **15 batch lanes + Proposal A's 8 (as images 1 and 2, so the three images compare)**, or more batch lanes
   (HBM has 32 ports; more area and build time).
2. A's controller clock: **125 MHz (split 2's MMCM)**, or 100 MHz straight from clk_hbm_ref (simpler, 12-20 % slower A).
3. Money cap: **$3** (estimate below; held by the instance's own power-off 320 minutes after it boots).
4. **New PCI IDs 0xF0A3/0x1D53** (or keep one of the earlier pairs).
5. **Proposal A's sources to the private AWS instance, the private S3 bucket and a private AFI** again (as for split 2).

## Progress (2026-11-15, all free; commits on proposals-AB; built on AWS as f4539443, stopped by G4: see below)

- Step 0: development merged into proposals-AB (1f4804f).
- Step 1: block sizes on the KU5P (synthesis): one batch lane at 256 bits 8,564 LUTs / 9,207 FFs / 4.5 BRAM / 33 DSP;
  Proposal A at 256 bits, bursts of 16: 93,814 LUTs / 104,602 FFs / 68 BRAM / 267 DSP, its gates after synthesis passed
  (lanes +1.401 ns at 4.0 ns, controller +4.353 ns at 8.0 ns).
- Step 2: the bridge (`f2h_axi3_bridge.sv`) and a model of an HBM port (`sim/f2h_hbm_port_model.sv`, the rules with
  their sources): 14 configurations x 4,000 random bursts pass (250:450 and 125:450 MHz, five off-ratio phase sweeps,
  the HBM side released 20,000 clocks late, R stalls 0-70 %); a read across 4 KB and a bridge without its write gate
  both fail as they must. The bridge alone on the KU5P after placement (`f2h_bridge_probe.tcl`, 473570a): the 450 MHz
  side **+0.735 ns** (gate +0.45), the HBM pins at most 2 logic levels in and 1 out, all crossing paths under the
  cell-scoped bounds (exactly five FIFOs found), the FIFO words in LUT RAM. (The first version's worst path, +0.573 ns,
  ran from the write-credit compare into the W stage's enables; the compare became a register.)
- Step 3: the host's path (`f2h_host_conv.sv` after `f2_pcis.sv`): 5 clock ratios x 3,000 random PCIS transactions
  (1-64 beats, partial strobes, 16 IDs, all 32 channels) pass; the requests before the HBM is ready refused with SLVERR
  at once and counted.
- Step 4: Proposal A at 256 bits from a clean checkout (473570a): the reader's unit test 2/2, the corpus with the
  oracle and the fallback 70/70, the photos 12/12, the restart copies 8/8, the 4:2:0 copies 2/2.
- Step 5: the batch lane at 256 bits through its bridge into the HBM model (`sim/tb_lane_hbm`, the HBM memory shared
  through `sim/f2h_hbm_mem_pkg.sv`): 2,460/2,460 jobs (the corpus, the 50 malformed files, truncations, aborts,
  padding, output overflow; four settings, one at clocks 7:4), every image = libjpeg 9e, nothing outstanding at done.
- Found on the way: Verilator 5.003 hoists an associative array read above the `exists()` that guards it, and the read
  inserts the key (the model's words now carry a written flag instead).
- Step 6: the whole CL in Verilator (`sim/tb_cl_hbm.cpp`, `make clh`, `run_cl_hbm_tests.py`; proposals-AB 541ff84,
  a6f906a): the real top level with AWS's wrapper unmodified above our model of the IP (generated from its `.veo`,
  not kept in the repository), four clocks on their own, the batch and Proposal A at the same time. From a clean
  checkout of a6f906a (`/root/aws_f2_tools/local/run_clean_sims_s3.sh`): the unit tests of steps 2-3 20/20 as
  expected, the lane regression 2,460/2,460, the CL 9/9 runs - five settings x (615 batch jobs + 75 Proposal A jobs)
  (F2 clocks; 30 % PCIS gaps and HBM ready 50 %; preload at unrelated clocks; Proposal A aborted in pass 1 and rerun,
  host latency 10; Proposal A on clk_hbm_ref with a commit stamp), Proposal A aborted in pass 2 and rerun, and three
  negative checks that must fire (a lane's address beyond its channel: exactly its BR_FLAG bit; the same for Proposal
  A: bit 16 and its MEM_ERR; a lane started before the HBM is initialized: the model counts it) - and the photos 4/4:
  36 batch photo jobs (12 photos and 12 4:2:0 copies hash only on 15 lanes beside Proposal A's 12 photos split 8 ways;
  the 24 again with every record written, read back and compared), a photo aborted in pass 2 and rerun. Every run:
  the accesses before the HBM is ready refused and counted exactly, a sweep of every register window, every PCIS and
  OCL access within 8 us (slowest 369 and 48 clocks of the 2,000), the HBM model's rules on every port (0 errors: no access before
  initialization, every lane in its own channel), ports 17-31 unused, the engines' clock offset 0 and constant.
  Found by it (fixed in 541ff84): AWS's wrapper reverses its first stack's ports (lane p was in channel p + 1, across
  the switch; now 14 - p); the wrapper's status bit 3 ("MMCM locked") is a constant 0 (STATUS bit 1 is now the 450 MHz
  side's reset release, bits 5:4 each stack's initialization); the front decoded only address bits 7:0; Verilator
  5.003 writes out of bounds for the wrapper's struct arrays (`sim/cl_hbm_wrapper_sim.vlt` splits them, AWS's file
  unchanged).
- Step 6 again from a clean checkout of f4539443 (after the reset fix of steps 8+9 and `REG_WREADY`): the unit tests
  20/20 as expected, the lanes 2,460/2,460, the CL 9/9 runs, the photos 4/4. The negative check neg_early became
  the positive check early: since 5623fdeb a lane started before the HBM is ready is held by its bridge (the HBM model
  counts nothing before its initialization) and its bursts follow; that the model's rule fires was proven by neg_early
  at a6f906a. XERR is still exactly as expected.
- Step 7, local Vivado (`cl_jpeg_hbm/local_check.tcl`, run by `/root/aws_f2_tools/local/run_local_check_s3.sh
  <commit>`; KU5P -2 standing in for the VU47P; AWS's HBM IP a black box generated from its template, everything else
  real: AWS's wrapper unmodified, AWS's HBM MMCM as its pinned `.xci` generates it, the kit's encrypted sh_ddr and
  sync), every stage from a clean checkout of f4539443:
  - elab: the whole CL elaborates with three black boxes (cl_hbm and the kit's encrypted sh_ddr and sync) and two
    MMCMs; the kit's sh_ddr with DDR_PRESENT 0 needs no AXI clock converter IP (images 1 and 2 needed two);
  - synth: only cl_hbm a black box; the floorplan's 23 entries present, AWS's DONT_TOUCH path
    `CL_HBM/HBM_PRESENT_EQ_1.HBM_WRAPPER_I/HBM_CORE_I` present, the HBM monitor's 184 port bits wired straight to and
    from the IP; every timed path between the four clocks has its exception: 18,537 of ours bounded, none
    looser than the faster clock's period (one clk_main_a0 period for the controller's crossings and the 450 MHz side's
    reset), the 8 of AWS's two XPM reset synchronizers false (the first run, 02795c7a, found those timed as
    ordinary paths: AWS puts the clocks into asynchronous groups, which we do not copy; false paths since 8a1b9098);
    the bridges' 85 FIFOs; worst slack after synthesis clk_main_a0 +1.399 ns, clk_ctl +1.705
    ns, clk_hbm_axi +0.857 ns; the dies' groups SLR0 83,438 LUTs / 122,847
    flip-flops, SLR1 61,545 / 89,383, SLR2 95,241 / 108,100;
    5,885 nets between the SLR0 and SLR1 groups, 308 between SLR0 and SLR2, 105 between SLR1 and SLR2;
  - scoped (the CL linked as `WRAPPER/CL`, as AWS's `build_level_1_cl.tcl` links it): the same floorplan entries,
    DONT_TOUCH path and monitor wiring, the shell's clocks found through the CL's pins (as gate G2 and the crossing
    check find them on AWS), and every clock pair's paths exactly as in synth, none skipped (the crossing check counts
    only the CL's paths once the shell is there);
  - negclk (the clock check proven): with two of our bounds left out (the 450 MHz side's reset synchronizer, the
    bridges' write pointers) it flags exactly the four pairs those join (main->axi 256, ctl->axi 5, axi->main 177, axi->ctl 11 paths without an exception) and
    nothing else;
  - neg (the structure checks proven): the real design passes, the monitor's reset through a register fails, the
    generate block renamed fails (the DONT_TOUCH path missing);
  - place (the HBM block alone with a stub of the IP whose ports sit in a band along the bottom edge, as the real
    ports do): the 450 MHz side **+0.503 ns** against the gate's +0.45 ns, met; worst path g_lane[9].u_br/u_awf/rg_reg[0]/C ->
    g_lane[9].u_br/u_aw/s_d_reg[10]/CE (3 logic levels). On the way: 64dc46aa stopped in placement (the stub's register chains had
    become SRL16Es, which some edge slots cannot hold: the stub's registers are flip-flops since 86589ee); 86589ee's
    worst path, -0.023 ns, was AWS's MMCM safe start, which the real build false-paths with AWS's own line (the probe
    reads it since d2244384); that run's next path, +0.274 ns, an R FIFO's write enable, came from a placer pulled
    towards the unfixable path, not from the design; with the exception in place the same netlist gave +0.509 ns (an R
    FIFO's write enable again); since f4539443 the bridges' R and B FIFOs take their ready from a register
    (`REG_WREADY`), and the forward FIFOs' read side into the register stages' enables leads at about +0.50 ns, as it
    did at d2244384 (+0.511): the placer levels the paths there, so +0.50 is a floor of the margin, not a measure.
    What is left on that path beyond our logic is the IP's ready outputs (flip-flops of the stub here).
- Steps 8 and 9 in one (`/root/aws_f2_tools/local/xsim_s3/`): AWS's XSIM test itself
  (`cl_jpeg_hbm/verif/tests/cl_jpeg_hbm_test.sv`) in 4-state xsim against the real CL, through a stand-in for AWS's
  testbench top whose tasks (AWS's headers) drive the CL's ports, with Xilinx's MMCM, BUFG and BUFGCE models, AMD's XPM,
  AWS's HBM MMCM, the kit's simulation sh_ddr and sync and our HBM model. Its first run (8a1b9098) found lane 14 never
  finishing: the bridges' HBM side is reset only once AWS's MMCM runs (about 20 us), and engine hi's link latched for
  good the X its bridge's master side had read across (Verilator's two states and the card's power-up zeros hide this;
  AWS's XSIM gate would not have). Fixed in 5623fdeb: every bridge's master side is held in reset until the HBM is
  ready and its 450 MHz side out of reset, and a bridge in reset takes nothing. From a clean checkout of f4539443: TEST
  PASSED, 62 checks ok (the PCIS files read back; the batch's two lanes and Proposal A's split and restart split =
  golden, with their pixels and sizes; every error register 0), no X in 224 reads, our model's banner in the log,
  the HBM ready after 19 polls (21.7 us).
- Step 10: `cl_jpeg_hbm/build_on_aws.sh` (the gates below), `package.sh`, and `/root/aws_f2_tools/image3_build.sh`
  (outside the repositories). Its `ipcheck` passed on 11-15: AWS's IP branch head is still 6d32be97. The instance
  powers itself off, and so terminates, 320 minutes after it boots (user data `shutdown -P +320` and the shutdown
  behaviour terminate; `start` checks the schedule and sets it if the user data did not): at most about $2.83, whatever
  happens on the laptop. The gates' checks are the local check's own (`build/scripts/f2h_checks.tcl`), proven on broken
  designs by the neg and negclk stages.

## The first paid attempt (2026-11-15, proposals-AB f4539443): stopped by G4, no AFI, about $0.89

One r6i.2xlarge, 20:03-21:43 PKT (1 h 40 min). G0 and G1 (AWS's XSIM test, 4.5 min, COMMIT 0xf4539443, our model's
banner) passed; synthesis and the link took 17 minutes; G2 passed on the linked design with the real IP (the floorplan's
23 entries, AWS's DONT_TOUCH path, the monitor's 184 bits straight, 39 HBM hard-block cells); G3 +0.619 ns after logic
optimisation; AWS's "INFO: HBM found, setting DONT_TOUCH to 0" in the log. After placement -0.259 ns, after physical
optimisation -0.172 ns (TNS -99.7 ns): below G4's -0.15, stopped before routing. Two classes failed after placement:
- 450 MHz: the HBM hard block's AXI outputs (RVALID 0.590 ns after its clock, -0.213 ns of skew to the fabric) through
  one LUT into the enables of a lane bridge's 270-bit R stage, which the placer put 64 rows from its port (first net
  0.688 ns). The local probe had modelled the IP's ports as flip-flops (0.08 ns), with no distance to the bridges.
- 250 MHz: mem_lane's hash, mix() in one clock (16 logic levels, 13 CARRY8): -0.217 ns in ENG_HI's lane 4, -0.192 in
  ENG_LO's lane 1, their ends spread 45 rows apart by AWS's default placement directive (SSI_SpreadLogic_high), which
  this build ran by an omission (images 1 and 2 met timing with ExtraTimingOpt).

## The fix (2026-11-15/16, all free)

- mem_lane.sv: the hash one 64-bit addition per stage (as jpeg_split_lane.sv; 9 levels, +2.95 ns estimated at 4 ns).
- The bridges' HBM side: four two-entry stages per channel (f2h_pp_chain): an entry is written into the free slot every
  clock (enables from the stage's own count and pointer), the output is the entry under the read pointer, so the HBM's
  handshake pins reach only a pointer, the count and its flags, and its data pins go straight into the entries; the
  write gate decided from registers (a burst's first beat offered only with a credit: an address the port accepted,
  counted a clock late). The gate removed, the HBM model catches write data before its address.
- build_on_aws.sh: ExtraTimingOpt; after a timing stop, logs/classes.txt (every failing endpoint by class; run once
  locally on a failing checkpoint).
- The local probe of the HBM block: the hard block's real timing on the stub's port registers (outputs 1.502 ns, inputs
  1.922 ns), the stub's ports held at the edge and the bridges' FIFOs 60-150 rows above them, every 450 MHz endpoint
  under the gate listed by class. Acceptance: on f4539443's RTL it fails (-0.085 ns, the classes AWS failed on; about
  0.1 ns more lenient than AWS after physical optimisation, about 0.4 ns on the R side). Its pin-side numbers count the
  skew twice (the calibration and the stub's own), so they are pessimistic there; AWS's own figures give the new pin
  paths +0.48 ns (one LUT) to +0.62 ns (none) even 64 rows from the port.
- The probe's runs on the way: three single stages (c23a86a2) -0.024 ns; the two-entry stages (6b172fa4) +0.023 ns
  (levelled: the placer stops once paths meet); the port-side stages held by their ports (placenear) -0.035 ns: no
  region; with the gate's +0.45 ns as uncertainty (placemark) -0.148 ns = +0.30 ns of headroom. Four stages (6ad6e79)
  gave +0.168 ns (more cells by the ports; the worst class a pin straight into a register) and were reverted: three
  stages are kept as a choice, AWS's own count and fewer cells by the ports, not as a measurement (6cab12ee, the tree
  of 9f62b88).
- The like-for-like reference: the old design (f4539443's RTL, tag s3-probe-old-rtl-mark) under the same push gave
  -0.392 ns = +0.058 ns of headroom, its worst class the HBM's ready into the W stage's enables. The fix's gain in the
  probe is about +0.24 ns (one placement each, both best efforts below zero). Carried over to AWS it would bring the old
  design's -0.172 ns after physical optimisation to about +0.07 ns - if the 450 MHz clock was the one at -0.172 (after
  placement the two clocks stood at -0.259 and -0.217 ns; which remained is not known). Images 1 and 2, which met
  timing, stood at +0.346 and +0.374 ns there and routed +0.015 and +0.055 ns (image 1's router passed -0.147 ns on the
  way); no build lower was tried. So the probe alone does not predict a routed pass; a hand re-timing of the one
  reported path with AWS's numbers (RVALID's 0.590 ns; the data and ready pins' delays are in neither report) gives the
  repaired pin paths about +0.48-0.62 ns, for those classes only, and the 250 MHz side (the Huffman decoder's path, +0.072 ns after placement in attempt 1 under the spread
  directive; image 1 routed +0.015 ns with it under ExtraTimingOpt) is placed by no local check.
- AWS's build already runs phys_opt and route with AggressiveExplore (its defaults) and no optimisation after routing.
- The checks of the candidate, 74440bd (= 6cab12ee's design, the tree of 9f62b88, + the class report's fall-through),
  each from a clean checkout of 6cab12ee: AWS's XSIM test in 4-state xsim passed (224 reads, no X); the unit tests
  20/20, the lanes 2,460/2,460, the CL 9/9 runs (the HBM model 0 errors in every one, also with the HBM ready 50-60 %),
  the photos 4/4; local Vivado: elab; synth (every clock pair bounded as at f4539443: 18,537 of ours, AWS's 8 false;
  the floorplan's 23 entries, the DONT_TOUCH path, the monitor's 184 bits; clk_hbm_axi +1.080 ns after synthesis, up
  from +0.857; the groups SLR0 105,594 LUTs / 172,054 flip-flops, SLR1 61,400 / 95,377, SLR2 95,243 / 108,102); scoped
  equal to synth; negclk the four pairs; neg both variants caught. The bridge FIFOs' word count rose from 12,139 to
  16,618 cells: the extra 4,479 are LUTs (the stages' output multiplexers Vivado named after the FIFO memory they feed),
  which a max-delay bound cannot start at (Vivado's "Constraints 18-402 ... is not a valid startpoint"); the FIFOs' own
  LUT RAM cells are the same in both, and so is every bounded path count.

## Open before the second attempt (2026-11-16)

- The write gate offers no write data until the port has taken its address. AXI lets a slave wait for WVALID before
  asserting AWREADY, so a port that did would deadlock with this bridge; neither PG276 (not available here) nor AMD's
  model (transaction-level) settles it, and Intel documents the opposite hazard for its HBM controllers (write data
  before the address). AWS's traffic generator (cl_mem_perf's cl_axi_ctl.sv) waits for its slave's AWREADY, but that
  slave is the first of three register slices, so at the HBM's port its data can come while the address is offered and
  not yet taken: the only traffic known to run on a card. A compliant form for us: offer the data once its address has
  been offered (not taken).
- The batch lanes at 256 bits at 250 MHz are placed by no local check (image 1's core takes 512-bit lanes); the next
  250 MHz path after the hash, the Huffman decoder's, stood at +0.072 ns after placement in attempt 1 under the spread
  directive, and image 1 routed +0.015 ns with it under ExtraTimingOpt.
- The second attempt: $2.11 of the $3 left (one attempt; the instance's power-off at 235 minutes, about $2.08); G4
  offered at 0.0 ns (below it neither build that met timing gives a precedent) or about +0.25 ns (just under where
  they stood after physical optimisation; saves the route's cost of a doomed build, gives up an unknown chance).

## The second paid attempt (2026-11-17, proposals-AB 3aa565b): stopped by G1, about $0.17

Before it, the write ordering (proposals-AB 79f485e, 55acab4, dcdace4): our port model learned a mode in which the port
takes a write address only once it sees write data (`+hbm_aww`, as AXI allows a slave); the bridge until 74440bd hung
with it (0 writes), dcdace4 (the data follows once its address is offered, not taken) passes every suite with it
(units 25/25, lanes 3,075/3,075, the whole CL 10/10 with 7,966 host and 22,463 lane write bursts), and with the gate
removed the model's order check fires in 2 of 4 seeds per mode. The class report after a timing stop takes the gate
as its threshold (a3e55f6, 3aa565b). The local placement estimate then gave +0.10 ns of headroom (+0.30 the night
before, +0.20 since): it does not tell the old design from the new, so the "about +0.24 ns gain" above is withdrawn.

Launched 16:40 PKT with the 235-minute cap and G4 at +0.25 ns. AWS's XSIM test (G1) passed the batch lanes, then
Proposal A's split never signalled DONE in 560 us; the build stopped before synthesis as designed, the logs were
fetched, the instance terminated after 18.8 minutes (about $0.17; split 3 so far about $1.06).

Cause, reproduced with the local stand-in of AWS's testbench: AWS's shell model holds rst_main_n low 5,000 ns at
power-up (the stand-in held 64 clocks, 0.26 us). AWS's HBM MMCM has no reset and locks during it, so the HBM side
(o_rst_450m_n) leaves reset 0.1 us after rst_main_n, while the MMCM of A's controller clock, reset by rst_main_n, only
starts locking. The controller-clock side of A's bridge FIFOs had never been clocked; the HBM side read its pointers
as X, and the first two-entry stage of the AR channel kept X in its count for good (the register slice it replaced
reloaded every clock, so attempt 1 passed). With 0.26 or 1.5 us both MMCMs lock (about 3 us) before the HBM side leaves
reset, which hid it. On the card flip-flops configure to 0, but G1 must pass.

Fix (proposals-AB 8c70167): A's bridge alone gets its own HBM-side reset, released once A's MMCM is locked (a defined
0 while its clock stops; LOCKED is already a false path) and 256 HBM clocks more; the other 16 bridges and the stage
are unchanged. The stand-in now powers up as AWS's model does (5,000 + 1,000 ns) and also runs 1.5 us and 64 clocks;
its script checks the test's verdict (until now only the simulator's exit code counted). Fail fast: the port model
counts an X on a handshake input after its reset as an error (with the fix reverted: port 16 at its 5th clock), prints
each active port's state at the end, and the test prints A's registers when DONE does not come; G1 fails on any model
error (cf0bde6). From a clean checkout of cf0bde6: the stand-in at all three resets, units 25/25, lanes 3,075/3,075,
the whole CL 10/10 and photos 4/4 with 0 model errors, every clock pair as before (no path without an exception),
placement estimate +0.195 ns with A's new reset in none of the 458 classes under +0.45 ns. Audit of the rest of the
stand-in against AWS's model: the same address/data order, writes wait for their response in both, timelines within
about 1 us; AWS's macros reach none of our sources; its 100 ns HBM APB reset reaches nothing of ours.

A third attempt needs the owner's yes: $1.94 of the $3 is left (219 minutes), or the 235-minute cap with up to 30
minutes more as the owner allowed for the second (up to about $2.35).

2026-11-18, before the third attempt (the owner: "Lets get this on aws today"; cap 235 minutes + up to 30): armed for
10:40 and cancelled at 10:24, nothing launched. Attempt 1's passing AWS log holds one HBM-model error line ("port 15:
WLAST 0 on beat 0 of x") after the test's last check, during AWS's power_down (rst_main_n low 50 ns before $finish), so
cf0bde6's rule (G1 fails on any model error line) would have failed a good build. proposals-AB 8a17d8b: the test prints
END OF CHECKS before its final stop_now, and verif/scripts/g1_verdict.sh (G1 and the local rehearsal run the same
script) passes only with TEST PASSED, the marker and no model error above it; on the real logs attempt 1 (marker
inserted) passes, the same with the line moved above the marker fails, attempt 2 fails; the build script's own G1 block
run locally: a passing log reaches "G1 passed", a log with an error above the marker stops the build. The stand-in's
power_down is now AWS's; it reproduces the port 15 line after the marker and passes G1 at all three resets.

Open (not changed): at a CL reset a bridge's lane side is reset about 0.1 us before its HBM side (the wrapper's reset
path), and in between the HBM side reads its FIFOs' reset pointers as new entries and replays them: in the tests the host
had made 8 write bursts, so the replay reached a never-written slot of the 16 (X); on the card, after more than 16, a
reset would replay up to 16 stale but defined write bursts into the HBM. Only at a CL reset (AFI load, FLR), after which
the host reloads; to be fixed by resetting a bridge's HBM side no later than its lane side. Also: AWS's power_down resets
our HBM model too, so its end-of-run lines (which the test's DONE-timeout path relies on as well) are cleared; the X
check and the test's register dump print before it.

## The third paid attempt (2026-11-18, proposals-AB 8a17d8b) and why the timing attempts fail (analysis 2026-11-26)

Attempt 3: G1 passed (both of Proposal A's splits), G2 and the gate after logic optimisation passed (+0.619 ns), WNS
after placement -0.344 ns (attempt 1: -0.259), after physical optimisation -0.148 ns (attempt 1: -0.172): G4 stopped it
before routing, no AFI, 124.8 minutes, about $1.10. The three attempts together about $2.16.

The yardstick (both images that met timing): image 1 +0.346 ns after placement, +0.346 after physical optimisation,
+0.015 routed; split 2 +0.362, +0.374, +0.055. Routing took 0.32-0.33 ns both times, so a design needs about +0.35 ns
after physical optimisation; the 0.25 ns gate is if anything lenient. Split 3 is about 0.5 ns short of that; the
attempts' changes (two-entry stages, the hash pipelined, ExtraTimingOpt) moved it 0.02 ns.

What the real placements show (post-placement reports of attempts 1 and 3, 10 detailed paths per clock):
- 450 MHz, write data into the HBM (worst, about 3,500 endpoints): the read pointer of the port-side two-entry stage
  (fan-out 291: it selects the output mux of every data, strobe and last bit) 0.58-0.86 ns of wire to the mux LUT, then
  0.82-1.21 ns to the WDATA pin (one LUT; 92-94 % routing), clock skew -0.12 to -0.28 ns, the pin's setup about
  0.43 ns: 1.448 ns of budget for zero slack. AWS's own 32-port example (cl_mem_perf) puts Xilinx's AXI register slice
  there with C_REG_CONFIG = 1 on every channel (fully registered: the pins driven by flip-flops), not a mux.
- 450 MHz, read data from the HBM: the pin's clock-to-out 0.66 ns, then 1.47-1.49 ns of wire to entry registers about
  100 rows above the pins (attempt 1: the same, rows ~110), skew -0.39 ns. Nothing forces them there: SLR0 holds the
  17 bridges and batch engine lo (8 lanes), and its post-placement congestion is level 5 northward (32x32 long), the
  ports' ~10,000 signals climbing from the pins.
- 450 MHz, the new reset of A's bridge (mrst_a, one flip-flop): about -0.25 ns through its fan-out.
- 250 MHz: hbm_ready from the HBM block (SLR0) straight into ST_PIPE2, pinned whole in SLR2: two die crossings in one
  clock, 3.97 ns of wire (-0.316 ns). Proposal A's lanes, pinned into SLR2 with sh_ddr: -0.28 ns (5-8 levels, fan-outs
  68-106); in split 2, where A was in no child pblock, they were at least +0.36 ns.
- Not known: which clock held the -0.148 ns after physical optimisation (the build stops before the checkpoint).

The period is not fixed: the HBM IP is configured for a 450 MHz AXI clock, but AWS's F2 clock recipes give the HBM's AXI
clock (clk_hbm_axi from AWS_CLK_GEN) at H0 250, H1 125, H2 450 (the default), H3 300 or H4 400 MHz, and AWS's 32-port
example takes it from AWS_CLK_GEN through its own wrapper (cl_mem_hbm_wrapper: the same cl_hbm IP, the clock an input),
not from the fixed 450 MHz MMCM of cl_dram_hbm_dma's wrapper that split 3 uses. Predicted on attempt 3's measured
worst paths (same placement, period changed only): 250 MHz +1.43 ns (write and read), 300 MHz +0.77 ns, 400 MHz
-0.07 ns. The cost: 8 GB/s per port at 250 MHz (9.6 at 300) instead of 14.4; a lane needs at most about 4 GB/s, A's
reader at most 4 GB/s (125 MHz), the host's loads would be capped at 8 GB/s.

## The image-3 candidate (2026-11-27/28): an external review's patches, our fixes, every free check

An external review of the 11-27 hand-over recommended the owner's step 1 (the HBM's AXI ports at 250 MHz) and supplied
patches. On proposals-AB: 0812f89 = the review's patch 01 unchanged (a project MMCM under the name AWS's unmodified
wrapper instantiates, cl_hbm_mmcm in f2h_clock250.sv: 100 MHz x10 / 4 = 250 MHz; the bridges' HBM side reset from the
raw shell reset, port_stop; the two-die status hop fixed; Proposal A unpinned from SLR2 - a step-3 item; G1 now measures
the 17 port clocks and the shell's power-down, G4 >= +0.25 ns, routed setup and hold >= 0, release_record.py binding
commit, checks and package); its patch 02 on the private tools (an offline verify, the G4 floor in the launcher).
Our commits after it: 52d8467 (a comment beginning "Verilator ..." stopped the Verilator build), 3a0258a (G4 waits for
the post-physical-optimisation timing report, up to 180 s: the review's 15 s was shorter than the checkpoint's 34-52 s
write), beb8e78 (one reset copy per bridge after port_stop: the single flip-flop drove 3,604 loads and could not be
replicated), c5eca15 (the HBM clock buffer's enable as a false path, as AMD's clock wizard and AWS treat the stock MMCM's
- overriding the review, which timed it: it was the HBM domain's worst path, mostly skew; CE_TYPE HARDSYNC is not valid
on UltraScale+, Vivado rejects it), 3c0b717 (the class report also counts failing endpoints by block).

Checked, all free, from clean checkouts of c5eca15 (3c0b717 differs only in the class report, tried on a local link):
the kit's 36 offline checks; AWS's XSIM test in the local stand-in at the three power-ups (17 port clocks at 250 MHz,
four golden hashes, no model error through the power-down; at the HBM clock's first edge every reset copy asserted); a
negative control (the port reset from the wrapper's delayed reset only) fails G1; the whole CL in Verilator 10/10 and
the photos 4/4, 0 model errors; the Vivado stages (every crossing as before, the 17-pin clock check, all exceptions
matching objects); the local placement (informative): the HBM domain's worst +0.500 ns, none under +0.45 ns. Not
proven: the HBM model's replay detector (a second control showed the 250 MHz power-down produces no replay either way);
the decoder lanes at 250 MHz (no local check places them; attempt 3 had A's at -0.28 and engine lo at -0.09 ns after
placement) - the owner's step 2 (lanes at 200 MHz) is the fallback. For the reviewer: the Verilator comment, the 15 s
wait, the single reset, the enable override and the unproven replay detector.

Budget: $0.84 left plus $1.00 approved by the owner (11-27) = about $1.84, one attempt with a 205-minute cap and no
extension; a launch needs the owner's go.

## Attempts 4 and 5 (2026-11-28): an AFI, through an owner-approved exception

**Attempt 4** (proposals-AB 3c0b717, 49 min, about $0.44): G0 and G1 passed (17 port clocks, no HBM error through the
shell's power-down); G2 stopped the build after 27 minutes with "wrong source clock on ...HBM_CORE_I/AXI_01_ACLK". Queried
on the instance's linked checkpoint: AWS's real HBM IP drives the ACLK of all 32 physical AXI ports (HBM_SNGLBLI_INTF_AXI)
from AXI_00_ACLK inside, and synthesis ties AXI_01..31_ACLK at its boundary to 0; every physical ACLK carried
clk_hbm_axi at 4.000 ns. The review's new check read boundary pins that only our model of the IP drives. Fixed in
proposals-AB ffd45de (the physical port cells where they exist, otherwise the 17 boundary pins; same report line),
proven on that real checkpoint (GATES_LINK_PASSED; the crossing table: no crossing without a bound).

**Attempt 5** (ffd45de, 174 min, about $1.54; the day's total about $1.98 of the $2.25 approved): G0, G1, G2 passed;
after logic optimisation +0.711 ns; after placement and after physical optimisation **WNS +0.054 ns** (attempt 3:
-0.344 / -0.148), so G4 (+0.25) stopped the build before routing. The 250 MHz HBM clock worked: about +0.4 ns. Two lessons:

* the only path below +0.25 was in `async_default`: AWS's wrapper reset register `SLR0_AXI_RST_N/pipe_reg[3][0]` ->
  the reset of HBM port 31 (recovery, 0 logic levels, 97 % route); every clock's data paths were at +0.337 ns or more
  (lanes; HBM AXI +0.565, controller +0.986) - like images 1/2 (+0.346/+0.374, routed +0.015/+0.055);
* physical optimisation does not work on met timing (WNS unchanged at +0.054: only hold fixed), so a gate above 0
  after physical optimisation is in effect a placement gate. The +0.25 rule needs the owner's review before the next build.

The owner approved "route; AFI if it meets". Hand route on the build's post_phys_opt.dcp with AWS's own command
(`route_design -directive AggressiveExplore -tns_cleanup`, build_level_1_cl.tcl's default): **routed setup +0.012 ns,
hold +0.010 ns**, 0 unrouted nets, "The design met the timing requirement" (30 min); the route check
(check_gates.tcl route, its first run on a routed design) GATES_ROUTE_PASSED with the HBM clock line and every crossing
bounded. Packaged by AWS's `aws_build_dcp_from_cl.py --package-only` (recipes A1 B2 C0 H2, the defaults the normal build
records); the fetched tarball's checkpoint matches the manifest's hash. The package lacks the `debug_probes.ltx` that
image 1's had (the hand route did not write it). Exception record: `split3_release_exception.json` (local results
folder, not the normal `split3_release.json`; release_record.py's policy is unchanged). **AFI afi-0ed82b3f7e652ffe4 /
agfi-034f5ba9be79ead90**, created 2026-11-28 21:08 (local), **available 21:44** (AWS accepted it without the
probes file); untested on a card. All three F2 images now have available AFIs.

## Free steps, in order (each must pass before the next)

0. Merge development into `proposals-AB` (`SPLIT2_STEPS.md` and the README's F2 sections conflict as added on both
   sides: take development's text).
1. Block sizes first (KU5P -2, synthesis): one batch lane at 256 bits, Proposal A at 256 bits -> the floorplan, which
   decides where the links go (RTL), before the rest is written.
2. The bridge in Verilator against our model of an HBM port that asserts every rule above (and WRAP / FIXED absent,
   no 4 KB or pseudo-channel crossing, write data in address order), at 250:450 and 125:450 with random stalls on both
   sides. If AMD's real model runs (below), the same stimulus against it too.
3. The host path (PCIS 512 -> 256 bits, bursts split) against the same model; partial strobes, 1-512-byte writes.
4. Proposal A at 256 bits (its reader has run at 128 and 512 only): corpus, photos, restart copies, 4:2:0 copies,
   fallback, all = libjpeg 9e.
5. The batch lane at 256 bits through the bridge and the HBM model: the lane regression (4,920 jobs).
6. The whole CL in Verilator: AWS's wrapper unmodified with our models of `cl_hbm` (32 ports, switch, init delay,
   the rules above; ports generated from the IP's `.veo`) and `cl_hbm_mmcm` beneath it - if Verilator 5.003 compiles
   the wrapper (it has an unpacked struct and an interface port: linted first; if not, the Verilator runs model at the
   `CL_HBM` level and the 4-state run of step 8 must drive all 17 ports through the real wrapper); the shell model of
   images 1 and 2; files written over PCIS; 15 lanes (hash-only and full-output jobs, the output read back and compared
   with libjpeg 9e) and A (split, whole, restart, aborts) together; the photos; both A clock variants.
7. Local Vivado (KU5P -2, the IP and AWS's MMCM as black boxes): elaboration (every cell the placement constraints
   name, `CL_HBM/HBM_PRESENT_EQ_1.HBM_WRAPPER_I/HBM_CORE_I` present, the monitor wired straight through), synthesis
   (every crossing in our cells under its bound, AWS's cells only under AWS's exceptions; no SRLs in the links), the
   scoped link as the HDK links it, and placement: **the bridges' 450 MHz side at least +0.45 ns at 2.222 ns** (split
   2's decoders were +0.503 ns placed here and +0.055 ns routed on AWS: about 0.45 ns of optimism). If it misses that
   margin, the owner decides before any launch.
8. 4-state xsim of the real top level (Xilinx's MMCM and BUFG models, AWS's real `cl_hbm_mmcm` model, AWS's wrapper):
   no X in any register read, decodes = golden, every port used.
9. AWS's XSIM test, in the exact configuration of the instance (the HBM model define on), run to completion against our
   stand-in with AWS's task headers.
10. The gates proven here on a passing design and on deliberately broken ones (the monitor reset through a register,
    the hierarchy renamed); the tarball (`package.sh`); the build script; `/root/aws_f2_tools/image3_build.sh` (state3,
    key and security group `bepjpeg-build3`, S3 prefixes `dcp3/` and `logs3/`).

## The paid run (one r6i.2xlarge; terminated in every case)

- G0: just before the launch, the IP branch head = 6d32be97 (`git ls-remote` from the laptop); on the instance, the
  submodule's commit = 6d32be97 and both `.xci` files present before XSIM starts. Else stop.
- G1: AWS's XSIM test passes (about 20 min, as split 2 with the IP compile).
- G2, new, as soon as the HDK has linked the CL into the shell, in a second Vivado beside the build on
  `post_link.dcp` (`build/scripts/check_gates.tcl link`): every cell the floorplan places, AWS's DONT_TOUCH path with
  the real IP under it, the HBM monitor wired straight between the shell's ports and the IP (AWS refuses an AFI
  otherwise) - any failure or script error stops the build. That `HBM_CORE_I` holds the real hard block cannot be
  tried here (no VU47P): it reports only. After logic optimisation, AWS's log line "INFO: HBM found, setting
  DONT_TOUCH to 0" must be in the build's log, or the build stops.
- G3: after logic optimisation WNS >= -0.5 ns; G4: after placement WNS >= -0.15 ns (as splits 1 and 2).
- After routing: a design that fails timing is not offered for an AFI; one that meets it gets the crossing check on
  the routed design (`check_gates.tcl route`: every ordered pair of the four clocks, each of the CL's paths with its
  exception; the shell's own reported as skipped - split 2's routed design on AWS had every clk_main_a0 <-> controller
  path under the CL's 4 ns bound, so the shell's constraints do not override ours), then fetch at once (the instance's
  power-off would take an unfetched checkpoint with it), terminate, AFI (free), poll until available.
- **Cost**: the instance with its disk and address about $0.531/h. Split 1 (15 lanes) built in 1 h 19 min, split 2
  (8 lanes + controller) in 1 h 11 min; split 3 has both plus the HBM (240k LUTs in the CL's groups after synthesis),
  so about 2-3.25 h of build plus 30 min of setup and XSIM: **about $1.4-2.0** for a build that meets timing; stopped
  by G1 about $0.3, by G2 or G3 about $0.6, by G4 about $1.1-1.4. **Hard cap**: the instance terminates itself 320
  minutes after it boots (about $2.83; `image3_build.sh launch`). No second paid attempt without the owner's yes.

## Not covered before the card

The real HBM: AWS's XSIM does not run it, and AMD's model needs more memory than this laptop has free (below). Our
model follows AMD's model code and AWS's proven traffic; the first contact with the real HBM is the run on the card (a
host program and the F-instance quota of 24 vCPUs first, each after the owner's go-ahead).

A port that takes write beats before their address: AXI allows the data first, the bridge never offers it (its write
gate), and nothing in the bridge ties the two acceptances together, so no model mode tests it.

## The real HBM model (2026-11-15)

AMD's model (the IP's simulation sources at 6d32be97, compiled here with Vivado 2026.1 in 9 s) is the encrypted HBM
controller primitive (`secureip`) with a DRAM responder. Elaborating it alone was stopped by its 10 GB memory cap (10.5
GB at 13 minutes); retried in the owner's idle window (performance mode) with a 12.5 GB cap: stopped by that cap after 26 minutes,
in its code generation (peak 12.48 GB). It does not fit this laptop (15 GB); so no real-model run before the card.
Files: `/root/aws_f2_tools/local/hbm_sim/` (the fetcher, the smoke testbench generator, the run script; outside the
repository).
