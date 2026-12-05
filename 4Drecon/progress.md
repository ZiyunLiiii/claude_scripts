# 4D Reconstruction — Progress

## Status
- 4D MACE: merged into mbirjax as `mj.MACE4DModel` (branch `4DCT_for_merging`); multi-GPU implementation, DCT dejittering integrated. 2026-09-24: the rotating jitter of Phantom_30s_Run1 is a det_channel_offset error of -1.28 channels (confirmed by a calibration sweep); removing null-space content hurts (static test), so "null-space projection dejittering" is not the way to remove it; 2026-09-25: with no filter, correcting only the offset takes the 4D wobble from 0.720 to 0.059 voxel (nominal + DCT 0.126), with no harmonic-1 error left on static edges; write-up `offset_justification.tex` complete (no placeholders); convergence: interior consensus stable in all arms, agent states drift only with a filter in the loop, end axial slices grow in every arm (open)
- 2026-09-28 DIRECTION (Charlie): the offset is PARKED.  Charlie does not consider it an issue: the estimate is
  hacky and needs data, the current method works well, and the task is to FORMULATE the current method, not to
  improve it.  Do not propose calibration as the next step.  See the 09-28 log entry (the current filter placement
  has no equilibrium; H on the consensus point gives one, equal to the constrained minimizer).  Refined the same
  day: they are happy with what the DCT filter ACHIEVES, but the filter is hacky; the goal is to reformulate the
  theory into something more general that achieves the same.  Ziyun is sending their materials to review.
- Sensor Orthogonal Reconstruction note: rewritten 2026-09-24 (theory + three tests), see the 09-24 log entry
- Sensor Orthogonal Reconstruction -- Theory (new Overleaf project, 2026-09-28): Ziyun's handwritten notes verified and transcribed as written (nothing added, on request); see the 09-28 log entry.  2026-10-21: the theory in main.tex replaced by Ziyun's SVD-based constrained fitting (two slides); see the 10-21 log entry
- SOR, the newest formulation (2026-10-27): blueprint pages at https://claude.ai/artifact/648swpno4LjUtjvxwcf8jS
  (index, Theory, Theory 2, Software Architecture).  Theory removes from every voxel its least-squares fit to the
  centered harmonics 1 to p of the frame angles: P = I - Q_B Q_B^t.  p = 2 is implemented first (decided 10-21), and
  the fit is not regularized (decided 10-22).  Theory 2 (d < 2p directions chosen from X) is parked.  Open: the
  placement of P (Q2), and the Hardware Mapping, User API and Testing pages.  The fork
  (branch sor, the former svd_based_dejitter) holds the code: sor_filter_matrix(angles, order) and MACE4DModel with
  sor_order (default 3), DCT removed; pushed to the fork through 2ed1aad on 11-11.  Ziyun opened a draft pull
  request into prerelease on 11-11 and will ask Charlie and Greg on 11-12 whether the DCT may be removed; see the
  11-11 log entries.  The random-center-angle test on SimRack-1 (per-frame MBIR,
  p = 3) was submitted on 10-27 and resubmitted on ai the same day: smoke 17354383, simulation array 17354384, MBIR 17354385_0 (periodic) and 17359405_1-2 (shuffled6, random).  SOR is separate
  from dl4dct; the two share only the simulation datasets.  See the 10-27 log entries.
- SOR prior art (2026-11-05): no published method builds a temporal nuisance basis from the view angle or removes
  it from windowed CT frames.  The same operation exists as RETROICOR (fMRI), half-wave-plate synchronous signal
  removal (CMB polarimetry), and order tracking (vibration analysis).  The same artifact is treated in CT (partial
  scan artifacts, eSMART-RECON, RSTAR4D) and dynamic MRI (UNFOLD, DISPEL) by periodic-schedule filters or
  data-driven components.  Review and .bib in Slides/2026/1105/Claude outputs/sor_literature; see the 11-05 log entry.
- 4D beam hardening correction (2026-10-19, branch 4dbhc, uncommitted): option 1a (frame copies, theta per frame, metal rays only) cuts near-metal streaks ~12% on Tella ds2 24 frames; the 3D clamp at rays without metal causes haze and a 4% plastic drop; see the 10-17 and 10-19 log entries; 2026-11-30 blueprint (Theory and Software Architecture for review, `Lilly/4DCT/Blueprints/4d_bhc/`), code on the 3D IPMR interface (MACE4DModel.recon_plastic_metal), and the test: interpolation with a theta per frame matches frame copies (moving frames -11.8%), see the 11-30 log entries
- Single-view: ON HOLD (Ziyun, 2026-11-30); the literature search stopped in August
- MAR + multi-slice fusion: pipeline validated end to end on two real Lilly datasets; see `mar_fusion/progress.md`
- MACE4D port to mbirtorch (Greg's plan, `mbirtorch_plans/plans/features/mace4d/mace4d_migration_plan_v2.md`):
  Stages 0, 2, 3, 4, 5 done and pushed to `mace_4d_dev`; the decided questions of 2026-09-15 are being
  implemented in four increments, of which two are pushed (last commit `364e5d0`, 2026-09-16);
  Group 1 (questions 13 and 17) and Stages 6 to 8 wait for Greg's review
- 4D viewer: DONE (Ziyun, 2026-11-30).  History: (mbirtorch branch `4D_viewer`): design decided 2026-09-29 (`4d_viewer/decisions.md`); step 1
  implemented the same day as the new module `mbirtorch/viewers/slice_figure4d.py` (`mbirtorch.slice_viewer4d`),
  with the 3D viewer untouched; committed as 0a9ea35 plus the Retina menu fix 9997a8d; step 2's space-time
  planes, dialog fix, and slider layout committed as 677fa51, the tighter slider block as 68130fc, Save movie as 4223797; all pushed to origin/4D_viewer on
  2026-09-29 after the full suite passed (214 passed, 92 skipped); differences in time deferred (not needed for
  now); docs committed as 3b1cff8 and be2d2d4 and pushed; three viewer fixes found in a browser window committed
  as 010043e and pushed; the Gautschi trial on two full 4D volumes is set up and waiting in the queue (job
  16761899); next: that trial, then a pull request for Greg; 2026-10-02: playback and GIF buttons on both position sliders, also in space-time planes, committed as 17cd424 and pushed;
  see the 09-29 log entries

## Log

### 2026-12-05 (FastDVDnet tuned on random scenes, in MACE4D: done)
- 16 random scenes (19869990, preemptible, 10 preemptions) and the training (19869991, best at step 19000) done.
  make_scene.py and train_fastdvdnet_scenes.py now resume after a preemption (skip finished scenes, per-frame MBIR
  files, training checkpoint each 1000 steps).  MACE4D runs moved from normal (group cap held by hdor, AssocGrpGRES)
  to preemptible: SimRack-1 19905565, phantom 19905566 (preempted 3 times), score 19905567.
- Denoiser alone on 16 SimRack-1 XY-t videos: scene-tuned FDK 1.161 -> 0.248 (-79%), MBIR 0.678 -> 0.196 (-71%);
  never saw SimRack-1.
- MACE4D on SimRack-1, all voxels: qGGMRF 0.2052, SimRack-tuned 0.0881 (-57%), scene-tuned 0.2207 (+8%; held-out
  z >= 260 0.2104, +27%).  Error split (error_split.py): material part 0.1569 -> 0.1135 (-28%), empty part
  0.1322 -> 0.1893 (+43%).  The scene-tuned prior sharpens the objects but adds haze and smearing in empty space.
- Phantom (visual): the scene-tuned run keeps the gear hubs as rings, as the FDK shows them; the SimRack-tuned run
  draws the right hub as a flat block.  More smearing around objects with the scene-tuned run.
- README section "FastDVDnet fine-tuned on random scenes"; GIFs `results_mace_simrack/compare/simrack_yz_scenes.gif`
  (35.7 MB) and `results_mace_phantom/compare/phantom_yz_scenes.gif` (54 MB), desktop only.

### 2026-12-04 (FastDVDnet prior: SimRack-1 runs, phantom GIF, training on random scenes: submitted)
- SimRack-1 60 degree MACE4D with qGGMRF / pretrained / SimRack-tuned FastDVDnet, scored against truth:
  19867555 (preemptible, done), 19867556-7 (moved to normal after burst waited on MaxJobsPerAccount), score
  19867558.  Phantom GIF `results_mace_phantom/compare/phantom_yz.gif` (make_yz_gif.py; 59.5 MB, desktop only).
  All these runs have no SOR (dejitter=False).  Ziyun: the network prior does not remove the jitter either.
- SimRack-1 scores (all voxels / z < 240 / held-out z >= 260): qGGMRF 0.2052 / 0.2072 / 0.1655; pretrained
  FastDVDnet 0.4177 (+104%) / 0.4203 / 0.3798; SimRack-tuned 0.0881 (-57%) / 0.0858 / 0.1083 (-35%); per-frame
  MBIR 0.4443, FDK 1.1640.  Tuned per-frame NRMSE is flat (MBIR and pretrained oscillate every half turn).
  README section and `results_mace_simrack/` (compare/simrack_yz.gif, 40.9 MB, desktop only).
- Ziyun asked for many simulations with varied structures to fine-tune FastDVDnet, because the SimRack-tuned model
  draws gear shapes on the phantom.  New scripts in `vrt_prior_test/scripts/`: `scene_phantoms.py` (random scenes:
  ellipsoids, boxes, plates, cylinders, rods, tubes, capsules, prisms, tori; holes, inserts, pores; drift,
  oscillation, turning; no gears or toothed bars, so SimRack-1 and the phantom are held out), `make_scene.py`
  (SimRack-1 scanner via dl4dct 3f4e660, first 600 views = 49 frames of 60 degrees, I0 x U(1/2, 2), FDK, per-frame
  MBIR, truth), `train_fastdvdnet_scenes.py` (scenes 0-13 train, 14-15 validate, SimRack-1 XY-t test).
- Smoke 19869875_100 passed (72 views, 2 min 22 s; MBIR about 20 s per frame).  Submitted: scenes 19869990_[0-15]
  (preemptible, 1 GPU each), training 19869991, MACE4D with the new weights on SimRack-1 19869992 and the phantom
  19869993 (normal, 2 GPUs).

### 2026-12-04 (MBIR with and without transmission_root weights, NSI phantom: submitted)
- Ziyun asked for a small test: MBIR of the downsampled NSI phantom (detector ds 4, every 4th view, auto crop,
  sharpness 1, positivity, seed 0) with transmission_root weights and with weights=None, on the latest mbirtorch
  (git archive of origin/prerelease e98075b, 0.2.0).  sigma_y is auto-set from the weighted sinogram, so it differs
  between the arms (recorded).  Job 19868457 (ai, burst, 1 H100, 20 min; the preemptible submission 19867647 was cancelled while pending).  Code
  `~/PycharmProjects/scripts/2026/1204/mbir_weight_test/`, output `~/Desktop/data/output/2026/1204/mbir_weight_test/`
  (run/ holds the two volumes, run_record.json, compare.png).

### 2026-12-03 (FastDVDnet fine-tuned on SimRack-1, in MACE4D on the phantom: done)
- Ziyun asked to fine-tune on SimRack and run MACE4D on the phantom with the tuned and the original model.  Scripts
  `train_fastdvdnet.py`, `run_mace4d_prior.py`, `compare_phantom.py` (+ prior_*.sbatch) in
  `Slides/2026/1203/Claude outputs/vrt_prior_test/`; README section "FastDVDnet fine-tuned on SimRack-1"; copies in
  `results_mace_phantom/`.  Gautschi output `~/Desktop/data/output/2026/1203/vrt_prior_test/`.
- Training: SimRack-1 60 degree FDK and per-frame MBIR -> truth, 5 frame 96 x 96 windows in all three orientations,
  noise map sqrt(3) x FDK sigma / 0.023 x U(1/2, 2), z < 240 train, z >= 260 validation.  Best at step 4000 (then
  overfits).  Held-out XY-t videos: MBIR 0.307 -> pretrained 0.312, tuned 0.116 (-62%); FDK 1.305 -> 0.092.
- Phantom binned by 2 = SimRack-1 model exactly; FDK sigma 0.00631 (sim 0.00502); FastDVDnet level 121/255 (out of
  the pretrained range).  MACE4D, 60 degree frames, no filter, 2 H100 each: qGGMRF 31.4 min, pretrained FastDVDnet
  49.5 min, tuned 49.2 min.  Jobs: prep 19812500, train 19812501, smoke 19812502, MACE 19812764-6.
- Visual (no truth): pretrained FastDVDnet keeps FDK streaks and jitter; qGGMRF blurred with edge zigzag; tuned is
  sharp (gear teeth, round disk) with a small zigzag left.  The tuned model may draw SimRack-1 shapes; untested on
  other objects.
- Denoiser task time per iteration: qGGMRF 23 s, FastDVDnet 225 s (FastDVDnet matched the test; the earlier qGGMRF
  estimate of 4.5 min came from a cold first iteration).

### 2026-12-03 (FastDVDnet as a MACE4D prior: same test as VRT)
- Ziyun asked to try FastDVDnet (github.com/m-tassano/fastdvdnet, MIT, commit c8fdf61, weights model.pth in the repo)
  as a faster option.  The test script is now `scripts/video_denoise_test.py --model vrt|fastdvdnet` with
  `video_test.sbatch <model>`; the VRT path gives identical scores (stand-in check).  FastDVDnet runs in `~/venvs/vrt`
  (its model code needs only torch); setup_fastdvdnet.sh clones it into `vrt_prior_test/code/fastdvdnet`.
- Job 19810961 (one H100, 42 s, COMPLETED), same 60 degree data and cases.  Results in
  `Slides/2026/1203/Claude outputs/vrt_prior_test/results_fastdvdnet/`, comparison table in the README.
- Scores almost equal to VRT: truth + noise -91% to -94% (level x sqrt(3)), MBIR + noise -68% to -88%; the MBIR
  itself 0.3620 to 0.3550 (-1.9%); the 60 degree shape errors and the jitter sawtooth stay.
- 1.05 ms per 130 x 130 frame (36 times faster than VRT, peak 1.3 GB), about 3.8 min per MACE4D iteration on the
  whole volume, against about 4.5 min for qGGMRF.  Fast enough for the MACE4D loop; the pretrained weights do not
  remove the limited angle error.

### 2026-12-03 (VRT prior test: results on the 60 degree frames)
- Ziyun asked to use the 60 degree frames so that the test compares with earlier results.  Job 19808969 (99 frame
  arcs data) was cancelled before it started.  Job 19808977 ran on the SimRack-1 60 degree per-frame MBIR
  (`output/2026/1027/sor_random_angle/arc60/periodic/mbir.npy`, 199 frames) and the truth of
  `SimRack-1-frames-periodic-fpr12-arc60`: one H100, 8.5 min, COMPLETED.  Setup: VRT commit ed9498a, torchvision
  0.29.1+cu130 in `~/venvs/vrt`.  Results copied to `Slides/2026/1203/Claude outputs/vrt_prior_test/results/`.
- Added Gaussian noise (NRMSE over 4 z planes): with VRT given sqrt(3) times the added level, -93% to -95% on the
  truth and -63% to -87% on the MBIR; with the level x 1 only -45% to -65%.  The gray copy needs the sqrt(3) factor.
- The MBIR itself against the truth: 0.3620 before, 0.3530 to 0.3565 after (-1.5% to -2.5%).  The MACE4D estimator
  gives the MBIR a level of 48.2 (0-255 scale).  VRT removes the fine noise and keeps the 60 degree shape errors and
  the jitter sawtooth.  One denoising pass, not a MACE4D run.
- Time: 37.5 ms per 130 x 130 frame on one H100 (peak 20.4 GB), so about 136 min for the three denoisers of one
  MACE4D iteration on the whole volume.  The qGGMRF denoisers took 32.8 s per iteration on 24 frames on one A100
  (arc60 smoke), about 4.5 min for 199 frames: VRT is about 30 times slower.

### 2026-12-03 (VRT prior test: scripts written and copied to Gautschi; nothing run)
- Ziyun asked for the test proposed in the VRT reading: VRT model 008 on XY-t videos of SimRack-1, scored by NRMSE
  before and after, and timed.  Folder: `Lilly/4DCT/Slides/2026/1203/Claude outputs/vrt_prior_test/` (README,
  scripts).  Gautschi scripts: `~/PycharmProjects/scripts/2026/1203/vrt_prior_test/`; output
  `~/Desktop/data/output/2026/1203/vrt_prior_test/`.
- Data: per-frame MBIR `output/2026/1027/sor_random_angle/periodic/mbir.npy` and the truth of
  `SimRack-1-arcs-periodic`, (99, 130, 130, 364); 4 z planes spread over the material planes.
- Cases: added Gaussian noise 10, 25, 50 (0-255 scale) on the MBIR and on the truth, VRT level x 1 and x sqrt(3)
  (gray copied to RGB gives the same noise in every channel); the MBIR as it is against the truth, with the MACE4D
  noise estimate and 10, 25, 50.  Clips of 12 frames, overlap 2, frames padded to a multiple of 8.
- The Gautschi mbirtorch env has no torchvision or einops.  `setup_vrt.sh` (login node) clones VRT, downloads the
  102 MB weights, and makes `~/venvs/vrt` (system site packages, torch pinned) with torchvision (cu130 index) and
  einops.  Checked on the Mac with a stand-in model only.  Waiting for Ziyun's OK to download and submit.

### 2026-12-03 (Learned priors in MACE4D: Charlie's frame argument; VRT read; nothing run)
- Charlie: with a good enough prior, more frames cannot make the recon worse, because 2N frames
  contain N frames as the special case of each frame replicated (same data fit).  Coarse binning is
  the fine model plus a hard "equal within the bin" prior.  Ideal is one frame per view, limited by
  computation.  Conclusion: the loss with more frames is the prior's fault, and the temporal part
  of the prior is what matters.
- Direction (Ziyun): keep the MACE framework and try better priors such as neural networks.
- The plug-in point is `MACE4DModel._stack_denoiser_factory`: each `HyperplaneAgent` passes a stack
  of shape (hyperplanes, frames, d1, d2), which is a batch of one-channel videos along t in all
  three orientations (XY-t, YZ-t, XZ-t), plus the global sigma.
- VRT (github.com/JingyunLiang/VRT), model 008_VRT_videodenoising_DAVIS: non-blind (noise-level map
  channel), sigma 0-50 on a 0-255 scale, RGB only, 6-frame clips, temporal tiles 12 with overlap 2,
  SpyNet flow + deformable conv (torchvision, no custom CUDA), trained on DAVIS natural video,
  CC-BY-NC license, no runtime numbers in the README; RVRT is the lighter follow-up.

### 2026-12-03 (SOR golden-sampling test: results)
- Jobs 19794189-92 completed (simulation 2.5 min, per-frame MBIR 15.1 min on 2 H100, analysis 0.6 min); data checks
  passed (reprojection residual 5.8-6.2% against 9.7-10.2% with the offset moved one channel).  README section
  "Results" in `Slides/2026/1202/Claude outputs/sor_golden/`; GIF and figure in its figures/ (sent to Ziyun).
- All-voxel NRMSE (center truth): none 0.3316, DCT 6 0.2361 (-28.8%), SOR p = 3 0.2244 (-32.3%); static angle error
  removed 98.4% and 100%; damage 1.2% and 0.5%.  p = 6, 8 equal p = 3 (5 directions), as predicted.  Static error
  before the filter at harmonics 1-3: RMS 13.5, 20.4, 5.7e-4.
- DCT and SOR differ mainly at the scan ends: frames 20-78 DCT 0.2274 vs SOR 0.2241; the 40 end frames 0.2490 vs 0.2250.
  The static voxel keeps a non-repeating variation after SOR (noise and streaks of the moving rack).
- No evenly sampled control with the same code; the stride-27 re-cut that would separate SOR from DCT is offered, not run.

### 2026-12-02 (SOR golden-sampling test: scan defined by Ziyun, drawn, submitted)
- Ziyun's scan (after two corrections): the table turns in one direction as before, the 144 views of each turn sit at
  the golden-mean angles frac(k / phi) x 360 deg in turning order, every turn repeats them, and the 4D frames are cut
  as before (48 views every 24 views).  Purpose: show that SOR removes this jitter, not a better 4D.  The earlier
  readings (golden view order, every frame full circle) are not what Ziyun meant; their predictions moved to
  `sor_golden/predictions_frame_order_designs/`.
- Scan facts (numpy): steps 1.809 and 2.927 deg (55 short, 89 long, ratio phi, Fibonacci pattern), at most 0.555 deg
  from the even grid; exposure 1.809 deg per view at constant speed; frames are 117.45 deg arcs; 6 distinct sensor
  angles, -60 deg apart to within 0.03 deg, repeating every 6 frames.  So SOR p = 3 spans every function of the 6
  frames and should remove all repeating static error; DCT 6 targets the same period, so this test does not separate
  SOR from DCT (a stride-27 re-cut of the same scan would).  construct_time_frame_models would cut 41-view frames here.
- Figure `sor_golden/figures/golden_sampling_views_circle.png` (one turn on a circle vs SimRack-1, frames 0 and 1, the
  step pattern), sent to Ziyun.  Scripts `sor_golden/scripts/` (golden_schedule.py, make_golden_scan.py, job files),
  copied to Gautschi `~/PycharmProjects/scripts/2026/1202/sor_golden/`.
- Submitted on Gautschi ai, preemptible: smoke 19794189, simulation 19794190, per-frame MBIR 19794191 (2 GPUs),
  analysis 19794192, chained with afterok; output `~/Desktop/data/output/2026/1202/sor_golden/`.

### 2026-12-02 (Tella_15cP: MACE4D with the SOR filter as a baseline, submitted)
- Ziyun asked for a 4D MACE baseline with SOR on Tella_15cP.  Same as the DCT base of the 12-01 full-resolution
  4D BHC test (first 24 frames, 48 views, stride 24, full resolution, driver MACE settings, 10 iterations, stop 0,
  seed 0), with SOR order 3 (6 distinct centers, so every function of the frame angle) from the `sor` archive
  fad23e3 in place of the DCT filter of the 4dbhc copy.  Output has the BHC base layout, so 4D BHC passes can
  start from it.
- Job 19794116 (ai, preemptible, 2 H100, 20 min limit).  Code `~/PycharmProjects/scripts/2026/1202/mace4d_sor_tella/`,
  output `~/Desktop/data/output/2026/1202/mace4d_sor_tella/base/`, local README and scripts
  `Slides/2026/1202/Claude outputs/mace4d_sor_tella/`.
- RESULT: completed in 6 min 53 s; the filter removed harmonics 1 to 3 (5 of 24 modes); change 1.71% at
  iteration 10; base/ is 8.9 GB.  Not yet compared with the DCT base.

### 2026-12-02 (SOR golden-angle test: redesigned as a proof that SOR removes the golden-frame error; nothing run)
- Ziyun: the golden-angle scan is not meant to make 4D better; it is meant to show that SOR removes this kind of
  jitter.  README rewritten (`Slides/2026/1202/Claude outputs/sor_golden/`); predictions in its scripts/ (numpy, < 1 s
  each).
- Why SOR applies: frames of consecutive golden views are turned copies of frame 0, so for a static object and a linear
  reconstruction the frame error is a function of the turn theta_t alone; theta_t never repeats, so DCT has no period.
- The error is not at harmonics 1-8 (|c(m)| <= 0.10) but at the Fibonacci harmonics (0.46 at 34 to 0.995 at 377), so
  `sor_order` p = 3-8 is not enough; the main filter is SOR at harmonics 1-8 and 34, 55, 89, 144, built from a
  harmonic set in the analysis.
- Stride 25 (95 frames) instead of 24: at 24 the frames turn 299.81 deg, so DCT 6 hits harmonics 1-3 by coincidence
  and harmonic 6 folds to 0.0031 cycles per frame (SOR p >= 6 changes 85-94% of a slow step).  At 25 (turn 162.31 deg)
  no harmonic 1-8 folds near 0.
- Linear-model predictions (three guesses of G_m): DCT 6 removes 6-8% of the error; SOR p = 3 1-31%; main filter
  65-90% with 0.7% of a slow step changed.  Proof criteria: spectrum peaks of the static region at the predicted
  frame frequencies, most flicker removed by SOR, little by DCT 6, no ghost.
- One dataset (SimRack-1-golden), about 25 GPU-minutes on Gautschi.  Waiting for Ziyun's go-ahead.

### 2026-12-02 (SOR golden-angle test: designed; nothing run)
- Ziyun asked for a golden-angle scan of simulated data, dejittered by DCT and by SOR.  Design and predictions:
  `Slides/2026/1202/Claude outputs/sor_golden/README.md`; numbers from `scripts/predict_golden.py` (numpy, < 1 s).
- Design: SimRack-1 with only the view angles changed (-137.508 deg per view, the 2.5 deg blur of a view kept), 99
  frames of 48 views every 24 views; control SimRack-1-stride24, reconstructed again with fad23e3; per-frame MBIR;
  filters none, DCT 6, SOR p = 3, 6, 8, and SOR at harmonics 34, 55, 89, 144, 233; scores against the center-time
  truth: all-voxel NRMSE, flicker removed (temporal variance of the static region), angle error at harmonics 1-8,
  damage, temporal spectrum, GIFs.  About 40 GPU-minutes on Gautschi.
- Predictions: |c(m)| of a golden 48-view frame is 0.019 and 0.027 at m = 1 and 2 (arc 0.827 and 0.414) and largest at
  Fibonacci m (0.46 at 34 to 0.995 at 377), which fold to 0.316 down to 0.029 cycles per frame.  Golden frames turn by
  299.81 deg per frame, so harmonic 1 sits at 0.1672 cycles per frame and harmonic 6 at 0.0031 (a slow trend):
  SOR p >= 6 should take slow rack motion, and a bar with a period of 6 frames cannot be kept (left out).
- Checked: the circular-mean frame angle of `_get_frame_center_angles` follows the turn of the golden view set
  (constant offset 0.150 rad, spread 2e-12 rad).  `construct_time_frame_models` and MACE4DModel cut frames from the
  median angle step (137.5 deg here), so MACE4D on a golden scan needs frames given by view count.
- Waiting for Ziyun's go-ahead.

### 2026-12-02 (Lilly SOW 2026-2027 draft v2 read against the progress; nothing run)
- Ziyun asked what to do now, given `Lilly/2026-2027-Lilly-SOW-draft-v2.pdf` (period 10/1/2026 to 9/30/2027).  Five
  tasks: (1) sensor orthogonalization, "based on generative AI methods for sampling from the posterior"; (2)
  physics-informed AI priors (CNN, transformer) in 4D on MBIRTorch; (3) 4D MAR, including a 3D static reference scan
  and an AI model that infers the 4D structure from it; (4) MBIRTorch port; (5) technology transfer (4D algorithms in
  the MBIRTorch object-oriented framework).
- Mapping given in the chat: task 1 has the linear SOR (theory, motion and stride tests, sparse-view demo, draft pull
  request 32) but nothing generative; task 2 has nothing in 4D (the 3D MAR fusion has DRUNet agents); task 3 has 4D
  BHC (limited effect on Tella_15cP) and no simulation with ground truth, and no use of a static reference (the still
  first turn of Tella_15cP, views 0 to ~245, could be one); tasks 4 and 5 wait on pull request 32 and on Greg's
  review of MACE4D stages 6 to 8.
- Suggested order: ask for the blocked decisions at the 12-03 meeting; finish SOR as the first paper (MACE4D on
  exp 1 and 2, narrow frames on SimRack-1 with truth, a geometry-error test, the rule for choosing harmonics);
  4D MAR simulation and the static reference in parallel; then the generative part of task 1 and task 2 on MBIRTorch.
- Draft wording noticed: "1.8 rotations per second ... 1.8 Hz" does not match the measured phantom (80 views/s,
  144 views per turn, so one turn per 1.8 s, 0.56 Hz); "two high-impact problems" is followed by three bullets;
  SOR is a reconstruction method, not an "acquisition strategy".

### 2026-12-02 (SOR: how to choose p for evenly spaced frame angles, derived in the chat; nothing run)
- theta_t = theta_0 + t Delta, r = Delta / 2 pi = a / K in lowest terms (K distinct angles, repeat every a turns).
  Harmonic m appears in the frames at the folded frequency ||m r||, and it lands on bin j / K exactly when
  m a = +-j (mod K).  All harmonics on one bin are one sinusoid over the frames; p >= floor(K / 2) removes every bin.
- Removing bin j gains about T |A_j|^2 (a line) and costs about 2 S_obj(j / K) of the object motion (a continuous
  spectrum), or a share that grows with T if the motion is periodic at that bin.
- a = 1 (whole frames per turn): p = floor(K / 2), and the slowest notch is the rotation frequency.  a > 1: the slowest
  bin, f_rot / a, holds harmonic m*(1) with m a = +-1 (mod K) (stride 27: 5, then 6 on bin 2), so choose bins, not
  1 to p.  Prefer whole frames per turn; keep T >> K; |A_j| can be estimated from the static-region energy in the
  Gram matrices.  `sor_order` is one number, so a set of harmonics needs Charlie's view.

### 2026-12-02 (SOR at stride 27 without harmonics 5 and 6)
- score_harmonic_sets.py (Gautschi login node, 25 s; results/harmonic_sets.json, figures/ghost_<dataset>.png): SOR
  with harmonics 1-3, 1-4, 1-8, and 1-4 + 7, 8 ("skip56").  Folded frequencies at stride 27 (cycles per frame):
  1 0.1875, 2 0.375, 3 0.4375, 4 0.25, 5 0.0625, 6 0.125, 7 0.3125, 8 0.5.
- SimRack-1 stride 27 (slow rack), NRMSE (center) / angle error removed / damage / ghost (1e-3, empty-now pixels of
  the y-z slice): none 0.3326 / 0 / 0 / 0.75; 1-3 0.2641 / 65.2% / 0.7% / 1.14; 1-4 0.2448 / 84.5% / 1.2% / 1.28;
  1-8 0.2187 / 100% / 9.1% / 2.13; skip56 0.2352 / 88.9% / 1.5% / 1.32.  The ghost of SOR 1-8 is gone with skip56
  in the images (SimRack-1 and the measured scan, where it also doubled gear teeth).  The all-voxel NRMSE is still
  lowest at 1-8: harmonics 5 and 6 carry 11% of the angle error over the whole volume, the ghost is local.
- Oscillating bar at stride 27 (period 6 frames): skip56 damage 8.5% (1-8 8.9%, 1-4 1.0%): harmonics 7 and 8 fold
  to 0.3125 and 0.5, near the second and third harmonics of the bar motion (0.333, 0.5).  Rule: leave out the
  harmonics whose folded frequency lies where the motion has energy; slow motion -> leave out slow folded ones.
- Measured scan: temporal variance removed 1-3 73.2%, 1-4 78.6%, skip56 81.8%, 1-8 88.4%.

### 2026-12-02 (SOR motion test: rescored against the center-time truth; GIFs and figures)
- analyze.py scores against the truth at the center time (Ziyun's rule); rerun on the Gautschi login node (40 s; the
  preemptible job 19774095 waited on priority and was cancelled).  Old tables kept as results_window_truth.*.
- Motion kept, MBIR / DCT 6 / DCT true / SOR: periodic 29.6 / 3.8 / - / 0.0%; shuffled6 47.7 / 6.0 / - / 44.8%;
  oscillating stride 27 41.7 / 2.4 / 41.0 / 40.7% (p = 8).  NRMSE (center): shuffled6 0.3728 -> DCT 0.3664 (-1.7%) ->
  SOR 0.2636 (-29.3%); osc stride 27 0.3736 -> SOR p = 8 0.2534 (-32.2%); SimRack-1 stride 27 0.3326 -> 0.2187 (-34.2%).
- export_slices.py (Gautschi) wrote float16 y-z slices; make_figures.py (Mac) made gif_<dataset>.gif and
  fig_<dataset>.png in `Slides/2026/1202/Claude outputs/sor_motion/figures/`; all sent to Ziyun.
- New finding: SOR p = 8 at stride 27 leaves a ghost of the rack where it moves later (SimRack-1 and the measured scan);
  harmonics 5 and 6 fold to 0.0625 and 0.125 cycles per frame and take slow motion.  Damage SimRack-1 stride 27: p = 3
  0.7%, p = 6 8.9%, p = 8 9.1%.  SOR keeps the time-mean MBIR error (static voxel 18-20e-3 vs truth 23e-3).

### 2026-12-02 (4D sparse-view test: SOR from all view angles)
- Ziyun asked to use all view angles of a frame instead of the center angle.  sor4d_sparse_demo.py now also builds P
  from c_t(m) = sum_j exp(i m phi_tj), m = 1 to 15 (all distinct columns at 30 angles per turn), centered, rank
  tolerance 1e-8 ("SOR all angles"); the figures have a sixth column.
- It removes 4 directions, center-angle SOR p = 3 removes 5: for 10 views 12 deg apart, C(m) = sin(60 m deg) / sin(6 m
  deg) is zero for every m divisible by 3, so harmonic 3 (and its aliases at 6 frame angles) holds no artifact of a
  linear reconstruction.  This explains why p = 2 and p = 3 gave the same result.
- Results equal to SOR p = 3 at every speed: static 0.5837-0.5838, moving region 0.3841 / 0.4012 / 0.4171, motion kept
  88.4 / 75.7 / 60.0% (x1 / x3 / x6).  With view sets that are turned copies of one set and repeat, the center angle
  loses nothing.  The two differ only when view sets do not repeat or are not turned copies (proposed next).

### 2026-12-02 (4D sparse-view test: truth at the frame center time)
- Ziyun: "the truth should not be blurry".  sor4d_sparse_demo.py now uses the phantom at the center time of each
  frame (sharp disk) as the truth; the window-mean numbers of the previous entry are replaced.  Figures overwritten.
- Relative L2 error static / moving region, motion kept (frames 2-44):
  x1: frame FDK 1.053 / 0.681, 89.4%; SOR p = 3 0.584 / 0.384, 88.4%; one-turn 0.577 / 0.373, 77.0%; all-views 0.576 / 0.426.
  x3: frame FDK 1.053 / 0.693, 77.9%; SOR 0.584 / 0.401, 75.6%; one-turn 0.577 / 0.401, 44.4%; all-views 0.576 / 0.429.
  x6: frame FDK 1.053 / 0.703, 60.0%; SOR 0.584 / 0.417, 60.0%; one-turn 0.577 / 0.429, 17.7%; all-views 0.575 / 0.431.
- Reading: SOR keeps what the frame FDK holds at every speed; the moving-region error of the one-turn FDK ties SOR at
  x3 and is 2.8% higher at x6; it keeps 77 -> 44 -> 18% of the motion.  Motion kept falls for every method with speed,
  because a 120 deg frame spans 3.3 to 20 voxels of travel.
- Open: the SOR motion test (exp 1, 2) led with the window-mean truth; its motion kept against the center truth needs
  a rerun of analyze.py (asked Ziyun).

### 2026-12-02 (4D sparse-view test on the Mac: disk speed x1, x3, x6)
- Ziyun noted that the one-turn FDK had a lower error than SOR and asked for faster motion.  sor4d_sparse_demo.py now
  takes --speed (the disk moves back and forth between columns 88 and 168 at 10 x speed voxels per turn) and uses the
  mean of the phantom over the views of a frame as its truth (the first run used the disk at the frame's mean
  position; the x1 numbers below replace it).  Figures sor4d_sparse_demo_speed{1,3,6}.png.
- Relative L2 error static / moving region, motion kept (frames 2-44):
  x1 (3.3 voxels per frame): frame FDK 1.053 / 0.687, 93.3%; SOR p = 3 0.584 / 0.387, 92.3%; one-turn 0.577 /
  0.374, 81.3%; all-views 0.576 / 0.425, 0%.
  x3 (10 per frame): SOR 0.584 / 0.396, 91.0%; one-turn 0.577 / 0.390, 56.2%; all-views 0.576 / 0.417, 0%.
  x6 (20 per frame): SOR 0.584 / 0.4035, 93.4%; one-turn 0.577 / 0.4042, 32.5%; all-views 0.576 / 0.406, 0%.
- Reading: the L2 errors of SOR, one-turn and all-views FDK sit at the same 30-angle sparse-view floor at every speed
  (one-turn 1.2% lower in the static region); the moving-region error barely sees the motion (all-views FDK, with no
  motion, scores 0.41-0.43), and one-turn reaches SOR only at x6.  Motion kept separates them: SOR keeps 91-93% (as the
  frame FDK) at every speed, one-turn 81 -> 56 -> 33%.

### 2026-12-02 (SOR along the z-slices of one sparse scan: the fit takes the object, not the streaks)
- Ziyun asked to try their first idea: one sparse scan, each z-slice as a column, SOR along the slices.  Mac test
  `fdk_partial_sum/sor_slice_columns.py`, figure `slice_columns/slice_columns_views30.png`, 7 s: cone beam, 30 views
  over 360 deg, FDK on 256 x 256 x 30, slice k given the angle of view k (12 k deg).
- Share of the change along z that the fit takes, phantom / error, and the error of X P against the phantom (FDK
  alone 0.563): p = 1 24% / 9%, 0.671; p = 2 38% / 21%, 0.709; p = 3 46% / 30%, 0.730; p = 6 66% / 54%, 0.772; p = 14
  100% / 100%, 0.826.  SVD of the centered slices: the first r components hold phantom / error 20% / 4% (r = 1),
  38% / 10% (r = 3), 58% / 17% (r = 10).  The fitted part looks like the phantom (ventricles, rim).
- Reading: the slices share one view set, so the streaks follow the object of each slice and no sensor variable changes
  along z.  Any filter along z takes the object first and makes the error worse.  In parallel beam X P would equal the
  FBP of G P (one linear operator per slice; reasoning, not tested); in this thin cone beam grid the rays cross about
  10 slices, and the difference was 17-29%.

### 2026-12-02 (4D sparse-view test on the Mac: SOR gives the static part the views of the whole scan)
- `Slides/2026/1202/Claude outputs/sor4d_sparse_demo/` (sor4d_sparse_demo.py, figure), FDK only, 20 s on MPS.
  Shepp-Logan 256 x 256 x 16 plus a disk (radius 10, +0.2) moving 80 voxels along one axis over 8 turns; 30 views per
  turn that repeat every turn; frames of 10 views (120 deg), a new frame every 5 views (6 frame angles), 47 frames.
  Truth = mean of the phantom over the views of the frame.  Scored on frames 2-44 (those with a one-turn FDK).
- Relative L2 error static / moving, motion kept: frame FDK 1.053 / 0.681, 89.4%; SOR p = 1 0.792 / 0.531, 88.6%;
  SOR p = 2 and 3 0.584 / 0.384, 88.4%; one-turn FDK 0.577 / 0.373, 77.0%; all-views FDK 0.576 / 0.426, 0%.
- Reading: SOR lowers the static error by 45% to within 1.4% of the all-views FDK (the 30-angle floor) and keeps the
  motion; pooling a turn reaches the floor but loses a quarter of the motion.  p = 2 and 3 are equal: harmonic 3 holds
  almost no artifact here (odd harmonic).  Streaks from the moving disk stay (not angle-locked).

### 2026-12-02 (Group FDKs as columns of a matrix: SOR cannot go below the FDK of all views)
- Ziyun proposed SOR on group reconstructions for sparse views: FDK of each group of views, each recon as one column
  of a matrix.  Tried on the Mac (`fdk_partial_sum/sor_sparse_groups.py`, figure `sor_groups/sor_groups_views30.png`,
  5 s): Shepp-Logan, 256 x 256 x 16, 30 views over 360 deg, 6 groups of 5 views (interleaved sets, or 60 deg arcs).
- Relative L2 error against the phantom (all voxels): full FDK 0.5665 (head 0.280); one group alone 1.58 (sets) and
  1.44 (arcs).  Columns (SOR with the group angle; for an interleaved set of n views the angle is n x its offset):
  p = 1 1.21 / 1.25, p = 2 0.82 / 0.87, p = 3 0.5665 = the full FDK to 1.3e-6 in every column.  Rows (remove the r
  leading left singular vectors of the deviations from the mean): sets no change (0.5665), arcs worse (0.577, head
  0.280 -> 0.316).
- Reading: for a static object the full-view sparse artifact is the same in every column, so no filter along the
  groups can remove it; SOR at best gives each group the FDK of all views.  SOR helps sparse views only in 4D, where
  the views cannot be pooled because the object moves.

### 2026-12-02 (FDK of parts of a scan add up to the full FDK, Shepp-Logan on the Mac)
- Ziyun asked to reproduce on the Mac that partial-angle FDKs add up to the full FDK.  Script and figure:
  `Slides/2026/1202/Claude outputs/fdk_partial_sum/` (fdk_partial_sum.py, fdk_partial_sum.png); mbirtorch on MPS,
  11 s.  Cone beam, magnification 2, 120 views over 360 deg, detector 48 x 96, grid 96 x 96 x 48, 3D Shepp-Logan.
- mbirtorch scales each view by pi / (views of the model), so the full FDK is sum_k (n_k / N) FDK_k: with 6 equal parts
  the mean of the 6 partial FDKs, and the plain sum is 6 x the full FDK.  Both splits (6 contiguous 60 deg arcs, 6
  interleaved sets of every 6th view) match the full FDK to 1.4e-6 of its maximum (relative L2 2.8e-6, float32).  One
  part alone has relative L2 error 1.02 (arc) and 0.49 (sparse set).
- Rerun at Ziyun's request: 60 views (views60/, grid 96) showed weak streaks, because the grid is small and the
  window was set by the rim.  Rerun on a 256 x 256 grid (detector 16 x 256) with the gray window 0 to 0.4 and an
  error panel (full FDK - phantom): grid256_views60/ (relative L2 error of the full FDK 0.337, streaks outside the
  ellipse) and grid256_views30/ (0.592, streaks inside too).  The mean of the 6 parts still equals the full FDK
  (largest difference 1.0e-6 of the maximum).  The script now takes --detector_rows, --detector_channels, --window_max.
- Link to SOR: for a static object, SOR with enough harmonics keeps the mean over frames; for FDK that mean is the
  FDK of the union of the views.  MBIR is not linear, so this does not hold exactly for per-frame MBIR.

### 2026-12-02 (SOR motion test, experiments 1 and 2: results)
- All jobs completed (simulations 1-5 min, MBIR 13-15 min on 2 H100, analysis 19 s).  README section "Results" and
  results/results.{md,json} in `Slides/2026/1202/Claude outputs/sor_motion/`; filtered slices (2.1 GB) on Gautschi.
- All-voxel NRMSE (window ground truth), none -> DCT 6 -> SOR; motion kept by the MBIR in the moving region:
  periodic arcs 0.3653 -> 0.2552 (-30.1%) -> 0.2415 (-33.9%), motion 72.5% -> 9.3% -> 0.0%;
  shuffled6 arcs 0.3631 -> 0.3540 (-2.5%) -> 0.2480 (-31.7%), motion 88.5% -> 11.3% -> 82.0%, angle error removed
  15% (DCT) and 100% (SOR);
  oscillating stride 27: none 0.3613, DCT 6 -0.1% (motion 6.5%), DCT 5.33 -13.3% (motion 84.9%, angle error 57%),
  SOR p = 8 -35.6% (motion 85.4% of 87.0%, angle error 100%);
  SimRack-1 stride 27: none 0.3311, DCT 6 -1.2%, DCT 5.33 -14.1%, SOR p = 3 -20.9%, p = 6 -31.9%, p = 8 -35.1%.
  Measured scan at stride 27: temporal variance removed DCT 6 4.0%, DCT 5.33 61.3%, SOR p = 8 88.4%; harmonic 1 is
  the largest (RMS 34.4e-4); needs a visual check (no ground truth).
- Every prediction from the frame angles alone held within a few points; SOR p = 3 at stride 27 removed 63-65% of the
  angle error against 69% predicted.  In the periodic arcs SOR removes all of the motion and the NRMSE still falls 34%,
  so the NRMSE alone hides the loss of motion; report motion kept with it.
- Open: the sparse-view 4D test (setting given to Ziyun, waiting for a go-ahead); MACE4D runs wait (Ziyun).

### 2026-12-02 (SOR motion test, experiments 1 and 2: scripts written, smoke passed, chain submitted)
- Scripts, README, and predictions: `Lilly/4DCT/Slides/2026/1202/Claude outputs/sor_motion/`; on Gautschi
  `~/PycharmProjects/scripts/2026/1202/sor_motion/`, output `~/Desktop/data/output/2026/1202/sor_motion/`, datasets
  `~/Desktop/data/sor/datasets/`.  mbirtorch is a git archive of the fork branch `sor` at fad23e3; the DCT filter is
  the prerelease e98075b `temporal_filter_matrix`, copied into analyze.py.  The oscillating bar is in the experiment's
  own oscillation.py (front end 4.79 mm + 3 mm sin(2 pi t / period)); dl4dct (archive 3f4e660) is unchanged.
- Experiment 1: SimRack-1-osc1.8s-arcs-periodic and -shuffled6 (period 6 frames).  Experiment 2: stride 27, 48 views
  (88 frames, 16 distinct centers): SimRack-1-osc2.025s-stride27, SimRack-1-stride27, Phantom_30s_Run1-stride27.
  Per-frame MBIR, then none, DCT 6, DCT 5.33 (stride 27), SOR p = 3, 6, 8, all scored from Gram matrices.
- Checked on the Mac with synthetic data (period-6 motion plus an angle-locked artifact): periodic SOR keeps 0% of the
  motion, shuffled6 SOR keeps 92.7% and removes 100% of the artifact, DCT 6 keeps 12.5%.
- Smoke 19764574 passed (6 min 11 s): all checks pass, the measured scan loads with offset -1.338453 mm, SimRack-1 at
  stride 27 matches the SimRack-1 ground truth exactly on frames 0 and 8, MBIR 19 to 24 s per frame.  Submitted on the
  preemptible QOS: simulations 19765213 (array 0-3), MBIR 19765214 (0-3, aftercorr) and 19765215 (task 4, measured
  scan), analysis 19765216.  MACE4D waits for the MBIR results (Ziyun).
- Sparse view, discussed in the chat, nothing run: SOR needs an axis along which the object stays the same and the
  view set changes.  Ziyun asked about a 3D test with 30 evenly spaced views over 360 degrees and 30 slices as columns.
  Answer: the z-slices of one scan share one view set, so no sensor variable changes along that axis and P has nothing
  to remove; 30 recons of one slice from rotated sets of 30 views give SOR = their mean = the FBP of all 900 views.
  Proposed instead: sparse views per frame in 4D (SimRack-1 every 2nd and 4th view, strides 24 and 27).

### 2026-12-02 (SOR experiments: stride above 24 checked; stride 27 proposed)
- Ziyun moved the stride-22 case of experiment 1 into experiment 2 (same frame cutting), and asked for a stride above
  24, such as 30.  Prediction as before (`predict_strides.py` in the session scratchpad), motion of period 6 frames.
- Stride 30 (4.8 fpr, 79 frames, 24 distinct angles): harmonic 4 of theta has period 6 frames exactly
  (4 x 75 deg = 300 deg per frame), so SOR p >= 4 removes 100% of the motion; p = 3 keeps it but removes only 69% of
  the angle error.  Stride 28 has the same trap at harmonic 6.  The trap is m x stride = +-24 (mod 144).
- Stride 27 (5.33 fpr, 88 frames, 16 distinct angles, motion period 2.025 s = 1.125 turns): no harmonic ever lands on
  the motion (27 m mod 144 is a multiple of 9, and 24 is not).  Motion removed / angle error removed: DCT 6 91 / 3.5,
  DCT 5.33 2.9 / 57, SOR p = 3 0.8 / 69, SOR p = 6 1.7 / 96, SOR p = 8 1.8 / 100.  With 16 distinct angles, p = 8
  spans every function of theta, so it removes every angle-locked artifact, as p = 3 does at 6 fpr.
  `construct_time_frame_models` with frames_per_rotation = 144 / 27 and frame_overlap_factor = 48 / 27.
- Proposed (waiting for Ziyun): stride 27 in place of 22 in experiment 2.

### 2026-12-02 (SOR experiments 1 and 2: designs checked from the frame angles; nothing submitted)
- Ziyun asked for two experiments.  (1) A simulation with motion of period 6 frames in 120 degree frames, DCT at
  period 6 against SOR; Ziyun hopes that DCT removes the true motion and SOR does not.  (2) The measured phantom cut
  with a frame stride that does not divide a turn, DCT against SOR.  Ziyun asked what settings are missing.
- Prediction from the frame angles alone (`predict.py` in the session scratchpad; the DCT matrix copied from
  prerelease `temporal_filter_matrix`, SOR as `gen_sor_filter_matrix`; angle error modeled with the 10-27 random-order
  harmonic RMS and random phases).  Percent of the motion of period 6 frames removed / percent of the angle error
  removed:
  stride 24 (6 fpr), motion period 1.8 s (one turn): DCT 6 88 / 89, SOR p = 3 100 / 100.
  shuffled6 arcs, motion 1.8 s: DCT 6 88 / 8.5, SOR p = 3 8.4 / 100.
  stride 22 (6.55 fpr, 107 frames, 72 distinct angles), motion 1.65 s: DCT 6 88 / 1.6, DCT 6.545 2.8 / 62,
  SOR p = 3 4.6 / 69, SOR p = 6 4.8 / 96.  Stride 23 (motion 1.725 s, 4% off the turn) leaves SOR removing 12-13%.
- So the design as asked (stride 24) gives the opposite of the hope: a motion that repeats every turn is a function
  of theta, and SOR removes all of it (proposition 4a).  The hope holds when the angles do not repeat every 6 frames:
  shuffled arcs (concept) or a stride of 22 views with motion of period 6 frames (a real continuous scan).
- `construct_time_frame_models(model, frames_per_rotation=144 / stride, frame_overlap_factor=48 / stride)` already
  gives strides 23 and 22 with 48 views per frame (checked on a parallel model with 2400 views at -2.5 deg), and
  MACE4DModel passes these floats through; the docstrings say int.  No new utility is needed.
  `temporal_filter_matrix` accepts a float period.
- Proposed (waiting for Ziyun): experiment 1 on SimRack-1 with the bar oscillating, 3 mm amplitude, in three
  schedules (stride 24 with period 1.8 s as the control, shuffled6 arcs with 1.8 s, stride 22 with 1.65 s); per-frame
  MBIR, then no filter, DCT 6, DCT at the true period, SOR p = 3 and 6.  Experiment 2: Phantom_30s_Run1 and the
  SimRack-1 scan cut with stride 22 (SimRack-1 gives the ground truth), per-frame MBIR and the same filters.
- Ziyun: everything in code and on Gautschi is in English (memory updated).

### 2026-12-02 (SOR: the theory stated as five propositions with proofs, in the chat; nothing run)
- Ziyun asked for the proofs behind SOR.  Given in the chat for the filter applied to frame reconstructions,
  X_hat = X P, with K the number of distinct frame angles and d = rank(H B):
  (1) d = min(2p, K - 1), so p >= floor(K / 2) spans every function of the K angles (a trigonometric polynomial of
  degree p has at most 2p zeros on the circle); it matches every rank on record (5, 11, 6, 16).
  (2) For an angle-locked artifact in span(1, B), P a = mean(a) 1: SOR removes the part that changes with the angle
  and keeps its time mean.
  (3) The change to the true object is exactly ||Q^T s||^2.  For an isotropic random motion it is d / (T - 1) on
  average; for angles linear in time it is a notch at the harmonics of the rotation, about 1/T cycles per frame wide.
  Check on the 10-27 records: d = 5 in both, periodic damage 0.5% against shuffled 4.5% (predicted 5.1%); random
  5.8% (6.1%); 199 frames 2.9% and 7.6% (3.0% and 8.1%).
  (4) Motion inside span(Q) cannot be told from the artifact by any method that sees only X and theta, so the
  assumption Greg asked for is necessary; among linear filters that remove all of span(Q), P alone has the least
  average damage (||I - F||_F^2 = d + ||(I - F) P||_F^2).
  (5) Parallel-beam FBP of a frame of width w: the artifact holds only even harmonics m = 2k, with amplitude
  |sin(k w)| / (pi k), so its energy above p falls like 1/p.  The 10-27 random-order harmonics agree only in part:
  m = 2 and 4 exceed m = 3 and 5, but m = 1 is large and m = 6 is not zero (cone beam or MBIR, not tested).  A frame
  with tapered angular weights should need a smaller p (hypothesis).
- Open, said in the chat: no proof for P inside the MACE4D loop (4DCT Theory Q3); the 09-28 linear-model check found
  no equilibrium at the current placement.  Placement itself is decided and was not reopened.

### 2026-12-02 (SOR: next research directions and experiment designs proposed; nothing run)
- Ziyun asked what to do next for SOR besides the paper that Charlie suggested.  Generalization stays inside 4D CT.
  The plan was given in the chat.  Nothing was run, and nothing was written outside this log.
- Gap: every validation so far has slow, one-way motion (the SimRack-1 bar, the measured phantom), so the main
  assumption (the object motion does not follow theta) has not been tested.  In a scan with steady rotation,
  theta_t = omega t, so cos(m theta_t) is a sinusoid at m times the rotation frequency f_rot.  SOR is then a notch
  filter on the object motion at m f_rot (folded by the frame rate), about 1/(T dt) wide (about +-6% of f_rot for
  99 frames).  The DCT filter has the same notches.  No filter can tell motion at m f_rot from an angle-locked
  artifact in such a scan.  The shuffled and random orders of 10-27 and 10-29 do not occur with steady rotation.
- Proposed experiments, in order: (1) effect of SOR on true motion: the curve predicted from theta alone, then
  SimRack-1 with the bar oscillating at f / f_rot = 0.5, 0.9, 0.97, 1.0, 1.03, 1.1, 1.5, 2.0, per-frame MBIR with no
  filter, DCT, and SOR p = 3, and MACE4D at 1.0 and 1.5; (2) frame stride that does not divide a turn: SimRack-1 and
  Phantom_30s_Run1 cut with a stride of 23 views (6.26 frames per rotation, 103 frames), per-frame MBIR, DCT at
  period 6, SOR p = 3 and 6; (3) geometry errors that depend on the angle: shift or turn each view of the clean
  SimRack-1 sinogram (constant offset, a shift of a sin(theta), detector turned in its plane), reconstruct with the
  nominal geometry, then SOR; (4) fewer views: every 2nd and every 4th view of SimRack-1; (5) a rule for p from the
  energy of each harmonic in the saved Gram matrices, on the Mac.  Tella_15cP as the second measured scan.
- Proposed, not confirmed: new simulated datasets go under sor/datasets on Gautschi, and the oscillating motion is
  written in the experiment's own script, so dl4dct does not change.

### 2026-12-02 (SOR: prerelease merged into `sor` again, pushed as fad23e3)
- Ziyun asked me to merge the new `prerelease` into `sor`.  `upstream/prerelease` had moved from dfd0c2b to e98075b
  (pull request #38, 2026-11-27, by Greg): three commits that change only `mbirtorch/triton_cone.py`,
  `triton_multiaxis.py`, and `triton_parallel.py` (the parallel forward kernel retuned for Triton 3.9, relaxed
  atomic adds).  No file is changed on both sides, and the merge had no conflict.
- Merge commit fad23e3 on local `sor`, "Merge remote-tracking branch 'upstream/prerelease' into sor".  `sor` is
  4 commits ahead of `origin/sor` (a315886) and 0 behind `prerelease`.
- Pushed on Ziyun's word (2026-12-02): `origin/sor` is fad23e3, so pull request 32 holds the merge.  I have not
  seen the CI result of fad23e3.  The blueprint pages still cite a315886 and `prerelease` at dfd0c2b; the code
  and the line numbers that they cite are unchanged by the merge.
- `sor` still differs from `prerelease` in the same five files (198 lines added, 154 removed).
- Checked: the merged files compile, `mbirtorch` imports, the three tests that run no reconstruction pass, and the
  docs build with `-W` passes.  Not run: the tests that run reconstructions.  The Triton kernels need a CUDA GPU,
  so nothing on the Mac runs the code that the merge brought in.
- Pull request 32 was unchanged until then: open, draft, head a315886, no comments (checked 2026-11-27).

### 2026-12-02 (Tella_15cP: the first turn is still, checked on the measured sinogram; per-frame IPMR submitted)
- Ziyun asked how we know views 0-143 are still.  turn_difference.py (login node, 10 min 45 s, 3.9 GB) compares view
  v with view v + 144 (same angle, one turn later).  RESULT: at the noise floor up to later view ~245, so views 0 to
  ~245 are still; ~3 x floor from view 246 (rows 100-240 and 560-700), ~12 x floor from view 290 (the spring end
  runs from row 330 to 590 by view 1220); back near the floor after ~1430.  Frames 0-8 fully still, small change in
  frames 9-10, the jump in frame 11.  `Slides/2026/1202/Claude outputs/still_check/`.
- Ziyun: to see what IPMR does, compare per-frame MBIR with per-frame IPMR.  per_frame_ipmr.py: frames 0-23, full res,
  48 views each, MBIR and 3D recon_plastic_metal (3 passes, 15 its, stop 0, seed 0, 10-17 code copy as the 3D run),
  each frame its own Otsu thresholds and theta.  Array job 19778007 (preemptible) failed at once: the 10-17 copy
  exports construct_time_frame_models only from mbirtorch.utilities.  Ziyun: use burst, and try one frame with
  beta = 0 (ridge regularization of the theta fit; default 0.002).  Resubmitted as burst job 19787006 (4 H100, one
  process each: frames 0-7, 8-15, 16-23, and frame 2 IPMR with beta = 0 in ipmr_beta0/; 45 min); it waited on
  MaxJobsPerAccount (one running burst job per account).  Ziyun: fewer frames with preemptible, and burst does not
  need 4 GPUs.  Preemptible 19787204 (1 H100, 20 min): frame 13 (the deck slide), frame 2, frame 2 with beta = 0.
  19787006 cancelled; burst 19787229 (2 H100, frames 0-12 and 13-23, skips frames done, 56 min).  Ziyun plans to
  replace deck slide 5 (4D MACE vs 4D MACE + IPMR, frame 13) with per-frame MBIR vs per-frame IPMR.
- 19787204 done (8 min 18 s).  Deck copy with slide 5 replaced (frame 13, per-frame MBIR over per-frame IPMR, labels
  3.0 in wide, Ziyun's arrows kept): `Slides/2026/1202/Claude outputs/per_frame_ipmr/Ziyun_26_1203_slide5_per_frame.pptx`
  (the deck had a lock file).  Per-frame IPMR of frame 13 fades the plastic walls and the rod and raises the air.
  Beta = 0 on frame 2: plastic within ~0.002 of beta = 0.002, but metal unstable (max 2.83 vs 0.53, MBIR 0.35;
  a thin bright line in the spring at z ~150).
- Burst 19787229 done (2 H100, 25 min): all 24 frames.  GIF `per_frame_ipmr/media/per_frame_mbir_ipmr_yz.gif` (deck
  style, 6 fps).  In moving frames per-frame IPMR fades the plastic and grays the air inside the housing.
  Code `~/PycharmProjects/scripts/2026/1202/per_frame_ipmr/`,
  output `~/Desktop/data/output/2026/1202/per_frame_ipmr/`.

### 2026-12-02 (3D MBIR vs 3D IPMR on the still first turn, figures)
- Ziyun asked for the still 360 deg MBIR vs IPMR (job 19710042, views 0-143, full res, IPMR 3 passes).  y-z x = 130
  and axial z = 200 with the difference, `Slides/2026/1202/Claude outputs/still3d_mbir_vs_ipmr/`.  IPMR fills the
  diagonal dark streaks out of the coil ring at z = 200, dims the coils, raises the air by up to ~0.005 and lowers the
  plastic walls (the 3D clamp at rays without metal, still open in 3D).  Per-frame MBIR vs per-frame IPMR was
  offered (24 full-res frames), not run.

### 2026-12-02 (4D BHC: full-res 4D metal mask in the 4D viewer)
- Ziyun asked to see the segmented 4D metal mask.  The runs do not save masks; make_mask4d.py segments the full-res
  base (`1201/bhc4d_fullres/base`) one frame at a time (summed histogram, same Otsu code; equal to
  segment_plastic_metal_4d on the ds2 base, every voxel), 1 min 11 s, 1.7 GB on a login node.  Thresholds plastic
  0.01095, metal 0.08539.  Metal voxels per frame: ~236k still (frames 0-9), 145k-190k moving (11-23).
- Output `~/Desktop/data/output/2026/1202/mask4d_fullres/` (labels.npy int8 0/1/2, recon_f16, metal_f16, thresholds.json);
  viewer serve_mask4d.sh on login03, port 8988, opened in the browser pane.  README and scripts
  `Slides/2026/1202/Claude outputs/mask4d_fullres/`.

### 2026-12-02 (Spring ghost in still frames of 4D MACE comes from the DCT filter)
- Ziyun saw the spring in still frames of the deck's 4D MACE GIF, where the spring goes later, and asked if the
  earlier 4D MACE did this too.  Compared frame 2, y-z at x = 130: per-frame MBIR, 10-06 4D MACE without and with
  the DCT filter (65 frames), 12-01 full-res control pass 1 (DCT, 24 frames).
- RESULT: the ghost coils (z 240-440) are in both DCT runs and in neither per-frame MBIR nor 4D MACE without the
  filter; the 65-frame October run shows them to z ~550.  Cause: the DCT dejitter filter acts on all frames at
  once, as the SOR p = 8 ghost.  Figures and README `Slides/2026/1202/Claude outputs/mace_dct_ghost/`.

### 2026-12-01 (Dark streaks between the coils come from the limited angle)
- Ziyun saw that 3D MBIR of one full turn has no dark streaks between the coils, while 120 deg frames do.  Test:
  3D MBIR (job 19716099) and FDK (19716741) at full resolution of 144 views / 360 deg, 48 views / 360 deg (every
  third view), and 48 views / 120 deg (views 48-95), same settings.  README and figures
  `Slides/2026/1201/Claude outputs/mbir3d_views/`.
- RESULT: the dark streaks appear only with 48 views / 120 deg, so they come from the limited angle, not from the
  number of views.  48 / 360 gives fine radial streaks instead.  At axial z = 200 the coil ring becomes a diamond
  (MBIR) or a lens (FDK) with 120 deg.  This is why IPMR cannot remove them.
- Dark sectors in the 360 deg axial slice at z = 150 lie only at z 100-165, below the holder plate face (z ~165);
  likely circular cone-beam incompleteness far from the central slice plus truncation (reading, not tested).  Use
  axial slices inside the plate (z = 200).
- The autoinjector (AI, `output/2026/0702/slides/recon_ai_*`) has the spring axis normal to the rotation axis, so rays
  run along the spring through many wires; Tella's spring axis is along the rotation axis, so a ray crosses one coil
  turn.  This explains strong metal artifacts in AI and weak ones in Tella with full angular coverage.
- Deck slide 6 replaced by bullets "IPMR in 4D MACE" (no 3D method), on Ziyun's 15:17 edit of the deck; the edited deck
  is saved in `deck_1203_ipmr/`.

### 2026-12-01 (4D IPMR slides added to Ziyun_26_1203.pptx)
- Ziyun asked for English slides in `Slides/2026/Ziyun_26_1203.pptx`: one experiment slide, one slide on extending
  IPMR from 3D to 4D MACE, then result slides with GIFs.  No numbers on the slides (no ground truth; numbers only
  for private reference).  Settings and motivation only; Ziyun's reading is that the extension has a limited effect.
  Everything at full resolution.  GIFs use whole y-z slices (no crop), one row per method, stacked.  The GIF
  comparison includes per-frame MBIR as a reference row, not called a baseline.
- Full-res runs submitted for the deck (preemptible): 60 deg MACE4D 19710041 (2 H100, 13 min 8 s), 3D MBIR and 3D
  IPMR of views 0-143 19710042 (3 min 51 s).  Per-frame MBIR reused from `output/2026/1006/tella_15cP/mbir`
  (same frames and grid, cross-correlation shift 0).
- Slides 11-16 appended after the 11-30 slides (experiment, extension, per-frame MBIR / 4D MACE / 4D MACE + IPMR
  GIF, 3D full turn 2 x 2, 120 vs 60 deg GIF, summary).  Validated with the pptx skill; GIFs need a look in
  PowerPoint (LibreOffice shows only the first frame).  Deck before: `Slides/2026/1201/Claude
  outputs/deck_1203_ipmr/Ziyun_26_1203_before_ipmr_slides.pptx`; README, scripts and media in the same folder.

### 2026-12-01 (Stripes in the air of moving frames: MACE4D in 60 degree frames)
- Ziyun asked what the vertical stripes in the y-z plane of moving frames are (frame 16: from the coils through the
  air to the edge of the field of view; frame 0 has none; BHC does not remove them).  My guess was motion of the
  coils within the views of one frame.  Ziyun asked to reconstruct the same times in 60 degree frames.
- Job 19707466 (preemptible, 1 H100, 9 min 45 s): base stage of bhc4d_run.py, ds2, 12 frames per rotation, overlap
  2, 49 frames (views 0-599), otherwise as the 120 degree base.  60 deg frame 2t + 1 matches 120 deg frame t.
  Code `~/PycharmProjects/scripts/2026/1201/mace60/`, output `~/Desktop/data/output/2026/1201/mace60/`, README,
  scripts and figures `Slides/2026/1201/Claude outputs/mace60/`.
- RESULT: 60 degree frames do not reduce the stripes.  Air RMS (true value 0, 1e-3): still 1.28 (120) vs 1.91 (60),
  moving 4.09 vs 4.19, frame 16 / 33 3.29 vs 3.63; both rise from about view 280, where the spring starts to move.
  Frame 33 shows the same stripes at z 140-190 as frame 16.  The motion-within-a-frame guess is not confirmed; more
  limited-angle error in 60 degree frames and the MACE4D time prior can hide a gain.

### 2026-12-01 (4D BHC: the slice that shows the gain best)
- Ziyun asked for the slice where BHC shows the clearest drop of artifacts against the control.  Data: the 11-30
  ds2 test, blend_theta vs control, passes 1 and 3 (full resolution still in the queue).  Searches on a Gautschi
  login node (scripts and README in `Slides/2026/1201/Claude outputs/bhc4d_best_slice/`).
- Streak index (z high-pass, 1-6 voxels from metal) falls most at frame 0, axial z 110 (-29% pass 1, -50% pass 3),
  but that slice does not look better: within the slice the holder plate std rises 6.77e-3 -> 7.67e-3 (+13%).
  A search by std within axial slices picks frames 12-20, z 93-124, but that drop is the blurred coil (plastic class)
  getting dimmer, not fewer artifacts.
- Chosen figure: frame 0, x 84 (z bands next to the coil: -20% pass 1, -38% pass 3), `frame0_x84_control_vs_bhc.png`.
  The visible change is small; BHC also lifts the holder plate beside the coil by about 2e-3 at all distances.

### 2026-12-01 (4D BHC at full resolution: submitted)
- Ziyun: test the data without downsampling on part of the frames.  Same design as the 11-30 test with
  --downsampling 1, frames 0-23, 2 GPUs per run, preemptible: base 19706381 (35 min limit), control 19706382 and
  blend_theta 19706383 (afterok base, 35 min), metrics 19706384 (afterok both, 20 min).  Code
  `~/PycharmProjects/scripts/2026/1201/bhc4d_fullres/`, output `~/Desktop/data/output/2026/1201/bhc4d_fullres/`, local
  README and scripts `Slides/2026/1201/Claude outputs/bhc4d_fullres/`.
- RESULT (all jobs about 7.5 min on 2 GPUs, metrics 3 min): blend_theta vs control at full resolution: streak
  index 1-3 voxels -10.5%, 3-6 voxels -16.1%, still frames -10.6%, moving frames -11.8%; metal mean -6.7%; plastic
  1-3 voxels -7.2%, 20+ voxels +0.1%.  About the same gain as at downsampling 2, so the count averaging before the
  log is not the main limit.  Figures fullres_yz.png and fullres_axial_z150.png in the local folder.

### 2026-12-01 (4D BHC: metal masks shown in the 4D viewer)
- Ziyun asked to see the interpolated metal masks in the 4D viewer.  make_mask_views.py (login node, 47 s) wrote
  three float16 volumes (93 display points = 4 per frame step, 1.14 GB each) to
  `~/Desktop/data/output/2026/1130/bhc4d_blend_theta/mask_views/`: base 4D image of the nearest frame, metal mask of
  the nearest frame, and the mask interpolated in time.  Served with serve_masks4d.sh on login04 (the login node
  allows 10 GB per user), tunnel on port 8988, opened in the browser pane at 1000 x 900.
- Seen in the t-z plane at x 65, y 40: coils at z 60-90 (peak 0.12-0.19) are metal in every frame; coils at z
  100-180 peak at 0.04 in frames 0-10 and 0.07-0.11 in frames 11-23, around the metal threshold 0.079, so they are
  metal in some frames only.  The interpolated mask shows gray ramps where neighboring frames disagree.
- Comparison viewer (Ziyun's request): serve_compare4d.sh on login04, port 8989, panels no BHC (control pass 1),
  BHC 1 pass (blend_theta pass 1), BHC 3 passes (blend_theta pass 3), window 0-0.05; opened at frame 16, z 54 in
  the browser pane and in Ziyun's browser.  The mask viewer still runs on port 8988.
- Ziyun: BHC does not look better.  Agreed: the gain is small and near the metal; the largest artifacts (holder rim,
  frame blur, blurred coils labeled plastic) are not beam hardening.  Ziyun asked if the bands between the coils are
  beam hardening.  4D frame 2 vs the October 3D full-turn reconstruction of the still part (still3d): the bands are
  in the 3D image too, so they come from the metal physics, not the 120 deg frames or motion.  Streak RMS 1-6 voxels:
  4D 0.0147 -> 0.0120 with BHC (-18%), 3D 0.0256 -> 0.0235 with 3D IPMR (-8%; 3D noisier, compare within pairs).
  BHC in 3D or 4D leaves most of the bands on this scan.  Figure seg_check/streaks_4d_vs_3d.png.

### 2026-11-30 (4D BHC: passes 2 and 3 submitted; segmentation check)
- Ziyun: run passes 2 and 3, and check the masks, because the recon shows a shadow, possibly a foam holder.
  Jobs (preemptible): blend_theta pass 2 19663174, pass 3 19663175, control pass 3 19663176, metrics 19663177 (pass 2)
  and 19663178 (pass 3).  The new root's control is now a folder with links to the October pass 1 and 2 and the
  new pass 3, so nothing is written into the October results.
- Segmentation check (seg_check.py and counts on the login node; README section and seg_check/ figures in
  `Slides/2026/1130/Claude outputs/bhc4d_blend_theta/`): (1) moving frames lose 31% of the metal voxels (30,790 ->
  21,220 per frame) to the plastic class (plastic above 0.05: 13,400 -> 20,800), so the metal sinogram misses about
  a third of the spring there; (2) a holder plate at slices 89-132 fills the field of view, is plastic inside the
  segmentation cylinder, and has a bright truncated rim outside it (7,570 voxels per frame above the metal
  threshold beyond radius 59.45, none labeled metal); (3) the bottom 10 slices hold a metal base (6,307 voxels per
  frame) that is in neither mask; (4) the faint haze around the object is below the air/plastic threshold.
- Passes result (all jobs completed; blend_theta vs control of the same iterations, streak index within 1-6 voxels):
  still frames -13.2% / -18.9% / -21.3% after passes 1 / 2 / 3; moving frames -11.8% / -7.5% / -11.5%; within 1-3
  voxels -12.5% / -11.9% / -15.7%; metal mean -8.1% / -10.6% / -13.8%; plastic within 3 voxels -3.4% / -2.4% /
  -6.2%; plastic 20+ voxels -0.2%.  Passes help still frames only; the metal mean keeps falling (no ground truth).
  Theory Q5 now recommends one pass by default (moving frames gain nothing) and a simulation with ground truth.

### 2026-11-30 (4D BHC: test result, interpolation with a theta per frame works)
- Jobs (preemptible, started within minutes although the 3 normal slots were full): smoke 19662472 passed
  (MACE4DModel.recon_plastic_metal on 6 frames ds4: shape, finite, pass logs, flags restored), blend_theta 19662473
  (5 min 21 s, correction 15.3 s), metrics 19662474.
- RESULT: one theta was the cause of the October blend loss.  Streak index within 1-6 voxels of metal, change from
  control, still / moving frames: blend (one theta) -9.8% / -2.4%; frame copies with theta per frame -12.1% / -11.1%;
  blend_theta -13.2% / -11.8%.  Within 1-3 voxels: -4.6%, -11.6%, -12.5%.  Plastic 20+ voxels within 0.2% of control;
  metal mean -8% (as frame copies; no ground truth).  The 24 thetas: plastic coefficient 0.96-1.27, p*m 1.93-3.84, m
  -0.26-0.05; why per-frame theta helps is not known.  One scan, one pass.
- Blueprint: Theory Q4 decided (interpolate the plastic), Q6 decided (the test); Q3 now recommends theta per frame,
  Q2 linear interpolation; Architecture Q2 recommends theta_per_frame default True if Q3 says so.  Open with Ziyun:
  Q2, Q3, Q5, Q1, Architecture Q1 and Q2, and whether to test Ziyun's idea "3 passes of 3D IPMR, then one MACE4D".
- Local copies: `Slides/2026/1130/Claude outputs/bhc4d_blend_theta/` (README with the table, metrics/, figures/, logs/).
- Correction (Ziyun): passes also help because each pass segments a reconstruction of a corrected sinogram.  The
  October pass 2 and 3 runs (frame copies, theta per frame; 1-3 voxels 151, 159, 152) still had the clamp at every ray
  (plastic -4%), so they do not test passes of the current design.  Theory Q5 now recommends running passes 2 and 3 of
  blend_theta with a control of the same iterations.  Preemptible got GPUs because burst allows one running job per
  account (yang1581's second burst job waits on MaxJobsPerAccount) and normal jobs count against gres/hp_gpu=3.

### 2026-11-30 (4D BHC: code rewritten to the 3D IPMR interface, Software Architecture page)
- Ziyun asked to keep the interface of 3D IPMR.  beam_hardening_4d.py (4dbhc, uncommitted) now has
  segment_plastic_metal_4d(recon_4d, num_metal, margins) -> (plastic_mask, metal_masks, plastic_scale, metal_scales)
  and correct_sino_plastic_metal_4d(mace_model, measured_sino, recon_4d, num_metal, order, alpha, beta, gamma,
  num_constraint_update_iter, margins, theta_per_frame=False) -> corrected sinogram; always metal rays only; the
  frame-copy method, the device and metal_rays_only arguments are gone.  mace4d.py gets
  MACE4DModel.recon_plastic_metal(sino, weights, num_BH_iterations=1, ..., max_iterations=10, init_recon=None,
  log_dir=None, seed=None, margins, theta_per_frame=False): pass 0 is MACE4D of sino, regularization pinned from
  sino and the flags restored at the end.
- Checks (scratch, fake linear projector): segmentation and theta_per_frame=False byte-identical to the October
  segment_frames and blend (metal rays only); theta_per_frame=True equals the October pieces mixed by hand; the
  method's control flow checked with recon and the correction stubbed.
- Blueprint: software-architecture.html (for review; 3D/4D name table, argument table, open Q1 export, Q2 default
  of theta_per_frame); theory.html code names and the mask size updated (bool masks: (1+K)/4 of the 4D image).
- Test folder updated: bhc4d_run.py arms blend and blend_theta on the new module, metrics with
  segment_plastic_metal_4d, smoke_recon_plastic_metal.py (RUN=smoke: 6 frames, ds4, 1 iteration per pass).
  Gautschi copy updated (md5 match).  Still not submitted.

### 2026-11-30 (4D BHC: test of interpolation with a theta per frame, set up, not submitted)
- Ziyun asked why the blueprint's questions were needed, since the idea is the October blend.  Answer: only one
  question is open.  Blend (one theta) lost its gain in moving frames (streaks within 1-6 voxels: still -10%,
  moving -2%; frame copies with theta per frame -12% and -11%), and the two arms differ in two factors.  Ziyun said
  yes to one test arm: interpolation with a theta per frame.
- Code: `correct_sino_plastic_metal_4d(method='blend', fit='frame')` in beam_hardening_4d.py (4dbhc, uncommitted).
  Each frame fits theta to its views of the blended sinograms; the corrections are mixed with the blend weights
  (blend_frames_to_views).  Synthetic check (scratch, fake linear projector): the three October paths are
  byte-identical to the October code; the new path equals a hand mix.
- Overhead (from the 3D IPMR timing logs): fit 0.5 s (phantom) and 2.2 s (board) per pass, correction 0.1 s, against
  40-43 s of projections and 355-780 s of MBIR; theta per frame about doubles the fit and correction work and lowers
  the fit's peak memory.
- Gautschi: code `~/PycharmProjects/scripts/2026/1130/bhc4d_blend_theta/`, output
  `~/Desktop/data/output/2026/1130/bhc4d_blend_theta/` (mbirtorch_4dbhc copy, links base, control, frame_theta, blend
  to the October results).  Local record: `Slides/2026/1130/Claude outputs/bhc4d_blend_theta/` (README, scripts).
  Job: RUN=blend_theta EXTRA="--pin_regularization --metal_rays_only", 15 min, then RUN=metrics
  ARMS="control frame_theta blend blend_theta".  Not submitted: the group cap (gres/hp_gpu=3) was full with 7
  normal jobs pending and the one burst slot taken; waiting for Ziyun's yes and choice of QOS.

### 2026-11-30 (4D BHC blueprint: Theory page for review)
- Ziyun's idea: IPMR in 4D.  Segment every frame, interpolate the plastic and metal masks in time to a 4D mask,
  correct the sinogram, then MACE4D.  Blueprint set (software kind of Greg's kit): `Lilly/4DCT/Blueprints/4d_bhc/`
  (index.html, theory.html for review, decisions.md with no entries).  Not published.  Opened in Safari (MathML).
- Linear interpolation of the frame material images, projected at each view, equals the same interpolation of the
  frame sinograms (projection is linear).  So no mask per view is ever formed, and this is method='blend' of
  beam_hardening_4d.py (October arm 2).  Binary masks interpolated and then thresholded give the nearest frame.
- Size: int8 labels of all frames are 1/4 of the float32 4D image (Tella ds2, 24 frames: 0.15 vs 0.59 GB).  Work:
  1 + K forward projections of the 4D image per pass.
- Theta across 3D IPMR passes, read from the timing study logs (IPMR_paper/timing/results/gautschi/*/timing.json,
  mbirjax 0.7.3, 3 passes, last qp_solve of each pass, normalized units): the plastic coefficient changed 0.1%
  (phantom), 0.2% (board), 4.4% (two_rods) from pass 2 to 3; the first-degree cross and metal coefficients changed
  4% to 54% in the same step (phantom p*m 3.73/2.90/2.32, m 1.55/2.62/3.34).  Hypothesis, not checked: part of this
  is the per-pass normalization by the sinogram max and the correlation of m, m^2, m^3, so the fitted curves change
  less than the coefficients.
- Found: the IPMR paper's correction uses gamma * median(G_p); mbirjax 0.7.3 and mbirtorch use gamma * mean(G_p).
- Open on the page, with recommendations: Q1 review (Charlie), Q2 interpolation or nearest frame (linear), Q3 one
  theta or one per frame (one), Q4 moving plastic (interpolate), Q5 passes (one), Q6 a one-factor-at-a-time test on
  the October setup before the Software Architecture page (yes, as a linked experiment blueprint).

### 2026-11-30 (4D catch-up after the IPMR revision: decisions, 4D BHC status, 120 vs 60 degree slide proposed)
- Ziyun: the 4D viewer is done, and the single-view sub-project is on hold (Status and goal.md updated).
- 4D BHC status re-read from the 10-19 write-up and sent to Ziyun with the figures.  Correction of my first answer
  today: the 4D haze is NOT open.  It was solved on 10-19 by metal_rays_only.  Still open: the same clamp in the 3D
  method (probably the 6% plastic drop of recon_plastic_metal; untested; changing beam_hardening.py needs Ziyun's
  approval), the -7% metal mean and -3.5% plastic next to the metal with no ground truth, option 1b not rerun with
  metal rays only, and full resolution with all 65 frames.  Ziyun wants to investigate more.
- Ziyun wants to show the 60 degree results to Charlie and Greg, maybe as a slide with GIFs of 120 and 60 degree
  frames.  Proposed: one slide, measured phantom Phantom_30s_Run1, MACE4D-SOR only, 120 degree frames (99 frames,
  SOR k = 1-3, 5 directions, slices in `Slides/2026/1020/Claude outputs/mace4d_theta/`) beside 60 degree frames
  (199 frames, SOR p = 6, 11 directions, slices in `Slides/2026/1027/Claude outputs/sor_random_angle/results/real60/`),
  y-z x = 130 above x-y z = 364, gray 0-0.03, one turn per second (6 and 12 fps), full-frame looping GIFs small
  enough for the deck.  Waiting for Ziyun's go-ahead.  The slide does not need the 90 GB on Delta.
- Built on Ziyun's go-ahead, as slides 3 and 4 of `Slides/2026/Ziyun_26_1203.pptx` (after the TO DO slide): slide 3
  "Experiment: 120° Frames vs. 60° Frames" (motivation, goal, data, method, two pie wedges); slide 4 "Experimental
  Results: 120° Frames vs. 60° Frames" with one GIF holding both settings as rows (120 degree frame t pairs with 60
  degree frame 2t + 1, which has the same center view; 198 GIF frames, one turn per second, 16.4 MB, 64 gray levels).
  One GIF instead of two keeps the rows in step and avoids the cross-flashing of 11-29.  No conclusion text on slide
  4; that is Ziyun's.  Deck 23.5 -> 39.4 MB, validate.py passes, LibreOffice render checked; not yet seen in
  PowerPoint.  Folder `Slides/2026/1203/Claude outputs/frame_width/` (README, scripts, GIF, the deck before the edit).

### 2026-11-30 (IPMR: Charlie's edits to the response letter proofread; nothing changed)
- Dropbox was not running on the Mac after the OS update, so the Overleaf folder was still at 11-27.  Claude started
  Dropbox; only revision-v1/response_letter.tex changed (11-30 11:18).  main.tex, supplementary.tex, ref.bib are as on
  11-27.  A scratch build of the letter is clean (7 pages).
- Charlie's edits: \markup no longer colors the responses red; new opening paragraph; R1 major 2 (m_k) rewritten with
  the units and a new last sentence; "robust to different segmentation algorithms" added to R1 major 5 and R3-1;
  R1 major 6 reworded.
- Slips in the new text: L76 "We have address" and an unclear "it"; L124 "metal's density in units of cm^-1" (cm^-1
  is the attenuation coefficient, as in the paper's footnote) and two "so"; L126 a second "However" with no contrast;
  L128 "found the projecting"; L165 "a new section Section IV-E ... that now gives".  L128's claim that projecting the
  metal-masked reconstruction improves the metal reconstruction is not in the paper.
- Still open from before: L113 "The NMAR-MBIR works" and "a section IV-F"; L262 "number of metal"; L255 "Table VII"
  for the 1.7-9.1 s (they are the Table S2 runs); L136 says nothing about the Fig. 4 ROI change.
- 11:32 sync: Ziyun fixed "it" -> "this", density -> attenuation, "found that projecting", "We have added", Table S2
  for the 1.7-9.1 s (checked in timing/results/timing_table.md: 3.5, 1.7, 5.2, 9.1 s are the four Table S2 runs; the
  Table VII runs saved only a total), and "number of metals".  Left then: L76 "We have address"; L113 "The" removed
  from the wrong sentence ("MBIR-BHC algorithm was close", "The NMAR-MBIR works") and "a section IV-F"; L165 "section
  Section IV-E"; L111 and L305 "Figs." split from "3-6" at a line break (no ~).  Letter builds clean, 7 pages; a rough
  word-list spelling check found nothing.  main.tex and supplementary.tex still as on 11-27.
- 11:54 sync: Ziyun fixed "addressed", the two articles on L113, "a new Section IV-E", and the double "so" and second
  "However" in R1 major 2.  The letter builds clean (7 pages) with no error left.  Cosmetic only: L113 "a section
  IV-F"; L111 and L305 "Figs." still split from "3-6" at a line break on pages 2 and 6.
- 12:19 sync, after a discussion of how Charlie writes responses (state the result in the letter, concede plainly,
  short self-contained sentences; R2/R3 responses that only pointed to sections got a result sentence): Ziyun added a
  summary paragraph to R2-1 (L248) and R3-3 (L310), "Generally, IPMR takes 1.8 to 2.7 times as long as standard MBIR"
  to R2-2 (L256), and the ~ and -- on L111 and L305.  Builds clean, 7 pages, no Unicode dash left.  Left then: L256
  sits after the Table S2 sentence, whose ratios are 2.2-3.4 (say "In Table VII"); L310 "comparable results" (to
  IPMR) and "times as long" (as IPMR) have no reference; L113 "Section IV-F that" -> ", which"; page 6 "Section" split
  from "IV-F".
- 12:37 package for the Lilly co-authors, checked from ~/Downloads (Overleaf downloads): IPMR.pdf (clean, 15 pages, no
  red text or rules; made with `\colorlet{red}{black}` after \usepackage{xcolor}, now commented out in main.tex),
  IPMR_diff.pdf (red-marked, same text and pages), Response_letter.pdf (7 pages, black, equals a build of the
  12:35 source), Supplementary_material.pdf (5 pages, equals a build of the 11-27 source, no missing panels).
  All pointers of the letter and the supplement match the PDFs (Tables I-VII, Figs. 1-13, IV-A to IV-F, S-I to S-IV,
  Tables S1-S2, Figs. S1-S9).  No ??, TODO or annotations.  Total size 21.6 MB.
- Both paper PDFs lack the IV-C sentence "All reconstructions for this quantitative evaluation use a 1495 x 1495 x
  1555 reconstruction grid ... 36.45 um", which the Dropbox main.tex of 12:35 still has.  So Overleaf was ahead of
  Dropbox at the download; Ziyun to confirm the deletion was meant.  The letter changes since 12:19: ~ ties, and the
  "Generally ... 1.8 to 2.7" sentence removed; L310 "comparable results" unchanged.
- Source audit for a possible LaTeX upload (Dropbox state 12:55, grid sentence of IV-C now removed in main.tex;
  nothing changed).  Internal comments: main.tex L589, L960-962 (script path, Gautschi jobs, "downsampling of 2
  with every 6th view (300 views)"), L1172-1173 (timing scripts and jobs), L134-139 (commented-out draft equation);
  supplementary.tex L39-41 and L52-54 (placeholder notes and the unused \todo macro); response_letter.tex L53-60
  ("HOW TO USE THIS FILE (Ziyun)") and L135 (commented-out plan).  ref.bib and seg_sim_table.tex are clean.  Figure
  PDFs carry only tool names in their metadata.  Not to upload: 14 unused figure files (round-one board panels in
  Figures/circuit_board_cad/axial and coronal, params_sensitivity/sensitivity_curves_plastic.pdf,
  segmentation/seg_paper_nrmse.pdf = the dropped segmentation sweep figure), Review/closest_methods.tex ("for
  Advisor Review ... generated with Claude's help"), Short-paper-summary.tex, backup/, original-submission-backup/,
  revision-v1/, and the build leftovers (three .fls files hold the Mac user path).  68 figure files are referenced.
- DO NOT RAISE AGAIN (Ziyun, 11-30): the Lilly collaborator who did the Volume Graphics analysis of Table V has left
  Lilly, so nobody can confirm how the ideal plastic volume or the master mask was obtained.  The Table V text and
  numbers are final.  Never suggest asking Lilly about it.  Ziyun had said this before; it was in no note.  It is
  also why Table V and Figs. 8 and 9 were not extended to NMAR-MBIR and MBIR-BHC: the analysis cannot be rerun.  Do
  not flag that as a gap.
- 13:15: Ziyun removed the internal comments from main.tex (13:11) and supplementary.tex (13:15, with the unused
  \todo macro).  Only dividers and neutral layout notes are left.  Scratch builds: 15 and 5 pages, no errors, same
  text.  response_letter.tex still has its internal comment blocks (matters only if the .tex is uploaded).
- Package emailed to Javad Eshraghi and John Toaquiza (cc Charlie, Greg), subject "IPMR paper revision", asking
  whether the revision needs CLEAR again.  Javad replied the same day: he submitted the paper to CLEAR and asked for
  an expedited review.  CLEAR normally takes about two weeks; the TCI deadline is 12-11.  WAITING on Lilly; ask TCI
  for an extension if CLEAR will not be done in time.
- Proofreading rule (Ziyun, 11-30): report errors only, give the full corrected sentence once, no style rewrites, and
  do not re-raise an item Ziyun has decided to keep.
- Ziyun decided not to mention the Fig. 4 ROI change in the letter (the larger ROI covers the streak triangle between
  the copper rods, 30 voxels from the center, which the old radius-25 ROI missed).  Do not raise again.
- Also on 11-29: the red rules of Algorithms 1 and 2 on page 4 come from the red paragraph of III-A that spans pages
  3-4 (the float package draws its rules outside the float's color reset).  A preamble redefinition of \fs@ruled with
  \normalcolor fixes it in a scratch build; Ziyun chose to leave main.tex as it is.

### 2026-11-29 (SOR deck: full-frame GIFs against cross-flashing, deck v5)
- Ziyun saw the two GIFs of "How a 4D CT Scan Works" (deck slide 2) flash each other's frames in PowerPoint.  The
  slide is in order (shape ids 5 and 8, separate GIF parts; identical in the original deck, v3 and v4).  Both GIFs
  hold one full frame and 71 transparent patch frames (disposal 1).  Likely cause: PowerPoint for Mac draws a patch
  over the wrong GIF's canvas.  Not confirmed (no PowerPoint here).
- New `sor_theory_slides/scripts/gif_full_frames.py`: re-encodes a GIF with every frame full and opaque (Pillow
  always writes patch frames, so it splices single-frame GIFs into one), and checks pixels and durations.
  `make_angle_gif.py` now uses it.
- v5 = Ziyun's saved v4 (21:18; jitter plot removed, GIF centered on slide 8) with three media parts replaced:
  image4.gif (volume), image5.gif (scan), image40.gif (sensor angle); pixel-identical, ffprobe reads them; all
  other parts byte-identical; deck 38.1 -> 41.4 MB.  Validated; not yet seen in PowerPoint.
- On Ziyun's word, slide 4's two GIFs (image35.gif, image36.gif) re-encoded the same way: v6 = v5 with those two
  parts replaced (pixel-identical; 0.51 -> 0.42 MB and 3.79 -> 3.53 MB; deck 41.0 MB).  `swap_full_frame_gifs.py`
  now takes the step (v5 or v6).  The single GIFs of slides 5, 7, 12 and 13 keep patch frames.  v5 and v6 are
  not yet seen in PowerPoint.

### 2026-11-29 (SOR: jitter plot colored by center angle, deck v4 for Charlie)
- Ziyun rearranged v3 (titles now say "4D PnP" on slides 6 and 7; the voxel plot moved from the model slide onto
  "Jitter Follows the Sensor Angle", deck slide 8, beside the GIF cropped to the circle and the list; new bullets)
  and asked for a clearer plot: each frame has a center angle, and this gives the periodic jitter.
- New plot `sor_theory_slides/sor_jitter_by_angle.png` (`make_jitter_angle_plot.py`): the same static voxel
  (z = 364, row 70, column 304, 4D MACE without dejitter) over four turns, frames 12 to 35, each frame colored by its
  center angle in the GIF's colors, alternate turns shaded, a "one turn" arrow; no harmonic fit.  Angles are taken
  along the direction of travel (stored angles negated): 58.75 ... 358.75 deg, within 1.25 deg of the GIF's values.
- `swap_jitter_plot.py` wrote `for_charlie/4DCT_slides_SOR_theory_v4.pptx` from Ziyun's saved v3 (v3 unchanged; a
  stale lock file of v3 from 11-25 is in the folder).  Same position and size, crop removed.  Validated and checked
  as a LibreOffice render; not yet seen in PowerPoint.
- Earlier the same day Ziyun asked whether the model slide is in the blueprint and whether Charlie will follow it.
  Answer: theta_t, p, the harmonics m = 1..p and the coefficients are in the blueprints; the additive object term
  s_v(t) and the per-voxel notation are not.  The gap: nothing states that the object motion does not follow
  theta_t (the cost the temporal filter blueprint names, and what Greg asked to state on 11-25).  Also flagged:
  slides 10, 11, 12 and 14 still say "4D MACE".  A v4 edit was offered; Ziyun rearranged the slides instead.

### 2026-11-27 (IPMR: four-member panel on the reviews against the revision; nothing changed)
Panel: Reviewer 1 round two, Reviewers 2 and 3 round two, an editor's checker (fresh builds: main 15 pages, supplement
5, letter 7), and a numbers auditor.  The items Ziyun already decided were excluded.  Dropbox state of 11-27 18:17.
- Clean: all 60 pointers of the letter; every cell of Tables IV, VII, S1, S2; the ratios 1.8-2.7, about 150, 55-86,
  2.4-3.3; 4.2e9; the simulation description against the code; no TODO, undefined reference, GDT or NMAR+MBIR left.
- Fig. 4 (checked by Claude): the ROI radius went from 25 to 35 voxels (plot_simulation_6_metal_zoomedin_v6.py, 11-03);
  the letter does not say so.  The FDK and MBIR volumes are those of round one.  ROI 25 with GT 0.0345: FDK 0.0345,
  MBIR 0.0331, IPMR 0.0324.  ROI 35: 0.0302, 0.0308, 0.0321.  IPMR is 6 to 7% below GT with both.
- Table V (checked): Lilly slide 8 gives V_ideal = "Master mask of Plastic volume ideal_not for calculation
  (manipulated)" 25216.795 - metal 519.571, and "recon-4 itself becomes moment of truth".  The metal-free reference is
  24585.863, "not a comparison baseline" (IPMR +0.45%, no constraints -0.13% against it).  The documents do not say
  which scan the master mask came from; main.tex L1086 says the no-metal scan.  To confirm with Lilly.
- R3-1: the three segmenters give masks within Dice 0.990-0.999 of Otsu (panel).  Letter L146 and L273 point to the
  end of II-B for wrong segmentation cases; that paragraph is only about several plastics.
- S-III (checked): no text interprets Fig. S9.  beta at pass 3: 0 -> 0.0987, 1e-5 0.206, 1e-4 0.349, 3e-4 0.153,
  1e-3 0.156, 2e-3 0.126, 5e-3 0.133 (MBIR 0.152).  Not monotone; cause unknown.  NSI Figs. 5-6 use beta 0 and the
  multi-metal simulation order 2 (also in the public repo), against Table II's 0.002 and 3.
- Baselines (checked): MBIR-BHC is order 2 on mbirtorch, 30 iterations in the simulations (still improving), 50 on the
  scans; the paper says none of it, and L838 now says "all methods" use MBIRJAX (an unmarked change).
- Figs. 12-13 and Table VII (checked): board 300 views, phantom 450 views, detector binning 2; not stated.  The
  left-wall stripes boxed in 12(d),(e) are also in 12(a),(b) and absent from the round-one figure.  In 13(f) the
  connector pins merge, as in round one.
- Fig. 6(g), RMS deviation from the metal-free profile (panel, not rechecked): IPMR 0.0026, NMAR-MBIR 0.0082,
  MBIR-BHC 0.0089, no constraints 0.0100, MBIR 0.0106, FDK 0.0203 /mm.
- Run time (checked): IV-F "1.8 to 2.7" against Table S2's 2.2-3.4; the letter's 1.7-9.1 s are the Table S2 runs, not
  Table VII; Table VII FDK 4.7 and 5.0 s are the warm-up calls (timed 1.48 and 1.57 s).
- Small: Table IV multi-metal rows are slice 128 only; letter R1-3 lacks the NRMSE/SSIM answer (panel: 91% of IPMR's
  squared error is in the first voxel layer at the metal); R1 minor 5 says "added" for a 512 -> 256 correction; the
  public simulation_spectrum.py has kvp=95.

### 2026-11-26 (IPMR: Charlie's R1C2 rewrite reviewed; full proofread of main, supplement, response letter)
- Charlie rewrote the R1C2 paragraphs on 11-25 (baseline: backup/main-v3.tex, 18:59). Section II-B keeps m_k as a
  physical path length (L_0 = p, L_k = m_k), with a footnote; Section III-A ("Estimation of Beam-hardening
  Parameters", NOT III-B) explains that Algorithm 2 projects the metal-masked recon, so m_k is unitless and only
  rescales the BH parameters. Ziyun applied the grammar fixes and a new R1C2 response.
- Proofread found: the R1C2 response cites Section III-B (should be III-A); abstract and Sec. I say all datasets
  are public, but IV-D uses nine proprietary Lilly datasets; Fig. 4 caption "roughly 50x slower" has no source
  (Table VII gives 55-86x); Summary says "as good or better than MBIR-BHC" although MBIR-BHC wins Table IV;
  Table VI SDD/SOD = 2.31, not 2.37; supplement S-II uses two baselines (0.4% vs Otsu, 0.7% vs true masks);
  "internal sinogram" (main L245) is no longer defined; letter R1C4 says 0.0004% is partly chance while the paper
  still claims three orders of magnitude. Nothing was edited by Claude.
- Ziyun declined (do not suggest again): adding the USB connector/solder classification to the paper (R1C5),
  an outer-loop sentence in the R1 minor 7 response, and moving the scatter discussion into the paper (R3C5).
- 19:26 sync: Ziyun fixed most grammar items, the III-A reference, 'internal sinogram' and the loss-fraction symbol,
  and renamed NMAR+MBIR to NMAR-MBIR. Still open then: Table IV/VII headers, letter R1C6 and the Fig. 6(g)
  legend still say NMAR+MBIR; 'Jin et al..' (letter L78); 'consists of plastic component' (main L1080); and the
  content items (public-data claim, 50x, 'as good or better', 2.37, 0.4%/0.7%, three orders of magnitude).
- Ziyun kept all six content items as they are (do not raise again): public-data claim with the nine Lilly sets,
  Fig. 4 '50x', 'as good or better' (meant visually), Table VI magnification 2.37 (calibrated value, differs from
  SDD/SOD by design), 'three orders of magnitude', and the 0.4%/0.7% baselines in supplement S-II.
- Fig. 6(g) legend now says NMAR-MBIR: label changed in Revision_codes/fig6_nsi_phantom_roi_profile.py and the
  script re-run into Revision_figures/fig6_nsi_phantom_roi_profile/ (previous outputs in
  fig6_nsi_phantom_roi_profile_backup_2026-11-26_NMAR+MBIR/). Only the legend text changed; the ROI panels differ
  only by PDF creation date.
- 19:43 sync: Ziyun switched Fig. 6(g) in main.tex to demo_cross_section_plot_line_styles.pdf (the new NMAR-MBIR
  version, uploaded to Overleaf; the A1-style demo_cross_section_plot.pdf was removed there) and fixed the typos and
  table headers. Left then: letter L152 (R1C6) still says NMAR+MBIR; Table VII header splits as NMAR / -MBIR.
- 2026-11-27: main.tex switched to IEEE journal style (Ziyun changed the class; Claude replaced the conference
  author blocks with names plus \thanks affiliation footnotes and dropped the unused 'lettersize' option).
  Builds clean at 15 pages (16 in conference style). Plan for TCI upload: clean (no red) main PDF as the
  'Formatted (Double Column) Main File', red-marked or latexdiff version as a supporting document,
  supplement, response letter, ORCIDs; due 2026-12-11.
- Decision (2026-11-27): keep the hand-marked red version (no latexdiff). Ziyun sends it, the supplement and the
  letter to the Lilly co-authors first, then builds the clean version and submits both to TCI.

### 2026-11-25 (Blueprints: Greg's review, placement of P decided, SOR filter in the 4DCT set)
- Greg answered Ziyun's email, which linked only the temporal filter set.  His specific comments are on the October
  SOR blueprints (648), which that set links to: the sentence "a function of theta alone, and it must be periodic"
  (Theory 1.3) needs its assumption stated; he agrees with the placement of P (he writes Q1, the page labels it Q2);
  he agrees with Q2 and Q3 of Software Architecture (keep the DCT through validation, the sor_ names); for Q4
  (apply P to the returned image) he wants examples both ways; he suggests a check for evenly spaced angles, to be
  discussed.  He has not answered the question of the pull request, which removes the DCT now.  A reply was drafted
  in the chat; I do not know whether Ziyun sent it.
- Ziyun: the placement of P is not an open question, because all combinations were tried before and the current
  one was agreed on.  Done: the SOR copy's Theory page has no open question, Q2 is a decision of 2026-11-25, and
  the placement study is gone from its Testing card; the temporal filter set no longer mentions a placement study.
- The 4DCT Theory page now describes the SOR filter: F = I - Q_B Q_B^T from the frame angles and p (`sor_order`),
  the assumption that two frames with the same sensor angle have the same artifact, and the three places of F.
  The set follows the branch `sor` at a315886 (decision Q2); `decisions.md` has two entries.  Open on that page:
  Q1 review, Q3 the fixed point, Q4 the symbols rho_Mann and p.
- Published: 4DCT version 3 (https://claude.ai/artifact/Td949iq4D9ZhLnQfsxCxd2), SOR copy version 2
  (https://claude.ai/artifact/GF7x5MCc174NFPFxSmZxkT), temporal filter version 9
  (https://claude.ai/artifact/6oTS5U8DMXmsULsPXESENM).
- State of the sets, as told to Ziyun: the 4DCT set is the main set (Theory current; the other pages not started);
  the temporal filter set is current for pull request 32 and is needed until the pull request is merged; the SOR
  copy has current theory, and its Software Architecture page describes the October design (SensorSubspace,
  `dejitter_method`, `sor_rank`) that was not built; the original 648 is superseded by the copy.

### 2026-11-25 (Blueprints: 4D CT reconstruction set created; math of the temporal filter set in MathML)
Ziyun asked me to read the math section of `writing_style_greg.md`, to create a 4DCT blueprint set like the SOR
blueprints (https://claude.ai/artifact/648swpno4LjUtjvxwcf8jS) that they can modify and track, and to update the
SOR and 4DCT blueprints.
- The math rules for HTML pages: equations and symbols in MathML, no MathJax or KaTeX, an equation with several
  parts as an `mtable` aligned at the equals sign, and the notation of `docs/source/theory.rst` of mbirtorch
  (y, x, A, Lambda, sigma_y, h, rho, b_{s,r}).
- The kit is now Greg's repository `repository/blueprints` (github gbuzzard/blueprints; `BASE.md`, `KINDS.md`,
  kinds software, experiment, paper).  It merges Charlie's starter kit v6.  I followed its software kind.
- New set: `Lilly/4DCT/Blueprints/4dct_reconstruction/` (`index.html`, `theory.html`, `decisions.md`), published
  as a private artifact, https://claude.ai/artifact/Td949iq4D9ZhLnQfsxCxd2.  Front page: Theory for review;
  Software Architecture, Hardware Mapping, User API, and Testing and Verification not started; linked sets are
  the temporal filter set and the SOR blueprints.  The Theory page describes `mace4d.py` and `mace.py` on
  `prerelease` at dfd0c2b: the frames, the data-fit agent (one proximal map per frame), the three qGGMRF prior
  agents (XY-t, YZ-t, XZ-t), the iteration (z = sum mu_k (2 v_k - w_k), w_k <- w_k + 2 rho_Mann (z - v_k),
  x_bar = sum mu_k v_k), the three places of the filter F, and the automatic parameters.  It has four open
  questions (review, which code, the fixed point, the symbol rho_Mann).  Only the Theory page is written; the
  kit writes one page at a time.
- Temporal filter set (https://claude.ai/artifact/6oTS5U8DMXmsULsPXESENM, version 8): the math of the Theory
  page is MathML, the symbols F, P, p, theta, N_t on the other two pages are inline MathML, and the front page
  links the 4DCT set.  The sentence that used x for one voxel now speaks of the rows of X, because x is the image
  in the mbirtorch notation.  The copy before the change is in the session scratchpad only.
- The SOR blueprints 648 were not changed.  They are owned outside Ziyun's organization, so I cannot publish to
  them.  Their math is plain HTML, not MathML.  Offered: an own copy with the math in MathML.
- Chrome on the Mac is version 105 and does not typeset MathML (it needs 109).  I checked the pages with headless
  Firefox 161.  Safari 18.6 typesets MathML too.
- Tools: `Claude_scripts/4Drecon/blueprints_tools/` (publish helper, the two one-time scripts, README).
- Later the same day, on Ziyun's yes: an own copy of the SOR blueprints with the math in MathML.  Folder
  `Lilly/4DCT/Blueprints/sensor_orthogonal_reconstruction/` (`index.html`, `theory.html`, `theory2.html`,
  `software-architecture.html`), published as a private artifact, https://claude.ai/artifact/GF7x5MCc174NFPFxSmZxkT.
  `blueprints_tools/copy_sor_blueprints_mathml.py` made it from the four pages read from artifact 648.  It
  converted 382 pieces of inline math (9, 191, 112, 70 on the four pages) and set the 11 displayed equations as
  aligned `mtable`s, with their equation numbers.  The text, the diagrams, and the pseudo-code are unchanged.
  The front page foot says that the set is a copy and that `decisions.md` of the original is not in it (it was
  not published).  Checked: no broken tags, no old sub or sup markup left outside the diagrams, and Firefox
  renders of Theory, Theory 2, and Software Architecture.  Two false matches were found and fixed (the d of
  `mace4d`).  The copy keeps the symbols of the original; h, H, L, and D mean other things in the mbirtorch
  docs (prior, denoiser) and were not renamed.
- The 4DCT front page now links the copy (version 2 of its artifact).  The temporal filter set still links the
  original 648 in two places.

### 2026-11-25 (IPMR: drive copy brought up to date, now Paper_Materials_2026-11-25; June copy compared)
- Ziyun chose to update the 11-11 drive copy in place, Overleaf included.  Every file new or changed on the Mac
  since 11-11 was copied with rsync (no --delete) into the folder of the README's mapping table; changed files
  replaced their 11-11 versions.  494 files, 11.4 GB, all byte-identical to the source afterwards; a second rsync pass finds nothing left.  New on the
  drive: 3_Revision_experiments/Revised_figures/Revision_data/ (axial_padding, board_x2_300, board_x2, board_crop,
  fig6) and 3_Revision_experiments/Table4_NRMSE_check/.  Folder renamed Paper_Materials_2026-11-11 ->
  Paper_Materials_2026-11-25; README.md rewritten for the current main.tex and supplementary.tex (13 figures; the
  board coronal figure is now Fig. 12 and the axial Fig. 13, while the panel folders keep the old numbers;
  sensitivity and segmentation figures moved to the supplement as S6 to S9).
- Every panel the paper and supplement include matches a Mac file: by MD5, or (multi-metal GT/FDK/MBIR/IPMR, all
  board x2_300 panels, 3 supplement board panels) by the same bytes except the matplotlib CreationDate.
  Fig. 5(a) FDK is still Figures/v2/demo/fdk.pdf; the revised script's fdk.pdf differs only by matplotlib version
  (3.9.2 vs 3.10.8) and looks the same.
- June copy (/Volumes/ziyun/IPMR_paper/{data_for_MAR_paper,Figures,Draft,pseudo_code}): holds nothing that the
  new copy lacks.  Its data_for_MAR_paper (20 files, 11 GB) is a subset of 2_Original_experiments/data_for_MAR_paper
  (36 files), all 20 byte-identical (cmp); the new copy adds mar_for_slides/ and simulation/six_rods_pet_rerun/.
  recon_demo_mbir.npy matches trivially (the 11-11 copy took it from the June copy).  Draft, pseudo_code and
  MBIRJAX_MAR_theory.pptx identical; Figures differs only in 5 files where June has the older version, plus .idea.
- On Ziyun's go-ahead, the June data_for_MAR_paper (11 GB) was moved to the drive Trash with Finder
  (/Volumes/ziyun/.Trashes/502/data_for_MAR_paper; restorable until the Trash is emptied, space freed only then).
  README, paths.md updated.
- Revision_figures/final/ (named in paths.md, 2026-11-23) does not exist on the Mac; not found anywhere.
- Three Fig. 6 PDFs of 11-11 remain in the drive's padded fig6 folder (now duplicates of the _unpadded ones), and
  revision-v1/response_letter.pdf of 11-11 remains (no longer in Overleaf).  Nothing was deleted.
- axial_padding/nsi_phantom/nmar_mbir.npy was iCloud-only on the Mac; the copy downloaded it.

### 2026-11-24 (SOR: the sensor angle diagram as a GIF, deck v3 for Charlie)
- Ziyun asked for the diagram of "Jitter Follows the Sensor Angle" as a GIF.  Ziyun had saved v2 in PowerPoint at
  15:43 (the model slide's equation shape was touched: a space added, fallback redrawn), so v3 is made from that
  saved v2: `for_charlie/4DCT_slides_SOR_theory_v3.pptx`; v2 is unchanged.
- `gifs/sensor_angle.gif` (`make_angle_gif.py`; 76 frames, 9.7 s per loop, 0.12 MB, loops forever, pure white
  background): the sensor turns once and leaves a trail of views; each complete 120 deg window adds its arc, center
  dot, an arrow to theta_t, and its list row; after the turn the brace, arrow and "SOR filter" box appear and hold
  3 s.  `add_angle_gif.py` swaps it in for the native-shape diagram; title and bullets stay.
- Pillow maps colors to a given palette at reduced precision, so white landed on a near-white entry (an off-white
  box on the slide); the script now maps each frame to its exact nearest palette entry.
- Not yet seen in PowerPoint; LibreOffice shows only the first GIF frame.

### 2026-11-24 (SOR: slide "Jitter Follows the Sensor Angle", deck v2 for Charlie)
- Ziyun saved `for_charlie/4DCT_slides_SOR_theory.pptx` with "Why 4D CT?" deleted (plus the scan caption on slide 2
  and the "Neighboring windows share part of their views." line removed), and asked to show what theta is and to
  connect the jitter to theta, that is, to the sensor.  PowerPoint kept the native equations, so the OMML is valid.
- New file `for_charlie/4DCT_slides_SOR_theory_v2.pptx` (14 slides; the saved deck is unchanged).  New deck slide 8,
  "Jitter Follows the Sensor Angle", after "4D MACE on a Real Scan".  A native-shape diagram in the frames, colors and
  angles of "From Views to 4D Frames": a circle with the views of frame 2 as dots, its 120 deg window and an arrow to
  its center angle theta_2; a list with one angle per frame (theta_1 = 60 deg, theta_2 = 120 deg, ...); a brace and
  an arrow into a red "SOR filter" box.  Bullets: each frame t has one sensor angle theta_t, the center angle of its
  views; frames with the same theta_t have the same jitter, so the jitter follows the sensor; the SOR filter is built
  from these angles alone.  The model slide dropped its own definition of theta_t; the shapes below its equation
  moved up 0.4 in.
- Ziyun dropped a first version's plot of the static voxel against theta_t: the voxel plot on the model slide has the
  same purpose.  Ziyun asked for a more detailed diagram that stresses "center angle, one angle per frame" and that
  this angle is what the SOR filter uses.
- Checked as a LibreOffice render (fallback text) and with validate.py; not yet seen in PowerPoint.
- Script `sor_theory_slides/scripts/add_theta_slide.py` (reads the saved deck, writes v2).

### 2026-11-24 (SOR: two theory slides added to the deck for Charlie)
- Ziyun asked for extra SOR theory in `Slides/2026/for_charlie/4DCT_slides.pptx` (the FuSe2 deck, 12 slides, no
  speaker notes), in the style of the math slides of `FuSe2_workshop/reference.pptx`: a bullet, a centered equation,
  a "where" list, and no complicated figures.  A first design of three slides with a four-panel figure was dropped.
- New deck `Slides/2026/for_charlie/4DCT_slides_SOR_theory.pptx` (14 slides); the input deck is unchanged.  Deck
  slide 10, "SOR: A Model of the Sensor Artifacts": x_v(t) = s_v(t) + sum over m = 1..p of a_{v,m} cos m theta_t +
  b_{v,m} sin m theta_t, with one plot of a static voxel and its fit.  Deck slide 11, "SOR: Remove the Least-Squares
  Fit": C* = argmin ||X - C B_c^T||_F^2, X~ = X - C* B_c^T = X P, P = I - Q_B Q_B^T; P needs only theta and p; in
  4D MACE, P acts on the output of the data-fitting model and the input of each denoiser.  Slide 9's bridge line is
  now "Next: how SOR works"; "Next: results on a real scan" moved to slide 11.
- The plot: Phantom_30s_Run1, 4D MACE without dejitter (`1020/.../real_nofilter.npz`), slice z = 364, row 70,
  column 304 (top edge of a static block).  Harmonics 1 to 3 of theta give 5 directions and hold 97.7% of the
  voxel's change over all 99 frames (98.6% over frames 12 to 85).
- The equations are native OMML (Cambria Math) with a plain text fallback.  LibreOffice shows the fallback, so the
  native equations have not been seen in PowerPoint.  The file passes the pptx skill's validate.py against the input.
- LibreOffice was gone from /Applications (Ziyun removed it, not knowing I had installed it); reinstalled on Ziyun's
  word with `brew reinstall --cask libreoffice`.
- Scripts, plot and README: `Slides/2026/1124/Claude outputs/sor_theory_slides/`.

### 2026-11-23 (SOR: pull request 32 is green at a315886; blueprint matches the branch)
- The draft pull request is https://github.com/cabouman/mbirtorch/pull/32, "SOR - Sensor Orthogonal
  Reconstruction", from `ZiyunLiiii:sor` into `prerelease`.  Its head is a315886, with 8 commits and 5 changed
  files.  GitHub reports it mergeable with no conflict, and it has no comments or review comments.
- CI on a315886 (run of 2026-11-18): `docs` success, `test (3.11)` success, `versions` success, `floor` skipped
  (it is skipped for `prerelease`).  Read from GitHub's public API without a login; `gh` is not installed.
- The published blueprint (version 7) cites a315886 and `prerelease` at dfd0c2b.  Every cited line number, name
  and value was checked against both branches and holds.  The published pages equal the local files.
- The fork has nothing to commit or push: `sor` equals `origin/sor`, no tracked changes, no stash.
  `upstream/prerelease` has not moved since 11-18.

### 2026-11-23 (IPMR revision: why main.tex went from 16 to 15 pages)
Local build (TeX Live 2023) of the Dropbox state of 14:06: 15 pages, page 15 all references, about 4 lines free in
its right column.  This morning's main.tex (rebuilt from the session transcript) gives 16 pages, about a quarter
column of references on page 16.  Of Ziyun's 27 edits today, only the merge of the two sentences at L96-97 (Jin et
al. / 2D beam-hardening function) matters: alone it gives 15 pages, and without it all the other edits still give 16.
It moves Eqs. (15)-(16) from page 5 to 4 and Table III from page 10 to 9.  The margin is about 4 reference lines.

### 2026-11-20 evening (IPMR revision: full read of main.tex, supplement and letter for errors; nothing changed)
Dropbox state of 11-20 15:21.  Scratch build: no undefined refs; main 16 pages, supplement 5, letter 7.
- Table IV: every cell reproduced from the saved volumes (scratchpad check_table4.py), but the rows use different
  metrics: single-metal = whole 3D volume (Figures/v2_code/simulation_2_metal.py), multi-metal = slice 128 only
  (simulation_6_metal.py).  Multi-metal in 3D: FDK 1.2412/0.9551, MBIR 1.1459/0.9700, NMAR+MBIR 1.0754/0.9709,
  MBIR-BHC(30) 0.8323/0.9795, IPMR 0.9116/0.9752; ranking unchanged.  The paper does not say which.
- Fig. 4 caption "MBIR-BHC roughly 50 times slower": not measured on the simulation (BHC 30 it. ~14 min on A100 vs
  IPMR 108 s on H100); Table VII gives 55-86x on the scans.
- Table II vs runs: NSI phantom volume beta 0 (file name), multi-metal sim order 2 (settings.json).  IV-D says Table II
  is "essentially optimal" on the single-metal phantom, but the sweep's beta 0 gave 0.099 vs 0.126 (left out of S-III).
- Table VI: SOD 173.38 / SDD 400 (nominal, .nsipro) gives mag 2.31 and 55.05 um; 2.37 and 53.48 um come from the
  calibrated geometry (source 166.24 mm, detector 228.25 mm, SDD 394.5 mm).  Also in the original submission.
- Letter gaps: R1-3 no answer to NRMSE>1 vs SSIM; R1-4 no answer on thresholds/registration (paper has it) and
  "partly chance" vs paper's "three orders of magnitude"; R1-6 asked a per-step breakdown (timing/results/
  timing_table.md has it, Table S2 does not; R2-2's 1.7-9.1 s is only in the letter); R1 minor 7 cropping sentence
  still in IV-C; R3-5 scatter discussion kept out of the paper; R3-4 "not shown in the paper"; R3-1 no controlled
  boundary offset or volume error.  II-A "K materials" but sum k=0..K.  1.8-2.7x vs Table S2's 2.2-3.4x.

### 2026-11-20/21 (IPMR revision: cause of the MBIR line artifacts in Fig. 5, axial padding, padded Fig. 5 panels b-f)
Greg suggested reconstructing a larger volume with mbirtorch and cropping it back to the paper's grid.  Findings:
- Feature: `axial_pad_fraction` of `ConeBeamModel` (mbirtorch, every branch since 2026-09; mbirjax since v0.7.1,
  not in 0.6.15, the version of the paper volumes).  The parameter is read only by `auto_set_recon_geometry`, so
  call that method after `set_params`.  A float pads both ends; a (top, bottom) pair pads each end, top = low slice
  indices.  1 pads out to the farthest point that any measured ray reaches inside the support radius.  The lateral
  equivalent is `resize_recon_fov(s, s)`.
- NSI phantom geometry (the paper grid, mbirtorch on the Mac, geometry only): pad 0 gives 748 x 748 x 804 and
  recon_slice_offset 4.3231, the paper grid exactly.  Bottom pad (0, 1) gives 879 slices (+75 at the high indices,
  +9.3% voxels), offset 7.0568, and slices 0-803 are the paper grid.  Pad 1.0 at both ends gives 935 (+56 top).
- Where the artifacts sit (Fig. 5 shows `rot90(vol, -1, (1, 2))[374]`, so the image row is the slice index): the V
  lines are in slices ~750-803, below the bottom of the phantom (~slice 745), and peak between the boundary of the
  region that every view measures and the last slice.  Axial slices 760-803 show a bright cone-shaped shell that
  narrows to the last slice.  They are in MBIR, NMAR+MBIR, MBIR-BHC, IPMR iter 0 and iter 15 and the no-metal MBIR
  scan alike, and not in FDK.  The top end (object ends inside the volume) is clean.  FDK shows a small object on
  the rotation axis in the last slices, possibly the top of the mount.
- Hypothesis (not tested): material below the volume, seen by the bottom detector rows, is not in the forward model,
  so MBIR puts mass in the partly measured end slices.  This is a reconstruction-geometry effect, not beam hardening
  or the IPMR loop.  The letter (R1 minor 7) says the artifacts are "not related to specific geometry", and IV-C says
  "slightly adjusting the reconstruction position" removes them; both need rewording.
  Ziyun: "not related to specific geometry" was meant as "not a problem special to cone beam".  My reply: the
  general cause (unmodeled material outside the volume) is not special to cone beam, but this axial-end form needs
  the cone angle (in parallel beam, row k sees only slice k), so the sentence still reads as an answer of "no" to
  the reviewer's geometry question.
- Proposed (waiting for Ziyun): one controlled MBIR run with the bottom pad, against the paper MBIR, then pad and
  crop the other MBIR-based panels.  Caveat: Table V and the VG renderings (Lilly) use the unpadded volumes.
  Diagnostic images in the session scratchpad only (bottom.png, axial.png).
- Ziyun's plan: reconstruct 10% more slices at the top and the bottom, crop back to the paper grid, and if it works
  regenerate Fig. 5 panels b-f.  Test on plain MBIR first.  Job 19006550 (Gautschi, 1 H100, 45 min limit, burst QOS; 19005989 on normal sat in AssocGrpGRES and was
  cancelled, see gautschi/job_times.md), code
  ~/PycharmProjects/scripts/2026/1120/mbir_axial_pad/ (run_mbir_pad.py, compare_mbir_pad.py, submit_mbir_pad.sbatch),
  output ~/Desktop/data/output/2026/1120/mbir_axial_pad/.  mbirjax 0.6.15 (~/venvs/nmar), recipe of the paper MBIR
  (scripts/2026/0219/gen_result_mbir_fdk_mar.py with every 4th view).  Control = paper grid 748 x 748 x 804; padded =
  748 x 748 x 964 (80 slices each end, same offset and voxel size, checked on the login node), crop [80:884].
  SSH from the Mac works with the key: `ssh -o BatchMode=yes li5273@gautschi.rcac.purdue.edu` (no `gautschi` alias).
- Result of job 19006550 (COMPLETED in 8 min 18 s on h002; load 17 s, MBIR control 200 s, MBIR padded 220 s, FDK 8 s):
  the padding works.  At the Fig. 5 window (0-0.08) the padded crop looks like the paper panel without the lines.
  Beside the phantom in slices 750-803 (inside the Fig. 5 crop, row 374): max 0.0130 -> 0.0063, p99 0.0115 -> 0.0050,
  mean 0.00129 -> 0.00071 (control -> padded crop).  A faint X stays below about 0.006, visible only at a 10x narrower
  window; it crosses at the axis at the original last slice, where every bottom edge ray passes.  The phantom is
  unchanged: padded crop vs control 0.36% relative RMS over the object (slices 0-744, > 0.0104); per-slice RMS
  difference 1e-5 to 1e-4 in slices 0-600 (a bump at the metal slices, MBIR stopping differences), rising to 5e-4 in
  700-744; Fig. 6 ROI mean 0.047419 vs 0.047411.  The control rerun is 0.70% relative RMS from the paper volume (same
  recipe, not bit-exact).  In the added slices the padded MBIR puts a bright patch (max 0.048, slice 944) at the lower
  edge of the field of view where the padded FDK also shows faint material: something real lies below the paper grid,
  which supports the out-of-volume hypothesis.  80 slices exceed the farthest-ray reach at both ends (56 top, 75 bottom).
  Results, figures (compare.png, zoom.png, added.png) and code: IPMR_paper/Revision_figures/axial_padding_test/.
  Volumes on Gautschi: mbir_control.npy, mbir_padded_full.npy (964 slices), mbir_padded_crop.npy (the new panel b),
  fdk_padded_full.npy.  Next (waiting for Ziyun): pad and crop c-f (NMAR+MBIR, MBIR-BHC, IPMR no constraints, IPMR),
  then regenerate Fig. 5 and Fig. 6 (same volumes).
- Ziyun: rerun c-f with the padding, burst QOS.  Job chain on Gautschi (all burst, one runs at a time):
  19007218 smoke (c/e/f code at downsample 8, every 8th view) -> 19007219 c/e/f full (afterok) -> 19007220 MBIR-BHC
  part 1 (afterany, 8 h, BUDGET_MIN 455) -> 19007221 part 2 (afterany, 3 h, continues only if needed).  Code
  ~/PycharmProjects/scripts/2026/1120/fig5_pad/ (run_cef_pad.py, compare_pad.py, crop_bhc_pad.py, two sbatch files,
  code/NMAR_reproduction snapshot of the Mac repo's nmar package at 662a63b), outputs
  ~/Desktop/data/output/2026/1120/fig5_pad/{smoke,cef,mbir_bhc}/.  Design: each of c, e, f has an unpadded control.
  (c) NMAR runs on the paper grid in both; only the final 15-iteration MBIR of the corrected sinogram is padded, then
  cropped and the FDK metal voxels put back.  (e)/(f) recon_plastic_metal with num_constraint_update_iter 0 / 15,
  order 3, alpha 1, beta 0, gamma 0.1, 3 passes (scripts/2026/mar/mar_recon.py recipe); in the padded runs the 0.6.15
  segmentation margins are widened from 10 to 90 slices so IPMR segments the same slices as on the paper grid.
  (d) MBIR-BHC runner and code snapshot of 2026-11-10 with --recon_shape 748 748 963 (803 + 2 x 80), 50 iterations;
  paper grid = padded slices 79-882 (old file: a zero slice + the 803 grid).  mbirtorch snapshot keeps
  recon_slice_offset when recon_shape changes (checked on the login node).  Paper panel volumes: b
  data_for_MAR_paper/demo/recon_demo_mbir.npy (Mar 31; NOT 0319/demo/mbir_recon_demo.npy, which the plain MBIR test
  compared against), e/f data_for_MAR_paper/demo/recon_3_1_demo_alpha1_beta0_gamma0.1_*_iter_{0,15}.npy (Apr 1).
  fig5_nsi_phantom.py got a --padded option (volumes from Revision_data/axial_padding/nsi_phantom/, panels to
  Revision_figures/fig5_nsi_phantom_padded/).
- Smoke 19007218 COMPLETED in 7 min 5 s (h010): grid 187 x 187 x 216, padded 260 (pad 22), same offset.  Padded
  crop vs control over the object: NMAR+MBIR 0.05%, IPMR no constraints 2.6%, IPMR 1.65% relative RMS; mean of the
  last 8 slices 0.00117 -> 0.00052 in all three.  The IPMR change is larger, probably from the outer loop (re-segmentation,
  refit) and the 0.5% change threshold of each MBIR pass (the padded volume has more near-empty slices); the full run's
  control vs paper difference will show whether it is within IPMR's run-to-run spread.  c/e/f full 19007219 started on h010.
- c/e/f full 19007219 COMPLETED in 1 h 25 min (NMAR+MBIR 451 / 438 s, IPMR no constraints 945 / 1133 s, IPMR
  976 / 1084 s, control / padded).  Lines beside the phantom (slices 750-803, Fig. 5 crop), max / p99, control ->
  padded: NMAR+MBIR 0.0134 / 0.0117 -> 0.0065 / 0.0051; IPMR no constraints 0.0122 / 0.0110 -> 0.0058 / 0.0047; IPMR
  0.0123 / 0.0110 -> 0.0058 / 0.0048.  Plastic-only relative RMS (0.0104 < control < 0.06, slices 0-744), padded vs
  control / control vs paper: MBIR 0.63% / 0.32%; NMAR+MBIR 0.60% / (paper volume not on Gautschi); IPMR no
  constraints 1.4% / 6.4% (metal 1.9% / 9.7%); IPMR 1.37% / 1.36%.  So the padding changes each panel about as much as
  a rerun does, and the unconstrained IPMR reproduces the paper volume worst (fits the paper's claim that it is
  unstable).  Fig. 6 ROI means within 0.15%.  Results in Revision_figures/axial_padding_test/fig5_pad_cef/.
- CORRECTION: the padding does not remove the lines, it halves them.  At the Fig. 5 window (0-0.08) a fainter V is
  still visible when zoomed in (fig5_bottom_zoom.png); earlier I said they were gone at that window.  The residual V
  sits where the first V was (crossing at the original last slice).  More axial padding cannot help (80 > ray reach).
  Test 2 (job 19015239, burst, queued behind MBIR-BHC): axial 80 + lateral x1.2 (rows/cols 898, hypothesis: the stage
  below is wider than the reconstruction cylinder; the padded MBIR shows a bright ring at the field-of-view edge in the
  added bottom slices), and axial 80 + zero weights on the first and last 8 detector rows.  Code
  scripts/2026/1120/mbir_axial_pad/run_mbir_pad2.py, output .../mbir_axial_pad/test2/.
- MBIR-BHC part 1 (19007220, h002, started 17:40): 17 iterations by 19:58 at about 460 s each, metal threshold 0.128231
  (unpadded 0.128232), peak 58.6 GB; expected to finish 50 iterations around 00:15 EST.
- The Mac has 13 GB free (97% full) and the drive ziyun is not connected: padded volumes not downloaded yet (asked
  Ziyun).  fig5_bcef_old_vs_padded.png (old vs padded b, c, e, f from the row-374 cross-sections) in axial_padding_test/.
- 2026-11-21: MBIR-BHC 19007220 COMPLETED in 6 h 29 min (50 iterations; 19007221 found nothing left, 47 s).  Metal
  threshold 0.128231 (unpadded 0.128232).  Padded crop vs the unpadded run (object > 0.0104, metal included): MBIR
  start 0.49%, bhc_50 1.9% (max abs 0.21, in the metal); per-slice RMS difference in slices 1-599 1.1e-4.  Lines beside
  the phantom max / p99: bhc_50 0.0216 / 0.0175 -> 0.0080 / 0.0060.  Fig. 6 ROI mean 0.055901 -> 0.055941 (+0.07%).
  Results in axial_padding_test/fig5_pad_bhc/.
- Test 2 (19015239, 11 min).  Lines beside the phantom p99 / max: unpadded 0.0115 / 0.0130, axial only 0.0050 / 0.0063,
  axial + lateral x1.2 0.0034 / 0.0043, axial + zero weight on 8 edge rows 0.0045 / 0.0054.  Neither removes the
  residual V; the full padded cross-sections show an X of lines below the phantom in both.  Lateral padding also
  changes the phantom: 2.0% plastic RMS vs axial only, mostly in the wide top plate layer (image rows 250-340, mean
  -1%); Fig. 6 ROI mean 0.047411 -> 0.047164 (-0.5%), upper metal box of Fig. 5 -2.3%.  The lateral grid shows
  material at its left and right edges in the bottom slices.  Hypothesis (untested): the wide plates reach beyond the
  748 x 748 grid in some direction, so the paper grid truncates them.  Edge rows: 0.3% plastic change, ROI unchanged.
  Results in axial_padding_test/test2/ (test2_compare.png, test2_full_rows.png).
- Padded Fig. 5 panels b-f drawn: Revision_figures/fig5_nsi_phantom_padded/{mbir,nmar_mbir,mbir_bhc,
  ipmr_no_constraint,ipmr}.pdf, from row 374 only (Revision_data/axial_padding/nsi_phantom/<panel>_row374.npy,
  748 x 804, extracted on Gautschi by scripts/2026/1120/fig5_pad/extract_rows.py; sources.json has volume paths and
  md5; README.md there).  fig5_nsi_phantom.py --padded reads the row files (row path draws the same image as the
  volume path, checked).  Padded vs paper panels at row 374 (rows < 700, plastic): b 0.44%, c 0.34%, d 1.3%, e 6.5%,
  f 2.2%; line p99 down by a half to two thirds in every panel.  Comparison images: axial_padding_test/
  fig5_bf_old_vs_padded.png, fig5_bf_bottom_zoom.png.  Full volumes stay on Gautschi.  Open: whether the residual V
  is acceptable (or lateral padding, which changes the region the paper analyzes), Fig. 6, the letter wording.
- 2026-11-23: preview of Fig. 5 with the padded panels for Ziyun, typeset with the manuscript's Fig. 5 block
  (IEEEtran, 2 x 3 at 0.30\textwidth, same caption): Revision_figures/previews/fig5_nsi_phantom_padded.pdf/.png, and
  fig5_nsi_phantom_current_paper.png (same layout, Overleaf panels) to flip between.  (a) FDK is the paper's.  Overleaf
  not touched.  Template in previews/fig5_padded_tex/.
- 2026-11-23: Fig. 6 redrawn with the padded volumes: fig6_nsi_phantom_roi_profile.py got --padded (MBIR,
  NMAR+MBIR, MBIR-BHC, both IPMR from the row-374 files; FDK, NMAR, metal-free reference unchanged), panels in
  Revision_figures/fig6_nsi_phantom_roi_profile_padded/, preview previews/fig6_nsi_phantom_roi_profile_padded.pdf and
  _current_vs_padded.png (manuscript layout).  Mean absolute deviation from the metal-free profile, paper -> padded:
  MBIR 39.3 -> 39.2%, NMAR+MBIR 31.0 -> 30.3%, MBIR-BHC 30.8 -> 30.6%, IPMR no constraints 24.2 -> 24.9%, IPMR 9.9 ->
  8.1% (FDK 57.3%), so the text's claim (IPMR closest to the metal-free profile) holds.  Visually the same; the IPMR
  no-constraints spike near voxel 66-69 moves by about two voxels (profile max diff 0.057).  Found: the current
  Fig. 6 (c) NMAR+MBIR (Revision_data/fig6/fig6_row374.npz, table run 18441113) is a different reconstruction from
  Fig. 5 (c) (Revision_data/nmar_baseline, max diff 0.09 at row 374); the padded figures use one volume for both.
- 2026-11-23, Ziyun approved: padded Fig. 5 (b)-(f) and Fig. 6 panels copied into Overleaf Figures/demo_object/
  (mbir, nmar_mbir, mbir_bhc, ipmr_no_constraint, ipmr; mbir_roi, nmar_mbir_roi, mbir_bhc_roi, mar_noconstraint_roi,
  mar_iterative_roi, demo_cross_section_plot; byte-identical to Revision_figures).  fdk.pdf / fdk_roi.pdf not
  touched.  The supplement's NSI NMAR+MBIR panel uses the same nmar_mbir.pdf, so it changed too.  The 13 previous
  Overleaf files are in Revision_figures/overleaf_backup_2026-11-23_unpadded/demo_object/.  Revision_figures:
  fig5_nsi_phantom and fig6_nsi_phantom_roi_profile now hold the padded panels; the old ones moved to
  *_unpadded (with READMEs).  Revision_codes: fig5_nsi_phantom.py and fig6_nsi_phantom_roi_profile.py draw the padded
  panels by default, --unpadded for the old ones; make_previews.py fig6 entry no longer needs the old
  demo_cross_section_plot_with_nmar_mbir.pdf; previews refreshed (Fig. 5/6 panels 0.00 from Overleaf, FDK 0.26 as
  before).  Not yet: letter R1 minor 7 and section IV-C wording about the line artifacts; Table V and VG renderings
  still from unpadded volumes; baseline_comparison.py, profile_style_trials.py and plot_demo_cross_section.py
  (not paper figures) still read the unpadded volumes.
- 2026-11-23: the five padded panel volumes downloaded to Revision_data/axial_padding/nsi_phantom/<panel>.npy
  (748 x 748 x 804, md5 match sources.json; Mac now 34 GB free).  Row files moved to nsi_phantom/row374/.  The test
  data (JSON/NPZ/NPY) moved from Revision_figures/axial_padding_test/ to Revision_data/axial_padding/checks/{mbir,
  cef,mbir_bhc,lateral_edge_rows}/; images, job code and logs stay in Revision_figures/axial_padding_test/ (README).
  fig5_nsi_phantom.py and fig6_nsi_phantom_roi_profile.py now read the full volumes; redrawn panels are pixel-
  identical, and the files that Overleaf has were kept byte-identical.
- 2026-11-23, Ziyun decided: Table V and the VG renderings stay on the unpadded volumes (no VG access, and the
  results do not need to be perfect; padding changes the phantom about as much as a rerun).  Do not redo them.
  Still open: letter R1 minor 7 and section IV-C wording about the line artifacts.

### 2026-11-20 (IPMR revision: check of every section, figure, table and equation pointer in the response letter; nothing changed)
Compiled main.tex and supplementary.tex from a scratch copy (Dropbox state of 11-19 18:35) and checked each pointer
of revision-v1/response_letter.tex against the .aux numbers and the text.  Wrong: R2-2 "Table~S3" (the supplement
has only S1 and S2; run time is S2); cover-letter bullet 2 still says S-II tests "shifted thresholds" (dropped
11-19); R3-3 has "[and 12--13]" in brackets; R1-5 gives K per dataset (1: single-metal, NSI; 2: multi-metal, board)
and the board classes, but the paper does not (Table II still "Dataset specific"); R3-4 says the nine Lilly
datasets are "not shown in the paper", but IV-D reports them.  Inconsistent: 0.4% (letter R1-5, main IV-D, vs Otsu)
against 0.7% (S-II, vs true masks); R2-3 "not updated in each IPMR iteration" is true of K only, the masks and
Otsu thresholds are recomputed every pass.  Content flags: IV-C still says the line artifacts "can be removed by
cropping" (R1 minor 7); R1-4 letter says 0.0004% is partly chance, paper still claims three orders of magnitude.
Verified: all section numbers (II-B, III-A, IV-A to IV-F, S-II to S-IV), Figs. 3-6 and 12-13, Fig. 6(g), Eq. (10)
and (25), Table VII, Fig. 1 at 90 kV (SpekPy at 90 kV reproduces 46.172 / 15.448 keV), no GDT left, R2-2 numbers
(1.7-9.1 s = parameter estimation from timing/results/timing_table.md; 4.2e9 = 2 x 900 x 1588 x 1467).
- Later the same day Ziyun revised the letter and main.tex (Dropbox 15:02): Table S2, "shifted thresholds" removed,
  brackets removed, K per dataset now in IV-A (red sentence) with "$K$" in the Table II row, R1-5 points to IV-A
  and the last paragraph of II-B, R2-3 drops "not updated" and points to IV-A.  Recheck: all pointers now correct;
  numbering unchanged.  Still open: 0.4% (letter, IV-D) vs 0.7% (S-II); R2-3 no longer says whether the masks are
  updated per iteration; R3-4 still "not shown in the paper" without pointing to IV-D.  Page count: a local build
  (TeX Live 2023) gives 16 pages, refs [52]-[58] on page 16, both with and without today's edit, so the overflow
  predates it; not checked on Overleaf.

### 2026-11-19 (IPMR: explained the fit and the correction; code vs paper differences found, nothing changed)
Read mbirjax 0.7.3 `preprocess/mar.py` (nmar env on the Mac) against main.tex Section III.  Differences to check
against the mbirjax version of the paper's results (not checked):
- The gamma floor uses the mean of G_p (code comment: mean is a cross-device all-reduce); the paper says median.
- The rescale c = <y, p'>/<p', p'> is fitted only on rays with plastic and no metal, so p_hat = y exactly on those
  rays and p_hat = r G_p(0)/G_p(m) elsewhere; the paper says it matches "the global magnitude of the measured
  sinogram".
- p = plastic_scale * A(plastic mask), plastic_scale = LS fit of the mask to the recon (about the plastic mean), and
  then p and each m are divided by their max before the fit; the paper says p is in cm.
- H column order [p, p m, p m^2, m, m^2, m^3].  Sim default pass 3: G_p falls to 0.23 of G_p(0) at the largest m;
  S_m(1) = 1.67 while max m = 1.20; the gamma floor was never active.

### 2026-11-19 (IPMR: why the true masks give a higher plastic NRMSE than Otsu; analysis only, nothing changed)
Ziyun asked why the true masks give a higher NRMSE (0.1269) than the estimated masks (Otsu 0.1264, ISO-50 0.1260,
watershed 0.1263) in Supp S-II.  From segmentation_robustness/results/sim (metrics.json, extra_metrics.json):
- Over the interior plastic (true plastic eroded by 5 voxels, 6.07M of 7.19M voxels) the true masks are the best:
  NRMSE 0.0348 vs Otsu 0.0354 (-1.5%), ISO-50 0.0351, watershed 0.0350; interior std 2.98% vs 3.04%.
- The other 15.5% of the plastic voxels (within 5 voxels of air or metal) carry about 93% of the squared error
  (derived RMS about 0.31 for all runs); there the true-mask run is about 0.6% worse, which outweighs the interior
  gain.  SSIM ranks the true masks best (0.9721 vs 0.9717).
- The masks are nearly equal anyway: Otsu metal Dice vs truth 0.990 at pass 1 and 0.995 at pass 3, metal mask
  1-2% larger than the true one; fitted theta nearly the same (theta_1 0.8787 for both at pass 3).
- Why the boundary layer moves the other way was not tested (the volumes are on Gautschi only).  The metal sweep
  is not monotone (+1 voxel +7%, -1 voxel 0%), so no simple mask-size story.
- Correction, same day: the interior NRMSE is noisier than the whole-mask NRMSE.  Air/plastic threshold -0.05 and
  +0.05 (nearly the same masks) give interior +11.4% and -2.8% against the default; four perturbed runs beat the true
  masks there (thr_plastic +0.05 0.0344, thr_metal +0.05 0.0346, thr_plastic -0.2 0.0347, plastic_+2 0.0330).  So the
  true masks' -1.4% is within the noise.  Recommended to Ziyun: do not add the interior NRMSE to the supplement.

### 2026-11-19 (IPMR revision: Supp Fig S6 redesign proposed; nothing changed in the paper yet)
Ziyun asked to drop the threshold-shift test from S-II (the segmentation methods stand in for it), plot only the
NRMSE, and use the true masks as the baseline in the figure and Table S2.  Fig. S6 is `seg_sim_curves.pdf`.
- Draft (session scratchpad only): horizontal bars of plastic NRMSE from 0, rows true masks (baseline), Otsu,
  ISO-50, watershed, MBIR, FDK, each labeled with its value and change against the true masks: Otsu -0.44%,
  ISO-50 -0.69%, watershed -0.47%, MBIR +20.0%, FDK +47.4%.  SSIM against true masks: -0.04, -0.02, -0.01, -0.96,
  -4.61%.
- Consequences: main.tex IV-D says "at most 0.4%" (against Otsu); against the true masks it is 0.7%.  The letter
  (key revisions list and R3-1) still says "two perturbation tests ... shift the thresholds".
- Flagged: the methods are a much smaller perturbation than the sweep.  ISO-50 moves the thresholds by 0.3% and 1.2%
  of the class gap; every method's metal mask is within 1.2% of the Otsu voxel count (metal Dice vs truth >= 0.995).
  The sweep reached a metal mask +10.6% (Dice 0.944) and the largest NRMSE change, +6.3%.  With the metal sweep
  already gone (11-12), dropping it leaves R3-1 without a controlled perturbation.  The true masks are not the best
  run, but the 0.7% spread is below the ~2% run-to-run spread seen between nearly identical masks.
- Waiting for Ziyun's approval and two choices (SSIM in Table S2; threshold rows out of Figs. S7 and S8).
- Ziyun then dropped MBIR and FDK from the plot (the paper already shows IPMR beats them): Fig. S6 becomes one
  panel, NRMSE of the four segmentations as points, true masks first, dashed line at the baseline, title
  "Reconstruction quality vs. segmentation method".  Drafts at y ranges of +-5% and +-2% of the baseline;
  +-5% recommended, because a tighter range makes the 0.7% spread look like a real effect.
- Ziyun chose +-5% and asked to replace only the image, with no text change.  New script
  segmentation_robustness/scripts/plot_sim_nrmse.py writes figures/seg_sim_nrmse.pdf at 5.71 in, the include
  width (0.8 \textwidth, \textwidth = 516 pt), so the text is not scaled.  It is copied into the Overleaf folder
  as supplement/figures/seg_sim_curves.pdf (the old file there was identical to the repo's seg_sim_curves.pdf,
  which stays), so supplementary.tex is unchanged.  A scratch compile gives 6 pages with only the two old
  warnings.  README updated (figure list, copy command).  Still stale: the Fig. S6 caption (top/bottom,
  left/right, MBIR/FDK lines), the S-II C paragraph, Table S1, Table S2 baseline, Figs. S7/S8 threshold rows,
  main.tex 0.4% -> 0.7%, the letter's threshold wording.
- Later the same day, on Ziyun's request, the supplement text, figures and table were updated (supplement only).
  Scripts: `SHOWN_SWEEP_KEYS = []` in seg_results.py (SWEEPS kept for the old figure scripts); make_tables.py puts
  the true masks first with the change columns against them (`BASELINE`; NSI table keeps Otsu) and uses two label
  columns when no sweep is shown; plot_sim_slices.py shows true masks before Otsu; both slice scripts use
  squeeze=False and save cropped (`R.save(..., tight=True)`).  Figs. S7 and S8 are one row each.  supplementary.tex
  S-II: intro, A (now "Segmentation Methods", true masks named as the simulation baseline), C, D, the S6/S7/S8 and
  table captions, and the summary (now a paragraph) rewritten; the table of the two tests removed.  Table numbers:
  the simulation table is now Table S1, the run-time table Table S2.  Backups of the replaced Overleaf files are
  in the session scratchpad only.  A scratch compile gives 5 pages with the two old warnings.  Still to do, outside
  the supplement: main.tex IV-D 0.4% -> 0.7%, the letter's threshold wording (key revisions, R3-1), and the
  letter's "Table~S3" (R2, run time) -> Table~S2.
- Then Ziyun had the red metal mask outlines removed from Fig. S7 (plot_sim_slices.py passes metal_line=False for
  the method row) and the caption sentence on the red line removed.  Copied to Overleaf; 5 pages, two old warnings.
- Check of Table S1 (simulation table): every cell matches metrics.json / extra_metrics.json after rounding; the
  IPMR rows are the 3rd iteration.  FDK and MBIR recomputed from data_for_MAR_paper/simulation/two_rods with the
  definitions of Figures/v2_code/simulation_2_metal.py: 0.187113/0.927263 and 0.152303/0.962763, equal to the table and
  to Table IV.  The paper's IPMR volume gives 0.126394/0.971687 and the study's Otsu run 0.126360/0.971653; both
  round to Table IV's 0.1264/0.9717.  True masks, ISO-50 and watershed cannot be recomputed on the Mac (volumes only
  on Gautschi).  Issue: two SSIM change cells are computed from unrounded values and do not follow from the shown
  SSIMs: ISO-50 -0.02 (shown values give -0.03), watershed 0.00 (shown values give -0.01).  ISO-50's NRMSE change
  is -0.69% unrounded but -0.71% from the shown values, against the text's "within 0.7%".  Ziyun decided to leave the table and
  the text as they are (changes stay computed from the unrounded values).
- Ziyun asked whether S-II explains why the true masks give a slightly higher NRMSE than the other segmentations.  It
  does not.  Evidence that the <1% gap is not a ranking: threshold runs with metal masks of the true masks' size gave
  0.1262 and 0.1264; air/plastic +-5% (plastic mask +0.1% / -0.25%) gave 0.1291 and 0.1255.  A one-sentence addition
  (difference below 1%, small against the IPMR-MBIR gap of Table IV) was drafted; Ziyun chose to leave the text as is.

### 2026-11-18 (IPMR revision: Reviewer 3 comment 2, check of Ziyun's claims and a plan; nothing changed in the paper)
Greg found the response to Reviewer 3 comment 2 (several plastics) insufficient: the reviewer asks for changes to the
paper, and the paper says nothing beyond "we assume a single plastic material" (Section II-B).  Ziyun asked for a
check of five claims and a plan.  The check ran the mbirjax 0.7.3 segmentation (`segment_plastic_metal`, default
margins) on the saved volumes in data_for_MAR_paper (board at full size; autoinjectors and NSI phantom at a 2x
subsample).  The scripts were in the session scratchpad and are not saved.
- IPMR was NOT run.  Only its segmentation step was applied to saved volumes (CPU, mbirjax 0.7.3, nmar env).  The
  intermediate volumes of IPMR passes are not saved, so the pass statements below are inferences.
- Board, plain MBIR, IPMR final, and unconstrained IPMR final (the `_iter0` file, `mar_noconstraint` in
  Figures/v2_code/plot_circ.py; not the output of pass 1): the case (mean 0.016 /mm) and the PCB substrate (0.035
  /mm, 18% of the plastic voxels) are both in the plastic class.  Merging them is the cheapest Otsu merge (cost 65),
  ahead of merging the two metal classes (94).  Board, FDK (the input of pass 1 in mbirjax 0.7.3; the paper's run
  used an older version, not checked): the substrate is in metal class 1 (mean 0.037) and all real metal is in metal
  class 2.  So the claim likely holds for passes 2 and 3 only; a board run that saves the masks of each pass would
  confirm it.
- cai (Connected_Autoinjector_Vertical): the housing (0.016) and a denser part (0.031) are both in the plastic class,
  in FDK and MBIR.  ai: one broad plastic class up to 0.08, spring near 0.16.  NSI phantom: one plastic; an extra
  Otsu class splits the metal.
- Synthetic test (air, two plastics, one metal, 3 Otsu classes): the plastics merge when the denser one is at most
  about 2x the lighter one and the metal is far away given its voxel count.  A close, rare metal (0.06 /mm) takes the
  denser plastic; plastics 3x apart put the lighter one with air.  The merge cost n1 n2 / (n1 + n2) (mu1 - mu2)^2
  predicted 33 of 36 cases.
- Boundary flash: MBIR only, at the volume boundary.  Rim voxels above the plastic/metal threshold: ai 9,032 and cai
  15,364 (2x subsample) against 0 and 2 in FDK; board and NSI flash is at plastic level only.  The mask leaves the
  thresholds nearly unchanged; it mainly removes wrong labels.  Some plastic-level flash survives just inside the
  end-slice margin (ai about 2% of the plastic voxels).
- The code comment of `segment_plastic_metal` calls the flash "flash"; the paper does not mention the mask, and its
  sentence "The only parameter of the segmentation is K" is not exact.
- Correction step: p' = (y - S_m) / G_p uses the measured sinogram, so merged plastics keep their contrast; they
  share only G_p and S_m.  This is an argument, not a test.
- Page budget: main.pdf is 15 pages; page 15 has about 110 pt free in the right column (about 9 lines).
- Open for Ziyun: case and substrate materials (FR-4?), whether to name the autoinjectors, where the scope text
  goes, and whether to run a two-plastic simulation after all.
- Later: Ziyun wants no new supplement material, only changes to main.tex and the letter.  Drafts were tested in a
  scratchpad copy, not applied.  The III-A boundary-layer sentence fits at no cost.  A new subsection IV-G "Scope and
  Limitations" (about 85 words) fits 15 pages only with two trims: the Conclusion sentence "By exploiting an
  efficient active-constraint approach..." removed, and the MBIR-BHC sentence of IV-F shortened to "It also takes 55
  to 86 times as long as IPMR (Table VII)."  The same text as a Conclusion paragraph needs only the first trim.  With
  either, page 15 is full to the last line.  The letter draft for R3-2 compiles (7 pages).
- Later: Ziyun wrote an own version.  It puts the MBIR boundary artifact (already called "model mismatch" in Section
  IV-C, line 1057) into IV-D, and the letter points R3-2 to it.  Review: the boundary artifact is not a
  several-plastics failure, so the paper still lacks the scope that R3-2 asks for.  It fits Reviewer 3 comment 1
  better.  Ziyun's IV-D text alone gives 16 pages by 2 lines; either trim fixes it.  A compact IV-D (boundary
  artifact plus three sentences on several plastics, with "in the MBIR reconstruction") fits 15 pages only with both
  trims.  Not applied.

### 2026-11-18 (SOR: new interface slide for the 11-19 deck, written for a model user)
Charlie found the slide "Interface of the SOR Code" of last week confusing.  It compared the signatures of
`temporal_filter_matrix` and `sor_filter_matrix`, which a user never calls.  Ziyun asked for the slide to be redone
the way Charlie thinks: what a user sees.
- New slide "SOR in 4D MACE: What a User Sees": two bullets (the pull request replaces the DCT dejitter filter of
  4D MACE with SOR; a user's script stays the same and one optional parameter is new), the three-line script with
  `sor_order=3` marked in red, a table of what `dejitter=True`, `sor_order`, and `frames_per_rotation` do before and
  after, and one sentence on `gen_sor_filter_matrix` inside the model.
- Files in `Lilly/4DCT/Slides/2026/1119/Claude outputs/sor_interface/`: `sor_user_interface_slide.pptx` (one
  slide, built from deck slide 3 of `Ziyun_26_1119.pptx`, so it has the deck's layout and table style),
  `sor_user_interface_slide.png` (LibreOffice render), `build_sor_user_interface_slide.py`.
- The deck `Slides/2026/Ziyun_26_1119.pptx` was open in PowerPoint (lock file), so I first built the slide as a
  separate file.  Ziyun then closed the deck and said to write it in.  Deck slide 3 (Ziyun's slide 2) is now
  the new slide.  `write_slide_into_deck.py` copies every part of the deck unchanged and replaces only
  `ppt/slides/slide3.xml`; of 112 parts, only that one differs.  The deck before the change is
  `Slides/2026/_claude_tmp/Ziyun_26_1119_before_sor_slide.pptx`.  Checked: validation passes, and a
  LibreOffice render of slide 3 of the deck looks the same as the one-slide render.  Not checked in PowerPoint.
- python-pptx 1.0.2 is in the `mbirtorch` conda env.  The env has no PyMuPDF and the Mac has no `pdftoppm`; a
  one-page PDF from LibreOffice converts to PNG with `sips -s format png`.

### 2026-11-18 (SOR: `frame_views` named back to `view_slices`, committed as a315886)
Ziyun asked who came up with the name `view_slices`, and said to name it back if it was Charlie.
- In mbirtorch the name first appears in Ziyun's port commit 3c6236a (2026-09-14).  It was carried over unchanged
  from mbirjax, where `git blame` gives Charlie's commit bb4244c, "MBIRJAX v0.7.3 (#229)", 2026-09-08.  That commit
  is a squashed release, so git does not show who typed the line inside it.  Charlie's demo 5 reads
  `mace4d.view_slices`.
- Named back in the working tree of `sor`: 26 places in `mbirtorch/mace4d.py`, `mbirtorch/utilities.py`,
  `tests/test_mace4d.py`, `demo/demo_5_mace4d.py`.  The demo and `utilities.py` equal `prerelease` again, so the
  pull request is back to five files.  `_get_frame_center_angles`, `center_angles`, and `gen_sor_filter_matrix`
  are unchanged.
- Checked: no `frame_views` left, the files compile, the three tests that run no reconstruction pass, the docs
  build with `-W` passes.  On Ziyun's word the two MACE test files were run again: 10 passed in 169 s, with 36
  warnings (35 in the run before; the lines I saw are the partition-subset warning, and I did not capture the
  full list).
- Committed and pushed on Ziyun's word (2026-11-18): commit a315886, "Name frame_views back to view_slices",
  four files.  `origin/sor` is a315886, and the pull request differs from `prerelease` in five files.  I have
  not seen the CI result.
- Blueprint version 7: the User API page no longer lists a rename (table row and bullet removed, a bullet
  says that no name a model user writes or reads is changed, the decision says `view_slices` keeps its name);
  the Software Architecture page has no rename bullet, lists five files, and cites a315886; `decisions.md` has
  the entry that replaces the rename; the foot of the front page cites a315886.
- The pull request message must not have a bullet on the rename of `view_slices`.

### 2026-11-18 (SOR: `_temporal_filter` removed, committed as b5790c9)
Ziyun asked three times why the model needs `_temporal_filter` next to `gen_sor_filter_matrix`, and then said to
remove it.
- `MACE4DModel._temporal_filter` is deleted.  `recon` now gets the frame center angles, calls
  `gen_sor_filter_matrix`, applies the turn-off rule (trace of 1 or less, or one frame), and writes the note, all
  inline (`mace4d.py:549` to `569`), as `prerelease` did for the DCT filter.  Nothing a user sees changes.
- Tests: the float32-angles test builds the matrix with the same two calls as `recon` and no longer checks the note.
  The turn-off test now runs a one-iteration `recon` and checks the warning and the note.
- Checked: the three tests that run no reconstruction pass, `mace4d.py` has no undefined name, and the docs build
  with `-W` passes.  NOT checked: the three tests that run reconstructions (end to end, turn-off, two workers).
  My run of the two test files was blocked by the permission check, because it runs reconstructions on the Mac
  without Ziyun's word.  Ask before running them, or let the CI run them after a push.
- Ziyun then said to run them: `tests/test_mace4d.py` and `tests/test_mace.py` give 10 passed in 173 s on the
  Mac, with the method removed.  The 35 warnings are the partition-subset warning of the toy problem.
- Committed and pushed on Ziyun's word (2026-11-18): commit b5790c9, "Build the temporal filter in recon and
  remove _temporal_filter", two files.  `origin/sor` is b5790c9.  I have not seen the CI result.
- Blueprint version 6: the Software Architecture page now says that `recon` calls `_get_frame_center_angles`
  and `gen_sor_filter_matrix` directly, cites b5790c9 and the moved lines (build `:549` to `:569`, use 1 `:625`,
  returned image `:706`), and has the decision "No builder method".  `decisions.md` has the matching entry, and
  the foot of the front page cites b5790c9.

### 2026-11-18 (SOR: two renames on `sor`, not committed)
Ziyun found the names around the frame angles unclear and asked for two renames in the fork, on `sor` after the
merge commit ab20ac8.
- `view_slices` is now `frame_views` (Ziyun accepted my proposal; it follows `frame_agents` and `frame_devices`,
  and it drops the word slice, which elsewhere in mbirtorch means a slice of the volume).  It is a public attribute
  of `MACE4DModel` and the second return value of `construct_time_frame_models`, and it was in `prerelease`
  already, so the rename breaks scripts that use `mace4d.view_slices`.
- `_frame_angles` is now `_get_frame_center_angles` (Ziyun's name).
- 25 and 4 places in `mbirtorch/mace4d.py`, `mbirtorch/utilities.py`, `tests/test_mace4d.py`, and
  `demo/demo_5_mace4d.py`.  The local `view_slice` in `construct_time_frame_models` and the test name
  `test_frame_angles_are_the_middle_of_each_frame` are unchanged.
- Checks: no old name left in the tracked files, the four files compile, the three tests that run no
  reconstruction pass, and the docs build with `-W` passes (23 s, no warnings).  The other MACE tests were not run.
- Later the same day, two more changes on Ziyun's word: `sor_filter_matrix` is now `gen_sor_filter_matrix`
  (16 places in `mbirtorch/__init__.py`, `mace.py`, `mace4d.py`, `tests/test_mace.py`, `tests/test_mace4d.py`),
  and the local in `MACE4DModel._temporal_filter` is `center_angles`.  One comment in `mace4d.py` was rewrapped for
  the longer name.  Checks after all four renames: no old name left, every name in `mbirtorch.__all__` resolves,
  the three tests that run no reconstruction pass, and the docs build with `-W` passes (20 s).
- Found on the way: `~/Desktop` is synced by iCloud, and four test files of the fork were offloaded (`dataless`
  in `ls -lO`).  `git grep` and `git diff` failed on them with `short read` until they were read once.  This is
  the likely cause of the `stash failed` merge error and of the hung `git status` on 11-11.
- Nothing is staged or committed: seven files are modified on `sor`.
- Blueprints updated to the new names on Ziyun's yes: the User API page (new row and bullet for
  `view_slices` to `frame_views`, the old Q2 on names moved to the decisions, the old Q3 is now Q2), the
  Software Architecture page (helper, rename bullet, table headers `dfd0c2b` and `sor`, 2026-11-18), the foot of
  the front page, and three new entries in `decisions.md`.  The cited line numbers were checked and still hold.
  Republished as version 2 of https://claude.ai/artifact/6oTS5U8DMXmsULsPXESENM; the artifact is now shared
  with Ziyun's organization (Ziyun changed the sharing).  The publish copy and `make_publish_index.py` are in
  the scratchpad of the session, so pass the URL when publishing again.
- Ziyun then explained what Charlie means by the interface: what a user of `MACE4DModel` sees, since a user
  does not call the dejitter function.  The User API page was rewritten in that order (version 3 of the
  artifact): 1 the short answer (the calls stay the same, one optional parameter `sor_order` is added), 2 what
  a model user sees, 3 what can change for a model user (the result, the harmonics no longer follow
  `frames_per_rotation`, and `view_slices` to `frame_views`, the only change that can stop a model script),
  4 the functions that a model user does not call.  The card of the front page was updated to match.
- Committed and pushed on Ziyun's word (2026-11-18): commit 65c9734, "Rename the SOR filter function, the frame
  views, and the frame angle helper", seven files.  `origin/sor` is 65c9734, so the draft pull request holds
  the merge and the renames.  The full MACE tests were not run locally; the three light tests and the docs
  build passed before the commit.  I have not seen the CI result.  The blueprint now cites 65c9734 (version 4
  of the artifact).
- Blueprint version 5 (2026-11-18, on Ziyun's word): the Theory page has a new section 3, "How the SOR matrix
  is built" (the four steps, the properties, P does not depend on the data and is built once, the two filters
  cost the same in the loop: 1 h 35 min with the DCT and 1 h 30 min with SOR for Phantom_30s_Run1 at 199
  frames on Delta).  The Software Architecture page lists the seven files of the pull request.  The User API
  page says that `view_slices` is not documented and that only demo 5 reads it.
- A new pull request message was drafted for Ziyun in the chat.  It leads with what a model user sees.  I did
  not change the pull request.

### 2026-11-18 (SOR: Ziyun merged upstream/prerelease into `sor` in PyCharm)
- Ziyun merged `upstream/prerelease` (dfd0c2b, 16 new commits) into `sor` of the fork in PyCharm.  The first try
  at 10:32 failed after 42 s with `fatal: stash failed`, and the second try at 10:35 succeeded in 0.6 s.  The merge
  commit is ab20ac8.  It is local only: `sor` is 17 commits ahead of `origin/sor` (2ed1aad).
- The failed try is in `~/Library/Logs/JetBrains/PyCharm2025.3/idea.log`.  `git merge` saves the state with
  `git stash create` before a real merge, and that step failed.  PyCharm started two fetches and a re-index of the
  project during the same merge.  The log does not say which process blocked the stash.
- The merge has no conflict.  Only `mbirtorch/__init__.py` changed on both sides.  The merged branch differs from
  `prerelease` only in the five SOR files.  The tests and the docs build have not been run on ab20ac8.
- Pushed on Ziyun's word (2026-11-18): `origin/sor` is ab20ac8, so the draft pull request holds the merge.
  The tests and the docs build were not run locally before the push; the CI of the pull request runs them.

### 2026-11-18 (4D MACE demo: what the data of demo_5_mace4d.py looks like)
Ziyun asked what is in `demo/demo_5_mace4d.py`, when it was added, and what its data looks like.
- The demo was added by Charlie on 2026-10-08 (commit 26061b1, changed once in 21b1098), merged into `prerelease`
  as pull request #20 and into `main` as #21.  The file is the same on `sor` and `4dbhc`, and the SOR pull request
  does not change it.  The demo sets neither `dejitter` nor `sor_order`, so it runs the default temporal filter.
- Data (generated on the Mac with the demo's own call, 7 s, no reconstruction): a rack and pinion in a 64 x 64 x 64
  volume, 24 time steps, 240 views over 2 rotations (10 views per step, 3 degrees per view), 64 x 64 detector.  The
  bar has value 1.0 and the wheel 0.7, and both are 12 voxels thick (rows 26 to 37).  2.4% of the voxels change
  over the scan.  The largest sinogram value is 29.6.
- Outputs in `Lilly/4DCT/Slides/2026/1118/Claude outputs/demo5_data/`: `demo5_data.npz` (phantom_4d, sinogram,
  angles, step_of_view), `demo5_data.png`, `demo5_data_12fps.gif` (24 frames, loops forever), and the two scripts
  `gen_demo5_data.py` and `plot_demo5_data.py`.
- Found on the way: `gen_demo_data_4d(devices=[...])` fails, on `prerelease` too.  `utilities.py:2289` calls
  `ct_model.configure_devices(devices)`, and the first positional argument of that method is `num_devices`.  Not
  fixed and not reported; it is Charlie's code.

### 2026-11-14 (SOR: blueprints of the 4D MACE temporal filter, DCT before and SOR after the pull request)
Ziyun pointed to Charlie's Blueprinting starter kit (`~/Downloads/Blueprinting-starter-kit`: README.md, SKILL.md,
templates, example; plain HTML and Markdown, no scripts) and asked for a blueprint of the DCT / SOR filter, with the
focus on the user interface, how the interface changes after the pull request, and where the dejitter filter is in
4D MACE.  The fork was unchanged (branch `sor` at 2ed1aad, equal to origin).
- Folder: `Lilly/4DCT/Slides/2026/1114/Claude outputs/mace4d_temporal_filter_blueprints/` with `index.html`,
  `theory.html`, `software-architecture.html`, `user-api.html`, and `decisions.md`, built from the kit's templates.
  Hardware Mapping is marked not needed, and Testing and Verification is listed as not started.  The three pages
  were written together, because the code exists already; the kit writes one page at a time.
- Where the filter is (Software Architecture page): `MACE4DModel.recon` builds one matrix F before the loop
  (prerelease `mace4d.py:543`, pull request `mace4d.py:550` through `_temporal_filter` at `:708`).  F is applied in
  three places: to the initial image for the denoiser strength sigma_x (`:611` / `:612`), to the stack of data-fit
  outputs in `_DataFitAgent.pieces` (`:287` / `:296`, folded by `mace.py:468`), and to each denoiser input in
  `HyperplaneAgent._run_slab` (`mace.py:879`).  F is not applied to the denoiser outputs or to the returned
  consensus image (`:692` / `:693`).
- Counted for the Theory page: the DCT removes 8 of 99 modes at 6 frames per rotation, 17 of 199 at 12, and 11 of 15
  at 8, and its rows do not sum to 1 (largest difference 0.037, 0.035, 0.188).  SOR removes 5, 6 (order 3) or 11
  (order 6), and 6 (order 3) or 7 (order 4).
- Open questions on the pages, each with a recommendation: keep the DCT as an option (remove it), the names
  (keep), a public name for the frame angles (not in this pull request), filter the returned image (not in this
  pull request), the module (keep `mace4d.py`), the rank tolerance 1e-4 (keep).  The answer of Charlie and Greg on
  the DCT from 11-12 is not known to me.
- The pages were checked as headless Chrome renders.
- Published on Ziyun's yes (2026-11-14) as a private artifact: https://claude.ai/artifact/6oTS5U8DMXmsULsPXESENM
  (front page plus `theory.html`, `software-architecture.html`, `user-api.html`).  Only Ziyun can open it until they
  share it from the page's Share menu.  The published front page differs from the local one in three ways: the
  title is "4D MACE Temporal Filter Blueprints", the side padding follows the publish rules, and the foot points to
  the Decisions section of each page, because `decisions.md` is not published.  The publish copy is made by
  `make_publish_index.py` in the session scratchpad; to update the page, publish to the same URL.  The links between
  the published pages were not clicked, because the browser pane is not signed in to claude.ai.

### 2026-11-12 (MBIR-BHC: cost tables in the 11-12 deck, blueprint check, phantom figure over iterations)
- Deck `Lilly/4DCT/Slides/2026/Ziyun_26_1112.pptx`: Ziyun's slide 4 now holds the run table of MBIR-BHC (shape, GPU,
  iterations, time per iteration, total time, peak memory for the four datasets), and their slide 5 holds a new table
  of the estimated full-size run (phantom about 104 h and 390 GB, board about 77 h and 330 to 580 GB, at 60 iterations
  on one H100).  The deck before the change is `Slides/2026/_claude_tmp/Ziyun_26_1112_before_tables.pptx`.
- Charlie's blueprint (https://claude.ai/artifact/KkFcGjkMhvdDfW5XSM5um9, pages Theory, Software Architecture, User
  API) compared with the code.  The algorithm matches.  The code departs in the step size (preconditioner and
  backtracking together, plus momentum), the threshold penalty (closed form shrinkage), the mask update (exact change
  in cost, checkerboard halves), its own helper functions, a fixed number of iterations, and its location (a separate
  repository, not `mbirtorch_applications`).
- Memory: the differentiable projector saves only the pixel indices, so autograd is not the cause.  `update_image`
  holds about 16 volumes and 16 sinograms at once (four states with two projections each, gradients, curvatures,
  masked copies).  The high density copy is a full volume that is almost all zeros.  Possible savings, not made:
  project only the pixels with metal, and get `p_L` as `Ax - p_H`.
- New figure for the group: `IPMR_paper/Revision_figures/baseline_comparison/nsi_phantom_iterations.png`, the phantom
  after 10 to 60 iterations at the slice and window of Fig. 5, from `Revision_codes/phantom_iterations.py`.  Row 374
  of the six volumes is in `mbir_bhc_baseline/nsi_scans/nsi_phantom/gautschi_h100_60it/paper_row_374.npz`.
- The board viewer on Gautschi login01 lost its tunnel after about 8 h, and the process was stopped.

### 2026-11-11 night (IPMR revision: skeleton of Section S-I of the supplement, the baseline comparison)
Ziyun asked for a rough structure of Section S-I of `supplementary.tex`, and will fill in the images of NMAR,
NMAR+MBIR and MBIR-BHC.
- Section S-I is now "Comparison of IPMR with Baseline Methods" (`sec:baseline`) with subsections A Baseline Methods,
  B Datasets and Display, C to F one result subsection for each of the four datasets, and G Summary.  Labels start
  with `base_`.
- Each result subsection has one figure of four panels: NMAR, NMAR+MBIR, MBIR-BHC, IPMR (proposed).  The circuit
  board has two figures (axial region, coronal slice), so the section has Figs. S1 to S5.  The IPMR panel is the file
  of the paper's figure in `Figures/`.  A baseline panel is a box with its file name until the file is in
  `supplement/figures/` (macro `\panel{folder}{file}{label}`).  The names are `base_<single|multi|nsi|axial|coronal>_
  <nmar|nmar_mbir|bhc>.pdf`.
- Table S1 has the plastic NRMSE and SSIM of both simulations for FDK, MBIR, NMAR, NMAR+MBIR, MBIR-BHC, IPMR.  The
  three baseline columns hold "--".  Open: which MBIR-BHC iteration count the table uses (the README result is 10
  iterations, the group figures show 30).
- Missing text is marked with a red `\todo{...}`.  The supplement compiles to 10 pages with no warnings (build in
  the session scratchpad, nothing written into the Overleaf folder).
- The paper's IPMR panels have a colorbar and annotations, so the baseline panels need the same style to match.
- Later the same night: a paragraph in S-II G states that the metal mask is usually accurate in practice, because
  beam hardening mainly distorts the plastic (Ziyun's statement, placed after the paragraph on the limit).
- Format rules, from the SPS "Information for Authors" page (it does not name TCI, it covers the SPS Transactions):
  no format is required for the supplement file, so one column is allowed.  The supplement should not exceed six
  double-column pages at 10 point without approval of the Editor-in-Chief, and its equations, tables and figures
  should be numbered consecutively to those of the manuscript (the supplement uses S-I, Fig. S1, Table S1).
- Page count against that limit: a two-column 10 point copy (scratchpad only; every figure and table spans both
  columns, no \FloatBarrier) compiles to 7 pages, with about 1.2 pages of white space on the pages that hold only
  figures.  S-I still has placeholder text, so the final count is 7 unless something is cut.
- On Ziyun's request, `supplementary.tex` itself is now two-column at 10 point, with no change to the content:
  class option `[journal]`, every figure and table as `figure*` or `table*` at `[!t]`, and every `\FloatBarrier` and
  the `\clearpage` between the sections removed (with them the two-column file has 11 pages, and with only the
  `\clearpage` it has 8 pages and an empty column).  `placeins` is no longer loaded.  The file compiles to 7 pages
  with no warnings.  The figures no longer stay inside their subsection: the S-I figures are on pages 2 and 3, and
  the S-II figures are on pages 5 to 7.  Ziyun also reworded the paragraph on the metal mask and removed the scope
  paragraph of S-II G.

### 2026-11-11 night (SOR: the docs check of the draft pull request fails; fix found, uncommitted)
Ziyun sent a screenshot of the draft pull request's checks: CI / test (3.11) passed in 9 min, CI / versions passed,
CI / floor was skipped (it does not run for prerelease), and CI / docs failed after 53 s.
- Cause, reproduced on a scratch clone of 5aaf7b4 merged with upstream/prerelease: the docs job runs
  `sphinx -W` with `nitpicky = True`, and `MACE4DModel.set_params` said "See :func:`sor_filter_matrix`".  No docs
  page documents that function, so the reference does not resolve.  It was the only warning.
- Fix in the fork's working tree, not committed: that sentence is removed from the `sor_order` entry.  One line
  changes in `mbirtorch/mace4d.py`.  With the fix, the same build exits 0 with no warnings.  The local build passes
  the extensions by hand, because the env lacks `sphinxext.opengraph`.
- My readiness check of the branch had not built the docs.  The command is now in my notes.
- On Ziyun's yes, the fix was committed as 2ed1aad ("Remove an unresolved reference from the set_params docstring")
  and pushed to the fork.  The branch is d410389, be944b2, 5aaf7b4, 2ed1aad.  The push reruns the checks of the draft
  pull request; their result was not read, because `gh` is not installed.

### 2026-11-11 night (SOR: Ziyun opened a draft pull request)
Ziyun opened the draft pull request themself (from the fork's `sor` at 5aaf7b4 into cabouman/mbirtorch prerelease;
the number was not given).  They will ask Charlie and Greg on 11-12 whether the DCT filter may be removed now, since
the blueprint recommends keeping it through validation.  Depending on the answer, the next change is either nothing
or restoring `temporal_filter_matrix` as an option beside SOR.  Do not mark the pull request ready for review, and do
not push more to the branch, without Ziyun's word.

### 2026-11-11 night (SOR: demo problem run end to end with the committed code 5aaf7b4)
Ziyun asked whether the branch is ready for the pull request, and approved one run of the demo problem on the Mac.
The problem is that of demo_5_mace4d.py (240 views, 2 turns, 8 frames per rotation, 15 frames, 10 iterations, seed 0,
one MPS worker), run from the fork at 5aaf7b4.
- Default settings (sor_order 3, 6 of 15 modes removed): NRMSE 0.2262, 82 s, all values finite.
- sor_order 4 (7 of 15 modes removed): NRMSE 0.2287, which equals the earlier check with harmonics 1 to 4.
- References from the earlier check, same seed and same loop code: DCT 0.2390, no filter 0.2660.  The default is
  5.4% below the DCT and 15.0% below no filter.  This is one small problem and one seed.
Readiness points given to Ziyun: the branch is mechanically ready; the pull request removes the DCT although the
blueprint's Software Architecture page recommends keeping it through validation, and it has one function and
`sor_order` where that page has a SensorSubspace class and `dejitter_method`; the history has three commits with two
renames; 12 frames per rotation needs `sor_order=6` by hand.  A draft of the pull request message was given in the
chat.  The pull request stays on hold until Ziyun says to open it.

### 2026-11-11 evening (SOR: the rename committed and pushed to the fork as 5aaf7b4)
On Ziyun's yes, the rename was committed on `sor` as 5aaf7b4 ("Rename sor_projector to sor_filter_matrix") and pushed
to origin (ZiyunLiiii/mbirtorch_ziyun_fork), as a third commit with a normal push.  The branch is d410389, be944b2,
5aaf7b4 on main d9e8933: 3 commits ahead of upstream/prerelease and 14 behind, with a clean merge.  The message of
be944b2 still says "SOR projector"; Ziyun was offered one clean commit by force push and chose the third commit.  No
pull request is open.  Ziyun, the same evening: "dont submit the PR yet".  Do not open the pull request, and do not
push anything to cabouman/mbirtorch, until Ziyun says so.

### 2026-11-11 evening (SOR: `sor_projector` renamed to `sor_filter_matrix`; uncommitted on the fork)
Ziyun: "dont call it projector, projector has a specific meaning in CT. call it sor something".  The function is now
`sor_filter_matrix(angles, order)`, the name that parallels the removed `temporal_filter_matrix`.  The word
"projector" is gone from its docstring, from the `_temporal_filter` docstring, and from the test names and test
docstrings ("symmetric projection" became "symmetric and idempotent").  The exports in `mbirtorch/__init__.py` are the
upstream lines with `temporal_filter_matrix` replaced by the new name, as Ziyun asked.  Tests: 10 passed in the fork
and 10 passed on a scratch clone merged with upstream/prerelease.  The five files are changed against be944b2 and
are not committed.  The slide was rebuilt with the new name (same folder and file names).

### 2026-11-11 evening (SOR: committed and pushed to the fork as be944b2)
On Ziyun's yes, the five changed files were committed on `sor` as be944b2 ("Use the SOR projector as the temporal
filter of MACE4DModel") and pushed to origin (ZiyunLiiii/mbirtorch_ziyun_fork), on top of d410389.  The branch was
not rebased: it sits on main d9e8933, 2 commits ahead of upstream/prerelease and 14 behind, and it merges without
conflicts.  No pull request is open yet; `gh` is not installed on the Mac, so the pull request into
cabouman/mbirtorch prerelease has to be opened on GitHub.  A `git status` in the fork hung once during the session
(the untracked scan is slow there); stopping it left an empty `.git/index.lock`, which was moved aside.  Use
`git status --untracked-files=no` in that repository.

### 2026-11-11 evening (SOR: interface redesigned to the blueprint notation; fork branch `sor`, uncommitted)
Ziyun rejected the slide line "dejitter=True, with harmonics 1 to frames_per_rotation // 2".  Their points: the core
concept is that SOR does not need the frames-per-rotation parameter, the notation must be that of the blueprint
(https://claude.ai/artifact/648swpno4LjUtjvxwcf8jS: theta, p, P = I - Q_B Q_B^T), and the harmonics parameter is one
number.  Changes in the working tree of the fork (still nothing staged or committed):
- `view_angle_filter_matrix(frame_angles, harmonics=(1, 2, 3))` is now `sor_projector(angles, order)`.  `angles` is
  theta, the sensor angle of each frame, and `order` is p, the highest harmonic removed.  These are the code names of
  the blueprint's Software Architecture page.  `order` has no default.  The private helper is `_frame_angles`, and the
  tolerance is `_HARMONIC_RANK_TOL` (1e-4).
- MACE4DModel has the new parameter `sor_order` (p, default 3), recorded in the run settings.  The filter no longer
  reads `frames_per_rotation`.  The default 3 gives the same filter as before at the default 6 frames per rotation,
  and it is the value of Ziyun's harmonics slide.  The blueprint records p = 2 (Theory Q1) and 4 (Architecture) as
  defaults.  Ziyun confirmed the default 3 the same evening.  At 12 frames per rotation the earlier runs used p = 6,
  which now needs `set_params(sor_order=6)`.
- The guard no longer uses `frames_per_rotation` either.  The private method `_temporal_filter()` returns no matrix
  when the projector would keep only the mean over the frames (or with one frame), and `recon` then warns and runs
  with the filter off.
- Tests: the four-frame test model sets `sor_order=1` (2 of 4 modes removed), and one new test covers the guard.
  `tests/test_mace4d.py` and `tests/test_mace.py`: 10 passed in the fork, and 10 passed on a scratch clone merged
  with upstream/prerelease (clean merge).  The model's matrix still equals the saved 10-20 matrix to 1.4e-8 (6 fpr,
  order 3) and the wrapper formula to 2.6e-8 (12 fpr, order 6).
- The slide was rebuilt (same folder and file names): function `P = sor_projector(angles, order)`, a row "Frames per
  rotation: needed / not needed", and the blueprint symbols theta, p, m, N_t, Q_B.

### 2026-11-11 (SOR: one slide on the interface, for the 11-12 deck)
Ziyun asked for one slide on the interface of the SOR function and the change from the DCT.  The 11-12 deck
(`Slides/2026/Ziyun_26_1112.pptx`, open in PowerPoint) already had the slide "Interface of the SOR Code" (deck slide
12) with a gap for the function name.  A one-slide copy of it was built from a copy of the deck, so the deck itself
is unchanged: `Slides/2026/1112/Claude outputs/sor_interface/sor_interface_slide.pptx`, with a PNG preview and
`build_sor_interface_slide.py` (python-pptx; run with the venv python of an earlier session's scratchpad).  The slide
keeps Ziyun's two bullets, names `view_angle_filter_matrix` in the gap, and adds a table of DCT against SOR: function
signature, input, what it removes, output, and the use in MACE4DModel.  It passes the pptx skill's validation and was
checked as a LibreOffice render.  It states that `temporal_filter_matrix` is removed, which is true only for the
uncommitted working tree of the fork.

### 2026-11-11 (SOR: MACE4DModel uses the view-angle filter in place of the DCT filter; fork branch `sor`, uncommitted)
Ziyun asked to replace the DCT filter with SOR in the fork (`repository/mbirtorch_ziyun_fork`, branch `sor`), with one
core function, to put it into MACE4D as the wrapper scripts did, and to test it for a pull request into prerelease.
The changes are in the working tree only.  Nothing is staged, committed, or pushed.
- `mbirtorch/mace4d.py`: `MACE4DModel.recon` builds its temporal filter with the new private method
  `_view_angle_filter()`.  The method calls `view_angle_filter_matrix` with the center angle of each frame and the
  harmonics 1 to `frames_per_rotation // 2`, as the wrappers of 10-20 and 11-04 did.  `frame_center_angles` is now the
  private `_frame_center_angles` and is no longer exported, so `view_angle_filter_matrix` is the one public function.
  `temporal_filter_matrix` (the DCT) stays in the package, exported and tested, but MACE4DModel no longer calls it.
  Whether to delete it is open.
- Two faults fixed.  `_ANGLE_CURVE_RANK_TOL` is 1e-4 (was 1e-8): the float32 angles of a model give rounding values of
  up to 8.7e-6 (167 turns, 12 fpr, unwrapped), and the smallest real value is 0.54.  The angles are read with
  `ct_model.get_all_params()`, because `get_params('angles')` raises NameError on a ConeBeamModel (the old docstring
  example failed there).  An empty list of harmonics (one frame per rotation) gives the identity matrix.
- Tests: `tests/test_mace4d.py` has one new test (the model's filter from float32 angles equals the filter of the
  exact angles, unwrapped and mod 2 pi; it fails with the old tolerance) and one new assertion in the end-to-end test.
  `tests/test_mace4d.py` and `tests/test_mace.py`: 10 passed in the fork, and 10 passed on a scratch copy of
  upstream/prerelease (0d4ed66) with the whole branch diff applied (the patch applies, one hunk with fuzz).  The full
  suite was not run.
- Check against the wrapper: with the NSI angles ((-2.5 j) mod 360, 2400 views, cone beam) the model's matrix equals
  the matrices saved by the 10-20 runs (`mace4d_theta/data/theta_filter_{real,simrack1}.npz`, 99 frames, 5 columns) to
  1.4e-8, and the wrapper formula at 12 fpr (199 frames, 11 columns) to 2.6e-8.
- Demo problem of demo_5 (240 views, 2 turns, 8 fpr, 15 frames, 10 iterations, seed 0, one MPS worker): NRMSE 0.2287
  with the view-angle filter (7 of 15 modes removed), 0.2390 with the DCT filter (11 of 15 removed), 0.2660 with no
  filter.  This is one problem and one seed.
- Not done: commit, rebase onto prerelease, a run on a GPU, the docs page (unchanged).  The Delta scripts
  run_mace60.py and run_real60.py call `mbirtorch.frame_center_angles`, so they need the archived code of d410389.
- Later the same day, on Ziyun's word ("Remove it"): `temporal_filter_matrix` (the DCT) is deleted from
  `mbirtorch/mace4d.py` and from the exports.  The docstrings of `apply_temporal_filter` and `HyperplaneAgent`
  (`mbirtorch/mace.py`) name `view_angle_filter_matrix` in its place.  The DCT test and its helper are deleted from
  `tests/test_mace4d.py`; its checks of `apply_temporal_filter` moved into the view-angle test.  `tests/test_mace.py`
  uses a zero matrix and the view-angle matrix of 12 frames.  Five files are changed against d410389, all uncommitted.
  Tests: 9 passed in the fork and 9 passed on upstream/prerelease with the branch diff.  In a scratch clone, both a
  merge of prerelease and a rebase onto prerelease ran without conflicts.  No tracked file names the DCT function.
- Ziyun asked whether the filter costs the same as the DCT in the loop.  It does: the loop code is unchanged, and the
  filter is one matrix of the same size.  Delta, 199 frames at full resolution: 1 h 35 min with DCT, 1 h 30 min with
  SOR.

### 2026-11-11 (SOR: GIF of MACE-DCT and MACE-SOR on the measured phantom in 60 degree frames)
Ziyun asked for the GIF of the 60 degree MACE4D reconstruction of Phantom_30s_Run1.  No GIF existed, and the notes
held only the submission of 11-04.
- All four Delta jobs of 11-04 completed: prep 23539419 (7 min 17 s), MACE-DCT 23539420 (1 h 35 min, ended 11-05
  09:45), per-frame MBIR 23539422 (21 min, ended 11-05 15:14), and MACE-SOR 23539421 (1 h 30 min, ended 11-06 02:52).
  Each run has its 39 GB volume, slices.npz (355 MB), gram.npz, and metrics in `/work/nvme/bjda/zli98/real60/`.
- Copied to the Mac (MD5 of the two slices files match): gram.npz and the metrics of all four runs, and slices.npz of
  mace_dct and mace_sor_p6, into `Slides/2026/1027/Claude outputs/sor_random_angle/results/real60/`.
- GIF `real60_mace_dct_sor_yz_xy_12fps.gif` in that folder: MACE4D-DCT (period 12) above MACE4D-SOR (harmonics 1 to
  6, 11 directions), y-z slice x = 130 and x-y slice z = 364, all 199 frames at 12 fps, gray 0 to 0.03, 60 MB.  It was
  made with `Slides/2026/1020/Claude outputs/mace4d_theta/make_two_plane_gif.py` (a label must not hold "=").
- Not done: no scores from the Gram matrices, no GIF with FDK and MBIR (their slices are still on Delta), and no
  results section in the sor_random_angle README.  The SimRack-1 60 degree MACE runs of 11-04 were not checked.

### 2026-11-11 (SOR: check of the fork's `sor` branch before a pull request)
Ziyun asked whether the branch `sor` of `repository/mbirtorch_ziyun_fork` is ready for a pull request.  The branch
is the former `svd_based_dejitter`.  It holds one commit, d410389, on main d9e8933, and it is pushed.  Nothing was
changed in this check.
- The branch merges into upstream/prerelease (0d4ed66, 14 commits ahead) without conflicts.  The two new tests and
  the DCT filter matrix test pass with PYTHONPATH set to the fork.  The full suite was not run on the Mac.
- Fault found: models store the angles in float32, so the path of the docstring example
  (`frame_center_angles(ct_model.get_params('angles'), mace4d.view_slices)`) can add a rounding direction to the
  filter.  At 6 frames per rotation and 99 frames, unwrapped angles give a sixth relative singular value of 2.0e-7,
  which is above `_ANGLE_CURVE_RANK_TOL = 1e-8`, so the filter removes 6 directions and not 5.  Angles stored mod
  2 pi (the NSI loader) give 2.3e-9 and 5 directions, a margin of a factor of 4.  `gen_demo_data_4d` gives unwrapped
  angles.  The test of the branch uses float64 angles, so it does not see this.
- Open decision: MACE4DModel cannot use the filter.  `recon` always builds `temporal_filter_matrix`.  The MACE4D +
  SOR runs of 10-20 and 11-04 replaced that function from a wrapper script, and that code is not on the branch.
- Small points: no docs page lists the two functions, and a frame that spans 360 degrees has no defined center in
  `frame_center_angles`.  `gh` is not installed on the Mac, so the state on GitHub was not read.

### 2026-11-11 (IPMR revision: status of all reviewer comments, two decisions)
- Status check of the letter: 9 of 21 comments have finished responses (R1 major 3 and 6, R1 minor 1 to 5, R2-2,
  R3-4); 12 are TODO.  All requested experiments are done except the two-plastic simulation.  Left: the baseline
  comparison in the paper (Table IV columns, images in supplement Section S-I), the Fig. 6 profile with the NMAR and
  MBIR-BHC slices, and the writing of R1-2, R1-4, R1-5/R2-3, R1 minor 7, R3-5, and the NRMSE versus SSIM part of R1-3.
- Watch: NMAR (0.0981) and MBIR-BHC at 30 iterations (0.1099) beat IPMR (0.1264) on the single-metal simulation, and
  MBIR-BHC at 30 iterations beats it on the multi-metal one (0.8323 against 0.8833).  MBIR-BHC ran in mbirtorch, where
  plain MBIR already scores better than in mbirjax (0.1456 against 0.1526).
- Decision (Ziyun): no two-plastic simulation for R3-2, because the paper never claims IPMR handles several plastics;
  the response states the scope.
- Decision (Ziyun): after the whole revision is done, gather all data and plotting files into one folder.  Not before.

### 2026-11-11 (IPMR revision: segmentation figure in place of the table)
- The paper compiled to 15 pages (the limit) with the 22-row segmentation table, with the references ending halfway
  down page 15, and the NMAR and MBIR-BHC comparisons are still to come.  On Ziyun's request for a balance between
  "only mentioned" and "giant tables", the table in Section IV-D was replaced by a single-column figure
  (`fig:segmentation`, Fig. 15, `Figures/segmentation/seg_paper_nrmse.pdf`, 3.5 x 1.5 in): plastic NRMSE against
  the metal mask offset (left) and the threshold shift in percent (right), one point per run, with MBIR and FDK
  lines.  One added sentence gives the true masks, ISO-50, and watershed NRMSE (0.1269, 0.1260, 0.1263 against
  0.1264).  The paragraph points to Section S-I for the SSIM.  The references on page 15 now end 107 pt higher.
  The `multirow` package was removed again.  Made by `segmentation_robustness/scripts/plot_paper_curves.py`.
- Without the table, the run-time table is Table VII again, so the letter's "Table~VII" is correct.  The response to
  Reviewer 3 comment 4 still quotes the old title "Parameter sensitivity".

### 2026-11-10 late (IPMR revision: segmentation table in the paper, shifts in percent, K-edge note, letter wording)
- main.tex Section IV-D is now "Sensitivity Analysis" (Ziyun's retitle).  Ziyun added a red paragraph on the
  segmentation test, and a red table `tab:segmentation` follows it.  Ziyun's design of the table: the default Otsu
  run first as the baseline, one run per line, no ranges, group labels that span their rows (multirow; the
  `multirow` package was added to the preamble), groups in this order: other method, plastic/metal threshold
  lowered by / raised by, air/plastic threshold lowered by / raised by (5, 10, 20%), metal mask grown by / shrunk by
  (1, 2, 3 voxels), no correction (FDK, MBIR).  It compiles without an overfull box at \small with 4 pt column gaps.
- Threshold shifts are now written in percent of the gap between the two class means everywhere: the paper's table
  and paragraph ("up to 20%"), the supplement text and Table S1 (also the watershed band, now 25%), and the labels
  of Table S2 and Figs. S1 to S4.  The stored run names keep the fraction (`thr_metal_-0.2`).  Changed
  `seg_results.amount_label`, `make_tables.amount_cell` (escapes %), and the threshold axis of `plot_curves.py`;
  reran all figure and table scripts, copied the outputs to the Overleaf `supplement/` folder, and refreshed
  `segmentation_robustness/supplementary_preview.pdf` (8 pages, compiles cleanly).
- The new table makes the run-time table Table VIII.  The letter still writes "Table~VII" by hand in the responses
  to Reviewer 1 major issue 6 and Reviewer 2 comment 2, and the response to Reviewer 3 comment 4 still quotes the
  old title "Parameter sensitivity".  Not yet changed.
- Mass attenuation figure caption: a red note that the jumps of Al, Ti and Cu at 1.56, 4.97 and 8.98 keV are
  K-absorption edges, and that the K-edges of the elements of C2H4 and PET lie below 1 keV.
- Letter, Reviewer 1 major issue 3 (multi-metal ground truth): Charlie's two sentences kept (grammar fixed) plus
  the spectrum-weighted definition, the cause (polyethylene used instead of PET), and 0.0219 to 0.0345 /mm.  The
  NRMSE versus SSIM part of that comment is still unanswered.

### 2026-11-10 (IPMR revision: Reviewer 3 comment 1, results in and supplementary file written)
Ziyun asked for a supplementary material file in the Overleaf project that organizes the results of the segmentation
perturbation test.  All eight Gautschi jobs (18175212 to 18175219) had completed overnight without an error.
- Results copied to IPMR_paper/segmentation_robustness/results/ (metrics, settings, slices, logs).  The volumes stay on
  Gautschi (28 GB).  `scripts/analyze_volumes.py` (run on a login node) adds extra_metrics.json: volumes at the Otsu
  thresholds of the default run, statistics of the interior plastic voxels (more than 5 voxels from air and metal),
  and the same for the paper's FDK and MBIR volumes.
- Simulation (plastic NRMSE; FDK 0.1871, MBIR 0.1523, default 0.1264): true masks 0.1269, ISO-50 0.1260, watershed
  0.1263; thresholds moved by up to 0.2 of the gap 0.1244 to 0.1344; object boundary moved by up to 3 voxels 0.1158 to
  0.1272; metal regions grown by 1 to 3 voxels 0.1354 to 0.1366; metal regions shrunk by 1, 2, 3 voxels 0.1264,
  0.1435, 0.1983.  The run with the metal shrunk by 3 voxels is worse than FDK, and its rods are hollow (metal volume
  -54.7%).  The metal mean error grows from -37.6% to -47.4% already at 1 voxel, which the plastic NRMSE does not see.
- NSI phantom (std of the interior plastic in percent of the plastic value; FDK 25.7, MBIR 20.4, default 7.6): all 14
  changed runs are between 6.6 and 9.9.  A larger metal mask lowers it (6.6), and a smaller one raises it (9.9 at -2
  voxels, where the metal volume falls by 17.3% and the metal mean by 32.0%).  The plastic volume at fixed thresholds
  changes by -0.16% to +0.08% (MBIR -1.33%, FDK -2.06%, close to the 1.44% and 2.09% of Table V).
- Fitted beam-hardening functions: nearly unchanged in the simulation (G_p(1)/G_p(0) = 0.23), except for the metal
  shrunk by 2 or 3 voxels.  On the NSI phantom they change a lot (G_p(1)/G_p(0) from 1.84 to 6.35, default 2.86)
  while the interior plastic changes by at most 4.6% RMS.  G_p grows with the metal projection in every NSI run, which
  is the opposite of the simulation.  Flagged to Ziyun; not investigated.
- The paper's IPMR volume of March 2026 differs from the default run of this study by 0.49% RMS over the interior
  plastic, so the mbirjax version matters about as much as the smallest tested changes.
- Figures (segmentation_robustness/figures/: seg_<sim|nsi>_curves, _slices, _bh_functions) and tables
  (tables/seg_<sim|nsi>_table.tex) from the new scripts plot_curves.py, plot_sim_slices.py, plot_nsi_slices.py,
  plot_bh_functions.py, make_tables.py, seg_results.py.
- Supplementary file: `supplementary.tex` in the Overleaf IPMR folder (IEEEtran, one column, numbering S-I, Fig. S1,
  Table S1, the paper's item numbers defined once at the top), with supplement/figures/ and supplement/tables/.  It
  has five sections: overview, the tests, results for the simulation, results for the NSI phantom, summary and
  limitations.  It compiles locally to 12 pages with no warning (segmentation_robustness/supplementary_preview.pdf).
  main.tex, ref.bib, and the response letter are unchanged.  The text is black, not red.
- data_for_MAR_paper/demo/recon_demo_mbir.npy on the Mac is an iCloud placeholder (dataless), so a script that
  reads it stalls.  The NSI slice figure reads the two slices from results/nsi/paper_slices.npz instead.
- Later the same day Ziyun had the two volume error rows removed from Fig. S1, and then the metal mean error and
  the two volume error columns removed from Table S2.  Ziyun's reason: the paper uses NRMSE and SSIM, and new error
  metrics would raise new questions.  (In the simulation the plastic volume error of IPMR, +0.33%, is above that of
  MBIR, +0.17%, and FDK, +0.11%, a difference of about a tenth of a voxel of boundary position.)  Fig. S1 now shows the
  plastic NRMSE and SSIM, and Table S2 the mask changes, the fitted functions, NRMSE, SSIM, and the interior std.  The
  two sentences of the supplement that cited the removed numbers are edited.  The numbers stay in
  results/sim/extra_metrics.json and the README.  The NSI figure and table are unchanged.
- Ziyun then asked for the supplement to be organized by topic, because it will hold more than the segmentation
  test.  supplementary.tex now opens with a short introduction (one sentence per section), and the segmentation test
  is Section S-I, "Robustness of IPMR to Segmentation Errors", with the subsections A to G (role of the segmentation,
  changes, datasets, metrics, results for the simulation, results for the NSI phantom, summary and limitations).
  \FloatBarrier (package placeins) keeps the floats of each part inside it, and a commented template for the next
  topic is at the end of the file.  It compiles to 12 pages with no warning.
- Ziyun then made the NSI part a qualitative test on scanned data.  Fig. S4 (NSI curves) and Fig. S6 (NSI fitted
  functions, where G_p grows with the metal projection) are out of the supplement, and so are the NSI table and the
  NSI numbers in the text.  The NSI slice figure is now Fig. S4, with the window of Fig. 6 of the paper (0 to 0.08
  /mm) and no numbers in its titles.  In that window FDK and MBIR show dark bands next to the metal, IPMR removes
  them, and only the runs with the metal shrunk by 1 or 2 voxels differ visibly (dark lines along the metal boundary,
  brighter plastic next to it).  The interior std column also left Table S2.  The supplement is 8 pages.  The removed
  figures and the NSI table stay in segmentation_robustness/figures and tables, and the README lists what is shown.
- Ziyun then had the G_p(1)/G_p(0) and S_m(1) columns removed from Table S2, with the sentences that quoted their
  values.  Table S2 now has the mask changes, NRMSE, and SSIM.  Fig. S3 (the fitted functions of the simulation as
  curves) and the two equations that define G_p(m) and S_m(m) are still in the supplement, with two sentences that
  describe the curves without numbers.
- Ziyun kept Fig. S3 and its description, and asked for a more focused Table S2 with the change against the default
  IPMR run.  Table S2 now has four columns: NRMSE, its change in percent, SSIM, and its change in percent (FDK +48.1%
  and -4.57%, MBIR +20.5% and -0.91%, metal shrunk by 3 voxels +57.0% and -5.25%).  The mask change columns are out.
- Fig. S2 (simulation slices, a crop of slice 128 to the middle 120 x 120 voxels) now also uses the paper's window,
  0 to 0.08 /mm (Fig. 3), at Ziyun's request.  The hollow rods of the run with the metal shrunk by 3 voxels and the
  faint streaks of the run with the object boundary moved by -3 voxels are still visible in that window.
- Ziyun found the label "moved by" unclear.  The figures, Table S1, Table S2, the captions, and the text now name
  each change in words: "metal mask shrunk by 3 voxels", "object mask grown by 2 voxels", "plastic/metal threshold
  lowered by 0.2", "raised by 0.1".  The text uses "metal mask" and "object mask" (the plastic mask and the metal
  mask together) in place of "metal regions" and "object boundary".  The x axes of Fig. S1 keep the signed numbers
  and say what the sign means.
- Ziyun saw the panel titles of the slice figures touch the row above.  Both slice figures now have more space
  between the rows (ROW_HEIGHT and ROW_GAP in plot_sim_slices.py and plot_nsi_slices.py).
- Table S2 now starts with the baseline row, "IPMR, Otsu (default)", with dashes in its change columns.  FDK and
  MBIR follow, then the other segmentation methods, then the sweeps (Ziyun's request).
- Ziyun asked whether the object mask sweep is needed, and then had it removed.  Ziyun's view: beam hardening eats
  into the plastic mask, so growing it must help.  The simulation does not show that mechanism (the Otsu plastic mask
  is 0.2% larger than the true mask, Dice 0.997, and growing it by 3 voxels lowers the Dice to 0.969 while the NRMSE
  falls to 0.1160), but the sweep was hard to read (shrinking by 3 voxels also gave 0.1158, with unstable iterations)
  and the air/plastic threshold shift already tests the plastic mask.  The object mask rows are out of Fig. S1, S2,
  S4, Table S1, Table S2, and the text.  The runs stay in the results.  The supplement now has two sweeps of masks
  and thresholds per dataset plus the methods: metal mask offset, plastic/metal threshold, air/plastic threshold.
- Fig. S2, air/plastic threshold row: the red metal mask line is removed from this row (Ziyun's request), because
  this threshold does not act on the metal mask.  The caption says so, and adds that the threshold moves the outer
  plastic boundary, which is outside the view, by less than one voxel.  A preview of the row as the full slice with
  the plastic mask in blue was made first, and the row keeps the view around the rods.  In the preview the outer
  radius goes from 100.7 to 100.0 voxels (default 100.2), so the six panels look the same, and the rods become
  small.  The blue line also showed 12 to 27 voxels next to the rods that carry the air label (12 in the default
  run, none when the threshold is lowered).
- 2026-11-11: Ziyun had the fitted-function figure of the simulation removed (the former Fig. S3), because it does
  not give much information.  Its two equations in the Metrics subsection and the "Beam-hardening parameters"
  paragraph left with it.  The NSI slice figure is now Fig. S3, and the supplement compiles to 6 pages.  The figure
  stays in `segmentation_robustness/figures/` and its copy in the Overleaf `supplement/figures/` folder is deleted.
- 2026-11-11: Ziyun asked for a simpler, more compact "Results for the Single-Metal Disk Phantom" subsection.  It
  now has three run-in paragraphs (segmentation method, thresholds, metal mask) in place of five.  Two kinds of
  number left the text: the Dice coefficients of the Otsu masks (0.990 metal, 0.997 plastic) and the largest values
  of the metal sinogram over the iterations.  Both stay in the README of the test.
- 2026-11-11: Ziyun did not want the name "Metal mask offset" in Table S1.  The first test is now called "Metal mask
  size" in Table S1 and in the run-in heading of the subsection on the changes.  The word "offset" no longer appears
  in the supplement.
- 2026-11-11: Ziyun asked that Fig. S3 and the tables follow the order of Fig. S2: segmentation method, metal mask
  size, plastic/metal threshold, air/plastic threshold.  Fig. S3 (NSI slices) now has the layout of Fig. S2: the
  first row holds FDK, MBIR, and IPMR with Otsu, ISO-50, and watershed, and each other row has a label and the runs
  of one sweep.  Table S1, Table S2, the list of the tests, and the result paragraphs of the simulation follow the
  same order.  Fig. S1 was reordered next, on Ziyun's yes: its columns are now segmentation method, metal mask,
  Otsu threshold, and its caption follows.  The summary keeps its order from the smallest to the largest effect.  The slice figures are now saved with their images at 300 dpi inside the PDF
  (`PDF_IMAGE_DPI` in `seg_results.py`); before, the PDF held them at 100 dpi, below the resolution of the data.
  The group label "Segmentation method" of Table S2, which was edited by hand in Overleaf, is now in `make_tables.py`.
- Next: Ziyun reviews the supplement; then the response to Reviewer 3 comment 1 and a pointer to the supplement in
  main.tex.

### 2026-11-09 night (MBIR-BHC on the IPMR datasets: simulations and the two measured scans submitted on Delta)
Ziyun chose order 2 and a fixed 10 iterations for the IPMR datasets, and asked for the NSI phantom and the circuit
board too.  Scripts: `MBIR-BHC_reproduction/experiments/ipmr_simulation/` and `experiments/nsi_scans/` (READMEs there).
- Simulations: the sinograms and true volumes are the ones the NMAR baseline run saved on Delta (copied to
  /u/zli98/mbir_bhc/data/ipmr_simulation/<phantom>/), so MBIR-BHC is scored on the data of Table IV.  FDK, MBIR and
  MBIR-BHC run in mbirtorch with the IPMR settings (sharpness 1, weights transmission_root).  Threshold: IPMR's Otsu
  threshold between plastic and metal, from the MBIR image.  MBIR-BHC keeps x >= 0.  `score_ipmr_simulation.py`
  computes the plastic NRMSE and SSIM of the paper (needs scikit-image, so it runs in the NMAR env on Delta).
- Projector agreement at full size (smoke job): mbirtorch FDK of the mbirjax sinogram of two_rods scores 0.1871 /
  0.9273, identical to mbirjax and Table IV.  mbirtorch MBIR scores 0.1456 / 0.9686 against 0.1526 / 0.9627 for
  mbirjax MBIR.
- First smoke job 23699361 FAILED with CUDA out of memory in the mask update: the Triton cone kernel of mbirtorch back
  projects only the powers 1 and 2 of the coefficients, and the powers 3 and 4 fall back to a torch body that needs
  more than 40 GB at 256^3.  Fix: `mbir_bhc/projections.py` back projects powers above 2 in batches of 4096 pixels.
  Second smoke 23699433 COMPLETED: one MBIR-BHC iteration at 256^3 takes 24 s on one A100; after one iteration
  two_rods has plastic NRMSE 0.1399 and SSIM 0.9718.
- Simulation jobs (30 iterations, volumes saved at 10 and 30, the 10-iteration volume is the result; limit 30 min):
  23699601 two_rods, 23699602 six_rods.  Results in /u/zli98/mbir_bhc/out/ipmr_simulation/<case>/.
- Measured scans: loaded with the mbirtorch NSI reader at the paper's settings (phantom 2 x 2 and every 4th view,
  board 4 x 4 and every 4th view, auto crop), the extracted scans of the NMAR run in /u/zli98/nmar_baseline/data/.
  Smoke job 23699752 (board at 8 x 8 and every 8th view, 235 x 235 x 138) COMPLETED in 1 min 44 s.
  Jobs: 23699794 circuit_board (one A100, limit 45 min), 23699795 nsi_phantom (one H200 on gpuH200x8, --mem=200G,
  limit 5 h; the estimate is 2 to 3 h, not measured at that size).  Volumes go to
  /work/nvme/bjda/zli98/mbir_bhc/out/nsi_scans/<case>/ (fdk.npy, mbir.npy, bhc_latest.npy after every iteration,
  bhc_10.npy at the end), because the Delta home is at 84 of 102 GB; results.json is copied to
  /u/zli98/mbir_bhc/out/nsi_scans/<case>/.
- 23:14 CST: Ziyun said a 5 h H200 request would never start.  The scheduler agrees (`sbatch --test-only`): on
  gpuH200x8 a job of any length from 30 min to 5 h is estimated to start on 2026-11-18, with 420 jobs pending there.
  Job 23699795 (nsi_phantom) was cancelled.  The same test put a gpuA100x4 batch job at 2026-11-11 10:03, a
  gpuA100x4-interactive job at once, and a gpuH200x8-interactive job (1 h maximum, one job per user) about 35 min
  later.  The three A100 batch jobs (23699601, 23699602, 23699794) were left in the queue.
- `experiments/nsi_scans/run_nsi_scan.py` was then changed on the Mac so that it can run as a chain of short jobs
  (`--time_budget_minutes`, exit code 3 when more calls are needed, volumes saved per iteration).  This version
  compiles but has not run anywhere, and it is not copied to Delta.  Delta still has the version of the smoke test,
  which the circuit board job uses.  Ziyun then said to leave it, so nothing else was submitted.
- 23:25 CST: Ziyun asked for a 3 h A100 job on the phantom, to see what it does.  Job 23700170 (nsi_phantom,
  gpuA100x4 batch, one A100 of 40 GB, limit 3 h, BUDGET_MIN=172).  The memory at 748 x 748 x 804 on 40 GB is not
  known; the estimate from the small runs is above 40 GB.  The job uses the resumable script: it starts no iteration
  that would end after 172 min, exits with code 3, and the same command continues from the last finished iteration.
  The resumable script was copied to Delta.  Smoke job 23700163 (board at 8 x 8, three calls) COMPLETED in 2 min 27 s
  and confirmed the stop and the resume: the first call stopped after MBIR with exit code 3, the second ran
  iteration 1 and stopped with exit code 3, and the third ran iterations 2 and 3 and ended with exit code 0.
- Simulation results (jobs 23699601 and 23699602 started 2026-11-10 00:05 CST and COMPLETED in 14 min each; 24 s
  per MBIR-BHC iteration on one A100; metrics and logs copied to
  /Users/a124601/Desktop/Research_Purdue/Lilly/MAR/IPMR_paper/mbir_bhc_baseline/ipmr_simulation/, volumes on Delta in
  /u/zli98/mbir_bhc/out/ipmr_simulation/<case>/).  Plastic NRMSE / SSIM:
  - two_rods: FDK 0.1871 / 0.9273 (mbirjax and mbirtorch), MBIR 0.1526 / 0.9627 (mbirjax) and 0.1456 / 0.9686
    (mbirtorch), NMAR 0.0981 / 0.9753, IPMR 0.1264 / 0.9717, MBIR-BHC 0.1192 / 0.9808 at 10 iterations and
    0.1099 / 0.9828 at 30.  At 10 iterations MBIR-BHC is 5.7% below IPMR and 18.1% below its MBIR start.
  - six_rods: FDK 1.2412 / 0.9551, MBIR 1.1517 / 0.9700 (mbirjax) and 1.1005 / 0.9720 (mbirtorch), NMAR
    1.0721 / 0.9711, IPMR (PET rerun) 0.8833 / 0.9751, MBIR-BHC 0.9274 / 0.9785 at 10 iterations and 0.8323 / 0.9795
    at 30.  At 10 iterations MBIR-BHC is 5.0% above IPMR and 15.7% below its MBIR start; at 30 it is 5.8% below IPMR.
  - The plastic NRMSE falls at every one of the 30 iterations on both phantoms, and the coefficients still move
    (two_rods (1,1): 0.138 at 10, 0.161 at 30).  Limits of the comparison: MBIR-BHC starts from the mbirtorch MBIR,
    which scores better than the mbirjax MBIR; MBIR-BHC keeps x >= 0 and IPMR does not; the IPMR rows are mbirjax
    numbers, not rerun in mbirtorch.
- nsi_phantom job 23700170 (started 2026-11-10 01:42 CST on one A100 of 40 GB) FAILED after 6 min 22 s with CUDA
  out of memory.  FDK took 15 s and MBIR 285 s (peak 8.7 GB) at 748 x 748 x 803, and both volumes are saved.  The
  error came in the first gradient step of the first MBIR-BHC iteration, in the qGGMRF gradient of
  `mbir_bhc/prior.py`, with 38.6 GiB already held.  No MBIR-BHC iteration finished.  So the present image update
  does not fit 40 GB at the paper's size of this scan.  The circuit board (470 x 470 x 253) peaks at 11.4 GB; scaled
  by the sinogram size and by the volume size, the phantom would need about 58 to 92 GB (an estimate, not measured).
  Nothing was resubmitted.  Log and results.json copied to
  /Users/a124601/Desktop/Research_Purdue/Lilly/MAR/IPMR_paper/mbir_bhc_baseline/nsi_scans/.
- circuit_board job 23699794 (started 2026-11-10 01:36 CST, one A100) COMPLETED in 20 min at 470 x 470 x 253: FDK
  13 s, MBIR 89 s (peak 4.1 GB), 10 MBIR-BHC iterations 1058 s (about 106 s each, peak 11.4 GB).  The cost falls at
  every iteration (1.606e7 to 1.450e7).  The coefficients still move at iteration 10: (1,1) 0.086 to 0.303, (0,2)
  -0.057 to -0.200, (2,0) -0.016 to -0.062.  Image change per iteration 1.54% to 0.66%; 46,876 high density voxels.
  New scripts `experiments/nsi_scans/extract_slices.py` (two slices per volume, memory maps, runs on a login node)
  and `plot_slices.py` (nmar env).  Figures `slices.png` and `slices_zoom.png` in
  /Users/a124601/Desktop/Research_Purdue/Lilly/MAR/IPMR_paper/mbir_bhc_baseline/nsi_scans/circuit_board/ (with
  results.json and slices.npz; the volumes fdk, mbir, bhc_10, mask_10 stay on Delta in
  /work/nvme/bjda/zli98/mbir_bhc/out/nsi_scans/circuit_board/).  In the axial slice with the most metal (83) the
  bright streaks next to the metal parts are weaker than in MBIR; over the low density voxels with material
  (MBIR above 0.01 1/mm, median 0.017) the RMS change from MBIR is 0.0031 1/mm, and the mean of the high density
  voxels rises from 0.136 to 0.143.  No comparison with the IPMR image of the board was made.
  `experiments/nsi_scans/README.md` holds both scan results.
- 2026-11-10 10:01 CST: Ziyun said yes to a 1 h job on the interactive H200 partition for the phantom.  Job 23712015
  (nsi_phantom, gpuH200x8-interactive, one H200, limit 1 h, BUDGET_MIN=55, --mem=60G from the job file).  It continues
  from the saved FDK and MBIR volumes and records the peak GPU memory and the time of every iteration.  Scheduler
  estimate at submission: start 2026-11-10 18:59 CST (28 jobs pending and 3 running on that partition).  If it stops
  for its time budget it exits with code 3, and the same command continues it; that needs Ziyun's yes.
- 2026-11-10 11:10 EST: Ziyun asked for the phantom on Gautschi, one H100 (80 GB), burst QOS.  New files in
  `experiments/nsi_scans/gautschi/`: `common_gautschi.sh`, `nsi_scan.sbatch`, `copy_to_gautschi.sh`.  Code on
  Gautschi in ~/PycharmProjects/scripts/2026/1110/mbir_bhc/code/ (mbirtorch as a git archive of 296f738 on
  PYTHONPATH, ahead of the checkout installed in the env /home/li5273/.conda/envs/mbirtorch; the import check on the
  login node passed), logs in .../mbir_bhc/slurm_logs/, volumes in
  ~/Desktop/data/output/2026/1110/mbir_bhc/nsi_scans/nsi_phantom/ (scratch).  Scan:
  ~/Desktop/data/demo_nsi_vert_metal_all_views (1807 radiographs present).  Job 18214401 (ai, -n14, 1 GPU, burst,
  limit 3 h, BUDGET_MIN=172) starts from FDK and MBIR.  At submission the group's three normal slots were taken, and
  the job was pending with reason Resources (17 of 20 nodes fully allocated).  The estimate of 58 to 92 GB means it
  may not fit 80 GB.  The Delta job 23712015 (H200, estimate 18:59 CST) is still queued as a second chance.
- Both phantom jobs started within minutes, in parallel.  Delta 23712015 (one H200) started at 10:06 CST, far
  ahead of the scheduler's estimate of 18:59, ran 52 min and stopped for its time budget before iteration 10 (exit
  code 3, so Slurm shows FAILED): 9 of 10 iterations done, 318 to 354 s each, peak 51.0 GB, cost 1.117e8 after
  iteration 1 and 4.727e7 after iteration 9, coefficient (1,1) 0.183 to 0.440.  bhc_9.npy and mask_9.npy are in
  /work/nvme/bjda/zli98/mbir_bhc/out/nsi_scans/nsi_phantom/; results.json and the log copied to
  .../mbir_bhc_baseline/nsi_scans/nsi_phantom/delta_h200/ and slurm_logs/.  It was not resubmitted.  Gautschi
  18214401 (one H100) started at 11:07 EST on h015: FDK 15 s, MBIR 137 s (peak 8.7 GB), 365 to 409 s per iteration,
  peak 51.0 GB, 7 of 10 iterations done at 11:59 EST.  So the phantom at 748 x 748 x 803 needs 51 GB, below the
  estimate of 58 to 92 GB.  Ziyun had said to cancel the Delta job once the Gautschi job finishes; the Delta job
  ended by itself first, so there is nothing to cancel.
- Estimate for the full-size scans of the IPMR timing study (900 views, full detector; phantom 1467 x 1467 x 1588,
  board 1733 x 1733 x 953), scaled from these runs: about 400 GB (phantom) and 330 to 580 GB (board) on one GPU, and
  about 1 h 40 and 1 h 25 per iteration on one H100 (time follows voxels x views).  The present code runs on one GPU,
  so neither fits.
- Gautschi 18214401 COMPLETED at 12:16 EST after 1 h 9 min (h015, one H100): all 10 iterations, 3945 s in total
  (365 to 409 s each), peak 51.0 GB.  Cost 1.117e8 after iteration 1 and 4.686e7 after iteration 10; coefficients
  (1,1) 0.183 to 0.446, (0,2) -0.059 to -0.124, (2,0) -0.031 to -0.064; image change 7.02% to 0.71%; 1,600,229 high
  density voxels.  The Delta H200 run agrees to four digits at every shared iteration.  Volumes (fdk, mbir, bhc_10,
  mask_10, slices.npz) in ~/Desktop/data/output/2026/1110/mbir_bhc/nsi_scans/nsi_phantom/ on Gautschi (scratch);
  results.json, slices.npz, slices.png and slices_zoom.png in
  .../mbir_bhc_baseline/nsi_scans/nsi_phantom/gautschi_h100/ on the Mac.  What the slices show (axial 262, row 366):
  the bright plastic above and below the largest metal insert is gone and the dark bands from its two ends are
  mostly filled; the metal edges are sharper; a new speckled texture appears in the plastic next to the two ends
  of the insert.  Standard deviation of the plastic voxels (low density, MBIR above 0.01 1/mm; a rough selection):
  axial slice FDK 0.0189, MBIR 0.0147, MBIR-BHC 0.0083 (44% below MBIR); row slice 0.0088, 0.0070, 0.0037 (47%
  below MBIR).  `experiments/nsi_scans/README.md` holds the three phantom runs.
- Phantom against the paper's IPMR image (Ziyun: "Yes, compare").  IPMR volume:
  ~/Desktop/data/output/2026/0319/demo/recon_3_1_demo_alpha1_beta0_gamma0.1.npy on Gautschi (mbirjax, 748 x 748 x
  804).  It has the orientation and units of the mbirtorch volumes, and its slice k + 1 is slice k here (correlation
  of the two MBIR images in the axial slice 0.9997).  New scripts `experiments/nsi_scans/add_reference_slices.py`
  and `plot_comparison.py`.  Figure `comparison_ipmr_zoom.png` in
  .../mbir_bhc_baseline/nsi_scans/nsi_phantom/gautschi_h100/ (MBIR, IPMR, MBIR-BHC, window 0 to 0.04 1/mm).
  Reading: IPMR's plastic is nearly uniform; MBIR-BHC is between MBIR and IPMR, with weaker but visible bright
  regions above and below the largest insert, thin dark bands at the two smaller inserts, and the speckle at the
  ends of the largest insert (its mask marks 25,628 voxels of the axial slice as high density, about 6,800 more
  than are above the threshold).  Standard deviation of the plastic voxels (MBIR above 0.01 1/mm, outside the
  MBIR-BHC mask, below the threshold in every image): axial slice MBIR 0.0141, IPMR 0.0044 (69% below MBIR),
  MBIR-BHC 0.0056 (60% below MBIR, 27% above IPMR); row slice 0.0066, 0.0026, 0.0032 (MBIR-BHC 26% above IPMR).
  With the plastic chosen from the IPMR image instead, MBIR-BHC is 112% and 86% above IPMR.  The order is the same
  on every selection.
- Ziyun said "Yes, commit": the MBIR-BHC_reproduction repo got its first commit 4c109dd on main (39 files; the 20
  tests pass) and was pushed to github.com/ZiyunLiiii/MBIR-BHC_reproduction.  The copies of the code on Delta and
  Gautschi hold the same files except the two comparison scripts on Delta.
- Convergence (Ziyun asked 2026-11-10): neither measured scan has converged after 10 iterations.  On the phantom
  the tenth iteration lowers the cost by 0.94%, changes the image by 0.71%, and changes 264 labels (0.016% of the
  high density voxels, up from 0.0014% at iteration 4).  On the board it lowers the cost by 0.46% and changes the
  image by 0.66%, and the label change jumps between 0.03% and 2.4%.  New script
  `experiments/nsi_scans/plot_convergence.py` draws `convergence.png` in
  `IPMR_paper/mbir_bhc_baseline/nsi_scans/`.  Ziyun said "Yes, commit": the script and two README lines are commit
  63390d4, pushed.
- Longer runs (2026-11-10 afternoon): Ziyun wants both measured scans rerun because 10 iterations are not enough.
  I suggested 30 in total, with the volumes kept at 10, 20 and 30, and they said "ok, submit those jobs with burst
  mode".  Runner changes in `run_nsi_scan.py` (not committed): a call with a larger `--num_outer` continues a run,
  and `--keep_every` (default 10) keeps the volumes of every 10th iteration.  The Gautschi job script has a new
  `smoke` case.  Jobs on Gautschi, one H100 each, burst QOS, submitted about 15:40 EST: smoke 18231582, then
  circuit_board 18231583 (30 iterations from the start, new folder `.../1110/mbir_bhc/nsi_scans/circuit_board/`)
  and nsi_phantom 18231584 (iterations 11 to 30), both with `afterok` on the smoke job.  The phantom's iteration 10
  is backed up in `nsi_phantom/backup_iteration_10/`.  The smoke job passed in 1 min 55 s.  The board job took
  24 min 26 s (about 45 s for each iteration on the H100, peak 11.4 GB), and its first 10 iterations repeat the
  Delta run to every printed digit.  Board at iterations 10, 20, 30: cost 1.4498e7, 1.4101e7, 1.3869e7; cost
  decrease in that iteration 0.46%, 0.17%, 0.12%; image change 0.66%, 0.35%, 0.27%; coefficient of `p_L p_H`
  0.303, 0.326, 0.321 (it peaks at 0.327 near iteration 23); `p_H^2` -0.200, -0.235, -0.252; `p_L^2` -0.062,
  -0.084, -0.101.  The label change still jumps (4 labels at iteration 20, 1232 at 21, 512 at 30).  Results file
  on the Mac: `mbir_bhc_baseline/nsi_scans/circuit_board/gautschi_h100_30it/results.json`.  The phantom job was
  at iteration 19 at 17:06 EST (about 407 s for each iteration).  My two background waiters failed because zsh
  does not split a command kept in a variable, so I replaced them with one that uses a shell function.  The
  phantom job ended at 18:22 EST after 2 h 18 min (20 iterations at 403 to 448 s, peak 51.0 GB).  Phantom at
  iterations 10, 20, 30: cost 4.686e7, 4.498e7, 4.437e7; cost decrease in that iteration 0.94%, 0.21%, 0.10%; image
  change 0.71%, 0.32%, 0.20%; coefficient of `p_L p_H` 0.446, 0.475, 0.487; between 35 and 262 labels change in each
  iteration after iteration 10.  Neither scan has converged at 30 iterations.
- Images at 10, 20, 30 iterations (Ziyun asked for the comparison): slices added on the Gautschi login node with
  `extract_slices.py` and `add_reference_slices.py` (names `bhc_20`, `bhc_30`), figures
  `nsi_scans/<scan>/gautschi_h100_30it/iterations_zoom.png` and `nsi_scans/convergence_30it.png` on the Mac.
  Change of the axial slice, MBIR to 10 / 10 to 20 / 20 to 30: phantom 39.9%, 5.4%, 2.7%; board 10.7%, 4.2%, 2.9%.
  Board: the streaks get weaker with every step, but a speckled texture of bright dots appears on the board at 20
  iterations and grows at 30 (a second strip along the right edge of the board).  Phantom: the bright regions are
  weaker at 20 and 30, and the speckle at the ends of the largest insert stays and gathers into two patches.  IPMR
  is still the cleanest.  Ziyun did not like the log axis for the label change, so `plot_convergence.py` now draws
  it on a linear axis, with a tick at every 5th iteration for a long run.  Uncommitted in the MBIR-BHC repo:
  `run_nsi_scan.py`, `gautschi/nsi_scan.sbatch`, `plot_convergence.py`, and the README section for 30 iterations.
  At 30 iterations the simulations already
  have MBIR-BHC below IPMR in plastic NRMSE on both phantoms (two_rods 0.1099 vs 0.1264, six_rods 0.8323 vs 0.8833).
- To 60 iterations (2026-11-10, 23:38 EST): Ziyun asked "can you submit burst to continue running both phantom
  and circuit till the 60th Iteration".  Gautschi jobs, one H100 each, burst QOS: nsi_phantom 18274908 (limit
  5 h 20, BUDGET_MIN=310, expected 3 h 27 min) and circuit_board 18274909 (limit 45 min, BUDGET_MIN=40, expected
  24 min, `afterany` on the phantom job).  Both continue from iteration 30 with `NUM_OUTER=60`, and the volumes of
  iterations 40, 50 and 60 stay.  `results_iteration_30.json` in each folder is a copy of the results file before
  the continuation.
- Results at 60 iterations (2026-11-11): both jobs COMPLETED with exit code 0.  The phantom took 3 h 26 min 36 s
  (23:38 to 03:05 EST, 401 to 420 s per iteration, peak 51.0 GB), and the board took 23 min 22 s (03:06 to 03:29,
  43 to 60 s per iteration, peak 11.4 GB).  Neither scan has converged at 60 iterations.  Phantom at iterations 40,
  50, 60: cost 4.401e7, 4.377e7, 4.353e7; image change 0.20%, 0.14%, 0.13%; `p_L p_H` 0.494, 0.497, 0.499; 20 to
  295 labels change in each iteration.  The phantom's cost falls by 0.83% from 30 to 40, 0.54% from 40 to 50 and
  0.56% from 50 to 60, so it falls at a steady slow rate.  Board at iterations 40, 50, 60: cost 1.3708e7, 1.3596e7,
  1.3522e7 (falls by 1.16%, 0.82%, 0.55% over each 10 iterations); image change 0.23%, 0.19%, 0.16%; `p_L p_H`
  0.308, 0.297, 0.285; `p_L^2` -0.114, -0.125, -0.134; single iterations still change many labels (747 at 38,
  1,152 at 40, 612 at 50, 193 at 57).  Change of the axial slice, 30 to 40 / 40 to 50 / 50 to 60: phantom 2.5%,
  1.9%, 1.8%; board 2.6%, 2.2%, 1.7%.  Images: 40, 50 and 60 look almost the same as 30 in the display window.
  The phantom's two speckled patches keep their outline, and the board's speckle stays.  Figures on the Mac:
  `nsi_scans/convergence_60it.png` and `nsi_scans/<scan>/gautschi_h100_60it/iterations_zoom.png` (30, 40, 50, 60,
  and IPMR for the phantom); `results.json` and `slices.npz` (with `bhc_40`, `bhc_50`, `bhc_60`) are in the same
  folders.  Ziyun also asked for the phantom at 30 and 40 while the job ran: `iterations_30_40_zoom.png` there.
  The README of `experiments/nsi_scans/` has a section for 60 iterations (uncommitted, like the other changes).
  Greg's nightly burst job 17786680 was still pending with reason Priority at 03:32 EST, after both jobs had ended.
- Viewer of the board (2026-11-11, 13:36 EST): Ziyun asked for an mbirtorch viewer of the circuit board at 20, 40
  and 60 iterations with IPMR.  I first submitted a 1-GPU `ai` job (18325891, cancelled after 42 s), and Ziyun
  stopped me: the viewer needs no GPU.  It now runs on a Gautschi login node with WebAgg, in one ssh connection
  that also carries the tunnel to `localhost:8988`.  Scripts: `4Drecon/4d_viewer/serve_viewer3d.py` and
  `serve_viewer3d_board.sh` (Gautschi copy in `~/PycharmProjects/scripts/2026/1111/board_viewer/`).  The IPMR
  volume is `circ_stable/recon_3_2_horiz_mar_1800_alpha1_beta0.002_gamma0.1.npy` (363 x 363 x 251, mbirjax, auto
  crop); its crop is centered on the 470 x 470 grid of the MBIR-BHC volumes (offset about 53 voxels), and the
  orientation is the same.  Display window 0 to 0.0541 1/mm.
- Board grid mismatch (2026-11-11): Ziyun saw in the viewer that MBIR-BHC (470 x 470 x 253) and the paper's IPMR
  volume (363 x 363 x 251) differ in size and said that a baseline must match IPMR.  Cause: the paper's
  `mar_recon.py` crops the sinogram with mbirjax's `auto_crop_sino_conebeam` (363 channels, 251 rows), and my
  runner used `auto_crop=True` of the mbirtorch NSI reader (470 channels, 253 rows).  I had not checked the board
  against the IPMR volume.  Offset measured on the Gautschi login node with the two MBIR volumes (RMS difference
  over integer shifts): slices 2 (clear minimum), rows 53.5 and columns 53.5 (equal RMS at 53 and 54), so the two
  grids are half a voxel apart in rows and columns, as expected for 363 against 470 voxels.  Crops of `bhc_20`,
  `bhc_40`, `bhc_60` to 363 x 363 x 251 from (row 53, column 54, slice 2) are in
  `~/Desktop/data/output/2026/1110/mbir_bhc/nsi_scans/circuit_board/ipmr_grid/`, and the viewer now shows those
  beside IPMR.  An exact match needs a rerun of the board with `recon_shape` (363, 363, 251) and the one-slice
  shift; not run, needs Ziyun's yes.  The NSI phantom differs by one slice only (803 against 804).
- Volumes for the revision and figures for the professors (2026-11-11 afternoon): Ziyun said the crop is enough
  for now, and asked for the 60-iteration board (cropped) and NSI phantom in `IPMR_paper/Revision_data`, and for
  images of all four datasets with NMAR, NMAR+MBIR and MBIR-BHC at the paper's slices and gray windows (two rows,
  not for the paper).  Phantom offset measured like the board's: slice k of MBIR-BHC is slice k + 1 of the paper's
  grid (RMS 0.0007 against 0.0041 at the neighbours), rows and columns equal, so that grid match is exact.  New
  files: `Revision_data/MBIR-BHC_baseline/circuit_board/bhc_60.npy` (363 x 363 x 251),
  `nsi_phantom/bhc_60.npy` (748 x 748 x 804, one slice of zeros in front) and `README.md` there; the same two
  files are on Gautschi in `<scan>/ipmr_grid/`.  Script `Revision_codes/baseline_comparison.py` draws one PNG per
  paper figure into `Revision_figures/baseline_comparison/` (row 1 the paper's panels, row 2 NMAR, NMAR+MBIR,
  MBIR-BHC).  The MBIR-BHC volumes of the two simulations (iterations 10 and 30) are only on Delta
  (`/u/zli98/mbir_bhc/out/ipmr_simulation/<case>/`), and Delta needs Ziyun's login.  The Mac's disk is 97% full
  and macOS had moved `data_for_MAR_paper/demo/recon_demo_mbir.npy` to iCloud only.  The download did not
  arrive in 10 minutes, so the MBIR panel of the phantom figure reads row 374 of the Gautschi copy
  (`0319/demo/mbir_recon_demo.npy`; the FDK row of that folder is equal to the local FDK file).  Drawn so far:
  `nsi_phantom.png`, `board_axial.png`, `board_coronal.png`.  After Ziyun logged in to Delta, `bhc_10.npy` and
  `bhc_30.npy` of both simulations were copied to `Revision_data/MBIR-BHC_baseline/<two_rods|six_rods>/`, and
  `single_metal.png` and `multi_metal.png` were drawn with MBIR-BHC at 30 iterations.  All five figures are
  done.
- Not done: a comparison of the circuit board with IPMR, and an agreed evaluation of the measured scans for the
  paper.

### 2026-11-09 night (MBIR-BHC: the 2D check against the 2015 paper, submitted on Delta)
Ziyun asked for the 2D check on Delta.  The scripts are in `MBIR-BHC_reproduction/experiments/paper_2d/` (README there).
- Simulation of Section IV-A of the paper: parallel beam, 720 views over 180 degrees, 1024 channels of 0.24 mm, image
  512 x 512 over 250 mm.  Two-material phantom (water disk of radius 90 mm, two aluminium inserts of radius 10 mm, 36 mm
  from the center, read from Fig. 5(a)) and multi-material phantom (eight inserts on a ring of radius 60 mm, read from
  Fig. 7(a), materials of Table VI; PVC is the high density material at the 800 HU threshold).
- Source: spekpy 95 kVp, 12 degree anode, 10.259 mm Al, chosen so that the mean energy is the paper's 56.4093 keV; the
  standard deviation is 14.41 keV against the paper's 14.22.  Attenuation: NIST values held by spekpy.  The true HU of
  the five low density inserts (-184, -92, 89, 142, 594) agree with the axis of the paper's Fig. 8.  Water
  pre-correction: the exact inverse of the water beam hardening function (the paper fits a polynomial).
- Coefficients at the truth (`ideal_coefficients.py`, exact path lengths, least squares): multi-material order 2 gives
  (1,1) -0.0497 and (0,2) -0.0433; the paper's Table VII has 0.00945 and -0.03231.  Two-material order 2 gives -0.0469
  and -0.0229.  On the rays through the high density material p_L is 3.21 +- 0.42 (multi) and 3.54 +- 0.17 (two), so
  p_L p_H is close to a multiple of p_H, the same near-degeneracy as in the small phantom.
- Delta: code in /u/zli98/mbir_bhc/code/ (mbirtorch as a git archive of 296f738), results in
  /u/zli98/mbir_bhc/out/paper_2d/<case>/, logs in /u/zli98/mbir_bhc/slurm_logs/.
- Smoke job 23697694 (interactive partition, one A100): COMPLETED in 2 min 47 s.  At full size, FBP and MBIR take 31 s
  and one MBIR-BHC iteration (20 momentum steps and a mask update) takes 5.3 s.  After 4 iterations from the MBIR image
  the multi-material coefficients are (1,1) 0.0089 and (0,2) -0.0284, near the paper's values and still moving.
- Full cases, 300 iterations of 20 momentum steps from the MBIR image, beta = eta = 1, submitted 2026-11-09 22:06 CST:
  23697759 two_material_order2 (limit 45 min), 23697760 multi_material_order2 (45 min), 23697761 two_material_order3
  (55 min), 23697762 multi_material_order3 (55 min).
- Results (all four COMPLETED in 27 to 32 min, 5.3 to 6.0 s per iteration; copies, `summary.md` and four figures in
  /Users/a124601/Desktop/Research_Purdue/Lilly/MAR/IPMR_paper/mbir_bhc_baseline/paper_2d/, made by
  `experiments/paper_2d/summarize_paper_2d.py`; water RMS error in HU over the water region):
  - Multi-material, order 2: FBP 9.4, MBIR 7.6, MBIR-BHC 5.0 at 10 iterations and 3.2 at 300.  Coefficients
    (1,1), (0,2): 0.0100, -0.0340 at 10 iterations (paper 0.00945, -0.03231), then -0.0069, -0.0377 at 300, moving
    toward the fit with the true image (-0.0502, -0.0430).  PVC mean 1272 HU (MBIR), 1298 (10), 1446 (300), true 1935.
  - Two-material, order 2: FBP 8.9, MBIR 5.9, MBIR-BHC 2.0 at 10 iterations and 3.2 at 300.  Coefficients 0.0115,
    -0.0253 at 10 and 0.0319, -0.0277 at 300, where (1,1) moves away from the fit with the true image (-0.0475).
    Aluminium mean 2577 HU (MBIR), 2604 (10), 2370 (300), true 3563.
  - Order 3: water error 1.7 (two-material) and 1.9 (multi-material) at 10 iterations, then 8.2 and 4.4 at 300.  The
    two-material coefficients grow to (1,1) 1.42 and (0,2) -3.31.  At 10 iterations the multi-material coefficients
    (0.0574, -0.0339, -0.0117, -0.0124, 0.0075) have the signs and sizes of the paper's (0.0392, -0.0304, -0.0073,
    -0.0091, 0.0051).
  - The water mean is within 0.2 HU of zero for FBP, MBIR and MBIR-BHC; the paper's Table IV has -5.8 to -7.5 HU for
    all its methods, so that offset comes from its simulation.
- Reading: the implementation reproduces the paper's coefficients at an early stage (about 10 iterations), and MBIR-BHC
  then beats MBIR in all four cases.  A long run does not settle at one image: the direction of the drift depends on
  the phantom (the two-material phantom has the smaller spread of p_L on the high density rays, 0.17 against 0.42, and
  drifts away from the truth), and order 3 gets worse with iterations.  The number of iterations is therefore a
  setting of the method here, and it needs a rule before the IPMR datasets are run.

### 2026-11-09 night (IPMR revision: Reviewer 3 comment 1, scripts written and jobs submitted on Gautschi)
Ziyun narrowed the plan of the entry below to three tests on two datasets, and asked for the scripts and for jobs on
Gautschi with one GPU per reconstruction.  The datasets are the single-metal simulation (two_rods) and the NSI phantom
at the downsampling of the paper's figures (detector downsampling 2, every 4th view, 748 x 748 x 804).  The six_rods
set and the run with the FDK masks kept are not part of it.
- Folder: IPMR_paper/segmentation_robustness/ (README.md, scripts/).  `seg_perturb.py` holds the segmentations and a
  `Segmenter` that replaces `mjp.segment_plastic_metal` for one run.  `run_seg.py` runs one test on one dataset and
  records the metrics, the thresholds, the mask sizes, theta, and slices after every iteration.  `test_seg_perturb.py`
  has 8 tests on a synthetic volume (pass on the Mac).  Everything uses mbirjax 0.6.15 (`~/venvs/nmar` on Gautschi).
- Test 1 (morph): the metal regions, or the boundary between the object and air, moved by -3 to +3 voxels (simulation)
  and by -2 to +2 voxels (NSI) with a ball.  The boundaries move in the labels of the whole reconstruction and the
  cylindrical mask is applied afterwards.  Otherwise a rod that the mask cuts would lose slices at the cut.
- Test 2 (method): ISO-50 thresholds (midpoint between the histogram peaks of two classes) and a watershed of the
  gradient magnitude for the voxels within 0.25 of the class gap of an Otsu threshold.  k-means was left out because
  it has the objective of multi-threshold Otsu.  A Gaussian mixture was tried on the synthetic volume and dropped: its
  plastic component is narrow (thresholds 0.0184 and 0.0222 for plastic at 0.02), so it labels plastic with small
  artifacts as metal or air.
- Test 3 (threshold): the plastic/metal threshold or the air/plastic threshold moved by +/-0.05, 0.1, 0.2 of the gap
  between the two class means (NSI: +/-0.1 and 0.2 for plastic/metal, +/-0.2 for air/plastic).
- Reference runs: default Otsu, and for the simulation the true masks.  28 simulation runs and 15 NSI runs in all.
- NSI settings: Table II (order 3, beta 0.002, alpha 1, gamma 0.1, 3 iterations).  The paper's image file is named
  beta0, so the default run of this study is its own reference, not the paper's volume.
- Smoke job 18174842 (burst QOS, started in under a minute): completed in 10 min 14 s with every kind of segmentation
  on both datasets.  The default run gives NRMSE 0.1371 after one iteration, the value of the sensitivity study.  On
  the FDK image the Otsu metal mask has 2.1% more voxels than the true mask (Dice 0.990).
- Jobs (normal QOS, one H100 each, submitted 22:05 EST): 18175212 sim ref, 18175213 sim morph, 18175214 sim method,
  18175215 sim threshold, 18175216 nsi ref, and 18175217 nsi morph, 18175218 nsi method, 18175219 nsi threshold, which
  start after 18175216 succeeds.  Outputs: ~/Desktop/data/output/2026/1109/ipmr_segmentation/<sim|nsi>/<test>/.  At
  submission the group's three H100 were taken by another member's jobs (3 h 30 limits), with two older jobs pending,
  so these jobs wait.  The burst QOS would run them at once, at twice the charge and one burst job at a time, and the
  group's nightly burst job starts at 03:00.
- Next: when the jobs finish, copy metrics.json, settings.json and slices.npz to segmentation_robustness/results/,
  fill the actual times into gautschi/job_times.md, make the figure, and write the subsection and the response.

### 2026-11-09 (MBIR-BHC baseline for the IPMR revision: first implementation)
- Purpose: MBIR-BHC (Jin, Bouman, Sauer, IEEE TCI 2015) as a second comparison method for the IPMR revision.  Charlie's
  direction: minimize the paper's cost over the image x, the mask b, and the coefficients gamma, with a closed form fit
  for gamma, gradient descent for x on the mbirtorch projectors (autograd is available), and coordinate descent for b.
  His blueprint is at https://claude.ai/artifact/KkFcGjkMhvdDfW5XSM5um9.
- Code: /Users/a124601/Desktop/Research_Purdue/repository/MBIR-BHC_reproduction (new repo, nothing committed yet).
  `method/mbir_bhc_method.md` states the model, the cost in the scaling of mbirtorch, the three steps, and the
  differences from the paper.  Package `mbir_bhc`: `recon_mbir_bhc`, `fit_bhc_polynomial`, `update_image`,
  `update_mask`, `update_mask_sequential`.
- Image update: the gradient of the data term comes from autograd through `forward_project_differentiable`.  Each
  step divides by a diagonal curvature bound, applies the threshold penalty and x >= 0 in closed form, and is
  accepted only if the cost decreases.
- Mask update: the change in cost for one voxel that changes its label is exact and uses 2 x order back projections
  with powers of the projector coefficients (`coeff_power` 1 to 4 for order 2).  The voxels change in two checkerboard
  groups with a check of the cost.  A version that visits one voxel at a time, as in the paper, exists for small images.
- Momentum (added the same day on Ziyun's yes): `update_image(..., momentum=True)` is the default, FISTA with a
  return to plain steps when a step does not decrease the cost.  The projections are linear in the image for a fixed
  mask, so the gradient at the extrapolated point comes from the graph of the current image, and a step with momentum
  costs the same as a plain step (2 forward and 2 back projections).  `momentum=False` gives plain steps.
- Tests: 20 pass in 12 s on the Mac CPU (32 x 32 parallel beam phantom whose sinogram follows the polynomial model).
- Small phantom results (`experiments/small_phantom/run_small_phantom.py`, default settings, MBIR initial image,
  generating coefficients (-0.05, -0.10, -0.20), true metal value 0.2, cost of the true phantom 160.5):
  - MBIR: RMS error in the plastic 0.0056, metal mean 0.154.
  - Plain steps: 8 x 20 gives cost 150.3 and plastic error 0.0038; 150 x 20 gives 114.2 and 0.0014, gamma
    (-0.159, 0.676, -0.280), metal mean 0.144.
  - Momentum: 8 x 20 gives 130.9 and 0.0025; 150 x 20 gives 110.9 and 0.0018, gamma (-0.192, 0.763, -0.289), metal
    mean 0.139.  The lower cost comes with the higher plastic error.
  - With gamma fixed, momentum reaches the minimum of the image update (202.5) in 199 steps, and 600 plain steps
    reach 206.2.
- The minimum of the cost is not at the truth on this phantom.  The trial `--refit_every_step` (in the script only)
  refits gamma before every gradient step, so the momentum acts on x and gamma together.  It reaches cost 110.0 in
  160 steps and 81.6 in 3000 steps.  The metal mean falls to 0.102 (the threshold is 0.1), gamma (1,1) grows to 1.88,
  and the plastic error goes 0.0014, 0.0028, 0.0036, 0.0019, 0.0011.  Interpretation: p_L is nearly the same for all
  rays through the metal, so the term p_L p_H acts as a second linear term in p_H, and the data do not fix the metal
  value.  The prior lowers it, and the threshold penalty stops it.  The reconstruction therefore depends on the number
  of iterations.  Whether this happens on the paper's phantoms and the IPMR datasets is not known.
- With snr_db = 45 and plain steps, the cost after 150 iterations (644.9) is far above the cost of the true phantom,
  and 30 mask labels differ from the truth.
- Not done: the 2D parallel beam check against the paper (target coefficients 0.00945 and -0.03231 for the
  multi-material phantom, pre-corrected data), values of beta and eta, a rule for the number of iterations, any run
  on the IPMR datasets, memory and time on cone beam data.

### 2026-11-09 (IPMR revision: plan for Reviewer 3 comment 1, the segmentation perturbation test)
Ziyun asked for a plan to address Reviewer 3 comment 1 (revision-v1/response_letter.tex).  The reviewer asks for
perturbation tests of the segmentation, with NRMSE and volume error, and for a statement of the limits when the
segmentation fails.  The plan is proposed and waits for Ziyun's approval.  No script is written and no job is submitted.
- Role of the segmentation (mbirjax preprocess/mar.py and segmentation.py): multi-threshold Otsu with num_metal + 2
  classes gives one plastic mask and the metal masks in every IPMR iteration.  The plastic sinogram p is the scaled
  projection of the plastic mask, and p is used only in the fit of theta.  Each metal sinogram m is the projection of
  the masked reconstruction, and m is used in the fit and is added back to the corrected sinogram.
- Injection: a wrapper replaces mjp.segment_plastic_metal during the run and applies the same error in every
  iteration.  mbirjax 0.6.15 calls the function through mjp, so the technique of sensitivity/scripts/sweep.py works.
- Main set, two_rods on Delta in the environment of the sensitivity sweeps (21 runs): the metal boundary moved by -3 to
  +3 voxels, the plastic outer boundary moved by -3 to +3 voxels, the plastic/metal threshold moved by +/-0.1, 0.2 and
  0.4 of the gap between the plastic and metal means, and three reference runs (default Otsu, true masks, FDK masks
  kept for all iterations).
- Second set, six_rods (9 runs): the metal boundary moved by +/-1 and +/-2 voxels, the Ti/Cu threshold moved by +/-0.2
  of the gap, num_metal = 1, default Otsu, and true masks.
- Recorded after each iteration: plastic NRMSE, SSIM and mean error (Table IV code), plastic and metal volume error
  from an unperturbed Otsu segmentation of the result, the error of the masks in use against the true masks (Dice and
  volume), theta, and the normalization scales.
- Optional: four half-resolution runs of the NSI phantom (metal boundary +/-2 voxels, threshold +/-0.2), compared with
  the default IPMR, because the reviewer's concern is measured scans.
- Output: a folder IPMR_paper/segmentation_robustness/ laid out like sensitivity/, one figure in the style of Fig. 14,
  a red subsection "Robustness to segmentation errors" after Parameter sensitivity that also states the limits, and
  the response.  A new subsection before Computation Cost changes IV-E to IV-F, which two finished responses cite.
- Hypothesis to test: the metal boundary matters more than the plastic boundary, and a metal mask that is too small
  hurts more than one that is too large.

### 2026-11-06 to 2026-11-09 (IPMR revision: Reviewer 1 minor issues 1 and 6)
- Minor issue 1: main.tex before Eq. (10) now says 5-component and gives the general count binom(n+K, K) - 1, both in
  red; the response is in revision-v1/response_letter.tex.  Ziyun made the W -> D change (minor issue 3) and the
  GDT -> GT change (minor issue 4) in the same way.
- Minor issue 6 (Fig. 6(e) has no reference curve): the profile line crosses plastic only, so the true profile is
  constant.  Plastic level of the five saved half-resolution volumes (histogram mode over the volume, data_for_MAR_paper/demo):
  0.0198 to 0.0199 /mm in all five, and the no-metal MBIR median is within 0.5% of the metal-scan recons.  New panel
  with the metal-free plastic value as a dashed reference (mean 0.01990, std 0.00029 /mm over a 100 x 70 block of
  slice 374): Revision_codes/plot_demo_cross_section.py -> Revision_figures/demo_cross_section_plot.{pdf,png}; the
  Overleaf figure is untouched until Ziyun approves.  Along the line IPMR stays between 0.0097 (voxel 36) and 0.031
  (voxel 62) with a plateau of 0.023, FDK falls to -0.060, and MBIR to 0.  The no-metal scan is rotated about the
  vertical axis by roughly 10 to 20 degrees relative to the metal scan, and its insert cavities are air, so a no-metal
  profile along the same line would need a 3D rigid registration (not done).
- Style of the Fig. 6(e) panel decided 2026-11-09: Ziyun chose variant A1 of Revision_codes/profile_style_trials.py
  (single panel, thin colored lines, solid black line at the metal-free plastic value, framed legend at the upper
  left, inset of the IPMR ROI with the red profile line, light dashed grid, single-column width 3.5 in, 8 pt).  Six
  published profile figures and the four trials (A, A1, B, D) are in Revision_figures/style_trials/.  The old panel
  sampled every third voxel and hid the second FDK dip (-0.060 at voxel 64; the plotted voxels 63 and 66 read -0.034
  and -0.020); the new panels draw every voxel.  The final panel is not drawn yet: Ziyun will add NMAR (and possibly
  other baselines) to the figure first, keeping this profile line (slice 374, ROI rows 200-300, cols 400-600,
  column 100).  The NMAR phantom volume on the same 748 x 748 x 804 grid is on Delta only
  (/work/nvme/bjda/zli98/nmar_baseline/out/nsi_phantom/); only its slice 374 along axis 0 is needed for the profile.

### 2026-11-05 (NMAR baseline on Gautschi: one job per dataset of the IPMR paper)
Ziyun asked for NMAR on the four datasets of the paper (two_rods, six_rods, the NSI plastic metal phantom, and the
RP2040 circuit board) on Gautschi, one GPU for about 15 minutes each, with the results saved in an organized way.
- Layout on Gautschi: code `~/PycharmProjects/NMAR_reproduction` (a copy of the Mac repo) with
  `experiments/gautschi/submit_nmar.sbatch` (one sbatch, `DATASET` chosen with `--export`), the job folder
  `~/PycharmProjects/scripts/2026/1105/nmar_baseline/` (slurm_logs, a copy of IPMR_simulation at 14e7913, README),
  and outputs `~/Desktop/data/output/2026/1105/nmar_baseline/<dataset>/` with one `.npy` per method,
  `settings.json`, `slices.png`, the Slurm logs, the sbatch, and a SUCCESS or FAILED marker (the simulations add
  `gdt.npy`, `sino.npy`, `metrics.json`).
- The measured scans run through the new `experiments/run_nsi_scan.py` with the loader settings of the paper's own
  scripts, so the grids match the paper volumes: NSI phantom downsample [2, 2], every 4th view, auto crop
  (748 x 748 x 804, as `output/2026/0319/demo/`); circuit board downsample [4, 4], every 4th view, auto crop
  (363 x 363 x 251, as `output/2026/data_for_MAR_paper/circ/circ_stable/`, made by `scripts/2026/0611/mar_recon.py`).
  Methods: fdk, li, ln, nmar, and for the board nmar_bone (the lower metal class keeps its values in the prior).
  The simulations run at 256^3 with 360 views: fdk, mbir, li, ln, nmar, nmar_mbir.  The runner adds a figure
  against the paper's FDK, MBIR and IPMR volumes when the grid matches.  `reduce_metal_artifacts` now takes a
  precomputed `uncorrected` image, so the four methods share one FDK.
- Environment: mbirjax 0.7.3 dropped `compute_sino_and_params` and `auto_crop_sino_conebeam`, so the Gautschi venv
  `~/venvs/nmar` pins mbirjax 0.6.15, the version of the paper's Delta rerun.  The login node's proxy
  (squid.rcac.purdue.edu:3128) was down, so pip and conda only worked with the proxy variables unset, and conda's
  package cache was corrupted (readline), so the env is a plain venv of the conda module's python.  A separate
  `~/venvs/mbirjax` build (mbirjax 0.7.3 with spekpy) was running on the login node at the same time; it belongs to the IPMR timing study
  (`scripts/2026/1105/ipmr_timing/make_env.sh`).
- Both scan trees on scratch were hollow (1 and 0 radiographs left); restored from depot in 3 min each
  (1807 and 1867 tif), tarballs replaced by symlinks to depot, as in gautschi/restore_datasets.md.
- Jobs submitted 2026-11-05 evening (ai, 1 H100, 14 cores each): 17821763 smoke (two_rods at 64 voxels, 10 min
  limit), then 17821764 two_rods and 17821765 six_rods (15 min) and 17821766 nsi_phantom and 17821767 circuit_board
  (20 min), all afterok on the smoke.
- Why they wait (checked the same evening): AssocGrpGRES is the bouman account's own cap, 3 H100 at once for the
  whole group (`sacctmgr show assoc account=bouman`: GrpTRES gres/gpu=3), not a missing grant.  hdor, lin1311 and
  jhouri held the three, and four longer bouman jobs were ahead in priority (queue age decides, and all ages grow
  alike), so nothing of mine would start before about 4 am on 11-06, while 36 H100 of the ai partition were idle.
  The account may also use QOS `preemptible` (no account cap, usage factor 0.25, priority 0, a normal job can
  requeue it; seven such jobs of other groups were running on ai) and `burst` (priority 100000, never preempted,
  up to 8 GPUs per account, usage factor 2, 8 h at most; unused by the group so far, buzzard's nightly is set to
  it).  The QOS of a pending job can be changed with `scontrol update jobid=... qos=...`, which keeps the ids and
  the dependencies.  Ziyun has not chosen yet.
- ipmr_time_smoke 17821440 and ipmr_time_sim 17821441 in the same queue were the first attempt of the IPMR timing
  study (submitted at 19:33 by its `submit.sh`, before that study moved to Delta; the 4-GPU phantom and board jobs
  of the same chain had been rejected by the cap).  Cancelled at Ziyun's request the same evening.  The Delta
  smoke and sim were not submitted yet, and the Delta `out/` and `slurm_logs/` were empty.

- Moved to Delta the same night at Ziyun's request, because neither QOS passes the Gautschi cap (a two-minute burst
  probe was blocked too and cancelled; the preemptible QOS overrides only the untyped half of the cap, which is set as
  gres/gpu=3 and gres/gpu:h100=3).  The Gautschi chain stays queued on normal as the fallback.  Delta setup: code
  copied with tar over ssh to /u/zli98/nmar_baseline/code/ (NMAR_reproduction and IPMR_simulation at 14e7913), the
  sensitivity-sweep env /work/nvme/bjda/zli98/ipmr_six_rods_pet/env (mbirjax 0.6.15, jax 0.12 with CUDA, spekpy,
  scikit-image) with the repo on PYTHONPATH, experiments/delta/submit_nmar.sbatch (gpuA100x4, one A100, 16 cores,
  60 GB) and submit_nmar.sh (smoke 10 min, simulations 20, scans 45).  The NVMe work filesystem created files at
  about one per minute that evening (the timing study's phantom tarball had 46 radiographs after 57 min; find, df and
  rsync hung in D state) while dd read 665 MB/s and wrote 330 MB/s, so extract_scans.sh unpacks the two tarballs
  into /u/zli98/nmar_baseline/data/ (home, 612 MB/s): board 142 s, phantom 287 s, 1801 radiographs each; a scan job
  waits for the marker file.  The interactive partition holds one job per user (MaxSubmitPU=1, 1 h), so the chain
  uses the batch partition.  The first smoke 23584836 failed because nmar is not installed in the shared env
  (PYTHONPATH fixed); smoke 23585222 passed in 1 min 51 s, two minutes after submission, with the Mac's size-64
  numbers (FDK 0.2935, LI 0.2007, LN = NMAR 0.1940, NMAR+MBIR 0.1721).  Jobs 23585223 two_rods, 23585224 six_rods,
  23585225 nsi_phantom, 23585226 circuit_board; outputs /work/nvme/bjda/zli98/nmar_baseline/out/<dataset>/.
- Results (2026-11-06): all four Delta jobs COMPLETED the same night, 2 to 4 min each on one A100 after queue waits of
  15 min to 1 h, and the Gautschi fallback 17821763-67 was cancelled.  Plastic NRMSE / SSIM of two_rods: FDK 0.1871 /
  0.9273 and MBIR 0.1526 / 0.9627 reproduce Table IV, LI 0.0979 / 0.9759, LN = NMAR 0.0981 / 0.9753, NMAR+MBIR 0.0750 /
  0.9852, against IPMR 0.1264 / 0.9717 in the paper: NMAR is 22% below IPMR and NMAR+MBIR 41% below.  six_rods: FDK
  1.2412 / 0.9551 and MBIR 1.1517 / 0.9700 match the PET rerun of 2026-11-03 (1.2409, 1.1399), LI 1.0550 / 0.9760,
  LN = NMAR 1.0721 / 0.9711, NMAR+MBIR 1.0754 / 0.9709, against IPMR 0.8833 / 0.9751 of that rerun: NMAR is 21% above
  IPMR.  The one-material phantoms favor NMAR because its prior is the exact plastic support, and the plastic metric
  is dominated by the voxels next to metal.  Scans: the phantom (748x748x804) took 3 min 41 s (NMAR 56 s, FDK 18 s)
  and the board (364x364x251) 49 s; they have no ground truth, so the record is the slice figures.  Local copy with
  the tables: Lilly/MAR/IPMR_paper/nmar_baseline/ (README.md, scripts/, delta_report/).  The per-dataset metrics,
  settings, slices.png and logs still have to be fetched, because the Delta ControlMaster socket expired at 00:30
  and a new login needs Duo.  The volumes stay on Delta's NVMe only.
- Fetched 2026-11-06 morning after Ziyun logged in again: the per-dataset metrics, settings, slices.png and logs are
  in the local folder, except the board's settings.json, which the NVMe filesystem has not released (a cp on the
  login node has waited in cl_sync_io_wait since 08:45 CT, and so has the tar of the whole out/ folder; the figures
  came through a detached cp into home).  Scan checks with scripts/scan_stats2.py (numpy only, on a login node) on
  the saved volumes: on the phantom slice with the most metal (265) the RMS of the plastic within 2 mm of the metal
  about the far plastic mean is FDK 0.0399, LI 0.0024, LN = NMAR 0.0138 (NMAR leaves that plastic 67% high); on the
  board slice with the most metal (79) LI turns the plastic next to the metal into air (near mean 0.0026 against
  0.0136), NMAR keeps it 22% high with FDK's near RMS (0.0050), and NMAR with the bone class is the only variant
  below FDK (0.0035).  Plastic volume of the phantom by threshold count: FDK 24153.3 mm^3 (0.11% below the paper's
  VGStudio FDK), LN = NMAR 24393.4, LI 24633.5, against the paper's reference 24697.2 (MBIR 24342.9, IPMR 24697.1),
  so NMAR recovers 44% of what FDK misses and LI 88%.  Figures of those slices with a zoom around the metal:
  <dataset>/slices_<dataset>_{most_metal,center}_z<k>.png (scripts/plot_scan_slices.py on the npz slices in
  scan_stats/slices/).  The figures agree with the numbers: on phantom slice 265 NMAR keeps a faint copy of FDK's pattern (bright haze
  above and below the metal, dark wedges at its sides) while LI is clean; on the board LI blacks out the plastic
  between the metal parts, NMAR leaves blocky gray patches there, and NMAR with the bone class looks like FDK
  without the streaks.
- 2026-11-08: Ziyun wants NMAR (not LI or LN) added to the paper's comparisons; the code keeps LI and LN.  The simulation
  and board NMAR volumes were copied to IPMR_paper/Revision_data/nmar_baseline/ (two_rods fdk.npy and gdt.npy would not
  read from Delta's NVMe; the paper folder has both).  Comparison figures GT/FDK/MBIR/NMAR/IPMR on slice 128:
  nmar_baseline/<phantom>/comparison_<phantom>_z128.png (scripts/plot_simulation_comparison.py).  Shape check against
  data_for_MAR_paper: both simulations match (use six_rods_pet_rerun for the multi-metal row); the NSI NMAR run
  matches the paper FDK to 1e-4, and its nmar.npy and metal_mask.npy were copied to Revision_data the same day; the board NMAR is 364x364x251 against
  the paper's 363x363x251, a half-voxel grid shift, so it needs a rerun on the paper grid (Ziyun: not now).  A rerun with every 8th view (Delta job 23657207,
  out/circuit_board_v8, 58 s; DATASET=circuit_board_v8 added to experiments/delta/submit_nmar.sbatch, not committed)
  still gave 364x364x251, and its FDK is further from the paper FDK (15.8% after the half-voxel shift, against 7.9%
  for 450 views), so the view count is not the cause and the paper used at least 450 views.  Ziyun's decision: the board NMAR goes into
  one slice comparison figure only, not a table, so the 450-view run (364 grid, nmar_bone) is used as it is.
- 2026-11-08: revised Figs. 3, 4, 5, 6, 12, 13 with an NMAR panel.  Scripts in IPMR_paper/Revision_codes
  (fig<N>_*.py, each a copy of the script that made the paper figure, plus make_previews.py), panels as separate PDFs
  in IPMR_paper/Revision_figures/fig<N>_*/ and previews in Revision_figures/previews/.  Source scripts: Fig. 3
  v2_code/plot_simulation_2_metal_zoomedin.py (z 128), Fig. 4 v2_code/plot_simulation_6_metal_zoomedin_pet_rerun.py
  (PET rerun data, z 128), Fig. 5 v2_code/plot_demo.py (slice 374 after rot90), Fig. 6 v4/plot_demo_zoomedin.py
  (slice 374, rows 200-300, cols 400-600, profile at col 100), Fig. 12 v4/plot_circ_zoomedin.py (z 105, rows
  115-280, cols 45-160), Fig. 13 v2_code/plot_circ_zoomedin.py (index 136 on axis 1, rows 80-320, cols 40-140).
  The regenerated panels match the paper panels (Figs. 3 and 13 pixel for pixel; Fig. 4 differs only by the PET data).
  The paper itself was not changed.
- 2026-11-08: NMAR with a final MBIR reconstruction (15 iterations max) on the two real scans, submitted on Delta.
  The simulations already had nmar_mbir.npy.  run_nsi_scan.py gained the methods nmar_mbir and nmar_bone_mbir, and
  submit_nmar.sbatch the datasets nsi_phantom_mbir (fdk, nmar_mbir) and circuit_board_mbir (fdk, nmar_mbir,
  nmar_bone_mbir), with the views and downsampling of the NMAR runs.  Jobs 23673962 (phantom) and 23673963 (board),
  one A100 on gpuA100x4, 1 h 30 limit, outputs in /work/nvme/bjda/zli98/nmar_baseline/out/<dataset>/.  The code
  changes are uncommitted in NMAR_reproduction (with the earlier circuit_board_v8 edit), and copied to Delta.
  The 1 h 30 limit kept both jobs out of backfill (estimated start next noon), so at Ziyun's request the phantom
  limit was cut to 45 min and the board job was moved to gpuA100x4-interactive with 30 min (23673963 cancelled,
  now 23675655).  Both started within a minute, at 22:55 CST on 2026-11-08.
  Both COMPLETED (phantom 8 min 54 s, final MBIR 420 s; board 2 min 50 s).  Copied to Revision_data/nmar_baseline:
  circuit_board/nmar_mbir.npy and nmar_bone_mbir.npy (364x364x251, like nmar_bone) and nsi_phantom/settings_mbir.json.
  The phantom volume first stalled at 0 bytes on dt-login02 (the NVMe stall); after a new login on 11-09 it was
  read through `ssh delta "ssh dt-login01 cat <file>"`.  All NMAR+MBIR results are now on the Mac:
  nsi_phantom/nmar_mbir.npy (748x748x804), circuit_board/nmar_mbir.npy and nmar_bone_mbir.npy (364x364x251), plus
  settings_mbir.json and slices_mbir.png in each folder; the three volumes match the Delta MD5 sums.
- 2026-11-09: NMAR+MBIR panels added to the revised Figs. 3, 4, 5, 6, 12, 13 (after NMAR; the board uses
  nmar_bone_mbir cropped to 363).  The same Revision_codes scripts now also write nmar_mbir*.pdf into each figure
  folder; Fig. 6 also writes demo_zoomed_rois_1x6_with_nmar_mbir.pdf and demo_cross_section_plot_with_nmar_mbir.pdf
  (NMAR+MBIR in tab:brown).  The NMAR-only panels were rerendered pixel for pixel identical.  make_previews.py writes
  previews/<fig>.png (NMAR set) and previews/<fig>_with_nmar_mbir.png.  ROI stats of NMAR+MBIR: two rods mean
  0.021365, var 4.8e-10; six rods mean 0.035382, var 3.4e-5 (NMAR: 0.021364 / 3.4e-10, 0.035383 / 2.8e-5).

### 2026-11-05 (NMAR baseline for the IPMR paper: pseudo code and implementation)
Ziyun asked for NMAR (Meyer et al., Med. Phys. 37(10), 2010) as a baseline for the IPMR paper: first the pseudo code in
`method/`, then the implementation, in the new repository `/Users/a124601/Desktop/Research_Purdue/repository/NMAR_reproduction`
(GitHub ZiyunLiiii/NMAR_reproduction, empty before this work).
- `method/nmar_pseudocode.md` states the method, the two comparison methods of the paper (MAR1 linear interpolation,
  MAR2 length normalization), the settings the paper reports, and the choices of the reproduction.  Choices: units
  1/mm with air 0 and soft tissue set to its class mean (the paper uses HU with air -1000 and tissue 0); the bone
  class is off by default, because the plastic metal phantoms have no third material; the metal voxels of the prior
  take the soft tissue value; the Gaussian smoothing before the segmentation takes no values from the metal voxels
  (a plain Gaussian puts a bright ring around each metal part into the prior); the normalization floor is 1e-3 of
  the prior sinogram maximum and the same bounded denominator is used in both directions, so the corrected sinogram
  equals the input outside the trace; thresholds default to multi threshold Otsu with num_metal + 2 classes, which
  is the IPMR segmentation; a metal mask can be passed in so NMAR and IPMR share one mask.
- Package `nmar/`: `sinogram.py` (metal trace from the forward projection of the mask, vectorized linear
  interpolation along channels per view, normalized correction), `prior.py` (Otsu thresholds, masked smoothing,
  prior image), `pipeline.py` (`nmar`, `mar_li`, `mar_ln`; FDK by default at every step as in the paper, MBIR as an
  option for any step, optional MAR1 precorrection, optional trace dilation).  It runs on mbirjax, the projector and
  FDK of the IPMR paper, so the comparison changes only the correction.  Environment `~/anaconda3/envs/nmar`
  (python 3.12, mbirjax 0.7.3, jax 0.12, spekpy 2.5.4, scikit-image 0.26), made today because mbirjax_ref stays reserved.
- Tests (`tests/test_nmar.py`, 10 pass in 8 s): interpolation values, the identity outside the trace, the prior
  classes, the trace coverage, automatic thresholds on a plastic metal phantom, and an end to end check on a
  120 view cone beam phantom (plastic 0.02, dense insert 0.05 next to a rod of 0.1 /mm, which is about aluminum at
  90 kV).  With the true prior the corrected sinogram equals the metal free sinogram exactly (error 0).  With the
  FDK prior the relative RMS error inside the trace is 2.1% for NMAR and 8.7% for linear interpolation, and the
  insert's image RMS error falls from 0.0078 to 0.0047.  A first phantom with a rod 25 times the plastic and 72
  views gave NMAR 7.5% against LI 6.7%, because FDK of that scan has 55% per voxel streak error and the bone class
  keeps those values; the paper's advantage needs a usable uncorrected image.
- With one material plus metal, the NMAR prior is a scaled binary object mask, so NMAR equals MAR2 exactly (the
  paper says MAR2 is exact in that case).  The smoke run at 64 voxels confirms it (identical metrics).  NMAR differs
  from MAR2 only when a bone class is on.
- `experiments/run_simulation.py` rebuilds the IPMR two_rods or six_rods scan through the IPMR_simulation code
  (spekpy spectrum, beam hardened sinogram) at any size, runs fdk, mbir, li, ln, nmar, nmar_pre, nmar_mbir, and
  scores them with the paper's plastic NRMSE and SSIM plus the whole volume NRMSE; it saves volumes, metrics.json,
  settings.json, and a slice figure.
- two_rods at 128 voxels (360 views, Otsu metal mask with 83% overlap of the true rods, FDK at every step unless
  said, CPU on the Mac; plastic NRMSE / plastic SSIM / whole volume NRMSE / plastic mean against 0.02189):
  FDK 0.2345 / 0.8808 / 0.3671 / 0.02150 (8 s); MBIR 0.1875 / 0.9278 / 0.3177 / 0.02170 (237 s);
  LI 0.1501 / 0.9466 / 0.3555 / 0.02095 (19 s); LN 0.1481 / 0.9473 / 0.3552 / 0.02104; NMAR 0.1481 / 0.9473 /
  0.3552 / 0.02104 (19 s, identical to LN, and identical with the MAR1 precorrection); NMAR with an MBIR final
  reconstruction 0.1275 / 0.9672 / 0.3522 / 0.02147 (158 s).  NMAR lowers the plastic NRMSE of FDK by 37%, and
  NMAR with MBIR lowers that of MBIR by 32%.  The whole volume NRMSE stays near 0.35 for every method, because the
  reinserted FDK metal values hold most of the squared error.  Caution for the paper: a one material phantom is the
  case where length normalization is exact, so the two_rods simulation favors NMAR by construction; the real scans
  with several materials are the fair test.  Outputs in the session scratchpad only (sim_two_rods_128).
- Nothing is committed.  Files ready to stage: method/nmar_pseudocode.md, nmar/*.py, tests/test_nmar.py,
  experiments/run_simulation.py, README.md, requirements.txt, pyproject.toml, .gitignore.

### 2026-11-05 (SOR: prior-art literature search)
Ziyun asked whether anyone has done what SOR does.  Five parallel searches ran (CT and rotating-sensor tomography;
dynamic MRI and the UNFOLD lineage; the same mathematics in other fields; iterative reconstruction with subspace
constraints; patents, exact phrases, and conference venues), plus the lists of papers citing SMART-RECON,
eSMART-RECON, Willis and Bresler 1995, UNFOLD, TIMBIR, multi-slice fusion, and RETROICOR from Semantic Scholar.
The eSMART-RECON and time separation technique papers were read in full.
Result: no paper or patent builds a temporal nuisance basis from the view angle of a tomographic frame, and none
removes such a basis from a sequence of windowed reconstructions.  The same operation exists elsewhere with another
phase variable: RETROICOR (Glover 2000: per-voxel fit to two harmonics of the measured cardiac and respiratory
phases, mean kept, fit subtracted; Hu 1995 states that the fit does not rely on periodicity), half-wave-plate
synchronous signal removal in CMB polarimetry (MAXIPOL 2007, NIKA 2017: eight harmonics of the plate angle), the
scan-synchronous template of BICEP2, time synchronous averaging and order tracking in vibration analysis, sinusoid
regression of line noise in EEG, and the Frisch-Waugh-Lovell residual maker.  The same artifact is treated in CT by
other means: partial scan artifacts of perfusion CT (Primak 2007 synchronizes the ECG to the gantry; PSAR 2009; TSFF
2012; Mayo and Siemens patents), eSMART-RECON 2020 (SVD components whose temporal spectrum peaks at n / (2 t_s) are
dropped; needs the back-and-forth sweeps, never uses the angle, has no non-periodic case), RSTAR4D 2024 (streaks
that rotate with the phase in 4D CBCT, a CNN with circular temporal padding), ResyncCT 2022, and the synchrotron
papers that record the once-per-turn jitter of sliding-window frames and tolerate it (tomoscopy 2021) or read it as
sample motion (DYRECT 2025).  In dynamic MRI the artifact is handled by the UNFOLD lineage, radial UNFOLD, DISPEL
2017 (which states that golden-angle ordering defeats UNFOLD and DISPEL), and the period-matched median filter of
Frahm's group; all need a periodic schedule, which is the DCT filter under other names.  The projection as a
constraint has a theory paper: spotlight inversion (Calvetti, Hyvönen, Kolehmainen, Somersalo 2025) and the EIT and
DOT projection papers of the same group (projection equals the limit of an uninformative prior, not a
marginalization; a low-rank projector is their d < 2p).  The d < 2p variant itself has loose precedents only
(ZapLine, optimal basis sets, constrained PCA).  Novelty the search supports: the basis is built from the sensor
angle, so no periodicity is needed; 4D CT frames from a continuous rotation; the projector as a constraint agent in
the consensus loop; the eigenproblem inside the harmonic span.
Review README.md (ten sections, each item with a verification level: text, abstract, or snippet) and prior_art.bib
(about 110 entries, unverified details marked): /Users/a124601/Desktop/Research_Purdue/Lilly/4DCT/Slides/2026/1105/Claude outputs/sor_literature/.
Not text-searched: the Fully3D 2021 proceedings and the ICTMS abstracts.  Wiley and IEEE full texts were read only
through mirrors or PubMed Central.

### 2026-11-04 (the same 60 degree runs on the measured 4D phantom Phantom_30s_Run1, submitted on Delta)
- Ziyun asked for the same jobs on the measured phantom.  Added the per-frame MBIR, because the real scan has no 60
  degree MBIR yet.  Full resolution (sinogram 2400 x 728 x 260, grid 260 x 260 x 728), nominal channel offset -1.33845
  (the NSI loader's default; the script stops on any other), 199 frames of 24 views, the SimRack-1 settings.
- The NSI scan (2.5 GB) was copied from Gautschi depot to /work/nvme/bjda/zli98/real60/scan in 153 s (MD5 of all 2475
  files match).  New script run_real60.py (prep, fdk, mbir, mace_dct, mace_sor), reusing run_mace60.py and
  run_frame_mbir.py; no ground truth, so it saves center slices and the frame Gram matrix.
- MACE4D at full resolution needs about 400 GB of host memory (176 GB for 99 frames in job 17144248), more than the
  256 GB of a gpuA100x4 node, so MACE runs on half of a gpuA100x8 node (4 A100 80 GB, 600 GB; 1.5x the billing).
- Jobs (19:06 CST): 23539419 prep (interactive, 1 A100, 50 min: load, FDK, strength, MBIR smoke on 4 frames, MACE-SOR
  smoke on 24 frames), then 23539420 MACE-DCT and 23539421 MACE-SOR (gpuA100x8, 2 h), 23539422 MBIR (gpuA100x4, 2.5 h).
  README section "FDK, MBIR, and MACE4D of the measured 4D phantom in 60 degree frames: design".

### 2026-11-04 (SOR: FDK, MACE-DCT and MACE-SOR of the 60 degree frames, submitted on Delta)
- Ziyun asked for FDK, MACE4D with the DCT filter, and MACE4D with SOR p = 6 of the 60 degree frames (SimRack-1 cut
  into 199 frames of 24 views, 12 fpr), on Delta with 4 GPUs, to compare FDK, MBIR (10-29), MACE-DCT, and MACE-SOR.
  Gautschi scratch could not be read from any login node on 11-04 ("Cannot send after transport endpoint shutdown"),
  so the MBIR volumes and grams.npz are out of reach for now; the MBIR scores are in results/arc60 on the Mac.
- New script run_mace60.py (methods fdk, mace_dct, mace_sor), with the settings of the SimRack-1 baselines of 10-05
  and 12 fpr.  FDK is the MACE4D initial image; both MACE4D runs start from it and use the denoiser sigma_noise and
  sigma_x that MACE4D with the DCT filter estimates from it, so the filter is the only difference.  SOR enters MACE4D
  by replacing mbirtorch.mace4d.temporal_filter_matrix (as on 10-20).  Checked on the Mac with the real SimRack-1
  model: frames and centers match the dataset, the SOR matrix equals the post-MBIR SOR p = 6 (11 directions), the DCT
  at period 12 removes 17, and pinning sigma_x turns auto-regularization off.  Each run writes grams.npz in the format
  of run_frame_mbir.py.
- Delta jobs (18:27 CST): 23537605 prep (dataset, FDK, strength, MACE-SOR smoke on 24 frames, 1 iteration; 1 A100,
  interactive partition, 30 min), 23537606 MACE-DCT and 23537607 MACE-SOR (4 A100 each, 1 h 40 min, afterok on the
  prep).  Outputs in /work/nvme/bjda/zli98/sor_random_angle/arc60/{fdk,mace_dct,mace_sor_p6,smoke_mace}.  README
  section "FDK and MACE4D on the 60 degree frames: design" in Slides/2026/1027/Claude outputs/sor_random_angle.

### 2026-10-31 (FuSe2 workshop deck on 4D CT)
Built a 10-minute deck for the FuSe2 (NSF Future of Semiconductors) workshop: `Lilly/4DCT_FuSe2.pptx`.
It follows the story conventional FDK, per-frame MBIR, 4D MACE, 4D MACE + SOR, then parallel computing.
The MBIRTorch QR code is on the 4D MACE, parallel computing, and summary slides.
The deck keeps four slides of `Lilly/4DCT_presentation.pptx` (title, trade-off, multi-slice fusion, closing) and adds six.
The template itself is unchanged.
Five new GIFs and their scripts are in `Slides/2026/1031/Claude outputs/fuse2_deck/` (README there): the scan
animation, FDK vs MBIR, the 2 x 2 comparison of the four methods on Phantom_30s_Run1, the angle-locked shift with
and without SOR, and a replay of one MACE iteration on 4 H100 GPUs.
Facts used: the scan takes 80 views/s at 2.5 deg/view (one turn 1.8 s, a new frame every 0.3 s); the RMS shift of the
static parts is 0.604 voxel for 4D MACE and 0.023 voxel for 4D MACE + SOR (row component, z = 364); the SOR order
numbers are the 10-29 deck's per-frame MBIR + SOR results.
SOR code was not found in mbirtorch on any local branch.  Ziyun chose to keep the slides saying that MBIRTorch holds
the 4D and SOR code, so SOR must be pushed before the talk.  The deck was checked only as a LibreOffice render, not in PowerPoint.
Revision (v2, `Lilly/4DCT_FuSe2_v2.pptx`, because v1 was open in PowerPoint): the scan GIF now shows only the
scanner turning while the object moves (Ziyun: the frame view was too complicated), and the scan slide comes
before the "Why 4D CT?" slide, so the concept comes before any CT images.  Slide 9 now uses Ziyun's queue GIF from
`1001/Claude outputs/mace4d_queue_gif/` with its off-white background set to white.  `Lilly/4DCT_presentation.pptx`
was gone at the rebuild, so `build_deck.py` now reads a copy in `fuse2_deck/template/`.
Second revision (Ziyun's story, same v2 file): the trade-off slide now says that one full turn per frame blurs,
asks whether a short time window helps, and says that FDK on a third of a turn gives limited-angle artifacts (noise,
jitter, shading).  The MBIR slide says that the prior favors smooth images, that this regularization makes the
problem less ill-posed and lowers the noise, and that the frames are still not very clean and still jitter.  The
template's bottom GIF has 99 frames of 120 degrees; its old text said 60 degrees.
Third revision: slide 2 now pairs the scan GIF with a new 3D GIF (`make_volume4d_gif.py`, `gifs/volume_4d.gif`):
the 3D volume of the moving rack and gear, and a strip that collects six volumes along a time axis as the 4D data.
It is a matplotlib drawing, in step with the scan GIF.  No full 3D phantom volumes are on this Mac.
Fourth revision: a new slide 4, "From Views to 4D Frames" (`make_windows_gif.py`, `gifs/views_to_frames.gif`),
right before the trade-off slide.  Views (ideal projections of the drawn rack and gear) fill a row as the scanner
turns; each 120 degree window gets an arrow to its frame, an ideal image at the middle of the window; a new window
every 60 degrees.  The deck now has 11 slides.
Fifth revision: Ziyun prefers PowerPoint animations, so slide 4 is now built from shapes and pictures
(`fuse2_deck/views_to_frames/*.png`) with click animations written as p:timing XML by `build_deck.py`
(`add_click_animations`): five clicks, each showing a window's new views, its bar and arrow, and its frame.  The
slide XML passes pml.xsd, and LibreOffice reads all 45 effects; not yet played in PowerPoint.
Sixth revision: the trade-off slide (slide 5) has four clicks that follow Ziyun's talk (full-turn GIF and box,
question, short-window GIF and box, closing line).  "Why 4D CT?" (slide 3) now shows the drawn rack and gear as a
3D volume at three moments (`make_filmstrip3d.py`, `filmstrip_3d.png`) instead of real phantom frames.  Ziyun numbers
slides without the title slide, so their "slide 4" is deck slide 5.
Seventh revision (`Lilly/4DCT_FuSe2_v3.pptx`): the two template GIFs on slide 5 had no loop block, so they played
once and the bottom one had stopped by its click.  v3 is Ziyun's PowerPoint save of v2 (slide 5 moved: boxes left,
GIFs right, seven clicks) with both GIFs set to loop (`gifutil.loop_forever`, `loop_deck_gifs.py`) and the notes
matched to the clicks.  `build_deck.py` now writes v3 and reproduces Ziyun's slide 5.  v2 was left as saved.
Eighth revision (`Lilly/4DCT_FuSe2_v4.pptx`, built): the SOR slide no longer shows the angle-error GIF.  It splits a
reconstruction into the moving object plus sensor-related artifacts (ideal images, `make_sor_figures.py`), with angle
dials in the window colors, four clicks following Ziyun's story, and one line of the simulated NRMSE results.  The
results GIF now has FDK with 360 deg per frame, taken from `0702/fdk_144.gif` and calibrated on the static parts.
Ziyun's v3 edit of the MACE slide (diagram and QR moved) is ported into the build; v3 was left as saved.
Ninth revision (v4 rebuilt): at Ziyun's request the SOR slide is now in words, four clicks chained by arrows (sensor
characteristics -> artifacts blend in -> remove the sensor components -> SOR, "an algorithm we are developing"), with
a "Next: results on a real scan" line; no pictures and no simulated NRMSE.  The summary now says SOR is in development.
Tenth revision (`Lilly/4DCT_FuSe2_v5.pptx`, built; v4 left as Ziyun saved it): ported Ziyun's v4 edits with smoother
language (MBIR slide: optimization-based, less data than a 3D scan, regularize along time; MACE slide: 3D denoisers on
space-time volumes, data-fitting model) and Ziyun's new slide 8, "Step 2: 4D MACE Result", which now shows 4D MACE
without dejitter (`real_nofilter.npz`) beside an enlarged view of static parts with dashed average edges
(`gifs/mace_jitter.gif`, `make_recon_gifs.make_jitter_gif`).  12 slides.  `build_deck.py` now deletes unused template
slides after adding new ones, because python-pptx otherwise reused the part name slide12.xml.
Eleventh revision (`Lilly/4DCT_FuSe2_v6.pptx`, built; v5 left as Ziyun saved it): ported Ziyun's v5 edits (MACE result
caption without the number, results text, parallel slide QR and caption, summary bullet).  All speaker notes are now a
spoken script in `scripts/speaker_notes.py` (about 1,230 words, 9.5 min): thanks Mingqi (translation CT) at the start,
transitions between slides, [Click] marks matching the animations, and at the end MBIRTorch (all our code, open source
with documentation) and the hand-off to Jingsong (view selection).
Twelfth revision (`Lilly/4DCT_FuSe2_v7.pptx`, made from Ziyun's saved v6; v6 left as saved): the titles drop "Step N:"
(MBIR, MACE, and SOR are successive methods, not stages of one pipeline): "Model-Based Iterative Reconstruction (MBIR)",
"4D MACE with Multi-Slice Fusion", "4D MACE on a Real Scan", "Sensor Orthogonal Reconstruction (SOR)".  Ziyun's v6 notes
and results-slide highlight box (four clicks, panel by panel) are ported into the build (`speaker_notes.py`, exit effects
in `add_click_animations`); a fresh build matches v7.

### 2026-10-29 (SOR: 60 degree arc datasets in three orders, submitted from a forked session)
- Ziyun asked the forked session for the 10-27 random-angle test with 60 degree frames: 24 views, a new frame every
  12 views (12 frames per rotation, 50% overlap), 199 frames, in the periodic, shuffled (seed 20261028), and random
  (seed 20261027) orders.  DCT at period 12; SOR with p = 3 and p = 8 saved; SOR scored at p = 3, 4, 6, 8 from the
  Gram matrices.  With 12 distinct angles SOR p = 8 equals SOR p = 6 in the periodic and shuffled orders (11
  directions); in the random order it removes 16 of 198 directions.
- The run has its own snapshot of the 10-27 scripts (with the --views_per_frame option of the other session), its own
  datasets (sor/datasets/arc60_orders), and its own outputs (output/2026/1029/sor_arc60), because the other session
  was editing the shared scripts at the time.  README and scripts: Slides/2026/1029/Claude outputs/sor_arc60.
- Gautschi jobs 17442971 (smoke), 17442972 (simulation array), 17442973 (MBIR array, 2 GPUs per order), 17442974
  (filtering, figures, GIFs), submitted at 01:23 as a chain while ai was full (897 jobs pending).  Ziyun's rule: if
  they have not run by 3 am, cancel them and submit to Delta.  (Ziyun skipped Delta at about 01:30, then logged into
  Delta at 02:00 and restored the rule.)  stage_delta.sh copied the scripts, the SimRack-1 code archive, its geometry,
  and its ground truth to /work/nvme/bjda/zli98/sor_arc60/ in 56 s (MD5 checked, imports checked on the login node),
  and a check runs at 03:02 that cancels the pending Gautschi jobs by ID and runs submit_delta.sh.  The delta login
  script now connects to one login node (dt-login02), and the shared connection is named after it, so plain
  `ssh delta` does not find it.
- 03:02: no job had started, so 17442971-4 were cancelled by ID.  submit_delta.sh then hung: the connection to
  dt-login02 stayed up (keepalives answered), but no command returned for over 12 min, including the other session's
  `hostname`.  The chain was resubmitted on Gautschi at 03:15 as 17448863 (smoke), 17448864 (sim), 17448865 (MBIR),
  17448866 (filter).  The hung Delta submission was left running; if it goes through, cancel whichever copy has not
  started.  Lesson: cancel on one cluster only after the other cluster has confirmed its jobs.
- 07:21: the smoke job 17448863 passed (started 07:18, 3 min 8 s).  The ground truth of its odd frames matches
  SimRack-1 exactly, and its 6-frame MBIR has NRMSE 0.475 on average, at 13 to 22 s per frame.  At 07:24 the
  simulation array 17448864 was pending behind 859 ai jobs (Slurm's start estimate 2026-11-06).  At 07:25 the shared
  Delta connection refused new sessions, so Delta needs a new login by Ziyun before it can be used or checked.
- 09:28: Ziyun logged into Delta again.  No JOBS.txt and no Delta job existed, so the 03:03 submission never ran.
  At 09:29 the chain was submitted on Delta as 23319029 (smoke), 23319030 (sim), 23319031 (MBIR), 23319032
  (filter), and the Delta smoke job started at once.  A watcher on the Mac cancels by ID the chain of the cluster
  whose simulation starts second (until 10-30 12:00); it cancels nothing if a simulation or the Delta smoke fails.
- 09:33: the Delta smoke job passed (3 min 25 s, NRMSE 0.475 as on Gautschi), and the Delta simulation started, so
  the watcher cancelled the Gautschi chain 17448864-6.  The run goes on Delta only, with outputs in
  /work/nvme/bjda/zli98/sor_arc60/.  (The other session's job 17443031 had finished at 07:30 on its own.)
- 10:58: the Delta chain finished, and every job completed.  NRMSE over all voxels, MBIR / DCT / SOR p = 3 /
  SOR p = 8: periodic 0.4439 / 0.3244 (-26.9%) / 0.3330 (-25.0%) / 0.3106 (-30.0%); shuffled 0.4437 / 0.4334
  (-2.3%) / 0.3332 (-24.9%) / 0.3119 (-29.7%); random 0.4482 / 0.4359 (-2.7%) / 0.3421 (-23.7%) / 0.3223 (-28.1%).
  All four expectations held: MBIR error larger than with 120 degree frames (0.331 to 0.333); p = 8 leaves no
  static angle error in the periodic and shuffled orders; random damage 2.9% at p = 3 and 7.6% at p = 8, against
  6/198 and 16/198; DCT helps only in the periodic order.  The periodic dataset matches the other session's 60
  degree frames cut from SimRack-1 to 1e-4.  Ghost at p = 8: +23% / +43% / +68%.  Tables, figures, GIFs, logs,
  and Gram matrices copied to results/ (MD5 checked) and to the Gautschi output folder; the datasets and volumes
  (90 GB) stay on Delta.  The other session then installed its Delta login change (11:02).

### 2026-10-29 (SOR: per-frame MBIR of SimRack-1 with 60 degree frames, periodic only, submitted)
- Ziyun first asked for 45 degree frames in all three settings; I built and submitted that (18 views, a new frame
  every 9 views, 265 frames; jobs 17442536-9), and Ziyun dropped it before any job ran ("45 / 22.5 is not good").  The
  jobs were cancelled while pending, and their job files were removed.
- The run now: the regular per-frame MBIR of the SimRack-1 scan cut by construct_time_frame_models(model,
  frames_per_rotation=12, frame_overlap_factor=2): 199 frames of 24 views (60 degrees), a new frame every 12 views.
  One 4D volume, the periodic setting.  DCT at period 12 and SOR with p = 3 and p = 6 are applied and saved.  New
  script make_frames_dataset.py writes the frames as a dataset with the ground truth at the frame center times (the
  99 odd frames are compared with the SimRack-1 ground truth).  Code, files, and the job are in the README of
  Slides/2026/1027/Claude outputs/sor_random_angle, section "60 degree frames cut from the SimRack-1 scan".
- Gautschi job 17443031 (run60.sbatch, 2 GPUs, smoke test of 6 frames first) was pending at 01:23 with ai full
  (897 jobs pending).  Ziyun's instruction: if it has not started by 3 am, cancel it and run run60_delta.sbatch on
  Delta.  The Delta connection was closed at 01:25; Ziyun was asked to run `delta`.
- A forked session runs the 60 degree arc datasets in all three settings on its own (scripts/2026/1029/sor_arc60,
  output 2026/1029/sor_arc60, jobs 17442971-4).  It shares no files with this run.
- Delta fallback staged at 02:05: the scripts, the SimRack-1 simulator code (code/simrack1_code, dl4dct 3f4e660), and
  the SimRack-1 config, sinograms, and ground truth (simrack1/) in /work/nvme/bjda/zli98/sor_random_angle/, all MD5
  checked against Gautschi.  The imports and the 199 frames were checked on the login node.  Logging in took long:
  login.delta sent us to dt-login04 (141.142.140.205), which hung after the password and timed out (no Duo request
  was ever sent); dt-login02 worked.  At 02:05 the Delta gpuA100x4 queue had 2738 jobs pending, so Delta may not
  start sooner than Gautschi.
- Pending, approved by Ziyun: after tonight's two 60 degree runs finish, change the Delta login so that it works on any
  login node and plain `ssh delta` finds the connection.  `ControlPath ~/.ssh/cm/%r@%n:%p` in the Host delta block
  (checked with ssh -G: one socket, zli98@delta:22, for every node), and a new ~/bin/delta that tries dt-login01 to 04
  in turn, moves on when a node does not ask for Duo within 30 s, and stops if the password is rejected.  The draft
  is in this session's scratchpad (delta_new); both files are backed up with the suffix .bak-20261029 first.  Not
  done before the runs end, because the new ControlPath would hide the open dt-login02 connection.
- 3 am check (03:02): 17443031 was still pending (Priority; 882 ai jobs pending).  The Delta connection through
  dt-login02 was open (mux master alive, port 22 answering), but every command sent through it hung, my `hostname`
  test and the forked session's submit command alike, still at 03:14.  So 17443031 stays on Gautschi; it is
  cancelled only after a Delta submission succeeds.  A watcher checks every 5 min until 04:00 for Delta to answer.
  The forked session cancelled its Gautschi jobs 17442971-4 at 03:02:16, and its Delta submission was hanging; I
  told it so.  It resubmitted its chain on Gautschi at 03:15 as 17448863-6.
- Delta did not answer through dt-login02 at any check from 03:15 to 04:02, so 17443031 stays on Gautschi (still
  pending at 04:02).  A watcher (until noon) waits for every sor_arc60 job to finish before the Delta login change.
- 17443031 ran on Gautschi from 06:59 to 07:30 (31 min 18 s), and every check passed.  NRMSE over all voxels:
  MBIR 0.4437, DCT 0.3244 (-26.9%), SOR p = 3 0.3329 (-25.0%), SOR p = 6 0.3105 (-30.0%).  With 120 degree frames
  (12 fpr periodic arc dataset) they were 0.3312, 0.2291 (-30.8%), 0.2597 (-21.6%), 0.2153 (-35.0%).  The MBIR
  error repeats every 6 frames (180 degrees), and harmonic 2 holds 37.1 of the 42.0 angle part of the static error.
  SOR p = 6 removes the whole angle part.  DCT rises to 0.428 in the first and last 25 frames.  Results, tables,
  and figures: README section "60 degree frames cut from the SimRack-1 scan: results" and results/arc60/ in
  Slides/2026/1027/Claude outputs/sor_random_angle.  The Delta staging in /work/nvme/bjda/zli98/sor_random_angle/ was
  not used.
- The Delta login change still waits: at 09:42 the forked session's chain runs on Delta (23319030-2) through the
  connection that Ziyun opened at 09:28 with plain `ssh delta` (socket zli98@login.delta.ncsa.illinois.edu:22).  The
  new ControlPath would hide that socket from it.
- 11:02: the forked session reported that its Delta chain finished at 10:58 and that its copy back ended at 11:05,
  so the Delta login change was made.  ~/bin/delta and ~/.ssh/config were backed up with the suffix .bak-20261029.
  The ControlPath is now ~/.ssh/cm/%r@%n:%p (one socket, zli98@delta:22, for every node, checked with ssh -G).  The
  new ~/bin/delta tries dt-login02, 03, 04, 01 in turn with a 10 s connect timeout, uses HostKeyAlias
  login.delta.ncsa.illinois.edu (nodes 02 to 04 have its ed25519 key; dt-login01 did not answer), and stops if the
  password is rejected.  It passes bash -n and an expect parse check.  It has not run yet; Ziyun's next `delta`
  tests it.  Ziyun's 09:28 login (pid 70308) still holds the old socket, which the new ControlPath does not find.

### 2026-10-28 later (SOR at 12 frames per rotation: full p = 6 outputs, run on NCSA Delta)
- Gautschi job 17399665 (p = 6) waited 2.5 h because ai was full (835 jobs pending; smallgpu also full).  Ziyun asked
  to run it on Delta.  The inputs (3 x mbir.npy, grams.npz, ground truth; 29.5 GB) went Gautschi -> Mac -> Delta in
  8 min with three zstd streams, MD5 checked, to /work/nvme/bjda/zli98/sor_random_angle/.  Delta job 23292386 (one
  A100, scripts/filter12_p6_delta.sbatch) passed in 4.3 min; 17399665 was cancelled.  The ground truth is the same
  file in all three settings (same MD5), because the frame times are the same.
- Checks: volume NRMSE equals the Gram NRMSE to 2.0e-9; p = 6 numbers equal the sor_p.json sweep to 6e-17; MBIR and
  DCT numbers equal the p = 3 run to a relative 6e-14 (floating-point order on another CPU); inputs unchanged.
- Results against the MBIR (p = 3 in parentheses): static -18.8% / -18.8% / -17.6% for periodic / shuffled / random
  (-12.5 / -12.5 / -12.4); moving -8.4% / -1.3% / +1.1% (-6.3 / -1.5 / -1.5); damage 0.5% / 4.4% / 5.6%; ghost
  +67% / +167% / +216%.  The angle part of the static error is removed in periodic and shuffled, and drops from 25.7
  to 5.0 in random (harmonics 7 and 8 are left).  y shift -81% / -79% / -74%; static pixel error -49% / -50% / -41%.
- 12 fpr p = 6 against 6 fpr p = 3 (both use every harmonic the repeating angles hold, the same share of
  directions in random): random static -17.6% against -12.5%, moving +1.1% against +2.6%, damage 5.6% against 5.8%.
- All expectations held (flat static curves 0.180-0.188, y shift about 0.010, pixel error about 0.002, more ghost).
- README section "12 frames per rotation, SOR with p = 6: results (2026-10-28)"; local outputs in
  results/fpr12/analysis_p6/; the SOR p = 6 volumes copied back to Gautschi (<order>/mbir_sor_p6.npy).
- The Delta copy (about 60 GB on /work/nvme, shared project quota) is to be deleted once Ziyun agrees.
- For the slides (Ziyun's request): figures with MBIR, DCT, SOR p = 3, and SOR p = 6 in results/fpr12/analysis_p3_p6/
  (NRMSE per setting, all 197 frames; GIFs of frames 0-99, five rows with the ground truth, 28.6 MB).
  plot_nrmse_by_setting.py now takes several comparison.json files and --out_dir; make_setting_gifs.py takes
  several --harmonics and --num_frames.  SOR p = 6 is drawn in #16508f (validated with the dataviz checker).
- 2026-10-29: Ziyun wants the NRMSE over all voxels, not split into static and moving ("the jitter doesn't have
  anything to do with static or moving").  New plot_nrmse_all_voxels.py draws fig_nrmse_all_voxels.png in
  results/fpr12/analysis_p3_p6/ (one panel per setting, four results, the same y scale).  All-voxel NRMSE:
  SOR p = 6 -35.0% / -34.2% / -29.1%, SOR p = 3 -21.6% / -21.1% / -19.7%, DCT -30.8% / -2.8% / -2.8%.
- 2026-10-29 later: Ziyun asked for one image per setting and frame rate (6 in all; 3 curves at 6 fpr, 4 at 12 fpr)
  with easy labels.  plot_nrmse_all_voxels.py now writes one figure per setting (title = setting and frame rate,
  legend with mean and change, y range 0.20-0.40 in all six, --out_dir).  The six images are in
  results/figures_nrmse_all_voxels/ locally and on Gautschi.

### 2026-10-28 (SOR at 12 frames per rotation: results, p = 3)
- Jobs 17367617-9 and 17367840 on ai all finished on 2026-10-27 with exit 0.  The ground truth of the 99 even
  frames equals SimRack-1 (difference 0.0), and the filtered NRMSE equals the Gram NRMSE to 1.7e-9.
- MBIR is as good as at 6 fpr (static NRMSE 0.226 to 0.229).  With 12 distinct angles, the harmonics 4 to 6 of the
  angle no longer fold onto 1 to 3.  So SOR p = 3 now gives static -12.5% in the periodic and shuffled settings
  (6 fpr: -17.4%), the same as random (-12.4%).  p = 6 (11 directions) removes all of the angle part: static -18.8%
  in both repeating settings.
- Random angles, same p = 3: static -12.4% (6 fpr -12.5%), moving -1.5% (6 fpr +2.6%), damage 3.0% (5.8%),
  ghost +152% (+203%).  At p = 4: moving -1.3% (6 fpr +5.8%), damage 3.9% (8.7%).  The damage in the aperiodic
  settings is close to d / (T - 1), so doubling the frames halves the damage of a given p.
- Shuffled with every angle function removed (12 fpr p = 6 against 6 fpr p = 3): static -18.8% / -17.4%, moving
  -1.3% / -0.3%, damage 4.4% / 4.5%.  The gain from more frames is used up by the extra directions.
- DCT at period 12 (17 directions): periodic static -16.7%, all -30.8%; aperiodic about -1.8% static.
- SOR lowers the y shift by 55-56% in all settings.  The periodic MBIR y shift is 0.048 voxel (6 fpr 0.018): two new
  center angles 180 degrees apart (frames t mod 12 = 1, 7) give spikes of 0.1-0.2 voxel.
- Added `--pixel X Y` to plot_comparison.py; the 12 fpr static-pixel figure uses (76, 45) as at 6 fpr.
- One process per GPU made per-frame MBIR 3.5x faster (17 s against 60 s of GPU time per frame); times are in
  gautschi/job_times.md.
- README section "12 frames per rotation: results (2026-10-28)" in
  Slides/2026/1027/Claude outputs/sor_random_angle/README.md; outputs in results/fpr12/analysis/.
- Next: full p = 6 outputs at 12 fpr (curves and GIFs), with names that do not overwrite the p = 3 outputs.

### 2026-10-27 (NCSA Delta: storage checked, mbirtorch installed, first GPU job)
Ziyun logged in to Delta (ACCESS project ELE260090) through a shared SSH connection; the login and the facts below
are in paths.md under "Cluster (NCSA Delta)".  Storage: home /u/zli98 is empty (100 GB quota), and the project
space bjda holds 127 GB on /work/hdd (1 TB quota) and almost nothing on /projects or /work/nvme (500 GB each).
Compared with Gautschi: A100 40 GB instead of H100 80 GB, a 2-day job limit instead of 14 days, and 2,973 shared
GPU-hours instead of 18,327; Slurm bills the largest of the GPU, CPU and memory shares.
mbirtorch is cloned at ~/PycharmProjects/mbirtorch (main, d9e8933) with the conda env mbirtorch (miniforge3-python
module, Python 3.11.18, torch 2.14.0+cu130, mbirtorch 0.2.0 editable, 6.1 GB).  Test job 23256558 (~/delta_test/,
1 A100 on gpuA100x4-interactive, 4 min 51 s, 0.16 GPU-hours) passed: driver 595.71.05, 128^3 cone-beam MBIR 45.3 s
on the first run (kernel compile) and 4.6 s on the second, NRMSE 0.064; the 15-frame MACE4D demo 113.8 s and 101.3 s.
No Gautschi timing of the same script exists yet.

### 2026-10-27 night (SOR at 12 frames per rotation: scripts generalized, jobs submitted)
Charlie asked what happens when the frame rate increases.  Design (Ziyun approved): keep the 120° arc of 48 views and
start a frame every 12 views instead of 24, so 197 frames over the 30 s scan; the same three orders (periodic with 12
angles, shuffled with seed 20261028, random with seed 20261027); per-frame MBIR; DCT at period 12 (17 directions) and
SOR with p = 6 (11 directions with 12 repeating angles, 12 with random), also scored at p = 3, 4, 8.  Ziyun asked for
my choice of p and d: p = 6, d = 2p, because 12 repeating angles need harmonics 1 to 6, and p = 6 holds about 96% of the
random-setting spectrum at about the cost of p = 3 at 6 frames per rotation (12/196 against 6/98).
Code changes: schedule.py takes the frame rate (6 fpr output unchanged, checked against the saved centers);
make_arcs_dataset.py takes --frames_per_rotation and checks the ground truth of the frames with SimRack-1 times;
run_frame_mbir.py runs one spawned process per GPU writing into a memory-mapped mbir.npy (same settings and seeds);
analyze_filters.configure(fpr, p) sets the orders, DCT period, SOR harmonics, and frame window for every script.
Tests: the 10-21 regression gives the same numbers; a synthetic 197-frame run of apply_filters and score_sor_p passes
(volumes agree with the Gram NRMSE to 2.1e-9).  Preflight on the login node: 9456 views, centers to 2.5e-8 rad.
Jobs on ai: 17367617 smoke (2 GPUs, 15 min), 17367618 simulation array (1 GPU, 25 min each), 17367619 MBIR array
(4 GPUs, 45 min each), 17367620 filtering, tables, p sweep, figures, GIFs at 12 fps (1 GPU, 20 min).  Ziyun then
chose p = 3, d = 6 for the main comparison, for comparability with 6 fpr, and p = 6, d = 12 next: 17367620 was
cancelled while pending and resubmitted as 17367840 with --harmonics 3 (afterok 17367619; the p sweep 3, 4, 6, 8
stays in it).  Output
~/Desktop/data/output/2026/1027/sor_random_angle/fpr12/, datasets ~/Desktop/data/sor/datasets/SimRack-1-arcs-<order>-fpr12/.

### 2026-10-27 night (SOR random-angle test: cause of the ghost)
The ghost metric (mean |value| at pixels empty in the truth of the frame and filled in another frame, z = 182 and
x = 65, 1e-3) was split by applying each filter to the truth alone and to the MBIR error alone.  MBIR: 0.58, 0.58,
0.54 (periodic, shuffled, random), all of it MBIR error (a frame's 48 views span 0.6 s around the center time, so the
moving object also shows where it is before and after).  Filter applied to the truth alone: DCT 0.448 in every
setting; SOR periodic 0.417, shuffled 1.180, random 1.329 (p = 3), 1.686 (p = 4), 1.824 (p = 5).  Filter applied to
the MBIR error alone: 0.86 to 0.98 for every filter.  So the growth of the ghost with SOR in the aperiodic settings is
the filter moving part of the true object into other frames: SOR subtracts from every frame a least-squares fit of
the harmonic curves to each voxel's time series, with one amplitude per curve for all 99 frames, so a voxel that the
object enters or leaves gets a nonzero fit in its empty frames.  With periodic angles the curves are fast and a slow
step fits them little; with aperiodic angles they jump from frame to frame and a step fits them about as much as
random directions, more so the more curves there are.

### 2026-10-27 night (SOR random-angle test: p = 4 and p = 5)
score_sor_p.py (Gautschi login node, 16 s) scored SOR with harmonics 1 to p for p = 3, 4, 5 on the saved Gram matrices.
Periodic and shuffled: p = 4 and 5 give the same filter as p = 3 (5 directions; harmonics 4 and 5 coincide with 2 and
1 at six angles).  Random (MBIR static 0.2289, moving 0.3105, all 0.3322): p = 3 static 0.2004 (-12.5%), moving 0.3186
(+2.6%), all 0.2674 (-19.5%), angle part 14.4e-4, damage 5.8%, ghost 1.63e-3; p = 4 static 0.1920 (-16.1%), moving
0.3286 (+5.8%), all 0.2524 (-24.0%), angle part 9.2e-4, damage 8.7%, ghost 1.97e-3; p = 5 static 0.1905 (-16.8%),
moving 0.3353 (+8.0%), all 0.2444 (-26.4%), angle part 8.0e-4, damage 10.4%, ghost 2.06e-3.  So each step of p lowers
the static error and raises the moving error.  README and results/analysis/sor_p.{md,json} in the local folder.

### 2026-10-27 evening (SOR random-angle test: one NRMSE figure and one GIF per setting)
Ziyun asked for one figure per setting with the static NRMSE per frame on top and the moving one below
(plot_nrmse_by_setting.py, from comparison.json), and one GIF per setting whose rows are the ground truth, MBIR, DCT,
and SOR, each as the y-z slice x = 65 and the x-y slice z = 182, playing the 99 frames (make_setting_gifs.py on the
Gautschi login node, 51 s for three GIFs of 22 MB, 880 x 1110 pixels, gray 0 to 0.03).  First made at 3 fps, then
remade at 6 fps (160 ms per frame, one turn per second) on Ziyun's request for a higher frame rate.  Files
results/analysis/fig_nrmse_{periodic,shuffled,random}.png and gif_{periodic,shuffled,random}.gif in the local folder.

### 2026-10-27 later (SOR random-angle test: README results rewritten with plain statistics)
Ziyun asked to avoid statements such as "SOR removes 100% of the static error" and to compare the statistics plainly.
The results sections of the README now give each value for MBIR, DCT, and SOR with the change from the MBIR: NRMSE
(static, moving, all), the static error split into time mean, angle part, and rest (static_error_split.json; RMS 1e-4,
periodic MBIR 43.9 = 33.6 time mean, 25.0 angle part, 13.4 rest; SOR 36.1, angle part 0.0; random SOR 38.6, angle part
14.4), damage and ghost, the static pixel, and the shift.  The predictions section is kept as written.  New fact: DCT
raises the rest of the static error in every setting (13.4 to 15.4 in the periodic one).

### 2026-10-27 later (SOR random-angle test: low-pass filter removed from the comparison)
Ziyun decided that the temporal low-pass filter should not be in the plots and results.  It was removed from
analyze_filters.py, plot_comparison.py, and apply_filters.py, and the tables (results.md, results.json), the five
figures, and comparison.json were made again on the Gautschi login node (16 s); the README lost its low-pass rows and
prediction, with one line noting the removal.  The other numbers are unchanged.  The low-pass volumes
<order>/mbir_lowpass.npy (3 x 2.4 GB) are still on scratch, and filter_times.json still lists their timings.

### 2026-10-27 late (SOR random-angle test: per-frame NRMSE, frame shift, static pixel)
Ziyun asked for plots of the per-frame NRMSE (static, moving), the shift in x and y of each frame, and the value at a
static pixel, for MBIR, DCT, SOR, and low-pass in each order.  plot_comparison.py (Gautschi login node, 22 s) reads
analysis/results.json and <order>/grams.npz, rebuilds the filters, registers the 32-slice slab at z = 182 of every
frame against its mean frame on 376 static pixels (the least-squares shift of 2026-10-08, smoothing 1.5), and picks the
static pixel (76, 45) of z = 182 (truth 0.0079, an edge) with the largest temporal spread of the MBIR.  Shift RMS x/y
(voxels): periodic MBIR 0.048/0.018, SOR 0.039/0.008; shuffled MBIR 0.051/0.019, SOR 0.039/0.009; random MBIR
0.052/0.039, SOR 0.049/0.018, low-pass 0.038/0.017.  All shifts are below 0.06 voxel, so the jitter is an intensity
pattern.  Static pixel RMS error: periodic 0.0056 -> SOR 0.0019; shuffled 0.0054 -> 0.0019; random 0.0037 -> SOR
0.0032, low-pass 0.0026.  The static NRMSE per frame of SOR is the same flat curve (0.188) in the periodic and shuffled
orders.  Figures in results/analysis/ of the local folder; README updated.

### 2026-10-27 late (SOR random-angle test: results of the per-frame MBIR)
All jobs done: MBIR 24.6, 24.6, 24.9 min (periodic, shuffled6, random); filtering job 17360503 48 s for all three
(Gram comparison 3.1 s; per filter 0.005 s for the product, 0.6 s to the host, 1.5 s to save).  Every NRMSE of a saved
filtered volume equals the Gram NRMSE to 2.1e-9.  Filtered volumes <order>/mbir_{dct,sor,lowpass}.npy stay on Gautschi;
results/analysis/ (results.md, results.json, fig_spectrum.png, fig_tradeoff.png) copied to the local folder.
NRMSE all/static/moving, static angle error m <= 8 (1e-4), damage to the moving truth:
periodic MBIR 0.3316/0.2270/0.3119, 24.97; DCT 0.2365/0.1920/0.2885, 3.13, 0.8%; SOR 0.2249/0.1875/0.2878, 0.00, 0.5%.
shuffled6 MBIR 0.3319/0.2270/0.3111, 24.98; DCT 0.3218/0.2234/0.3072, 23.09, 0.8%; SOR 0.2278/0.1875/0.3103, 0.00,
4.5%; low-pass (K = 47) 0.2681/0.2003/0.2746, 11.99, 4.5%.
random MBIR 0.3322/0.2289/0.3105, 25.89; DCT 0.3244/0.2254/0.3069, 24.15, 0.8%; SOR 0.2674/0.2004/0.3186, 14.42,
5.8%; low-pass (K = 41) 0.2593/0.1970/0.2757, 11.96, 5.7%.
Findings: (1) SOR removes all of the static angle error in the periodic and shuffled orders, so the order of the angles
does not matter to SOR when the angles repeat; DCT fails in the shuffled order (15% removed).  (2) In the random order
the static error has large harmonics above 3 (RMS 1e-4 at m = 1..8: 12.3, 16.7, 5.7, 11.1, 4.7, 6.0, 3.5, 3.9), so
p = 3 removes 69% and p = 4 would remove 87%.  (3) The periodic values equal the random harmonics folded modulo 6 to 2%,
and m = 6 folds onto the time mean in the periodic order.  (4) At equal damage the low-pass beats SOR in the random
order on every measure and in the moving region of the shuffled order, because SimRack-1 moves slowly and the low-pass
also removes noise.  (5) SOR does not help the moving region in the aperiodic orders (0.3103 shuffled, 0.3186 random,
against 0.311), and its ghost grows to 1.6e-3.  Write-up in the README of the local folder.

### 2026-10-27 night (SOR random-angle test: scripts re-checked, job times, analysis script tested)
Ziyun asked to re-check the submitted scripts and to estimate the time of each job.  No error was found.  Timings from
past logs: the SimRack-1 simulation (16850958, L40S) took 380 s for the transmission of 2400 views x 5 sub-angles
(32 ms per view and sub-angle), 133 s for the ground truth, and 22 s for the checks; the 10-07 re-simulation took
554 s.  The arc datasets have 4752 views, so the transmission takes about 13 min.  The script makes a new one-view
model for every view and sub-angle (23760 models; SimRack-1 reused 720), and a copy takes 0.4 ms on the login node,
so this adds about 10 s.  Estimates against the limits: smoke 10 to 12 min (limit 30); simulation 17 to 20 min per
order (limit 60); per-frame MBIR about 20 min per order (limit 45), from the 10-05 MBIR (987 s on 4 H100, 39 s per
frame, the first frames 90 s with compilation), plus 2 to 3 min to save and compute the Gram matrices.  About 5
GPU-hours in all.  Not measured: whether a fresh one-view model costs more on the GPU; the smoke log will show it.
Analysis script analyze_filters.py (Mac, mbirtorch from the fork on PYTHONPATH): it reads <order>/grams.npz, scores
none, DCT, SOR (view_angle_filter_matrix, p = 3), a DCT-II low-pass at the damage of SOR, and SOR with shuffled
centers (20 orders) as the chance level, and writes results.json, results.md, fig_spectrum.png, fig_tradeoff.png.
Tested with --test_simrack1 on the 10-21 SimRack-1 MBIR data (treated as the periodic order): it reproduces the 10-21
numbers exactly (NRMSE all/static/moving: MBIR 0.3251/0.2259/0.3117, DCT 0.2340/0.1913/0.2884, SOR
0.2229/0.1867/0.2876; frames 12-85: 0.3249, 0.2275, 0.2226; ghost 0.578, 0.909, 0.956e-3; damage NRMSE DCT
0.0192/0.0089/0.0520, SOR 0.0136/0.0000/0.0443).  New numbers on that data: the static error of the MBIR at harmonics
m = 1, 2, 3 is 13.4, 20.2, 5.6 (1e-4); DCT removes 98.4% of it and SOR 100%; SOR changes 0.5% of the temporal
variance of the moving truth; the low-pass with at most that damage keeps 90 of 99 modes and removes 5%; SOR with
shuffled centers removes 9% and changes 5.1%.  Output Slides/2026/1027/Claude outputs/sor_random_angle/test_simrack1_1021/.

Resubmission (Ziyun's go, same day): the job history showed that smallgpu waited 9 to 18 h while 1-GPU ai jobs start
within about half an hour (gautschi/job_times.md).  Jobs 17353296-8 were cancelled while pending and resubmitted with
the same dependencies: 17354383 smoke (ai, 1 GPU, -n14, 25 min), 17354384 simulation array (ai, 1 GPU, -n14, 35 min
each), 17354385 MBIR array (ai, 4 GPUs, 35 min each).  OMP_NUM_THREADS is now 14 in common.sh.
Results of the resubmission: smoke 3.3 min (started 0.1 h after submission), simulations 5.1 to 5.5 min each on an
H100, all checks passed (ground truth equal to SimRack-1, reprojection residuals 0.058 to 0.059 as SimRack-1).  The
per-frame MBIR runs about 2x slower per frame than on 10-05 (40 to 90 s per frame per GPU against 19 to 33 s, about 11
iterations per frame in both), with the GPUs 0 to 8% busy and the process at 1.5 CPU cores: the four frames run as
threads of one Python process.  The fork's MBIR code equals upstream main d9e8933; the 10-05 run used 010043e, 111
commits earlier.  Ziyun chose to keep the current version.  MBIR tasks 1 and 2 were cancelled while pending and
resubmitted as 17359405_1-2 with a 45-min limit; task 0 (17354385_0) runs on with 35 min.
MBIR times: periodic 24.6 min, shuffled6 24.6 min.  Filtering on Gautschi (Ziyun's request): apply_filters.py runs
the Gram comparison of analyze_filters.py (which sets K of the low-pass filter), applies the DCT, SOR, and low-pass
filters to the full MBIR of each order on one GPU, saves <order>/mbir_<filter>.npy, checks the NRMSE of each saved
volume against the Gram NRMSE (tolerance 1e-4; 1.6e-9 on a synthetic local test), and records the time of each step in
<order>/filter_times.json and analysis/filter_times.json.  Job 17360503 (ai, 1 GPU, -n14, 20 min, afterok 17359405_2);
the comparison goes to ~/Desktop/data/output/2026/1027/sor_random_angle/analysis/.

### 2026-10-27 evening (SOR random-center-angle test: final design, scripts written, jobs submitted)
This entry replaces the design of the entry below it.  Changes agreed with Ziyun: one source of the artifact (exact
geometry, so the limited angle of each frame is the only source), per-frame MBIR only (MACE4D later), p = 3 fixed with
d = 2p (no sweep), and three filters plus the low-pass.  The old prediction "SOR removes at least 90% of the static
error up to harmonic p" tested nothing, because SOR removes that part exactly by construction.  On 6 distinct angles
sin 3 theta is proportional to cos 3 theta (both are a constant times (-1)^k), so the rank is 5 there, not 6.
Datasets (99 frames of 48 views, 4752 views; frame t keeps the view times of SimRack-1 views 24 t to 24 t + 47; the
angle step is exactly -2.5 deg in float64, because SimRack-1's config step -2.500003 deg is its float32 rounding and
makes a false sixth direction at the 1e-8 rank tolerance; noise seed 0 and i0 11000 as SimRack-1):
SimRack-1-arcs-periodic (the SimRack-1 centers, a control made by the same code), SimRack-1-arcs-shuffled6 (the same
centers in a random order, seed 20261028; counts 16, 16, 16, 17, 17, 17), SimRack-1-arcs-random (uniform, seed
20261027; 99 distinct centers, cond of the p = 3 basis 1.37).  Saved in /home/li5273/Desktop/data/sor/datasets/ (on
scratch; each folder also holds its scripts and schedule.npz so that it can be made again).
Filters, applied on the Mac to the saved Gram matrices: none; DCT temporal_filter_matrix(99, period=6) (removes 8
directions); SOR view_angle_filter_matrix(centers, harmonics=(1, 2, 3)) with the float64 centers (removes 5, 5, 6);
a low-pass that keeps the lowest K orthonormal DCT-II modes, with K set so that its damage to the moving truth equals
that of SOR; the SOR filter with the centers in a random order of the frames as the chance level.  Metrics, the
predictions, and the checks are in the README of the local folder, written before any result.
Code: mbirtorch from a git archive of mbirtorch_ziyun_fork, branch svd_based_dejitter (d4103890), for both the
simulation and the MBIR (Ziyun's instruction); the simulator and the phantom from the SimRack-1 code archive (dl4dct
3f4e660), imported as a library.  The MBIR settings are those of the SimRack-1 per-frame MBIR of 10-05 (sharpness 1.0,
positivity, transmission_root weights, default iterations, frame k seeded with k).  Login-node preflight passed: the
imports resolve to the two archives, the binned sinogram is (4752, 364, 130) and the recon grid (130, 130, 364), the
model centers match the schedule to 2.3e-8 rad, and SOR is symmetric and idempotent (1e-8, float32) and keeps the mean.
Jobs (submitted on Ziyun's go): 17353296 smoke (smallgpu, 1 GPU, 30 min: 6 frames of the random order, 2 sub-angles,
then their MBIR and Gram matrices); 17353297 simulation array 0-2 = periodic, shuffled6, random (smallgpu, 1 GPU,
1 h each, afterok smoke); 17353298 MBIR array (ai, 4 GPUs, 45 min each, aftercorr simulation).  Code
~/PycharmProjects/scripts/2026/1027/sor_random_angle/ (schedule.py, make_arcs_dataset.py, run_frame_mbir.py,
common.sh, smoke.sbatch, sim.sbatch, mbir.sbatch), output ~/Desktop/data/output/2026/1027/sor_random_angle/ (README,
code/mbirtorch_fork, slurm_logs, <order>/mbir.npy, metrics_mbir.json, grams.npz), local copies and README
Slides/2026/1027/Claude outputs/sor_random_angle/.  Not yet: the analysis script on the Mac.

### 2026-10-27 later (SOR generalization test: a random center angle for each frame, designed)
Ziyun wants to extend SOR to other sensor-induced artifacts and to test how it generalizes.  The first test gives
each frame a random center angle, so that the artifact is aperiodic.  Ziyun also said that SOR has nothing to do
with dl4dct.  dl4dct is a separate side project on the same problem, and the two share only the simulation datasets.
Why this test: with a constant frame stride, cos(theta_t) is a sinusoid in time even at a non-integer fpr, so a
temporal-frequency filter such as DCT can still remove it.  So this test replaces the 7.2 fpr test proposed earlier
the same day.  With random centers the artifact is broadband in time, and only the knowledge of theta_t separates it
from motion.
Design (discussed with Ziyun, not yet approved, nothing run):
- Data: four datasets, periodic or random centers (phi_t uniform on [0, 2 pi), fixed seed) crossed with exact
  geometry or the 10-07 offset error (-1.66393 mm simulated, -1.33845 mm used to reconstruct).  Each frame keeps the
  48 views and the view times of SimRack-1, and only its center angle changes.  The 99 arcs are simulated separately
  and placed one after another in one sinogram of 4752 views.  MACE4DModel(..., frames_per_rotation=3,
  frame_overlap_factor=1.0) then cuts out exactly these frames, with no change to mbirtorch.  The script calls the
  simulator and the phantom that made SimRack-1 as a library.  Check: the per-frame MBIR of the periodic
  exact-geometry dataset reproduces the SimRack-1 NRMSE of about 0.325.
- Stage 1, the decisive one: per-frame MBIR of the four datasets, with the 99 x 99 Gram matrices X X^t, X G^t and
  G G^t saved for the static and moving regions.  Filters applied on the Mac: no filter; DCT at period 6; SOR with the
  true theta, p = 1 to 8; SOR with shuffled theta (20 permutations); a temporal low-pass with a swept DCT cutoff;
  removal of the top-k principal components.  MBIR is used because the space-time denoisers of MACE4D already
  suppress an artifact that jumps every frame.
- Metrics: NRMSE against the truth at the center time (all, static, moving); the error at each harmonic m = 1 to 8 of
  theta, whose knee gives p*; each filter applied to the truth (damage to the object); the ghost metric; cond(B_c).
  Main figure: one trade-off curve per family of methods, with the damage to the moving truth against the static
  error left at the harmonics of theta.
- Predictions: (1) periodic: SOR with p = 3 is about equal to DCT, as on 10-20; (2) random: SOR removes at least 90%
  of the static error up to harmonic p, and DCT and shuffled theta remove only about 2p/98 of it; (3) random: the
  damage of SOR is about 2p/98 of the temporal variance, spread over all motion frequencies; (4) SOR removes less in
  the moving region, where the artifact depends on both the angle and the object.
- Stage 2: MACE4D on the two random datasets with no filter, SOR with p* and SOR with shuffled theta (6 runs).
  sigma_noise and sigma_x are pinned per dataset, P sits at the code placement, and the mbirtorch code is that of the
  SimRack-1 reference runs.  The periodic references are the existing 10-05, 10-20 and 10-07 runs.
- Planned locations: code ~/PycharmProjects/scripts/2026/1027/sor_random_angle/, output
  ~/Desktop/data/output/2026/1027/sor_random_angle/, local copies Slides/2026/1027/Claude outputs/sor_random_angle/.
  Cost about 14 GPU-hours on ai: simulations 1.3, MBIR 4.3, MACE4D 8.4.
- Open: where the new random-angle datasets live, next to SimRack-1 or in the SOR output folder.  The design keeps
  the overlapping frame times of SimRack-1, so its data are not one physical scan.  The physical version (random
  jumps between frames that do not overlap, 49 frames) is the fallback if a reviewer asks for it.

### 2026-10-27 (SOR blueprints reviewed; next-step plan proposed)
Ziyun shared the newest formulation as a set of blueprint pages: https://claude.ai/artifact/648swpno4LjUtjvxwcf8jS
(index, Theory, Theory 2, Software Architecture).  Theory: P = I - Q_B Q_B^t from the centered harmonics 1 to p of the
frame angles, with default p = 2 (decided 10-21).  P is applied after the data-fit agent and before each denoiser, and
the placement is open (Q2).  Theory 2 removes d < 2p directions, chosen by the leading eigenvectors of
K = Q_B^t X^t X Q_B, and it is parked.  Review points given to Ziyun:
(1) Software Architecture is written for Theory 2 (fit on x0, G, K, slice fraction, defaults p = 4 and d = 4).  Theory
Q1 implements d = 2p with p = 2 first, and that case needs only the angles.
(2) SensorSubspace raises below 2p + 1 distinct angles.  The 4 fpr runs of 10-08 have 4 distinct angles, so p = 2
would fail there.  A rank-revealing basis with a tolerance, as in view_angle_filter_matrix of the fork, handles this
case.  The inverse in the Theory pseudo-code fails there too, and plain QR does not drop the dependent column.
(3) frame_angles must be a circular mean computed in float64.  The angles are -2.5 deg x (24 t + 23.5), not
t 2 pi / fpr.  Both give the same span and the same P.
(4) The Architecture page cites "Theory 3.5", which does not exist.
(5) Q2 has a theory answer from 09-28: only P on the consensus point has an equilibrium, and it equals the minimizer
of mu_0 f + sum mu_k h_k over the complement of the sensor subspace.
Proposed plan: edit the blueprints; run p = 2 with both placements on the real scan and SimRack-1 by wrapper; add a
non-integer fpr test (SimRack-1 at 7.2 fpr, stride 20 views) and a top-d PCA baseline; then implement the chosen
placement in mbirtorch.  Nothing was run.

### 2026-10-21 (Theory note: SVD-based constrained fitting replaces the old theory)
Ziyun asked to replace the theory in `Sensor Orthogonal Reconstruction -- Theory/main.tex` with their new
formulation (two slides "SVD-based Formulation: Constrained Fitting").  The sections Pseudo-inverse reconstruction,
Correlation matrices, and Fourier domain were removed.  Greg's opening paragraphs were kept.  The new section
transcribes the slides: X in R^{Nv x Nt}; B = [cos k theta, sin k theta]_{k in K}; Q = orth(HB), H = I - 11^t/Nt;
X = [Us Ur] blkdiag(Sigma_s, Sigma_r) [Q^t; Vr^t]; the constrained problem (constraints as on the slide, including
Us^t Ur = 0); the split X = XQQ^t + X(I - QQ^t); output Xhat = X(I - QQ^t); Xhat Q = 0; the advantage over DCT.
Added only definitions (N_v, theta vector, K, entrywise cos and sin) and the reason (I - QQ^t)Q = 0 next to the
slide's V_r^t Q = 0.  Compiles locally with no errors or overfull lines (build in the session scratchpad only).
Numpy check (random X, 6 fpr angles, K = {1, 2, 3}, not saved): Xhat = X(I - QQ^t) and Xhat Q = 0 to 1e-14;
XQ = Us Sigma_s exactly only with Sigma_s a PSD (not diagonal) matrix, from the polar decomposition; the fitted
Us and Ur give max |Us^t Ur| = 0.21.  Raised with Ziyun, not in the note: (1) the constraint Us^t Ur = 0 is not met
by the stated solution, and the split into two independent problems holds only without it; (2) Us^t Us = I is not
listed, and with Us orthonormal Sigma_s must be a full PSD matrix for XQ = Us Sigma_s; (3) k is both the harmonic
and the size in I_k; (4) at 6 fpr with K = {1, 2, 3}, HB has rank 5 of 6, and plain QR does not drop the
dependent column (the code uses scipy.linalg.orth with a rank tolerance).
Ziyun's reply: no, the method must not assume that fpr is known.  The note was not changed.  Explained that m =
rank(HB) is computed from theta alone, and that 6 fpr was only the example where the rank drops.

### 2026-10-20 (DCT and theta-basis filters applied to the per-frame MBIR of SimRack-1)
Ziyun asked for both filters on the per-frame MBIR of the simulation, without MACE4D, because MACE4D itself reduces
the jitter.  MBIR: the 10-05 baseline (6 fpr, 99 frames).  Filters: the 99 x 99 matrices that MACE4D used on 10-20.
Job 17148672 (ai, 1 GPU, 21 s, extract_sim_mbir.py in the mace4d_theta scripts) saved X X^t and X G^t per region and
slices; the error of each filtered MBIR then follows exactly on the Mac (compare_sim_mbir_filters.py).  RESULT
(NRMSE against the window-mean GT, mean over 99 frames, all/static/moving / turn-locked error RMS in 1e-4,
all/static/moving / non-periodic content changed / ghost in 1e-3): MBIR 0.3235/0.2259/0.2930 / 14.67/24.80/13.82 / 0
/ 0.27; DCT 0.2313/0.1913/0.2671 / 1.10/2.04/3.88 / 0.080 / 0.60; theta 0.2201/0.1867/0.2664 / 0.96/1.65/4.17 / 0.000 /
0.66.  Both remove 0.638 of the temporal variance.  The DCT error rises to as much as 0.29 in the first and last 15
frames, and theta stays at 0.22, so most of the mean difference is this end effect (frames 12-85: 0.2248 against
0.2198; moving 0.2619 both).  MBIR holds far more turn-locked content than the truth (8.93/10.11/5.83 against
0.63/0.30/0.15 at 1/2/3 cycles per turn), and the static A is 0.005 voxel or less, so the turn-locked error of MBIR
here is a limited-angle intensity pattern, not a shift.  The ghost (mean |value| at pixels empty in the GT of the frame
and filled in another frame, slices z182 and x65) more than doubles with both filters, 10% more with theta; frame 2 of
the GIF shows the rack block outline before it arrives.  Folder `Slides/2026/1020/Claude outputs/simrack1_mbir_filters/`
(README.md, compare_sim_mbir_filters.py and .json, nrmse.png, frame.png, simrack1_mbir_dct_svd_yz_xy_6fps.gif with all
99 frames).  Also on 10-20, for the real scan: GIFs of MACE4D-DCT and MACE4D-SVD alone (z364), both one above the other
as y-z x130 and x-y z364 at 3 and 6 fps, and with the per-frame MBIR of 09-17 as the top row
(mbir_mace4d_dct_svd_yz_xy_6fps.gif, 33 MB, and an 80 dpi copy), in the mace4d_theta folder (make_single_gif.py,
make_two_plane_gif.py).
2026-10-21: on Ziyun's request, all SimRack-1 numbers (filtered MBIR and the MACE4D runs) now use ground_truth_center
(the phantom at the center time of each window) instead of the window mean, with the regions taken from it (moving
195423, static 566559 voxels).  extract_compare_data.py and extract_sim_mbir.py gained --truth center; the ai job
17154781 (run_sim_center.sbatch) waited in the queue and was cancelled, and on Ziyun's instruction both scripts ran on
the Gautschi login node instead (2.5 min, output compare_center/).  The bouman account has no grant on the cpu
partition, so CPU work like this runs on the login node.  The analysis scripts read data/center/ or data/window_mean/
through TRUTH in compare_mace4d_theta.py; the window-mean results are kept in *_window_mean.json.  RESULT, center truth.
Filtered MBIR (NRMSE all/static/moving / turn-locked error 1e-4 all/static/moving / ghost 1e-3): MBIR
0.3251/0.2259/0.3117 / 14.69/24.80/14.33 / 0.58; DCT 0.2340/0.1913/0.2884 / 1.31/2.04/5.60 / 0.91; theta
0.2229/0.1867/0.2876 / 1.19/1.65/5.74 / 0.96; frames 12-85: DCT 0.2275, theta 0.2226, moving 0.2833 both.  MBIR has a
larger ghost against the center truth (0.58 against 0.27), because a frame also sees the object before and after the
center time; the filters add 0.33 (DCT) and 0.38 (theta).  MACE4D: no filter 0.1430/0.1297/0.2259, DCT
0.1424/0.1288/0.2270, theta 0.1421/0.1287/0.2258; turn-locked error static 3.94/0.58/0.31, moving 5.18/4.76/4.71.
Filters on the center truth: DCT 0.0192/0.0089/0.0520, theta 0.0136/0.0000/0.0443.  Conclusions unchanged.  Both
READMEs, figures, and the two SimRack-1 GIFs were regenerated with the center truth.

### 2026-10-20 (the theta-basis filter as a function in Ziyun's fork: d410389, pushed)
Ziyun forked mbirtorch to ZiyunLiiii/mbirtorch_ziyun_fork, cloned at `repository/mbirtorch_ziyun_fork` with upstream
cabouman/mbirtorch, and asked for the branch `svd_based_dejitter` (from main d9e8933 = prerelease).  Commit d410389,
pushed to the fork on Ziyun's go, adds two functions to mbirtorch/mace4d.py.  The first is
`view_angle_filter_matrix(frame_angles, harmonics=(1, 2, 3))`.  It returns I - Q Q^t, with Q from the mean-removed
cos(k theta) and sin(k theta) and a rank tolerance _ANGLE_CURVE_RANK_TOL = 1e-8, as a float32 CPU tensor like
temporal_filter_matrix.  The second is `frame_center_angles(angles, view_slices)`, the circular mean of the view
angles of each frame.  Both are exported from mbirtorch.  Two new tests in tests/test_mace4d.py pass, and so do the
other filter tests of that file, run with PYTHONPATH set to the fork, because the env's editable install points at
the original checkout.  The function reproduces the 10-20 experiment filters to 3e-8.  MACE4DModel is not changed.

### 2026-10-20 (full MACE4D with the theta-basis filter in place of the DCT filter: jobs submitted)
Ziyun asked for full MACE4D runs with the theta-basis filter H = I - Q Q^t in place of the DCT filter, on the real
scan Phantom_30s_Run1 and on SimRack-1 (both 6 fpr), compared with MACE4D+DCT.  Q = scipy.linalg.orth of the
mean-removed cos k theta_t, sin k theta_t, k = 1, 2, 3 (rcond 1e-8), so Q has 5 columns and H removes 5 of 99 modes.
H depends only on the frame angles, so it is computed before the MACE loop.  Wrapper `run_with_theta_filter.py` (the
10-18 pattern: the script runs unchanged through runpy): it replaces temporal_filter_matrix, and it wraps
MACE4DModel.recon to read the model and to pin sigma_noise and sigma_x from PIN_SIGMA_NOISE and PIN_SIGMA_X.
theta_t = -2.5 deg x (central view index of frame t), computed in float64.  This formula was checked against the
code.  The NSI loader puts view j at (-2.5 j) mod 360 from view 0.  construct_time_frame_models makes frames of 48
views, stride 24, from view 0.  SimRack-1 config.json holds the same angles mod 2 pi.  The wrapper also compares
theta_t with the circular mean of each frame model's angles and stops the run above 1e-4 rad.  H uses the formula
and not the float32 angles of the models.  In a test with unwrapped float32 angles, the rounding gave a sixth
singular value of 2e-7 (above the tolerance), so Q would have gained a column of noise.  Both datasets store the
angles mod 360, so the frame angles repeat exactly every 6 frames and the rank is exactly 5.  Correction to the 10-20
note above: at the central angles -60 k - 58.75 deg, sin 3 theta is not 1e-13 but 0.065 in size.  It is
proportional to cos 3 theta, because both are proportional to (-1)^k, and this is why orth drops a column.  Checks:
local test (H symmetric, idempotent, rows sum to 1, trace 94; on frames 12-85 it equals the 10-20 svd123 filter
exactly; a scan with the opposite rotation is caught); login-node preflight on the SimRack-1 model with the archived
code 010043e (angles match to 1e-8 rad, 5 columns, pinned values set, auto_regularize_flag False).
Jobs, submitted on Ziyun's go (ai; `sbatch --test-only` estimated a start on 10-28): 17144247 smoke (1 GPU, 10 min,
ds8, 12 frames, 1 it, not a dependency of the others); 17144248 real (4 GPUs, 45 min: the 10-01 DCT settings with
sigma_noise 0.005993252620100975 and sigma_x 0.0006083836196921766 pinned as in 10-18, Gautschi checkout 4D_viewer
79d9600); 17144249 SimRack-1 (4 GPUs, 35 min: run_baselines.py mace4d with the 1005 code archives, sigma_noise
0.0034316671080887318 and sigma_x 0.00041685011819936335 pinned to the DCT baseline; output renamed mace4d_theta.*).
After each recon, extract_compare_data.py saves 99 x 99 Gram matrices and center slices of the new run and of the
runs it is compared with (real: DCT 10-01, periodic 10-18, no filter 09-24; SimRack-1: DCT, no filter, ground truth,
error Gram matrices per region).  Code `~/PycharmProjects/scripts/2026/1020/mace4d_theta/` (copies in
`Slides/2026/1020/Claude outputs/mace4d_theta/scripts/`), output `~/Desktop/data/output/2026/1020/mace4d_theta/`.
Smoke 17144247 started at once by backfill and passed (h012, 1 min 38 s, exit 0, recon saved).  The frame angles of
the real NSI model match the formula to 1.0e-8 rad, Q has 5 columns, and run_info records the theta-basis filter.
The removal of its compile cache at the end failed with "Read-only file system" on h012.  The cache was removed from
the login node, where scratch is writable.  The local analysis script compare_mace4d_theta.py (in the Slides folder)
was tested on stand-in data built from the saved 6 fpr MACE4D slices: static A of MACE4D-DCT 0.022 and of no filter
0.836, as the 10-09 static_check values (0.02, 0.86).  The full jobs 17144248 and 17144249 are pending.
DONE the same day (both started early by backfill, h012, exit 0): real 17144248 27 min recon + 3 min extraction
(consensus change at it 10 1.16%; DCT 1.15%, periodic 1.16%); SimRack-1 17144249 21 min (seed 209652396, the same as
the baseline; change 0.87%, the same as the baseline).  In both runs theta_t matches the frame models to 1.0e-8 rad,
and Q has 5 columns.  RESULT, real scan (frames 12-85; RMS left in 1e-4 at 1/2/3 cycles per turn and not periodic,
full volume / static A / whole-slice A on z364 / bar shadow in 1e-3): no filter 10.6 3.8 1.6 10.7 / 0.836 / 0.870 /
0.51; DCT 0.73 0.26 0.29 10.6 / 0.022 / 0.011 / 0.78; periodic 0.68 0.25 0.29 10.5 / 0.007 / 0.026 / 0.95; theta 0.66
0.25 0.18 10.5 / 0.007 / 0.027 / 0.93.  The theta and periodic recons differ by 0.64% on z364 (two identical DCT runs
differed by 0.39% on 09-24), and theta differs from DCT by 2.4%.  The periodic H of 10-18 removes 4 curves, all in the
theta span, and theta removes one more (the curve that alternates every frame).  The DCT static shift beats and
drifts to -0.35 voxel at scan frames 84-85, and the theta shift stays within 0.07 voxel along x.  Inside MACE4D the
DCT filter works far better than after MBIR (there it left 5.1 and 4.0 and changed the non-periodic content by 122%;
here it leaves 0.73 and 0.26 with the same non-periodic RMS as the others).  A possible reason is that the data fit
restores what DCT removes by mistake; this was not tested.  The shadow stays: theta adds 0.42e-3 over no filter, and
DCT adds 0.27e-3 (the bar is about 20e-3).  SimRack-1 (NRMSE against the window-mean GT, mean over 99 frames,
all/static/moving / turn-locked error RMS in 1e-4, all/static/moving / static A): no filter 0.1375/0.1298/0.1913 /
1.40/3.94/3.70 / 0.0004; DCT 0.1369/0.1288/0.1920 / 0.53/0.58/2.75 / 0.0006; theta 0.1366/0.1287/0.1910 /
0.51/0.31/2.77 / 0.0005.  So NRMSE differs by at most 0.001 (the run-to-run spread was not measured), theta halves the
turn-locked error of the static parts against DCT, and A is at the floor because SimRack-1 has the exact offset.  Each
filter applied to the GT itself (NRMSE all/static/moving): DCT 0.0142/0.0089/0.0337, theta 0.0094/0.0000/0.0310.  DCT
changes even the static truth, because its rows do not sum to one.  Write-up `Slides/2026/1020/Claude outputs/
mace4d_theta/` (README.md, compare_mace4d_theta.py and .json, real_frame.png, real_shift.png, sim_nrmse.png,
sim_frame.png, mace4d_dct_periodic_theta_z364_3fps.gif, simrack1_gt_nofilter_dct_theta_z182_3fps.gif, and data/,
573 MB copied from Gautschi compare/).

### 2026-10-20 (MBIR vs MBIR-DCT vs MBIR-SVD with cos(theta), sin(theta) as fixed bases)
Ziyun asked for the experiment on the 4D phantom MBIR.  Done on the Mac from saved data, with no job: the filter is a
74 x 74 matrix along time, so slice 364 and the full-volume Gram give exact results.  Data: the 0917 MBIR, scan
frames 12-85 (as compare_real6.py); theta_t = -2.5 deg x (24 t + 23.5); Q = orth(mean-removed [cos, sin]); filter
I - QQ^t (symmetric, idempotent, rows sum to 1, all to 1e-15).  Results (variance removed / non-periodic changed /
RMS left 1e-4 at 1, 2, 3 cycles per turn and non-periodic / static A / whole-slice A on z364): MBIR 0 / 0 /
42.0 33.6 19.9 15.7 / 1.40 / 1.52; DCT 0.839 / 1.223 / 5.1 4.0 0.1 23.0 / 0.17 / 0.19; SVD 0.499 / 0.000 /
0.0 33.6 19.9 15.7 / 0.013 / 0.055; periodic (5 bases) 0.930 / 0.001 / 0 0 0 15.7 / 0.004 / 0.031.  The MBIR row
matches the 10-19 numbers, and the DCT and periodic rows match compare_real6.json.  So cos and sin remove the
once-per-turn shift better than DCT and leave non-periodic content alone, but the 2 and 3 cycles-per-turn parts (43%
of the MBIR temporal variance) stay and are visible in the GIF.  Folder `Slides/2026/1020/Claude outputs/svd_theta/`
(compare_svd_theta.py, .json, frame and curves figures, mbir_dct_svd_z364_3fps.gif, README.md).
Then (Ziyun's request) a fourth method, MBIR-SVD with k in {1, 2, 3}: B = [cos k theta, sin k theta], Q = orth with
a relative rank tolerance 1e-8, so sin 3 theta (1e-13) is dropped and Q has 5 columns.  Result 0.930 / 0.000 /
0 0 0 15.7 / static A 0.004 / whole-slice A 0.041, the same as the periodic removal (filters differ by <= 0.0017 per
entry).  The GIF, the frame figure (2 x 4: frames, and what each filter removed; below MBIR its turn-locked part),
and the curves figure now show four methods.  Labels use "k in {...}" because make_panel_gif.py splits at the
first "=".
Bar leak (Ziyun: why are there leaking voxels at the bar location): bar_leak.py / bar_leak.png in the same folder.
The filter fits one amplitude per sinusoid to all 74 frames, and the bar's turn-locked jitter (RMS 2.21e-3) exists
only after scan frame 36 (50 of 74 frames).  So the fit finds about 50/74 of the amplitude, removes too little
after the arrival, and subtracts the same sinusoid from the empty frames before it.  Extra removal before the
arrival against a fit on those frames alone (mean |.|, 1e-3; bar level 20.4): k in {1} 0.90 (0.89 from the jitter
after the arrival, 0.18 from the step); k in {1, 2, 3} 1.21 (1.12, 0.24).  A unit step at frame 36 leaks 0.009 /
0.012 (k in {1} / {1, 2, 3}) and 0.030 for DCT.  Remedy, not run: let the amplitude vary in time (the 10-09 local
fit, h = 3 frames, cut the periodic-removal shadow from 1.46e-3 to 0.93e-3).

### 2026-10-19 (idea: fix cos(theta) and sin(theta) as temporal bases and zero them)
Ziyun's idea: put cos(theta_t) and sin(theta_t) (theta_t = center angle of frame t) among the temporal bases, fit
the rest of the SVD with that constraint, and zero the two singular values.  Analysis: the result is X (I - P_B),
where P_B is the orthogonal projection onto the span of the two curves, so the rest of the SVD does not change it.
It is a per-voxel least-squares fit of a cos(theta_t) + b sin(theta_t), and it is an Nt x Nt filter that can replace
the DCT matrix.  Check on the saved V of the real 6-frame-per-turn scan (compare_real6_filters.npz, 1017
temporal_bases folder; theta_t = 60 deg * t, both curves made orthogonal to the constant): v1 and v2 lie 99.6% and
99.8% in span{cos, sin}; v3, v4, v5 lie 0.3% or less in it and 99.99% in harmonics 1 to 3 of theta.  So cos and sin
alone remove v1 + v2 (50% of the temporal variance) and leave the period-3 and period-2 parts (43%).  With
cos 2theta, sin 2theta, cos 3theta added (sin 3theta is zero at 60 deg steps), I - P_B equals the saved periodic
filter to 0.0017 (max entry); with cos and sin only, the difference is 0.044.  Nothing run on Gautschi.

### 2026-10-19 (slide with an animation of the turn-average operator R)
Ziyun asked for one slide that shows how R works with an animation instead of the definition.  make_R_animation.py
writes R_operator.gif (19.6 s, loops, 0.35 MB): a made-up voxel curve (slow change + a pattern that repeats every turn +
noise) over 24 frames, P = 6; step 1 the curve with color and marker by position in the turn; step 2 R applied one
position at a time (dots move to the average of frames k, k+6, k+12, k+18; the matching rows of the 24 x 24 matrix R
light up); step 3 R w (turn-locked part plus the mean of w); step 4 w - R w + mean(w) against the true slow change.
make_R_slide.py builds R_operator_slide.pptx from the master and "Title Only" layout of Ziyun_26_1022.pptx (read
from a copy; the deck itself was open and is untouched): title, two lines of text, the GIF.  validate.py passes;
checked with a Quick Look render.  Folder `Slides/2026/1019/Claude outputs/R_operator/`.
Second slide (Ziyun's request): make_f_animation.py writes f_value.gif (17.8 s, loops, 0.26 MB): two made-up curves
with zero mean and unit length over 36 frames (6 turns, P = 6), curve A a pattern locked to the turn, curve B a motion
of period 9 frames (1.5 turns) plus a slow drift; R applied to both one position at a time, then a gauge per curve
with f = ||R v||^2 / ||v||^2: A 0.99, B 0.01 (0.0075; at 24 frames B would be 0.03).  make_R_slide.py now takes
--slide R|f; f_value_slide.pptx validated and checked with Quick Look.  The shared GIF code moved into save_gif and
render in make_R_animation.py; R_operator.gif is byte-identical after that change.

### 2026-10-19 (SVD of the per-frame MBIR at 4, 6 and 8 frames per rotation: done)
Ziyun asked for the SVD of the 4D MBIR recons [X0, X1, ...] at 4, 6 and 8 fpr and plots of all temporal bases.  Taken
as the real scan Phantom_30s_Run1, per-frame MBIR, full res, nominal offset, frames inside views 288-2105: 4 fpr
1008/real_span180_step90_ds1/mbir.npy (scan frames 8-56, T 49), 6 fpr the 0917 MBIR init cache (scan frames 12-85, T 74;
15-its init, older code: a confound), 8 fpr 1008/real_span90_step45_ds1/mbir.npy (16-115, T 100).  mbir_svd_fpr.py: T x T
Gram of X - E in row blocks (float64), eigh, share, periodic fraction f with P = fpr (as compare_real6.py), sign fixed so
the largest entry is positive, spatial bases of the first 12 on z364; local synthetic check matches a direct SVD to
1e-13.  plot_mbir_svd_fpr.py (tested on synthetic bases): x axis = turns of the central view, (k + 1) / P;
temporal_bases_<P>fpr.png (all bases), temporal_bases_first10.png (side by side, scaled by sqrt(T)),
temporal_bases_overview.png (share, f, spectra in cycles per turn).  Job 17119005 (ai, 1 GPU, 30 min) pending
(estimated start 13:35); a login-node run was blocked by the permission check.  Code `~/PycharmProjects/scripts/2026/
1019/mbir_svd_fpr/`, output `~/Desktop/data/output/2026/1019/mbir_svd_fpr/`, copies `Slides/2026/1019/Claude outputs/
mbir_svd_fpr/`.
DONE: job 17119005 started 10:43 (not 13:35), 1.5 min on h012.  6 fpr shares reproduce compare_real6 (25.6/24.4/16.4/
15.5/11.1%); sum of eigenvalues = trace of the Gram to 2e-16.  RESULT: in every setting exactly P - 1 bases have f = 1.00
and they are the leading ones (4 fpr 3 bases 89.4%, 6 fpr 5 bases 93.0%, 8 fpr 7 bases 93.7%); every other basis has
f = 0.00, so the period-P space is filled completely and the split is clean.  Each periodic basis is one harmonic of the
turn (cos/sin pairs at 1, 2, 3 cycles per turn, a single basis at the Nyquist harmonic).  Share by harmonic (cycles per
turn 1/2/3/4): 4 fpr 76.7/12.7; 6 fpr 49.9/32.0/11.2; 8 fpr 40.1/32.8/15.0/5.9.  Absolute RMS temporal deviation per voxel
(1e-4 recon units): harmonic 1 44.3/42.0/36.4, harmonic 2 18.0/33.6/32.9, harmonic 3 -/19.9/22.3, harmonic 4 -/-/14.0,
non-periodic 16.5/15.7/14.4 (4/6/8 fpr).  So the once-per-turn part falls slowly with the frame span (ratio 1.22:1.15:1;
offset-model MBIR A 1.70/1.48/1.39 gives 1.22:1.06:1) and the half-turn part nearly doubles from 180 to 120 deg frames,
then stays; the non-periodic content is the same in all three.  The non-periodic bases are shared across settings at the
same time: the slow trend (4 fpr comp 4, 6 fpr comp 6, 8 fpr comp 8, 0.06 cycles per turn; correlation 0.993-0.994
with 6 fpr on a common turn axis), a hump peaking near turn 8.5 (4 fpr comp 7 vs 6 fpr comp 9: 0.994), and the pair at
0.67-0.68 cycles per turn (4 fpr 5-6, 6 fpr 7-8, 8 fpr 9-10), so that pair (the 10-17 "period 8.9 frames") is fixed in
time, not in frames: an object or scanner motion of period about 1.48 turns, not a frame-construction effect.  Caveat:
6 fpr is the 0917 init (other code, 15 its), so absolute 6 fpr numbers are not strictly comparable.  Figures in the
local folder: temporal_bases_{4,6,8}fpr.png, temporal_bases_first10.png, temporal_bases_overview.png.
SVD of X without removing the mean (Ziyun's request, 6 fpr): job 17127338 (27 s) saved X^t X
(mbir_gram_uncentered.py -> mbir_gram_uncentered_6fpr.npz); plot_uncentered_6fpr.py derives both SVDs from it (centered
one matches mbir_svd_6fpr.npz to 1e-15).  The mean frame holds 74.6% of ||X||^2.  Basis 1 of X is the constant curve
(mean 0.99998; f with Pi 4e-5, with R 1.00); bases 2-12 of X match centered bases 1-11 with |cos| >= 0.99998 and means
<= 0.004 (vs 1 for the constant).  Mixing term c_t = <x_t - mean, mean> as a cosine: RMS 0.011, max 0.026 (76% of it
turn-locked).  Removal with the bases of X and f with Pi (bases 2-6): differs from the centered removal by 1.3e-4 of the
removed energy, voxel means move 0.17% RMS, max change on z364 0.7% of the slice max.  With f from R, basis 1 (the mean)
is removed too: voxel means change 100%, z364 changes up to 65% of the slice max.  So on this data centering matters
only through the f definition; the synthetic test (3% brightness term, mean 97.6% of ||X||^2) overstated the mixing.
Figure temporal_bases_uncentered_6fpr.png, numbers uncentered_6fpr.json.

### 2026-10-18 (full MACE4D with the periodic removal in place of the DCT filter: jobs submitted)
Ziyun asked for a full 4D MACE run of Phantom_30s_Run1 with the DCT filter replaced by the periodic component removal of
periodic_modes.tex.  Wrapper `run_with_periodic_removal.py` (driver unchanged, run by runpy, as the 09-24 and 10-05
wrappers): temporal_filter_matrix returns an identity placeholder; after the init is computed or loaded, H = I - V_Omega
V_Omega^t (SVD of the init minus its temporal mean, G accumulated in z slabs on cuda:0 in float64, f > 0.5, share >= 1e-3)
is written into it in place, so the data-fit outputs, the denoiser inputs and the denoiser statistics all use H; a guard
raises if the filter is used before H exists; periodic_filter.json/.npz record shares, f, Omega and checks of H.
Driver settings of the 10-01 DCT baseline (job 16664243: 99 frames, full res, nominal offset, FDK init, 10 its), with
sigma_noise 0.005993252620100975 and denoiser_sigma_x 0.0006083836196921766 pinned to that run's values, so the filter is
the only difference.  Local synthetic test passed (guard, slab gram = direct gram, H symmetric, rows sum 1, voxel means
kept).  Login-node CPU smoke test (ds8, 12 frames, 1 it) computed H (components 1-4, 99.0%, f >= 0.9999, trace 8) and
configured the denoisers, then timed out at 25 min in iteration 1 (no error).  Ziyun chose 45 min (10-01 run 28.5 min,
10-05 run 27 min end to end) and a chained GPU smoke test.  Jobs: 17081656 smoke (1 GPU, 15 min, ds8, 12 frames, 1 it;
fails unless the recon .npy is saved), 17081657 full (4 GPUs, 45 min, afterok 17081656).  Code
`~/PycharmProjects/scripts/2026/1017/mace4d_periodic/` (copies in `Slides/2026/1017/Claude outputs/mace4d_periodic/`),
output `~/Desktop/data/output/2026/1017/mace4d_periodic{,_smoke_gpu}/`.  Gautschi checkout 4D_viewer 79d9600 (recon code
equal to 157deaa except docstrings).  Not yet: displacement A of frames 12-85 against the 10-01 DCT run.
DONE: smoke 17081656 55 s (h006, recon saved); full 17081657 27 min 08 s (h011, exit 0, 10 its, change it10 1.16%, DCT
baseline 1.15%; sigma_x pinned as planned).  H from the 99-frame FDK init removed components 1-4 only (75.2% of the
temporal variance; f 0.9996-0.99996; component 5 on f <= 4e-4; trace 95; max |H - (I - Pi)| 0.012).  Harmonic split of the
FDK init: period 3 holds 45.8% (v1, v2), period 6 29.4% (v3, v4), period 2 0.0000, so H removes periods 6 and 3 fully and
keeps the period-2 curve (unlike the MBIR frames of periodic_modes.tex, where period 2 held 11.2%).  H is frozen, so any
period-2 content that the iterations create is not removed.  Recon
`recon_4d_Phantom_30s_Run1_Dec2024_voxel_pitch_119.56um_frames_99.npy` + GIFs in the output folder.  Not yet compared.
2026-10-19 viewing: ai and smallgpu estimated starts were 10-22, and highmem needs >= 96 cores for jobs that need more
memory than a standard node (this one does not), so the WebAgg route was not used.  Slices 300-427 (slice 64 = 364) of all
99 frames were cut on the login node from this recon and the 10-01 DCT recon (16-20 s each, 3.4 GB each, in
`.../mace4d_periodic/view_slab/`), copied to the Mac at 9 MB/s (12 min), and shown side by side in the 4D viewer of the
local checkout (4dbhc, macosx window, display 0-0.03).  The local slab copies were deleted on Ziyun's request.
YZ GIF (Ziyun's request): `Slides/2026/1019/Claude outputs/mace4d_periodic/mace4d_dct_vs_periodic_yz_x130_6fps.gif`
(x = 130, all 99 frames, DCT on the left, periodic removal on the right (--layout row), window 0-0.03, 6 fps at Ziyun's request (one turn per second); made on Gautschi with the 1008
make_panel_gif.py from dct_x130.npz and periodic_x130.npz in `.../mace4d_periodic/gif_yz/`).  The slice reaches 0.063
(p99.9), so dense parts saturate in the 0-0.03 window.

### 2026-10-17 (core_properties.tex)
New short note `Overleaf/Sensor Orthogonal Reconstruction -- Theory/core_properties.tex` (+ .pdf, 2 pp, compiles clean) on Ziyun's request:
setup plus five properties with short proofs: (1) 1^t v_r = 0 for sigma_r > 0; (2) X - sum_Omega s_r u_r v_r^t = X(I - V_Omega V_Omega^t)
via (X - E)v_r = s_r u_r and E V_Omega = 0; (3) H_Omega 1 = 1, mean kept; (4) H_Omega is an orthogonal projection and
||X||^2 = ||X~||^2 + sum_Omega s_r^2; (5) at most P - 1 bases with f_r = 1, and with P - 1 of them V_Omega V_Omega^t = R - 11^t/T,
X~ = X(I - R) + E (R = average over same turn position, as in periodic_modes.tex).  Checked on synthetic frames (N 400, T 74, P 6):
(1)-(4) hold to 1e-15; (5) holds to 5e-3 since f_r = 0.9999 there, not exactly 1.  The 6th basis with f > 0.999 is the sigma = 0
basis 1/sqrt(T), which eps keeps out of Omega.

### 2026-10-17 (periodic_modes.tex walked through for Ziyun)
Found while explaining it: at P = 6 the zero-mean period-6 space has dimension P - 1 = 5, and the five removed
components have f = 0.99997 (compare_real6.json; the rest <= 2e-5), so the removal there equals X (I - Pi_P) (subtract
each voxel's mean over frames at the same turn position) and tau, eps do no work.  The DCT row sums (0.968-1.017) come
from norm='ortho' in temporal_filter_matrix: the constant curve has 0.2% of its energy outside DCT-I mode 0 (0 with
norm=None).  The DCT filter keeps 9% of the energy of the period-6 space (||H Pi_P||^2 / ||Pi_P||^2).
Second walk-through (step by step): f of test curves at T = 74, P = 6: linear trend 0.002, one slow cycle
over the scan 0.003, white noise mean 0.069 (= 5/73), cosine of period 6.5 frames 0.004, so the score needs an exact
integer period.  Any artifact that depends only on the view angle lies in the range of Pi_P (rank <= P - 1) at every
order, not only to first order.
All 73 temporal bases plotted (Ziyun's request): `Slides/2026/1017/Claude outputs/temporal_bases/` (plot_temporal_bases.py,
temporal_bases_all.png, temporal_bases_overview.png; data compare_real6_filters.npz copied from the 1009 Gautschi
output).  Components 1-2 are period 6 (a cos/sin pair), 3-4 period 3, 5 period 2, so the five removed bases are the
three harmonics of the period-6 space.  6 and 9 are slow trends.  7 and 8 are a pair in quadrature with a period of 8.9
frames, not a scanner period (hypothesis: a rotating gear; not checked with u_7, u_8).  From about 20 on, the main
frequency rises with the index, and no basis after 5 has power at periods 6, 3, or 2 frames.
Harmonic split of the 93%: each of v1-v5 is >= 99.5% one harmonic; period 6 holds 49.9% of the temporal variance,
period 3 32.0%, period 2 11.2%.  The measured slab shift of the MBIR frames has turn-locked power (voxel^2 per frame)
2.237 at period 6, 0.000 at period 3, 0.061 at period 2: a shift that turns with the view flips sign after half a turn,
so it has only odd harmonics.  So v3, v4 (32%) are not a shift (u3, u4 in Fig. 1 show paired lines of both signs along
edges); hypothesis: limited-angle artifacts, which repeat after half a turn (conjugate views, same missing wedge),
consistent with SimRack-1 FDK static edges (10-08: period 3 > period 6).  v5 holds 22% of the energy of v1 + v2, while
the shift's period-2 power is 2.7% of its period-6 power, so most of v5 is not the shift either (cause not known).
Formula notes in `Slides/2026/1017/Claude outputs/svd_formulas/svd_formulas.{tex,pdf}` (dimensions, rank, zero mean,
share, Pi_P, removal as a time filter).  periodic_modes.tex: the Pi_P paragraph rewritten on Ziyun's request without the
class notation C_t: averages over frames t, t +- P, ..., minus the overall mean, with a T = 9, P = 3 example written out,
and a curve w so the entries are not confused with the bases v_r.  Compiles clean (checked in a scratchpad copy); the
note now runs to 6 pages, and page 6 holds only the Gautschi path.  Then Pi_P renamed R everywhere in the note (Ziyun
found Pi odd; R was unused, A and M are taken by the shift fit), also in svd_formulas.tex; both compile clean.
Then (Ziyun's go) R in the note is the average over frames at the same position in the turn only, without subtracting
the overall mean, so it projects onto all P-periodic curves, f = 1 for any such curve, and Q = I - R.  f_r and Q are
unchanged (checked on the saved V: differences 4e-15 and 1e-16); the code's Pi = R - 11^t/T gives the same results.
The note is back to 5 pages.  svd_formulas.tex keeps the zero-mean version of R.

### 2026-10-17 (4D beam hardening correction: options and first test, jobs submitted)
Ziyun asked for ways to bring the plastic and metal beam hardening correction (`correct_sino_plastic_metal`) into
MACE4D, on mbirtorch branch `4dbhc` (= prerelease 296f738), tested on Tella_15cP downsampled 2, partial frames.
Key fact: the 3D correction changes a ray using only its metal sinogram m and one fitted theta,
y_corr = c (y - S_m(m)) / S_p(m) + m; the plastic sinogram only enters the fit.  So in 4D, theta (spectrum and
materials) can be shared by all frames, and the 4D question is which m to use at a view.  In Tella the metal IS the
moving part: the spring stretches from rows ~100-230 (frame 0) to ~100-520 (frame 64) at full res.
Options: (1) one corrected copy of each frame's views from that frame's volume (1a theta per frame, 1b one theta);
(2) one corrected sinogram, m and p of a view = hat-weighted mean of the two frames that contain it (weights sum to 1
at overlap 2), one theta; (3) alternate correction and MACE4D, as recon_plastic_metal's 3 passes.  All arms use one
segmentation, Otsu thresholds computed once over all frames.
Code (uncommitted): `mbirtorch/preprocess/beam_hardening_4d.py` (segment_frames, frame_material_sinograms,
blend_frames_to_views, correct_sino_plastic_metal_4d; reuses the private fit and correction helpers unchanged).
Local checks: blend weights sum to 1; one-frame segmentation equals segment_plastic_metal; synthetic fit recovers
theta and corrected = p + m to 1e-5 relative.  Frame copies reach MACE4D by stacking them and resetting
mace.view_slices and mace.sinogram_shape in the script (no class change).
Gautschi: code `~/PycharmProjects/scripts/2026/1017/bhc4d/` (bhc4d_run.py, bhc4d_metrics.py, run_bhc4d.sbatch),
output `~/Desktop/data/output/2026/1017/bhc4d/`, mbirtorch copy of 4dbhc in `.../bhc4d/mbirtorch_4dbhc` on PYTHONPATH
(the cluster checkout is on 4D_viewer and has no beam_hardening.py).  24 frames, 10 its per run, seed 0, stop 0,
driver settings, DCT on, 1 GPU each.  Jobs: 17061356 smoke (6 frames, 1 it, whole chain), 17061357 base, then
17061358 control, 17061359 frame_theta, 17061360 frame_global, 17061361 blend (afterok smoke and base).
Metric: streak index = RMS of the z high-pass (sigma 2) of plastic voxels, binned by distance from metal (base masks).
Smoke and base done (base 5 min on 1 GPU; spring still in frames 0-8, moving 14-23).  Pass 1 arms done (~5 min
each).  Streak RMS (1e-4) 1-3 / 3-6 / 20+ voxels from metal: control 174.7 / 72.6 / 15.2; frame_theta 143.2 / 59.1 /
13.4; frame_global 157.9 / 62.4 / 13.5; blend 155.3 / 62.5 / 13.5.  Within 1-6 voxels, still / moving frames: control
126.4 / 134.0; frame_theta 102.2 / 110.7; frame_global 107.2 / 123.9; blend 105.1 / 122.4 (1b and 2 lose half their
gain where the spring moves).  Plastic mean -4% everywhere, metal mean -5 to -11%.  Consensus change at it 10: control
3.8% (base also levels at 3.84%), BHC arms 1.94-2.00% (possibly self-consistency: the correction adds back the
recon's own metal projection).  Theta: theta0 ~1.15 and the p*m cross term ~2.9-3.0 in every fit (positive, the
opposite of physical beam hardening); metal-only and higher terms small and unstable (per-frame std ~0.7).
PROBLEM: all BHC arms add broad bright wedges in the outer region of axial slices, static across frames (not the
120-degree limited angle), and they brighten z182 in frames 0-5 where no ray touches metal.  Cause found in code:
each frame model auto-sets sigma_y from the sinogram RMS and sigma_prox from a sinogram-based recon_std, so the
correction also changed the data-fit strength of every frame.  Rerun with --pin_regularization (regularization from
the measured sinogram in every arm; also logs what the corrected sinogram would give) in bhc4d/pinned/: jobs
17069354 control, 17069355 frame_theta, 17069357 frame_global, 17069358 blend, 17069359 metrics.
Pinned results: the corrected sinogram would have lowered sigma_y by 21% and sigma_prox by 30% (so pass 1 was
confounded), but pinning did NOT remove the wedges or the z182 brightening in frames 0-5 (mean diff +0.00066 both
ways): that hypothesis is rejected for the wedges.  Pinned streak RMS (1e-4) 1-3 voxels: control 174.7, frame_theta
151.1 (-13%), frame_global 166.5 (-5%), blend 163.6 (-6%); still / moving within 1-6: control 126.4 / 134.0,
frame_theta 110.0 / 115.2, frame_global 115.3 / 128.9, blend 113.0 / 127.4.  Plastic mean 20+ voxels -4% in all arms.
Per-frame theta (frame_theta): the p*m term is positive in EVERY frame, still ones too (2.1-2.8 still, 3.4-4.1
moving); the linear metal term ~0 throughout; m^2 positive in still frames, metal terms unstable in moving frames.  So
the odd fit is mostly not from 4D motion.  theta0 alternates with period 3 frames (180 deg) = per-frame normalization
of p.  Open hypotheses: frames 0-5 change at z182 by DCT mixing over all frames; wedges and plastic darkening by the
fit putting metal attenuation in p*m.  Next: 3D control (bhc3d_still.py: views 0-143, spring still, MBIR vs
recon_plastic_metal, theta from the same code) job 17072417; outer loop (pinned) frame_theta pass 2 17072418 and
pass 3 17072419, blend pass 2 17072420, control pass 2 17072421.
3D control done (job 17072417, 5 min): theta from the still-spring 3D MBIR [1.18, 2.94, -2.77, -0.01, 2.81, -1.36]
(same character: positive p*m, linear metal ~0).  recon_plastic_metal vs MBIR (views 0-143): streak RMS 1-3 / 6-10
/ 20+ voxels 368 -> 338 (-8%) / 60.2 -> 49.4 (-18%) / 22.8 -> 20.5 (-10%); plastic mean 20+ -6%; metal mean -7%.  So
the plastic darkening, lower metal and the odd fit belong to the BHC model on this object, not to the 4D use.  4D
frame_theta reduces streaks about as much as 3D (-13%).  Haze check (z182, window 0-0.012): control air ring (r 40-60)
mean 0.0002, frame_theta 0.0009, correlation with control structure -0.16, so it is an artifact (about 3% of plastic),
banded, and the plastic rings turn slightly wavy.  Hypothesis: correction errors on metal rays make haze in the spring
frames (12-23) and the DCT filter (acts on all 24 frames) spreads it to frames 0-5.  Test: pinned_nodct/ control and
frame_theta with --no_dejitter (17075639, 17075640, metrics 17075641).  Outer-loop metrics: pass 2 17075642, pass 3
17075643.
### 2026-10-19 (4D BHC continued: outer loop, DCT test, the clamp at rays without metal)
Outer loop (pinned) does not help: streak 1-3 voxels frame_theta pass 1/2/3 151.1 / 159.0 / 151.7 (control pass 2
174.2); moving frames 115.2 / 125.2 / 118.4; blend pass 2 170.2 (worse than pass 1 163.6).  Metal mean and near-metal
plastic keep drifting down (metal 0.125 -> 0.121, plastic 1-3 34.5 -> 33.7 at pass 3).
DCT test (no_dejitter frame_theta first run 17075640 died on node h018 with no log, signal 53; rerun 17118851 with
--exclude=h018): haze at z182 outer ring in frames 0-5 is 0.00070 with DCT off vs 0.00068 on, so the DCT filter does
NOT spread it (rejected).  No metal at z182 in frames 0-5 (max 0.016-0.023 < threshold 0.079); metal only at z 40-120
and z 320-364.  Cause in code: _correct_plastic_sinogram clamps y - S_m(m) at 0 at EVERY ray; at rays without metal the
correction is otherwise the identity, so the clamp turns negative noise of air rays into 0, a positive bias outside the
object (the 3D method does the same).  Added metal_rays_only to the 4D module (keeps the measured value where every
normalized metal sinogram is below _METAL_SUPPORT_FLOOR; logs the metal ray fraction and the mean change at the other
rays).  Local check: default sets negative non-metal rays to 0 (+0.0027 mean on the toy), metal_rays_only keeps them,
metal rays identical.  Gautschi copy updated (COPY_SOURCE.txt).  Jobs (pinned, metal_rays_only, pinned_metalonly/,
control = pinned/control): 17120788 frame_theta, 17120789 blend, 17120790 metrics.
RESULT (metal_rays_only, pinned): only 8.8-9.5% of rays meet the metal; the default clamp had changed ~30% more rays
(mean change at rays without metal +0.026).  Haze gone (z182 outer ring frames 0-5: 0.00068 -> 0.00001; RMS diff
0.00158 -> 0.00024); plastic far from metal within 0.2% of control (was -4%); consensus change at it 10 3.68% =
control (the earlier faster settling also came from the clamp).  Streak RMS (1e-4) 1-3 / 3-6 / 20+: control 174.7 /
72.6 / 15.2; frame_theta 154.4 / 63.6 / 14.9; blend 166.7 / 66.9 / 15.0; still / moving: control 126.4 / 134.0,
frame_theta 111.1 / 119.1 (-12% / -11%), blend 114.0 / 130.8.  Metal mean -7%, plastic 1-3 voxels -3.5% (correct or
not: unknown).  Recommendation: option 1a (frame copies, theta per frame) with metal_rays_only, one pass.  Write-up:
`Slides/2026/1019/Claude outputs/bhc4d/README.md` (scripts, metrics, figures).  Not committed: beam_hardening_4d.py on
4dbhc.  Open: whether the same clamp causes the 6% plastic drop of the 3D method (not tested in 3D); full resolution
and all 65 frames; 1b not rerun with metal_rays_only.

### 2026-10-09 (periodic component removal: an alternative to the DCT filter, documented)
Ziyun asked whether eSMART-RECON (Li et al., IEEE TMI 2020; summary already in the Theory folder as existing_method.tex)
offers a robust replacement for the DCT filter.  Idea taken: SVD of the mean-removed frames X - E = U S V^t, remove the
components whose temporal basis repeats every P frames (P = frames per rotation), measured by the periodic fraction
f_r = ||Pi_P v_r||^2 / ||v_r||^2 (Pi_P: average over frames at the same position in the turn, minus the mean), tau 0.5;
no soft thresholding, no DFT-peak test.  Equivalent to X (I - V_Omega V_Omega^t): a filter along time whose removed
curves come from the data.  Test (post-processing on the 64-slice slab images of frame_shift/slabs.npz, real scan,
nominal geometry): MACE4D without DCT, 4/6/8 fpr: removes 12-14% of the temporal variance (2-5 components), displacement
A 0.83/0.88/0.98 -> 0.062/0.023/0.028 voxel (MACE4D with DCT 0.059/0.015/0.090), residual 0.13-0.15 (DCT 0.18-0.36).
At 6 fpr: component 1 (83.5%, f 0.00) = rack motion, 2-3 (9.1%, 3.1%; f 0.99, 0.89) = edge images (displacement),
4 (1.7%, f 0.06) = teeth, kept.  FDK/MBIR: periodic components hold 44-92% (limited-angle artifacts too).  Noise-level
components cross the threshold (needs an energy floor).  FDK 4 fpr residual grows 0.17 -> 0.28 (unexplained).
Documented as `Overleaf/Sensor Orthogonal Reconstruction -- Theory/periodic_modes.tex` (+ .pdf, compiles clean, 4 pp),
figures/periodic_modes_fig{1_components,2_displacement}.png, code/periodic_modes/ (periodic_modes_test.py,
frame_shift.py, periodic_modes_test.json).  Gautschi output `~/Desktop/data/output/2026/1009/periodic_modes/`.
Not yet: full volumes, SimRack-1 with ground truth, inside MACE4D.
SimRack-1 4/8 fpr runs (16917513-20) all done 10-08 night; sim_frame_shift (16917521): static-mask displacement A
~0 for MBIR (0.005/0.005/0.028 at 4/6/8 fpr) and both MACE4D (<= 0.001); FDK 0.058/0.028/0.557.  The whole-image
registration gives 0.8-1.2 voxel for every method incl. MACE4D+DCT on the SimRack slab, so it fails there (sparse slice,
as the 10-05 note found); only the static measure counts in simulation.
Then Ziyun asked: apply DCT and the new method to the MBIR recons, compare, and replace the experiment in the note.
`compare_dejitter.py` (job 16924053, ai 1 GPU 1.5 h, code from the 1005 archives): both methods as T x T matrices
along time on full MBIR volumes (periodic: f > 0.5 and variance share >= 0.001); parts gt (window-mean GT of SimRack-1
frames at 4/8 fpr via scan_simulation.ground_truth_frames, saved as ground_truth_window_mean.npy in simrack1_fpr/fpr4,
fpr8), sim (NRMSE all/static/moving, periodic and other error RMS, static-slab A, removed variance and non-periodic
share), real (A, residual, removed shares; 6 fpr MBIR = 0917 init).  Output `~/Desktop/data/output/2026/1009/compare_dejitter/`.
Scripts `~/PycharmProjects/scripts/2026/1009/compare_dejitter/`.
Ziyun narrowed it: only the 4D phantom, 6 fpr, MBIR ("we have not gone that far").  16924053 cancelled after the GT part
and SimRack-1 4 fpr (printed: NRMSE all none ?/dct 0.2076/periodic 0.2114, moving 0.2641 vs 0.2842; not used).
`compare_real6.py` (job 16924075, 44 s): MBIR of 09-17, scan frames 12-85, full volumes, filters as T x T matrices.
Components: first five periodic fraction 1.00 hold 93.0% (25.6/24.4/16.4/15.5/11.1%), sixth 1.2% f 0.00 = rack (kept).
none A 1.480 residual 0.328; DCT A 0.181 residual 0.594, removed variance 0.839, change to the non-periodic part 1.223;
periodic A 0.007 residual 0.215, removed 0.930, non-periodic 0.001.  DCT rows do not sum to one (0.968 first frame);
its displacement curve beats (period 6 falls between DCT-I modes 24 and 25 at T = 74).  The experiment section of
periodic_modes.tex replaced with this (5 pp, compiles clean); figures periodic_modes_fig{1_components,2_displacement,
3_frame}.png; code/periodic_modes: compare_real6.py, make_figures_real6.py, frame_shift.py, compare_real6.json (the
old test files removed).
GIFs (z364, frames 12-85, 3 fps, window 0-0.03): `Slides/2026/1009/Claude outputs/dct_vs_periodic/`
mbir_dct_periodic_z364_3fps.gif (side by side) and mbir{,_dct,_periodic}_6fpr_z364.gif.  Rack bar region (1349 pixels,
empty before scan frame 36, about 0.021 after): before arrival MBIR 0.0001-0.0003, DCT +-0.0008 alternating, periodic
0.0000-0.0007 alternating, i.e. both filters leak about 3% of the bar into earlier frames; the arrival at frame 36
(0.0155) is kept by both.
Shadow (Ziyun: reduce it by tuning).  Cause: the jitter at the bar pixels exists only after the bar arrives, and the
global model removes it with constant strength from all frames.  Tests on slice 364 (shadow_test{,2,3}.py, in the
dct_vs_periodic folder; shadow = mean |value| of the bar region before scan frame 36; jitter = RMS of Pi_P over the
object; A, residual of slice 364): MBIR 0.52e-3 / 3.29e-3 / 1.52 / 0.61; DCT 1.16 / 0.49 / 0.19 / 0.84; global periodic
1.46 / 0.017 / 0.031 / 0.54; pixel gate alone removes the shadow but leaves A 0.15-0.41; running-median detrend does not
help (1.40); LOCAL removal (per frame, Gaussian-weighted LS over nearby frames with columns [V, 1, s - t], a T x T
matrix) h = 3 frames: 0.93 / 0.14 / 0.008 / 0.31; h = 3 + pixel gate 0.02-0.1: 0.56 (= MBIR) / 0.52 / 0.047 / 0.35.
GIF mbir_shadow_variants_z364_3fps.gif (5 panels).  Tuned and tested on the same slice only; not yet in the note.
Jitter table for Ziyun's slide (4 methods x 3 settings): `Slides/2026/1008/Claude outputs/frame_shift/jitter_table.py`
-> jitter_table.csv: per axis, the shift averaged over frames at the same position in the turn (one curve over a
turn), peak-to-peak and RMS.  Peak-to-peak (x, y) voxels: FDK (2.54, 2.25) / (2.38, 2.03) / (2.27, 1.69) at 4/6/8 fpr;
MBIR (2.64, 4.17) / (2.67, 3.46) / (2.50, 2.84); MACE no DCT (1.27, 2.02) / (1.67, 1.77) / (1.82, 2.04); MACE DCT
(0.04, 0.21) / (0.09, 0.03) / (0.26, 0.12).  6 fpr MBIR = 0917 init (older code).
Better display (jitter_loops.py -> jitter_loops.png, jitter_diameter.csv): per method, the (x, y) shift averaged over
frames at the same position in the turn, joined into a closed path over one turn; one panel per setting; size =
diameter (largest distance between two positions).  Diameter voxels 4/6/8 fpr: FDK 2.59/2.43/2.46; MBIR 4.25/3.48/2.96;
MACE no DCT 2.04/2.02/2.26; MACE DCT 0.21/0.09/0.28.
(jitter_loops.py later gained a --static mode outside this session; legends now show method names only.)
SimRack-1 slide set (Ziyun: GIFs and x-shift plots, 4 methods x 3 settings): `Slides/2026/1009/Claude outputs/simrack1_fpr/`
sim_<method>_<fpr>fpr_<span>deg.gif (z182, window 0-0.03, fps fpr/2; 6 fpr = 1005 baselines frames 12-85 from the 1007
slices) and sim_<method>_shift_x_<fpr>fpr.png (plot_sim_shift_x.py; static-parts registration from sim_frame_shift.json,
y axis +-1 voxel of 0.2391 mm).  Max |x shift|: MBIR 0.19/0.14/0.30, MACE no DCT 0.13/0.05/0.08, MACE DCT 0.12/0.04/0.05,
FDK 0.24/0.52 at 4/6 fpr.  FDK 8 fpr: the static registration fails on 59 of 100 frames (90-degree FDK streaks; more
smoothing and a bounded step, fdk8_static.py, do not help); failed frames are omitted and counted in the plot.
Then (Ziyun's suggestion) displacement against the GROUND TRUTH instead: gt_shift.py (job 16924562, 27 s; output
`~/Desktop/data/output/2026/1009/gt_shift/gt_shift.json`): each frame's 32-slice slab at z182 registered to its own
window-mean GT slab, whole image, cross correlation (and least squares).  GT of 4/8 fpr frames = the files saved by the
cancelled 16924053 gt part (fpr4/fpr8/ground_truth_window_mean.npy); frame NRMSE matches the baselines (6 fpr FDK 0.614,
MBIR 0.322, MACE 0.137), so frames and GT correspond.  Works for every stack incl. FDK 8 fpr.  Max |x shift| (SimRack
voxels, 0.2391 mm) 4/6/8 fpr: FDK 0.08/0.21/0.28, MBIR 0.12/0.31/0.33, MACE no DCT 0.07/0.05/0.07, MACE DCT
0.06/0.04/0.07; A <= 0.075.  The 12 sim_<method>_shift_x_<fpr>fpr.png redrawn from it (plot_sim_shift_x.py); the
static-mask version is replaced.
SimRack-1 loop plot (sim_jitter_loops.py, from gt_shift.json xcorr, mean subtracted as for the real scan):
sim_jitter_loops.png (own scale, +-0.146 voxel) and sim_jitter_loops_mm.png (--real_scale: mm on the real figure's
range +-0.287 mm, where all sim loops are dots).  Largest loops: FDK/MBIR at 8 fpr, about 0.1 voxel (0.03 mm) from the
center, a small turn-locked pattern; MACE runs about 0.01 voxel.  The 12 x-shift plots redrawn at +-0.4 voxel.
Center y-z slice (x65) GIFs of the same 12 stacks: sim_<method>_<fpr>fpr_<span>deg_yz.gif (make_panel_gif.py --plane x).
Everything (12 axial GIFs, 12 y-z GIFs, 12 x-shift plots, 2 loop plots) in simrack1_slides.zip in the same folder.
Ziyun: why is the sim shift "weird" / "but there is shift estimated".  Causes: spike at ~1800 deg in every method =
the rack's front end inside the slab (enters z = -3.7 mm at ~1520 deg, t 7.6 s; at z -2.2 mm at 1800 deg); later
growth = limited-angle streaks around the rack (non-rigid error read as a shift), worst at 8 fpr.  Test: gt_shift.py
gained 'static' (least squares on the static mask against GT; rerun 39 s).  Turn-locked part A on static pixels: MACE
0.000-0.001, MBIR 0.005/0.005/0.013 voxel; per-frame max 0.04-0.21 (scatter of a 376-pixel mask); FDK 8 fpr and MBIR 8
fpr static fails (max 25 / 3.4).  Real MBIR A 1.48 real voxels = 0.74 SimRack voxels, about 150x the sim static A.
Ziyun: estimate from one slice, do not average slices.  jitter_slice364.py (same folder; uses the z364 slices saved for
the slide GIFs; Gaussian 1.5 smoothing and cross-correlation to the stack mean kept) -> frame_shift_z364.json,
jitter_diameter_z364.csv, jitter_loops_z364.png.  Diameter voxels 4/6/8 fpr: FDK 2.02/2.08/2.24; MBIR 4.03/3.39/3.09;
MACE no DCT 2.01/2.02/2.16; MACE DCT 0.20/0.11/0.29 (slab values within 0.1-0.4 except FDK, which drops 0.2-0.6).
Ziyun questioned MBIR > FDK.  The difference was along y only and came from the whole-image registration.  Static-only
registration (static_check.py: static mask = object pixels with low temporal std in MACE4D+DCT, moving region dilated 4;
least-squares translation on the mask; -> static_shift.json; jitter_loops.py --static -> jitter_loops_static.png,
jitter_diameter_static.csv).  Diameter voxels 4/6/8 fpr: FDK 3.84/3.26/4.68; MBIR 3.86/3.33/3.25; MACE no DCT
1.88/1.87/1.96; MACE DCT 0.20/0.09/0.26.  FDK = MBIR at 4 and 6 fpr (4 fpr paths coincide); FDK 8 fpr irregular and
larger (90 deg FDK streaks; SimRack FDK 8 fpr static A was also spurious, 0.557).  Static-only numbers are the ones to
report; whole-image FDK was biased low.
Ziyun: the static loops go back and forth.  Cause: per-frame streaks in the static region also repeat every turn,
so turn-averaging keeps them.  Robust measure: A, the circular part of the fit against the central view angle.
Static-only A voxels 4/6/8 fpr: FDK 1.64/1.42/1.33, MBIR 1.64/1.47/1.38, MACE no DCT 0.77/0.86/0.92, MACE DCT
0.05/0.02/0.09; direction -85 to -100 deg; MBIR and MACE A nearly equal for both registrations.  Zigzag (turn-averaged
minus circle, RMS) static: FDK 0.63/1.40 at 6/8 fpr, MBIR 0.55 at 8.  Figure jitter_circles.png (fitted circles solid,
turn-averaged positions faint), jitter_circles.csv, jitter_circles.py.

### 2026-10-08 night (SimRack-1 at 4 and 8 frames per rotation: jobs submitted)
Context: Ziyun disagreed that the overlay of the real-scan displacement curves argues against Charlie's synergy view (any
effect tied to a frame's coverage repeats every turn; I conceded the overlay only fits the angle-locked view, it does not
exclude synergy).  Ziyun asked for SimRack-1 at 8 (and 4) fpr, the same frame settings as the real scan.  Folders
`~/Desktop/data/output/2026/1008/simrack1_fpr/fpr{4,8}/` (sinogram.npy -> SimRack-1 sinogram_noisy.npy, config.json =
the dataset's model params); real_frames.py (same file as the real runs) with --frames_per_rotation, views 288-2105.
Jobs per fpr: fdk (1 GPU, 15 min), mbir, mace4d_nofilter, mace4d (2 GPUs, 1 h): fpr4 16917513-16; fpr8 16917517-20.
Measurement 16917521 (afterany): sim_frame_shift.py, slab of 32 slices around z182 (= 64 full-res slices), 4/6/8 fpr
(6 = the 1005 baselines, frames 12-85), two registrations: whole image (as the real scan) and least squares on the
static mask only (GT slab never changes over 99 windows, moving region dilated 3 px, near material); synthetic test:
static registration recovers a planted 0.8-voxel turning shift exactly while a moving blob biases the whole-image one
to 0.67.  Output `.../simrack1_fpr/shift/` (sim_frame_shift.json, static_mask.npy).  Scripts
`~/PycharmProjects/scripts/2026/1008/simrack1_fpr/`, copies in `Slides/2026/1008/Claude outputs/simrack1_fpr/`.

### 2026-10-08 (real scan with 90 deg frames, 45 deg step, nominal offset: jobs submitted)
Ziyun asked for FDK, MBIR and both MACE4D runs on Phantom_30s_Run1 with frames of 90 deg starting every 45 deg (8 per
turn), nominal channel offset, resources like the SimRack-2 jobs.  Binning 2 x 2 (grid 130 x 130 x 364, as SimRack and
the dl4dct real partial recons); 132 frames of 36 views, step 18 views; the DCT filter period is frames_per_rotation, so
it removes periods 8, 4, 8/3, 2.  `real_frames.py` (stages prep, fdk, mbir, mace4d, mace4d_nofilter; settings of the
SimRack baselines / driver defaults; prep loads the NSI scan once from /depot, saves sinogram.npy + config.json and
checks that the rebuilt model gives the same FDK of frame 0); `run_real_frames.sbatch` (ai, resources at submission).
Code from the 1005 archives (dl4dct f26a4c1, MBIRTorch 010043e).  Scripts `~/PycharmProjects/scripts/2026/1008/
real_span90_step45/`, output `~/Desktop/data/output/2026/1008/real_span90_step45/` (<stage>.npy,
<stage>_center_slices.npz, <stage>_info.json); copies in `Slides/2026/1008/Claude outputs/real_span90_step45/`.
Jobs: 16909352 prep (1 GPU, 15 min), 16909353 fdk (1 GPU, 15 min), 16909354 mbir, 16909355 mace4d_nofilter, 16909356
mace4d (2 GPUs, 1 h each), all afterok prep.
UPDATE: binning 2 was my choice (to match SimRack); Ziyun asked for full resolution so the runs compare with the 120 deg
full-res runs (FDK 1001 init cache, MBIR 0917 init cache, no filter 0924 sor_stage1/4d_nominal_nofilter, DCT 1001).
Binned jobs cancelled (prep and fdk had finished; folder renamed `real_span90_step45_ds2_cancelled`).  BINNING = 1 now;
output `~/Desktop/data/output/2026/1008/real_span90_step45_ds1/`.  Jobs: 16909390 prep (1 GPU, 15 min), 16909391 fdk
(1 GPU, 15 min), 16909392 mbir (1 GPU, 2 h: Ziyun suggested 1 GPU 1 h; Tella full-res per-frame MBIR took 13 min on 4
GPUs for 65 frames of 48 views, so 132 frames here is about 1.5 GPU-hours), 16909393 mace4d_nofilter and 16909394 mace4d
(4 GPUs, 1.5 h; the 1001 99-frame run took 0.46 h of recon).
Prep 16909390 done (26 s): sinogram (2400, 728, 260), grid (260, 260, 728), offset -1.33845 (nominal), rebuilt-model FDK
of frame 0 matches to 2.1e-7.  Then, on Ziyun's request, only the center 100 of the 132 frames: frames 16-115 (views
288-2105, starting at 720 deg, so the turn phase is unchanged); real_frames.py updated (center_frames, info records
scan_frames/scan_views) before the four recon jobs started, so they run the new version; time limits unchanged.
8-per-turn status 17:20: fdk 16909391 done (47 s); mbir, nofilter, dct running.
4 frames per rotation (180 deg frames, 90 deg step) on Ziyun's request: real_frames.py now takes --frames_per_rotation
and keeps the frames inside views 288-2105 (at 8 per turn exactly frames 16-115 as before; the 8-per-turn version that
is running is saved as real_frames_v1_8perturn.py); at 4 per turn that is frames 8-56 of 65, 49 frames of 72 views,
step 36, views 288-2087; the DCT filter removes periods 4 and 2.  run_real_frames.sbatch takes FPR (default 8) and writes
to real_span<span>_step<step>_ds1.  Output `~/Desktop/data/output/2026/1008/real_span180_step90_ds1/` (sinogram.npy and
config.json linked to the 90-deg folder, no new prep).  Jobs 16909494 fdk (1 GPU, 15 min), 16909495 mbir (1 GPU, 2 h),
16909496 mace4d_nofilter, 16909497 mace4d (4 GPUs, 1.5 h).  Offset model prediction: frame shift beta * delta with
beta = 2 sin a / (a + sin a cos a), a = half span: 1.170 (120 deg), 1.100 (90 deg), 1.273 (180 deg).
ALL DONE by 17:52, exit 0.  90 deg (frames 16-115): fdk 0.6 min, mbir 17.5 min (1 GPU), nofilter 24.9 min, dct 24.5 min
(4 GPUs, 10 its each).  180 deg (frames 8-56): fdk 0.5, mbir 10.4, nofilter 12.2, dct 12.4 min.  Each folder has
<stage>.npy, <stage>_center_slices.npz (x, y, z center), <stage>_info.json.  Not yet looked at.
GIFs (made on the login node, `~/Desktop/data/output/2026/1008/real_frames_gifs/`, copied to `Slides/2026/1008/Claude
outputs/real_frames/`): real_span{90,180}_{z,yz,xz}_4fps.gif, panels FDK, MBIR, MACE4D no DCT, MACE4D DCT, center slices
z364 / x130 / y130, window 0-0.03 (MACE max 0.027, FDK p99.9 0.034-0.044), title gives the scan frame and turn.
make_panel_gif.py gained --frames_per_turn and --first_frame (the turn number was hardcoded to 6 frames per turn).
Jitter measurement (Ziyun's go): `frame_shift.py` on the 64-slice axial slab around z364 (smoothed 1.5, registered to the
stack mean) of frames inside views 288-2105 for 90 deg (scan frames 16-115), 120 deg (12-85; FDK = 1001 init cache, MBIR =
0917 init cache (15-its MBIR init, older code), no filter = 0924 sor_stage1/4d_nominal_nofilter, DCT = 1001 final) and
180 deg (8-56).  Fit s(k) = s0 + M [cos, sin](central view angle): radius A (circular part), direction phi from the
central view, anticircular part, residual; plus half-turn displacement and wobble; ratios to 120 deg vs the offset model
(0.940 for 90, 1.088 for 180).  Synthetic check recovers A, phi and 2A exactly.  Job 16916556 (ai, 1 GPU, 1 h), output
`~/Desktop/data/output/2026/1008/frame_shift/` (frame_shift.json, slabs.npz, fig_frame_shift.png); script copies in
`Slides/2026/1008/Claude outputs/frame_shift/`.
RESULT (job 16916556, 1.7 min): radius A (voxels) 90/120/180 deg: FDK 1.034/1.096/1.208 (ratios to 120: 0.943, 1.102;
offset model 0.940, 1.088); MBIR 1.391/1.480/1.703 (0.940, 1.151); MACE no filter 0.981/0.883/0.830; MACE DCT 0.090/
0.015/0.059.  Direction phi -84 to -97 deg for every span and per-frame method (constant, as the offset model predicts).
FDK half-turn 2.851/2.912/3.293 (120 deg reproduces the 09-24 sweep's 2.91).  Anticircular 0.2-0.57, residual 0.17-0.45:
the shift is not a pure sinusoid of the view angle (rows rise fast and fall slowly), with the SAME shape at every span.
Conclusion: the 90 deg frames jitter as an offset-like (fixed sideways, lab-frame) displacement predicts; not a
frame-setting effect.  The wobble metric is not comparable across spans (FDK 120 deg 0.21 is out of line with its A).
MACE without the filter keeps 60-90% of the per-frame A and its A falls with the span.  Figure fig_frame_shift.png and
frame_shift.json copied to `Slides/2026/1008/Claude outputs/frame_shift/`.
Slide GIFs for Ziyun's "Comparison: FDKs" slide (Charlie's synergy question): `Slides/2026/1008/Claude outputs/fdk_fpr/`
fdk_{4fpr_180deg,6fpr_120deg,8fpr_90deg}.gif, center axial z364, views 288-2105 (scan frames 8-56 / 12-85 / 16-115;
6 fpr = the 1001 FDK init from 0924 analysis/baseline_init_z.npz), window 0-0.04 (p99.5 of all three 0.036), fps =
fpr / 2 so one turn is 2 s in each; make_fdk_gif.py and the slices (fpr*_z.npz) there.
Shift curves for the same slide: fdk_shift_curve.png (whole range) and fdk_shift_curve_zoom.png (2160-2880 deg), x and y
shift of each FDK frame vs the turned angle of its central view, three settings, from frame_shift.json; data in
fdk_shift_curve.csv; script plot_fdk_shift.py (palette checked with the dataviz validator; markers differ per series).
Per-setting x-shift plots (Ziyun's request): fdk_shift_x_{4,6,8}fpr.png, shared axis limits, script plot_fdk_shift_x.py.
y label changed to 'displacement (voxels)'.  Same set for MBIR in `Slides/2026/1008/Claude outputs/mbir_fpr/`:
mbir_{4fpr_180deg,6fpr_120deg,8fpr_90deg}.gif (z364, window 0-0.03, p99.5 0.027; 6 fpr = the 0917 MBIR init cache, frames
12-85, extracted on the login node) and mbir_shift_x_{4,6,8}fpr.png; scripts make_frame_gif.py (--method) and
plot_shift_x.py (--method fdk|mbir|mace4d_nofilter|mace4d).
Same set for both MACE4D runs in `Slides/2026/1008/Claude outputs/mace_fpr/`: mace_{nofilter,dct}_{4fpr_180deg,
6fpr_120deg,8fpr_90deg}.gif (z364, window 0-0.03; 6 fpr no filter = 0924 4d_nominal_nofilter center slices, DCT = 0924
analysis/baseline_final_z.npz (the 1001 run), frames 12-85) and mace4d{_nofilter,}_shift_x_{4,6,8}fpr.png on a shared
+-1.5 voxel axis (plot_shift_x.py gained --ylim).  The DCT runs drift at the first and last turn (up to 1 voxel at 8 fpr).

### 2026-10-08 (SimRack-2: the rack motion tilted 10 deg from the rotation axis; jobs submitted)
Context: the scanner team confirmed the channel offset, and Ziyun and Charlie asked whether the jitter could come from
the scanner motion combined with an object motion that is not parallel to the rotation axis.  My answer in chat: unlikely
for the real scan (its static edges and its FDK frames carry the once-per-turn shift, which an object motion cannot
make, and a parallel-beam view and its conjugate view make a steady motion in any direction repeat every 3 frames, not
6); the test below checks it.  SimRack-1 already shows the period split: FDK static edges k2 (period 3) 0.0074 vs k1
(period 6) 0.0025; MACE4D no filter k1 0.00045 vs k2 0.00015.
dl4dct, uncommitted: `RackPhantom` motion parameter `tilt_deg` (bar and its motion turned from z toward x about the
line x = bar x, z = 0; the frame slot follows; absent = 0, bit-identical to SimRack-1 at t = 0, 13.7, 29.9 s on the
full grid); `DATASETS['SimRack-2']` (SimRack-1 with tilt_deg 10); README table row; test
`test_tilted_bar_lies_along_its_tilt`; 45 tests pass.  Tilted bar stays within 13.95 mm of the axis (grid half
width 15.54).  Figure `Slides/2026/1008/Claude outputs/simrack2/simrack2_phantom_xz.png`.
Gautschi: scripts `~/PycharmProjects/scripts/2026/1008/simrack2/` (run_make, run_recon, run_analysis sbatch,
analyze_jitter.py), output `~/Desktop/data/output/2026/1008/simrack2/`.  Make job from `code_make/` (dl4dct 6da9aa5 +
tilt.patch, MBIRTorch d75f13e as SimRack-1); recons with the 1005 baseline archives (dl4dct f26a4c1, MBIRTorch 010043e).
Jobs: 16906463 make (smallgpu), 16906464 fdk + mace4d_nofilter, 16906465 mace4d (ai, afterok), 16906478 analysis
(smallgpu, afterany; the bouman account cannot use the cpu partition).  analyze_jitter.py: error = recon -
window-mean GT over frames 0-95, temporal mean removed, RMS amplitude at periods 6/3/2 frames on static edges,
static near the object, and moving (dilated by 2 voxels) regions; run on SimRack-1 (1005 recons) and SimRack-2 with
the same definition; checked on a synthetic array (recovers the planted amplitudes exactly).  Prediction: the tilt
changes period-3 content, little period-6, and no once-per-turn shift of static edges.
UPDATE: committed as 1c6e308 on dl4dct main and pushed on Ziyun's go; Gautschi clone pulled; code_make/DL4DCT_COMMIT
now names 1c6e308.  Ziyun asked for MBIR as well: job 16906489 (mbir, ai, 30 min, afterok make).  Analysis 16906478
cancelled; 16906490 now also measures mbir (SimRack-1 mbir from 1005), afterany 16906464/65/89.
Offset estimator test (Ziyun asked whether a tilted motion biases the conjugate-view estimate): `estimate_offset.py`
runs `estimate_det_channel_offset` per full turn (144 views, 16 turns) as the 09-24 calibration did, on the clean and
the noisy sinogram; bias = estimate - model offset (exact in SimRack), in native 0.254 mm channels, with the bar speed
and front end per turn.  Local check: recovers a known offset to 0.0006 channels.  Jobs 16906510 (SimRack-1, now) and
16906511 (SimRack-2, afterok make), smallgpu, code from the 1005 archives; output offset_estimate_<name>_<clean|noisy>.json.
My bound in chat: bias <= f * d_perp / 2, d_perp ~1.6 channels at 10 deg over half a turn, so <= 0.8 f channels, far
from 1.28.  Real per-turn estimates: turns 0-7 flat at -1.24..-1.29, turns 8-15 scatter -1.26..-1.45 (possibly the
motion effect, the size the bound allows).
UPDATE 12:15, on Ziyun's request: SimRack-2 recons moved to 2 H100, 1 h (-n28): 16906464/65/89 and analysis 16906490
cancelled; now 16907863 (fdk mace4d_nofilter), 16907864 (mace4d), 16907865 (mbir), all afterok 16906463; analysis
16907866 afterany those three.  At 4 GPUs MACE4D took 20 min on SimRack-1, so 2 GPUs should take about 40 min.
Then FDK split off on Ziyun's request (1 GPU, 15 min, -n14): 16907863 and 16907866 cancelled; now 16907874 fdk,
16907875 mace4d_nofilter (2 GPUs, 1 h), with 16907864 mace4d and 16907865 mbir; analysis 16907876 afterany all four.
Then the make job moved to ai on Ziyun's request (1 H100, 15 min, -n14): new 16907878; the dependencies of 16907864,
16907865, 16907874, 16907875 and 16906511 repointed to it with scontrol update; 16906463 cancelled.  SimRack-1's make
took 11 min on an L40S including the smoke run, so 15 min is tight.
Estimator and analysis jobs also moved to ai (1 H100, -n14) on Ziyun's go: 16906510, 16906511, 16907876 cancelled;
now 16907889 estimate SimRack-1 (15 min), 16907890 estimate SimRack-2 (15 min, afterok 16907878), 16907891 analysis
(30 min, afterany 16907874/75/64/65).  Make job 16907878 started 13:32 on ai.
ALL DONE 2026-10-08 by 14:12 (make 5 min on ai; fdk 27 s, mace4d 16 min, mbir 15 min, nofilter 16 min on 2 H100;
estimates 20-30 s each; analysis 2 min).  Slides: slices x65 (y-z), z182 (axial), y95 (x-z through the bar, the tilt
plane) extracted to `<out>/slides/` and copied with GIFs to `Slides/2026/1008/Claude outputs/simrack2/`:
simrack2_all_{xz,yz,z}_4fps.gif (GT, FDK, MBIR, MACE4D no DCT, MACE4D DCT; 99 frames, window 0-0.03);
make_panel_gif.py there is the 1007 script plus --plane y and room for the suptitle.  Results JSONs not yet read.

### 2026-10-07 (SimRack-1 with the true offset, reconstructed with the nominal one: jobs submitted)
Ziyun asked for one example: forward project SimRack-1 with the real-scan offset and run MACE4D with the nominal one,
with and without DCT.  `simulate_true_offset.py`: SimRack-1 recipe with det_channel_offset -1.66393 mm (09-24 estimate;
nominal -1.33845, -1.28 native channels), code archives of SimRack-1 (dl4dct 3f4e660, MBIRTorch d75f13e), data in
`<out>/SimRack-1-true-offset/` (no zip), checks GT equals SimRack-1 and the sinogram difference.  `run_mace.sbatch`:
folder `<out>/nominal/` = SimRack-1 config.json (nominal offset) + links to the new sinogram and GT, then
run_baselines.py with the 1005 baseline archives (dl4dct f26a4c1, MBIRTorch 010043e), so the settings equal the
baselines.  Code `~/PycharmProjects/scripts/2026/1007/simrack1_offset/`, output `~/Desktop/data/output/2026/1007/simrack1_offset/`.
Jobs: 16899305 sim (smallgpu, 40 min), 16899306 mace4d DCT, 16899307 mace4d_nofilter (ai, 4 GPUs, 45 min, afterok sim).
16899305 DONE 2026-10-08 11:11-11:21, exit 0: GT identical to SimRack-1 (max diff 0), sinogram differs by 5.2% relative
(clean and noisy); data in `<out>/SimRack-1-true-offset/`.  MACE jobs now waiting for ai (estimated start 14:05, 14:55).
MACE jobs 16899306 (DCT) and 16899307 (no filter) DONE 12:37-13:19 (about 20 min each, 10 its).  NRMSE vs GT center,
mean over frames: no filter 0.198 wrong offset vs 0.143 correct (1005 baseline); DCT 0.174 vs 0.142.  Slides: x65/z182
slices in `<out>/slides/`; GIFs simrack1_offset_{yz,z}_4fps.gif (GT, MACE4D no DCT correct/wrong, MACE4D DCT
correct/wrong; correct = the 1005 SimRack-1 baselines) in `Slides/2026/1008/Claude outputs/simrack1_offset/`.
No FDK or MBIR was run on the wrong-offset data.

### 2026-10-07 (SimRack-1 slide GIFs)
Ziyun asked for slide GIFs of the SimRack-1 recons (GT, per-frame FDK, per-frame MBIR, MACE4D no DCT, MACE4D DCT; the
1005 baselines).  Center slices extracted on Gautschi to `~/Desktop/data/output/2026/1007/simrack1_slides/` and copied to
`Slides/2026/1007/Claude outputs/simrack1/`: per method z182 axial and x65 y-z GIFs, `simrack1_all_z_4fps.gif` (five in a
row), `simrack1_gt_fdk_mbir_yz_4fps.gif`, `simrack1_gt_mace_nofilter_dct_yz_4fps.gif`; 99 frames, 4 fps, shared window
0-0.03 (GT max 0.023); script `make_panel_gif.py` (any number of LABEL=npz panels, column or row).
Also pair GIFs without GT: `simrack1_fdk_mbir_yz_4fps.gif`, `simrack1_mace_nofilter_dct_yz_4fps.gif`.
NRMSE by region (`nrmse_static_dynamic.py`/.json, same folder and the Gautschi folder): dynamic = GT changes in any frame
(136089 voxels, 2.2%), static = the rest (6015511, of which 460144 object).  Mean [min, max] over 99 frames, static /
dynamic: FDK 0.632 / 0.459, MBIR 0.329 / 0.295, MACE no DCT 0.133 [0.128, 0.151] / 0.230 [0.167, 0.341], MACE DCT
0.132 [0.129, 0.137] / 0.231 [0.164, 0.334].  "All" reproduces the baseline NRMSEs.
The 10-06 jitter_metrics.json script was never saved (run inline over ssh); recovered from the transcript as
`jitter_metrics.py` in the same slides folder.  Its share_k123 sums rfft bins without doubling the non-Nyquist bins.

### 2026-10-06 night (run 4 on the real scan: started, then stopped)
Started run 4 (xy, last.pt epoch 30) on the real frames on the login node; Ziyun stopped it ("it seems that it is
overfitting").  The process was killed before it wrote anything; `output/2026/1006/real_apply/xy_last/` was left empty
and removed on Ziyun's request.  Note: a pkill -f pattern that appears in the ssh command line also kills that ssh shell; use the [a]pply trick.

### 2026-10-06 night (Desktop real-scan record reorganized by run)
On Ziyun's request, `DL4DCT/Experiment/version0_2dunet/2026-10-06_real_scan/` now has real_partial_recons/
(frames.json), run1_yz_seed0/ and run3_yz_context2/ (apply_info.json, fig_frames_x65.png, two zooms, movie_x65.gif small
and large, slices_x65.npz each; run 3's zooms and small GIF made for it), run1_vs_run3/ (three side-by-side figures),
scripts/.  README: folder table at the top, paths and commands updated (checked one command).  The repo record got the
same layout on Ziyun's request (git mv, run 3's own figures and small GIF added, README updated), pushed as the commit
after 120ee18.

### 2026-10-06 night (run 3 on the real scan)
Ziyun asked for run 3 (yz_context2, 5 slices per frame, best epoch 27) on the real scan.  Applied on the Gautschi login
node CPU (10 min) with apply_to_real.py and the saved real frames; output `output/2026/1006/real_apply/yz_context2/`.
Merged with the run 1 slices and drawn with plot_real_slices.py (scratchpad real_run3/).  Run 3 output close to run 1
(relative difference 0.10 on slice x = 65).  Air noise above the object (rows 2-15): input std 0.00030, run 1 0.00019,
run 3 0.00013, MACE4D 0.00007.  Neither corrects the gear rotation blur; run 3 keeps a little more streak texture
inside the moving middle gear and the rack at frame 98.  Added on Ziyun's request as Section 5 of the real-scan
record (figures redrawn with plot_real_slices.py, which now takes several slice files and --rows; apply_info files
named by run), both in the repo (commit 120ee18, pushed) and in the Desktop copy (with run 3's large GIF and slices).

### 2026-10-06 night (real scan result documented and pushed)
Ziyun: as a proof of concept the real-scan result is good (the network does not invent shapes).  Documented in
`dl4dct/experiments/version0_2dunet/2026-10-06_real_scan/` (README: why the frames were remade at binning 2, the real
partial recons, the use of the network, results, reading, next steps, files; figures, small GIF, apply_info.json, real
frames.json) and `experiments/real_data/README.md`; plan.md gained "8. Results so far" and new next steps.  New
`analysis/plot_real_slices.py` reproduces the zoom figures.  Local copy with the large GIF, slices npz, and scripts:
`/Users/a124601/Desktop/Research_Purdue/DL4DCT/Experiment/version0_2dunet/2026-10-06_real_scan/`.  On Ziyun's request
committed and pushed: 5404f7b (restore_frames, analysis scripts, real_data scripts), 1b6fe0e (first runs record),
c25b642 (real scan record, version0 README, plan).  The code that ran the real job is byte-identical to 5404f7b.

### 2026-10-06 night (run 1 on the real scan: result)
Job 16887939 done (17 min 49 s; the network itself 15 s for 99 frames).  Real partial recons at binning 2 with the
corrected offset saved in `~/Desktop/data/dl4dct/real/Phantom_30s_Run1/partial_recons/span120_step60_start0/`
(fdk, mbir, frames.json, geometry.json); network output `output/2026/1006/real_apply/yz_seed0/` (restored.npy, figure,
GIF, slices npz).  Visual result (YZ x = 65, zooms on the left gears and the middle gear): no SimRack shapes imposed;
the network removes part of the noise and streaks, much less than on SimRack-1; it stays as sharp as the MBIR input and
sharper than MACE4D on static parts (gear teeth, blocks, rack edges); it does not resolve the rotation blur of the
moving gears (teeth smeared as in the input and in MACE4D); the axial edge artifact at z < 40 remains.  Domain gap:
gears, real noise, scatter.  Figures in the scratchpad real_apply/.

### 2026-10-06 night (version 0 run 1 applied to the real scan: job submitted)
Ziyun asked to apply run 1 to the real 4D phantom.  Array size is no problem (fully convolutional, padding), but the
scale is: the real MACE4D recons are at 0.12 mm, the network learned 0.239 mm (binning 2), 120/60 deg frames, MBIR
with the driver settings, values / 0.023.  So: new `experiments/real_data/make_real_partial_recons.py` (real scan at
binning 2 with the corrected offset -1.66393, frames and MBIR settings of dl4dct.partial_recons; writes fdk.npy,
mbir.npy, frames.json, geometry.json to `~/Desktop/data/dl4dct/real/Phantom_30s_Run1/partial_recons/span120_step60_start0/`),
`analysis/apply_to_real.py` (groups of 6, last group 93-98 keeps frames 96-98; restored.npy; YZ slice x = 65 of input,
network, and MACE4D corrected DCT binned 2x2x2: figure, GIF, npz), `run_real_apply.sbatch`.  restore_frames moved into
version0_2dunet/utilities.py (volume_compare.py uses it; new test; 44 tests pass).  Smoke test at binning 8, 6 frames on
the login node passed (fixed a float32 JSON bug).  Job 16887939 (ai, 1 H100, RUN=yz_seed0) pending; outputs
`~/Desktop/data/output/2026/1006/real_apply/yz_seed0/`.  Not committed.

### 2026-10-06 night (version 0 first runs: comparisons and the record)
3D comparison on the same test voxels (4 groups, analysis/volume_compare.py): whole / moving / static: run 1 (yz)
0.138 / 0.268 / 0.060 at epochs 29 and 30; run 4 (xy) epoch 9 0.199 / 0.383 / 0.084, epoch 30 0.098 / 0.300 / 0.049;
MBIR 0.318 / 0.442 / 0.205; mean of 6 0.231 / 0.641 / 0.161; MACE4D 0.149 / 0.381 / 0.119.  XY better on static, YZ on
moving; run 1 never trained on YZ slices outside the object (skip_empty), which raises its whole-volume error.
Paired run 1 vs run 3 (analysis/paired_compare.py): run 3 better on moving (71-75% of samples), worse on static
(93-97%), in both splits; run 3 better at frame positions 1 and 4 only (not explained).  Zoomed figures of test sample
x = 58, frames 93-98 (analysis/plot_two_runs.py): moving parts in place, errors on moving edges, frame 98 smears the bar end.
Record written on Ziyun's request in `dl4dct/experiments/version0_2dunet/2026-10-06_first_runs/` (README with all
results and findings, runs/<run>/ small outputs, comparisons/) and copied, with configs and analysis scripts, to
`/Users/a124601/Desktop/Research_Purdue/DL4DCT/Experiment/version0_2dunet/2026-10-06_first_runs/`.  The analysis scripts
reproduce the numbers exactly (checked on Gautschi, output/2026/1006/version0/analysis_check/).  Not committed.

### 2026-10-06 evening (version 0: first four runs done)
Jobs 16887641-44 done (3-5 min each, 30 epochs x 315 steps, H100).  Test NRMSE (whole / moving / static), best
checkpoint by validation L1: yz_seed0 0.119 / 0.268 / 0.060 (best epoch 29); yz_seed1 0.144 / 0.303 / 0.093 (24);
yz_context2 0.124 / 0.253 / 0.066 (27); xy 0.170 / 0.383 / 0.084 (best epoch 9).  Baselines on YZ test slices: input
0.286 / 0.442 / 0.205, mean of 6 0.223 / 0.641 / 0.161, MACE4D 0.149 / 0.381 / 0.119 (moving and static masks cover the
same voxels in both planes, so those columns compare across planes).  Findings: (1) yz_seed0 beats MACE4D on all three;
(2) seed spread 0.119 vs 0.144 is larger than the context effect, so one seed per setting cannot rank settings;
(3) xy: validation L1 lowest at epoch 9 and rising, validation NRMSE falling to 0.098 at epoch 30 (best of all runs),
so selecting by L1 tested xy at a poor epoch; (4) train L1 0.003 vs valid 0.008-0.015: a generalization gap.
Figures in the scratchpad version0_results/; outputs on Gautschi output/2026/1006/version0/.

### 2026-10-06 night (version 0 cleaned up: utilities.py)
On Ziyun's request: new `dl4dct/version0_2dunet/utilities.py` (pick_device, count_parameters, load_config(path,
known_keys), take_slices, plot_losses, save_sample_figure); train.py keeps the options, make_data, evaluate,
train_epoch (the epoch loop, split out of main), and main in three commented parts; count_parameters left model.py.
Check: a deterministic CPU run before and after gives identical metrics.json, history.json, and checkpoint weights.
41 tests pass, docs clean, no unused imports.  The pending Gautschi jobs 16887641-44 still run the copy made before the
cleanup (same behavior).  Committed and pushed on Ziyun's go as 0ef373b (package: tracking, JSON configs, utilities.py)
and 681f967 (experiments/version0_2dunet: configs, sbatch, compare_runs.py, README).

### 2026-10-06 night (version 0: tracking, JSON configs, four training runs submitted)
train.py now logs the training L1 every 50 steps, the validation L1 and NRMSE (whole, moving, static) each epoch,
redraws fig_losses.png each epoch (baseline lines added at the end), and takes --config <json> (keys = option names;
"_" keys are notes; unknown keys refused; flags override; each run saves config.json, reloadable, plus run_info.json).
experiments/version0_2dunet/: configs/{yz_seed0, yz_seed1, yz_context2, xy}.json, run_version0.sbatch (RUN = config
name, 1 H100, -n14, 1 h), compare_runs.py (losses of all runs, summary.md test table), README.  40 tests pass, docs
clean.  A 4-GPU job was estimated to start 2026-10-24, and so was a 1-GPU job; four 1-GPU jobs submitted (single GPU
jobs started early before).  First four jobs 16887620-23 (flags) cancelled for the configs; jobs 16887641 (yz_seed0),
42 (yz_seed1), 43 (yz_context2), 44 (xy) pending.  Code copy: 89209eb + uncommitted train.py (md5 e602c57b...) and
experiments/version0_2dunet.  Outputs `~/Desktop/data/output/2026/1006/version0/<run>/`.  Not committed.  A watcher on
the Mac waits for the jobs, runs compare_runs.py, and copies the figures to the scratchpad (version0_results/).

### 2026-10-06 night (dl4dct: version 0, a 2D U-Net that fuses 6 frames)
Discussed models: recommended a residual 2D U-Net with frames as channels first, then a 3D U-Net over (t, y, z), then a
small Restormer after more datasets; not flow-based alignment (RAFT followed streaks) or diffusion.  Ziyun asked for
the first version under `dl4dct/dl4dct/version0_2dunet/`: model.py (UNet2D: GroupNorm+SiLU blocks, pads to 2^depth,
zero-initialized head; FrameFusionUNet: 6 frames x (slices + sin/cos of the start angle) as channels, output added to
the input slice), data.py (ScaledSamples: divide by 0.023, clip, random patches, z flips; no y flips because the angles
would need mirroring), train.py (AdamW + OneCycle, L1, bf16 on CUDA, best/last checkpoints, history, metrics vs
input / mean_of_6 / --compare arrays, over all, moving (target std > 0.02 across the group) and static voxels, sample
figure).  6 tests (37 total pass); docs clean; no MBIRTorch import.  Smoke run on the login node CPU with the real
recons (`output/2026/1006/version0_smoke/`, 6 steps): 7.77 M parameters; test NRMSE on YZ slices: input 0.286 (moving
0.442, static 0.205), mean of 6 0.223 (0.641, 0.161), MACE4D 0.149 (0.381, 0.119).  Committed and pushed as 89209eb on Ziyun's go.

### 2026-10-06 evening (SimRack-1 cleanup and zip of the partial recons)
On Ziyun's go, deleted: datasets/SimRack-1.zip (stale, made before the partial recons), output/2026/1003/sim_dataset_v1,
output/2026/1003/datasets/SimRack-1-smoke, output/2026/1006/slice_data_check.  Kept the code archives
(output/2026/1003/datasets/code, output/2026/1006/partial_recons/code).  Zipped the training folder as
`SimRack-1/partial_recons/span120_step60_start0.zip` (2.3 GB from 9.7 GB, 2 min, unzip -t clean).  A zip command that
Ziyun rejected had already run (datasets/SimRack-1_partial_recons.zip, same content); deleted with its log on Ziyun's
go.  Training needs from the setting folder: frames.json, mbir.npy, ground_truth_center.npy (fdk.npy and
ground_truth_window_mean.npy optional).

### 2026-10-06 later (Tella_15cP: per-frame FDK, per-frame MBIR, MACE4D with and without DCT, jobs submitted)
Ziyun asked for the same four recons on `~/Desktop/data/Tella_15cP_Run3_April2024/` (used before only in the 09-24
offset survey and FDK sweep).  Scan: 1600 views, 2.5 deg apart, continuous, 4000 deg (11.1 turns); radiographs intact.
120 deg frames = 48 views, stride 24 (exactly 60 deg), 65 frames.  Full resolution, nominal offset, driver defaults, as
for the 4D phantom.  Jobs (ai, 4 GPUs, 1 h 15 min each): 16887252 dct (driver; its FDK init cache is the per-frame FDK),
16887253 nofilter (driver --no_dejitter), 16887254 mbir (per_frame_mbir.py: 15 its, stop 0.02, the old MBIR-init
settings).  Code `~/PycharmProjects/scripts/2026/1006/tella_15cP/`, output `~/Desktop/data/output/2026/1006/tella_15cP/`.
Also on 10-06: slide comparison GIFs (4 fps) and viewers for FDK, MBIR, MACE no DCT, MACE DCT, and 4D-DCT vs static
no-DCT; deck `Slides/2026/Ziyun_26_1008.pptx` reviewed; email to Charlie and Greg drafted (Ziyun wrote a short one).
Tella jobs all done (dct 19 min, nofilter 18 min, mbir 13 min; dct consensus change 51% -> 1.86% at it 10).  GIFs of
the center axial slice z364, 65 frames, 4 fps, shared window 0-0.05 (a small dense part reaches 0.16-0.27 and saturates):
`Slides/2026/1006/Claude outputs/tella_15cP/` (tella_{fdk,mbir,mace_nofilter,mace_dct}_4fps.gif, make_gif.py, slices).

### 2026-10-06 afternoon (SimRack-1 partial recons done)
Job 16886735 (ai, 1 H100, started 15:53, 17 min 50 s, exit 0; MBIRTorch d75f13e, dl4dct 4720b3f): FDK 0.1 s and MBIR
10 s per frame.  NRMSE vs center GT: FDK 0.617 (0.597-0.643), MBIR 0.325 (0.304-0.350), equal to the baselines.  GT in
the folder identical to the dataset GT; FDK identical to the baseline FDK; MBIR differs from the baseline MBIR (010043e)
by ~2% relative.  torch dynamo hit its recompile limit in qggmrf_gradient_and_hessian_at_indices (falls back, speed
fine).  plan.md and experiments/partial_recons/README.md updated; committed and pushed as 5a2468d on Ziyun's go.

### 2026-10-06 (dl4dct: data loader for the stage 2 network, split by time)
Ziyun's plan: train on slices, 6 slices at 6 consecutive frames as input, the same slices of the ground truth as target,
YZ first; split frames 1-80 / 81-90 / 91-99.  Raised: YZ holds the whole motion of this phantom (bar along z,
bipyramid about x) but the limited-angle wedge lies in XY (suggested neighbor x slices as channels); the time split
tests extrapolation on one phantom (static parts shared, faster bar in test, 5 and 4 groups only, shared views at the
boundaries); suggested more SimRack datasets split by dataset.  Ziyun chose the split with the boundary frames dropped.
New `dl4dct/slice_data.py` (no MBIRTorch): SliceGroupDataset(recon_dir, split, plane yz/xz/xy, method, target,
frames_per_group 6, group_stride 1, context, skip_empty, preload, splits); DEFAULT_SPLITS train (0, 79), valid (80, 89),
test (90, 99), half-open, frames 79 and 89 unused.  Tests 8 (all 31 pass), docs clean.  Checked on Gautschi with the
baseline mbir.npy and the dataset GT through links (`output/2026/1006/slice_data_check/`): train 5032 samples (74 groups
x 68 non-empty x slices 31-98), valid 272, test 272; batch input (8, 6, 1, 130, 364); 52 samples/s with 4 workers; MBIR
inputs reach 0.112 (5 x plastic).  Not committed.  The plan of the first experiment is written in
`dl4dct_plans/idea_ziyun/plan.md` (decisions, data, samples, split, loader, limits, next steps); formulation.md points to it.
Committed and pushed on Ziyun's go: 9143297 (loader, tests, docs, CLAUDE.md), 0c987d9 (plan), 1b14f0d (README job number).  Partial recon job 16886735 (ai) est. start 2026-10-07 02:50.

### 2026-10-06 (dl4dct: stage 1 partial recons of SimRack-1, 120 deg frames, 50% overlap)
Found: SimRack-1 job 16850958 done 2026-10-04 (11 min); dataset moved by Ziyun to
`~/Desktop/data/dl4dct/datasets/SimRack-1/`; Ziyun's commits f26a4c1 (load_scan), b35d998/ea1a4a2 (baselines FDK/MBIR/
MACE4D on SimRack-1 with MBIRTorch 010043e, outputs output/2026/1005/simrack1_baselines/; MBIR NRMSE 0.325, MACE4D 0.142).
Ziyun asked for per-frame FDK and MBIR (120 deg, 50% overlap) saved in the dataset folder with the frame setting
labeled, for training the fusion network; more settings later.  New `dl4dct/partial_recons.py`: FrameSetting
(frames_per_rotation, overlap, start_view; label span120_step60_start0), frame_models (construct_time_frame_models with
a start offset), reconstruct_frames (sequential; MBIR seed = frame index, via rng or np.random.seed on d75f13e which has
no rng), make_partial_recons (writes <dataset>/partial_recons/<label>/ fdk.npy, mbir.npy, ground_truth_center.npy,
ground_truth_window_mean.npy, frames.json with views, rotation_deg, center times, recon settings, NRMSE); driver
settings sharpness 1.0, positivity, transmission_root, 15 its.  `experiments/partial_recons/` (script, sbatch, README).
tests/conftest.py gained a session tiny_dataset; 23 tests pass on both MBIRTorch 79d9600 and d75f13e; docs clean.
Committed and pushed as 4720b3f on Ziyun's go; the job's code copy matches 4720b3f byte for byte, and its DL4DCT_COMMIT now reads 4720b3f.  Job 16886486 (smallgpu) cancelled on Ziyun's request;
job 16886735 on ai (1 H100, -n14, 2 h, flags given on the sbatch command line; MBIRTorch d75f13e) pending.

### 2026-10-06 (static phantom jitter test: 60 deg frames, per-frame MBIR and MACE4D, job 16883322 submitted)
Ziyun asked whether a STATIC object jitters frame to frame: the NSI artifact phantom (JB-033, no metal) cut into 60 deg
frames with 50% overlap, MBIR of each frame on its own, plus MACE4D on the same frames; downsampling 2 and 1/4 of the views.
Data: `/depot/bouman/data/Lilly/demo_nsi_vert_no_metal_all_views.tgz` (1800 views, 0.2 deg, one 360 deg step scan, 1536 x
1920 detector), extracted to `~/Desktop/data/demo_nsi_vert_no_metal_all_views/` (the 200-view demo_data_nsi is too sparse).
At 1/4: 450 views, 0.8 deg apart; frames = MACE4DModel(frames_per_rotation=12, overlap 2): 75 views per frame, stride 38
views (30.4 deg; 37.5 rounds up), 10 frames in one turn.  10 frames < the filter period 12, so MACE4D runs with the
temporal filter off.  Model settings as the Lilly driver (sharpness 1, positivity, transmission_root weights).
`static_jitter_recon.py`: per-frame MBIR (default recon, one frame per GPU), full-turn MBIR reference, MACE4D (10 its).
`static_jitter_analysis.py`: each frame registered to the reference by 3D cross-correlation over the central 128
slices (Gaussian peak fit; recovers a known 1.5-voxel turning shift as 1.45 in a local test), first-harmonic fit
against the frame center angle, half-turn pair differences, figures.  Both scripts tested locally on a synthetic
cone-beam scan.  The login node kills the NSI loader at this size (memory), so there was no login-node smoke test.
Code `~/PycharmProjects/scripts/2026/1006/static_jitter/`, output `~/Desktop/data/output/2026/1006/static_jitter/`.
UPDATE: Ziyun asked for MACE4D with AND without the DCT filter.  One turn gives 10 frames, below the period 12, so
the turn is now used twice (copy at +360 deg; static object, same noise): 900 views, 22 frames, used by all three
reconstructions; reference = MBIR of the one real turn.  Job 16883322 cancelled before it started.  Jobs: 16883458
(--stage mbir: per-frame MBIR + reference), 16883459 (MACE4D nofilter), 16883460 (MACE4D dct), 16883461 (analysis,
afterany).  Output names: mbir_frames, mace4d_nofilter, mace4d_dct, reference (.npy, _center_slices.npz, _z.gif),
shifts.csv/png, frames_z.png.  Local synthetic test of all stages passed (DCT run: 'removes periods of 12, 6, 4, 3,
2.4, 2 frames').  Note: the stride rounds 37.5 to 38 views, so 12 frames span 364.8 deg (4.8 deg drift per turn).
UPDATE 2: Ziyun changed the frames to 120 deg with 50% overlap (frames_per_rotation 6) and asked for 8x view and 8x
detector downsampling.  Jobs 16883458-61 cancelled before start.  Now 225 views per turn (1.6 deg), two turns, frames of
75 views, stride 38 (37.5 rounded, 4.8 deg drift per turn), 10 frames; 1 GPU per job, 1 h.  Jobs: 16883982 (mbir),
16883983 (nofilter), 16883984 (dct), 16883985 (analysis).  Local test: with 11 frames at period 6 the DCT filter keeps
only 3 of 11 temporal modes, so the dct arm is close to a time average.
Ziyun keeps two turns (no 17-turn repeat).  Added stage fdk (per-frame recon_direct): job 16884275; analysis 16883985 now
also waits for it and measures fdk_frames.  Slide plan (Ziyun_26_1008, slide 3): rows FDK / per-frame MBIR / MACE no DCT /
MACE DCT, columns 4D phantom / static.  4D sources: FDK = output/2026/1001/init cache; MBIR = 0917
phantom_mbirtorch_full_slab2gb init cache (15 its); no DCT = 0924/sor_stage1/4d_nominal_nofilter; DCT = 1001.  Open: stride
at every 8th view is 38 views = 60.8 deg (not 60); every 12th view (2.4 deg, stride 25) would match exactly; asked Ziyun.
UPDATE 3 (final settings, on Ziyun's go): view downsampling 12 (150 views per turn, 2.4 deg; frames 50 views = 120 deg,
stride 25 views = 60 deg exactly, so 6 frames = 360 deg as in the 4D phantom), detector downsampling 8, THREE turns (450
views, 17 frames).  Jobs 16883982-85 and 16884275 cancelled before start.  New jobs: 16884363 fdk, 16884364 mbir,
16884365 nofilter, 16884366 dct, 16884367 analysis (afterany all four).  Lesson: when a view factor is chosen, check that
the frame stride is a whole number of views before submitting, and say so if it is not.
RESULTS (all jobs done 2026-10-06, 38 s to 4 min each): static geometry magnification 3.479, detector 0.127 mm, so the
ds8 voxel is 0.292 mm (4D phantom: 0.1196 mm).  Shift of each frame against the one-turn MBIR (voxels; mm):
FDK mean 0.217 (0.063 mm), first harmonic 0.21, half-turn pairs 0.31-0.52 (not a pure harmonic; FDK streaks bias the
registration); per-frame MBIR mean 0.056 (0.016 mm), first harmonic 0.055/0.057 (clear but tiny turning shift),
half-turn pairs 0.08-0.15 (0.02-0.04 mm); MACE4D no filter 0.012, DCT 0.010.  For scale, the 4D phantom's per-frame
shift at the nominal offset was 1.3-1.7 voxels (0.16-0.20 mm) and its FDK half-turn displacement 2.91 voxels (0.35 mm),
measured with other estimators.  So the static object with its own geometry barely jitters.  Slide GIFs and viewer:
`Slides/2026/1006/Claude outputs/static_jitter/` (side_by_side_{fdk,mbir}*.gif, make_side_by_side_gif.py, shifts.png,
frames_z.png); viewer runs on login06 from the Mac terminal panel (serve_viewer4d.py --frames 96, ports 28417/28418,
repeated static volumes static_{fdk,mbir}_first12_x8.npy in output/2026/1006/viewer/).

### 2026-10-05 (dl4dct: SimRack-1 baselines submitted)
Ziyun asked for FDK, MBIR and MACE4D baselines on SimRack-1 with the binning of the real MACE4D runs.  The real runs
(1001, 1005) used detector downsampling 1 and frames of 48 views, stride 24 (6 per rotation, overlap 2); SimRack-1 exists
only at detector binning 2, so "binning" was taken as the view binning, which equals the dataset's 99 windows.
dl4dct cloned on Gautschi at `~/PycharmProjects/dl4dct` (SSH remote; HTTPS needs a login).  New, uncommitted:
`dl4dct/experiments/simrack_baselines/run_baselines.py` (methods fdk, mbir, mace4d, mace4d_nofilter; the driver's
settings: sharpness 1.0, positivity, transmission_root, MACE4D driver defaults with the DCT filter, 10 its; FDK and MBIR
frames dealt to all visible GPUs, MBIR of frame k seeded with k; NRMSE per frame against both ground truths) and
`run_baselines.sbatch` (ai, 4 H100, METHODS env).  Code from archives dl4dct f26a4c1 + mbirtorch 010043e (the real runs'
recon code, FDK init) in `~/Desktop/data/output/2026/1005/simrack1_baselines/code/`; outputs `<method>.npy` and
`metrics_<method>.json` in that folder.  Ziyun declined the smoke tests.  Jobs 16872575 (fdk mbir, 0.5 h) and 16872576
(mace4d, 0.75 h) pending; ai had ~400 jobs pending.  Job 16872608 (mace4d_nofilter, 0.75 h) added on Ziyun's go.
Ziyun's correction: the limited angle of each frame also causes the period-6 jitter, so SimRack-1 has jitter even
with the exact offset (the 10-03 note that SimRack-1 lacks the jitter was wrong).
Results (all four jobs ran on h011 2026-10-05 19:56-20:56, exit 0).  NRMSE against ground_truth_center, mean [min, max]:
FDK 0.617 [0.597, 0.643] (0.4 min); MBIR 0.325 [0.304, 0.351] (16.4 min on 4 GPUs); MACE4D with DCT filter 0.142
[0.135, 0.154] (20.2 min, 10 its, change 0.87% at the end); MACE4D no filter 0.143 [0.136, 0.154] (20.1 min, change
1.03%).  Against window_mean, MACE4D 0.137/0.138.  The period-6 amplitude of the per-frame NRMSE (frames 6-92) is 0.0009
FDK, 0.0010 MBIR, 0.0011 MACE4D no filter, 0.0003 MACE4D with filter.  Neither MACE4D run reached the 0.2% stop.
Figures fig_nrmse.png and fig_slices_x65.png in the output folder: MACE4D smooths the rack teeth and loses the ball's
inserts.  A `smoke/` folder (FDK on SimRack-1-smoke, 16:17) exists although that tool call was rejected.
Committed with a README (results table) as b35d998 on dl4dct main, pushed on Ziyun's go; Gautschi clone pulled.
GIFs baselines_x65.gif and baselines_z182.gif (GT, FDK, MBIR, MACE4D filter, no filter, stacked; 99 frames) in the output folder.
Jitter on SimRack-1 (`jitter_metrics.json` in the output folder; x65 pixels that never change in the GT, first 96 frames):
temporal RMS on static edges FDK 0.0059 /mm (89% at harmonics 1-3, mostly k2 0.0074 amplitude, k1 0.0025), MBIR 0.0027
(67%), MACE4D no filter 0.00059 (32%, k1 0.00045), MACE4D DCT 0.00053 (2%, k1 0.00006).  Consecutive-frame wobble on z182
<= 0.024 voxel (0.006 mm) for every method: the limited-angle jitter is an intensity pattern, not a displacement.  Real
data, nominal offset, MACE4D no filter: 0.720 voxel at ds1 = 0.086 mm.  The shift-against-mean (first-harmonic shift)
metric fails on z182 (sparse slice, cross-correlation locks onto wrong peaks), so it is not reported.

### 2026-10-05 (full-res MACE4D with a one-turn FDK init, job 16872253 submitted)
Ziyun asked for a full-resolution MACE4D run on Phantom_30s_Run1 whose init uses more data: the MACE model keeps each
frame's 120 deg sinogram and projector, but frame t is initialized by FDK on the 144 views (360 deg) centered on the
frame's center view, cut at the scan ends (frame 0: 96 views, 240 deg; frame 1: 120 views, 300 deg; same at the end).
The aim is to put useful content in the null space of each frame.  Wrapper `run_with_fdk360_init.py` replaces only
`MACE4DModel._compute_init_recon`; driver defaults otherwise (nominal offset, DCT filter, 10 its).  Denoiser sigma_noise
and sigma_x pinned to the values of the 120 deg FDK baseline (job 16664243, output/2026/1001: 0.005993252620100975,
0.0006083836196921766), so the init is the only difference.  Gautschi checkout 4D_viewer 010043e (same recon code as
157deaa).  mbirtorch FDK has no short-scan weighting, so the cut end frames carry some streaks.  Smoke test on the login
node (ds8, 12 frames, 1 it, CPU) passed.  Code `~/PycharmProjects/scripts/2026/1005/fdk360_init/`, output
`~/Desktop/data/output/2026/1005/mace4d_fdk360_init/` (frame_windows.csv, init_center_slices.npz, init cache, recon).
Job 16872253 DONE 18:04 (h003, 0.44 h, 10 its).  Init: 18 s, range -0.54 to 0.37 (120 deg FDK: to -1.07), visibly
cleaner (no limited-angle streaks).  Consensus change it1 20.8% (baseline 57.5%), it5 2.9% (3.5%), it10 1.13% (1.15%).
Finals vs the 1001 baseline (`compare_with_baseline.py`, center slices): relative RMS difference median 0.76% (x130),
0.69% (y130), 0.89% (z364); end frames 0.7-1.2%; difference images show only faint edge residue.  For scale, two runs
with the same 120 deg init differed by 0.39%/0.36% (09-24 vs 09-23).  So after 10 iterations the init's extra content
is mostly gone: the final is set by the 120 deg data and the priors, not by the start.  Figures, CSVs and scripts copied
to `Lilly/4DCT/Slides/2026/1005/Claude outputs/fdk360_init/`.

### 2026-10-05 (dl4dct: SimRack-1 made)
Job 16850958 ran on g003 (L40S) 2026-10-04 03:20-03:31, exit 0; smoke run first, then the full dataset in 571 s.
`~/Desktop/data/output/2026/1003/datasets/SimRack-1/` (5.4 GB: sinograms 2400 x 364 x 130, ground truth
99 x 130 x 130 x 364, config, README, checks, fig_checks.png) and `SimRack-1.zip` (0.44 GB).  Checks: per-view vs batched
7.3e-8; reprojection residual of the GT against the clean sinogram 0.058-0.062 (0.097-0.102 with the channel offset moved
by one channel); single-window MBIR NRMSE 0.338 (window 0) and 0.314 (window 49), 15 iterations each.  Not yet uploaded to Box.
Moved on Ziyun's request (same day) to `~/Desktop/data/dl4dct/datasets/SimRack-1/` and `.../SimRack-1.zip`; smoke,
code archives and Slurm logs stay in the job's output folder.
`dl4dct.datasets.load_scan(sinogram_path, config_path)` -> (memory-mapped sinogram, model), shape-checked; verified that
`mbirtorch.utilities.construct_time_frame_models` (defaults 6, 2.0; not exported at top level) gives 99 frames equal to the
99 windows on the GT grid.  Committed f26a4c1 on dl4dct main and pushed on Ziyun's go (18 tests pass, docs clean).

### 2026-10-03 night (dl4dct: Ziyun's formulation of the fusion network)
`dl4dct/dl4dct_plans/idea_ziyun/formulation.md`, committed and pushed as 6148013.  Ziyun's idea: a network takes 6
consecutive partial reconstructions (120 deg, 50% overlap, together a full turn) with their angle ranges and returns 6
jitter-free, motion-corrected frames; frames split into consecutive groups of 6, no combining; trained on simulated 4D
data with every start angle; initial design processes 2D (x, y) slices one z at a time; padding (same voxel size,
symmetric so the axis stays centered) for other (x, y) sizes; later, more output frames than input frames.  Raised in
chat, not in the doc: the real motion (rack along z, gears about x) is out of the (x, y) plane, so a 2D slice network
cannot move content along z (suggested a few neighboring z slices as channels); seams between groups; frame counts
not a multiple of 6; the real jitter is mostly the channel-offset rotating shift, absent from SimRack-1.

### 2026-10-03 (4D viewer: checked for a pull request into prerelease)
Greg merged prerelease into 4D_viewer (79528af); the branch merges cleanly into prerelease, the PR target per the CI
config.  On the merged branch: full suite 226 passed, 92 skipped; docs build without warnings, with the three 4D viewer
sections intact; TkAgg drove both rows in x-y and t-y (8 steps per second, 20 asked) and wrote GIFs with no errors.  Qt
is untested (no Qt bindings installed).  Two faults fixed and pushed on Ziyun's go: the GIF folder dialog let a
FileExistsError escape when the path named an existing file (c601c29, with a test), and the docs figures lacked the
GIF buttons that the text describes (79d9600).  Left before opening the PR: one click on the GIF button's macOS
folder panel in a real window, Ziyun's decision on the space-time GIF aspect, and the PR description (with the two
3D viewer faults that the 4D viewer works around: the Retina menu position and dialogs in figures taller than 8 in).

### 2026-10-03 night (dl4dct: SimRack-1 named; dataset code in the package, committed)
Ziyun asked for a dataset name allowing easier or harder datasets later, and for the dataset code to be committed.
Name: SimRack-1 (family SimRack; each later dataset described by how it differs from SimRack-1; a recipe in use is never
changed).  Package: `dl4dct/phantoms.py` (RackPhantom from a parameter dict, torch only, shipped in each dataset),
`dl4dct/scan_simulation.py` (model_params/select_params/build_model/binned_params, view_schedule,
simulate_transmission, bin_and_add_noise, ground_truth_frames, checks), `dl4dct/datasets.py` (DatasetSpec, DATASETS,
make_dataset, load_model, window_views, dataset_readme), `dl4dct/dataset_load_example.py`; `experiments/datasets/`
(make_dataset.py with --smoke, run_make_dataset.sbatch with NAME, README with the dataset table); tests (18 pass, 19 s),
docs build clean.  The package reproduces the earlier script bit for bit.  Committed 5f71a95 and 3f4e660 (import check
compares resolved paths: ~/Desktop/data links to /scratch) on dl4dct main, pushed to origin/main on Ziyun's go.  Job 16850863 cancelled; job
16850958 (smallgpu, NAME=SimRack-1, code from git archives dl4dct 3f4e660 + mbirtorch d75f13e in
`~/Desktop/data/output/2026/1003/datasets/code/`) pending.  Output `~/Desktop/data/output/2026/1003/datasets/SimRack-1/`
and `SimRack-1.zip`.  The old folder output/2026/1003/sim_dataset_v1 holds only an unused MBIRTorch archive.

### 2026-10-03 evening (dl4dct: simple moving phantom and simulated dataset v1)
Ziyun asked for a simple moving phantom with structure comparable to the real scan, then a dataset made with MBIRTorch on
Gautschi, with a config that builds the CBCT model, zipped for Box.  Phantom (`dl4dct/experiments/sim_dataset_v1/phantom4d.py`,
torch, signed distances with partial-volume edges): toothed bar moving along z like the measured rack (0.98 -> 1.43 mm/s,
35.6 mm), a triangular bipyramid with an off-center hole turning about x (pitch radius 5 mm), a static frame cylinder
r 8 mm with slot and pocket (the pocket overlaps the slot by 1 mm; a shared face left a half-value line, fixed), three
0.6 mm plates at 0/60/120 deg, a ball with an air hole and a 0.019 insert.  GIFs in ~/Downloads/sim_phantom_gifs/.
`make_dataset.py`: real geometry (Step 0 geometry_ds1.json, nominal offset), 2400 views, each the mean transmission over 5
sub-angles at their own times, moving parts projected one view at a time (forward_project_differentiable with one-view
copies), static parts once, native detector and full-res grid padded 3.2 mm in z, binned 2 x 2 like the loader; Poisson
I0_native 11000 (matches real ds2 air variance 2.27e-5); GT at window centers and window means, 99 x 130 x 130 x 364.
config.json: model (binned) and model_full_resolution as build_model params, schedule, windows, noise, phantom.  Local
test (96 views at ds4, CPU): per-view = batched exactly; reprojection residual 5.7% vs 14-15% with a one-channel offset
error; single-window MBIR NRMSE 0.30-0.33.  Job 16850863 (smallgpu, 1 L40, -n64 required, 1.5 h; MBIRTorch d75f13e from
a git archive in the output folder) pending, est. start 2026-10-04 night.  Output
`~/Desktop/data/output/2026/1003/sim_dataset_v1/` (sim_4dct_phantom_v1/ and .zip).  Not committed.

### 2026-10-03 later (dl4dct simulation Step 0 written and submitted)
Plan pushed to dl4dct main (c1d7b27, a5fe3be: ground truth described as a 4D array kept as a recipe, sampled at every
view time).  Step 0 (`dl4dct/experiments/sim_step0/`, commit 4305bc6): `measure_real_scan.py` measures from the 0924
`4d_corrected_nofilter` recon (job 16672779) the moving parts, rack ends and speed, tooth pitch, gear angles (tooth
harmonic phase, rack band excluded) with a mesh check, I0 from views one turn apart, and saves the geometry JSON.
Synthetic checks passed (rack speed 0.593/0.878 vs 0.602/0.873, pitch 11.95 vs 12, gear angle -194.1 vs -194.2, mesh
ratio 0.996, I0 4932 vs 5000).  Prototype on x130: THREE gears move; the middle gear (z~400, 12 teeth) starts turning
near frame 40 when the rack end reaches it; rack speed by one-turn steps 1.09 -> 1.49 mm/s; all gear angles dip in
frames 80-90 (rack does not slow; to be tested by the mesh check).  Job 16850200 (cpu partition, standby QOS, accepted),
code copy `~/PycharmProjects/scripts/2026/1003/sim_step0/`, outputs `~/Desktop/data/output/2026/1003/sim_step0/`.

### 2026-10-03 (dl4dct: plan for simulated 4D scans)
Ziyun asked for the basic facts of the real scan (`Phantom_30s_Run1`, `.nsipro` copy in `Slides/2026/0820/`) and a plan
to simulate scans with MBIRTorch for training the dl4dct stage 2 model.  Plan written to
`dl4dct/dl4dct_plans/simulation_plan.md` (not committed).  Facts: 2400 views, 2.5 deg each, 80 fps, 12.5 ms integration
(the full frame period, so 2.5 deg rotation smear per view: 5.5 voxels at r = 15 mm), 30 s, 16.67 turns, 1.8 s per turn;
SDD 698.2, SID 328.7, magnification 2.124, voxel 0.1196 mm, recon 260 x 260 x 728 (728 = rotation axis); object is a rack
and pinion phantom of one plastic (~0.023 /mm).  Rack speed measured from the x130 GIF of the corrected no-filter MACE4D
run: 1.20 mm/s on average, 0.97 rising to 1.43 mm/s, about 35 mm over the scan.  Default design: random rack and pinion
phantoms on the full-res grid, per-view projection of the moving part with 5 sub-angles, Poisson noise matched to the
real I0, stage 1 at downsampling (2, 2) with 48-view windows and step 24, true frames at window center times.

### 2026-10-02 (4D viewer: playback and GIFs along either slider)
Ziyun asked for playback along any direction and a GIF button beside each Play button, and for playback in the
space-time planes.  The slice slider and the frame-row slider of `mbirtorch/viewers/slice_figure4d.py` now each
have Play and GIF buttons.  Play steps that slider's axis in every panel, in spatial and space-time planes, and
one row plays at a time.  GIF writes one GIF per panel that changes along the axis into a chosen folder.  "Save
movie" left the right-click menu.  `VolumeStack4D.movie_view` and `movie_frame_count` take the axis.  The design
and its reasons are in `4d_viewer/decisions.md`.  Tests: 40 4D viewer tests and the 5 3D viewer tests pass;
`slice_figure.py` is unchanged (md5 db0f0e29a14461d5c4d1af6081aa7e7a).  In a macosx window on the full-z demo
arrays, every row played at 14 to 14.5 steps per second (30 asked).  `gautschi_trial.py` now writes its test
GIFs through the GIF button code.  The docstrings of `save_data_hdf5` and `load_data_hdf5` now say that they
save and load 3D and 4D arrays (checked: 3D, 4D, and a strided 4D view round-trip exactly, and a 4D file from
`save_data_hdf5` loads in the 4D viewer as one 4D volume).  Committed on Ziyun's go as 17cd424 (viewer) and
ee0023a (docstrings), and pushed to origin/4D_viewer after the full suite passed (225 passed, 92 skipped).

### 2026-09-30 (GOAL stated by Ziyun: find the jitter frequency blindly)
Ziyun's goal for the theory work: detect the irregular (jitter) frequency from the reconstructed frame stack by computing
something, WITHOUT using the known period of 6 frames.  This is the main difference from the DCT filter, which is built on
knowing the period.  Findings so far that bear on it (36 frame fan beam stack, scratchpad plots, not in exp.tex): with no
frequency marked, the diagonal of Lambda_hat shows exactly 6 nonzero bins spaced 6 apart (k = 0, +-6, +-12, -18); the block
pattern of Lambda_hat and the frame correlation x_t^t x_t' (6 x 6 tiles, lag 6 correlation 1 after removing the mean) show the
same period; a moving object makes the frame correlation smooth, not tiled (cyclostationary signature of the jitter).

### 2026-09-30 (36 frames over 6 turns: the period 6 harmonics fall on DFT bins)
`frame_svd36.py` in `Slides/2026/1001/Claude outputs/frame_svd/` (README section): 120 deg frames, stride 60 deg (50% shared),
2220 views (6 turns give 35 frames, so plus 60 deg) -> 36 frames.  n/6 cycles/frame = bins 6, 12, 18 exactly (36 is a multiple
of 6).  Static X: all energy at 0 and on those bins (1e-15 elsewhere); fan 0.919 / 0.030 / 0.041 / 0.0095, parallel 0.934 / 0 /
0.065 / 0; ranks 3 and 6 as before.  Moving disk (one cycle in 36 frames): 3.3% of the energy off those bins; in fan beam some
modes mix the motion and the frame artifact (v_2: 0.75 at 2/6, 0.10 at 1/36).
- exp.tex (Theory project, 4 pp) holds ONE experiment only, on Ziyun's request: fan beam, static Shepp-Logan, 36 frames
  (figures `exp_fig1_overview.png`, `exp_fig2_spectra.png`: two-sided DFT of all 36 bases, jitter bases v2..v6 in red; the pinv write-up, parallel and moving cases removed from the doc and the project
  figures; frame_svd36.py now runs only this case).  Content: rank 6, energy 0.919 / 0.030 / 0.041 / 0.0095 at 0, 1/6, 2/6, 3/6;
  v4, v5 carry mostly 1/6 (0.88, 0.76) but all of v2..v6 overlap it; the index ranks energy, not frequency; neighboring harmonic
  images not orthogonal (0.13-0.18), so the SVD mixes them; the DFT of X over frames at bins 6, 12, 18 isolates the jitter.

### 2026-09-30 (temporal frequencies of the SVD of a stack of 18 frame reconstructions)
Ziyun asked: 3-turn scan split by `construct_time_frame_models` into 18 frames, per-frame pinv reconstructions stacked as
X (N x 18), SVD, DFT of the 18 columns of V.  `Slides/2026/1001/Claude outputs/frame_svd/` (README, 5 min, 48 x 48).  With 1080
views the default 120 deg frames give 17 frames, so two cases: 1080 views with 60 deg frames (overlap 1) and 1140 views with
the default 120 deg frames.  Static object: X has rank 3 in parallel beam (P_(t+3) = P_t) with energy only at 0 and 2
cycles/turn, and rank 6 in fan beam (magnification 2.124) with energy at 0, 1, 2, 3 cycles/turn (1e-28 elsewhere); modes come in
cos/sin pairs.  The 1 cycle/turn (period 6) content appears in fan beam with a correct geometry, from the frame construction
alone: 3.0% of the static X energy (120 deg frames), 4.3% (60 deg).  A moving disk (one cycle over the scan) makes X full rank
and fills the non-integer frequencies.

### 2026-09-30 (numerical checks of the Theory note on a small Shepp-Logan phantom)
Ziyun asked for simple experiments on the quantities of `Sensor Orthogonal Reconstruction -- Theory/main.tex`.  Script,
four figures and README in `Slides/2026/1001/Claude outputs/theory_pinv/` (5 s, numpy only; 32 x 32 image, disk field of
view of radius 15, 12 parallel views, M = 336, N = 1024).  Every identity of the note holds to 1e-13 (xhat = Px, A xtilde = 0,
P symmetric and idempotent, orthogonal split, the two Lambda_hat expressions); R_xhat = P R_x P^t confirmed by Monte Carlo
with 1/sqrt(n) error.  Shepp-Logan keeps 0.92 of its energy in Range(A^t); diag(F P F^H) is the star of the view angles plus
a low-frequency disk.  Lambda_hat has 42% of its energy off the diagonal, but P = D (field of view only) already gives 41%,
so the views mainly remove diagonal energy; the off-diagonal share of F P F^H itself is 0.30 for D and up to 0.54 at 8 views.
Circulant P (Fourier rows) gives a diagonal Lambda_hat.  Without the field-of-view cut, A A^t is singular (cond 4.6e18,
corner-grazing rays); with it, cond(A A^t) still grows from 1e2 (2 views) to 2e9 (24 views): no gap in the singular values.
Was written up in exp.tex, then removed on Ziyun's request (exp.tex holds only the 36 frame experiment).

### 2026-09-30 (GIF of the MACE4D scheduler)
- Made `mace4d_queue_iter4.gif` in `Slides/2026/1001/Claude outputs/mace4d_queue_gif/`. It replays iteration 4 of the task log of the 0924 `sor_stage1/4d_corrected_dct` run (99 frames, 4 H100s), which ran the current `MACE._run_threaded` scheduler. `make_queue_gif.py --iteration N` renders any other iteration.
- The log shows a critical path. The worker that finishes the last data-fit frame also runs the temporal filter and fold, which took about 17 s in iteration 4. That worker took no slabs, and the step ended with the filter at 169.5 s, 0.7 s after the last slab ended.

### 2026-09-29 evening (4D viewer served from a Gautschi compute node)
Ziyun asked for the 4D viewer to run on Gautschi on full 4D recons.  The viewer runs on a compute node with
matplotlib's WebAgg backend, which serves the viewer window as a web page.  The Mac opens the page in a browser
through an SSH tunnel, with `ssh -J` through the login node to the node's loopback address.  No X server is
needed, and nothing is installed.  WebAgg needs tornado, which the mbirtorch environment lacks, so the job links
tornado 6.5.1 from the anaconda/2025.12 module.  That tornado's C extension was built for Python 3.13 and fails
under the environment's Python 3.11, so the job turns it off with TORNADO_EXTENSION=0.  The page sits under a
random URL prefix, so other users on the node cannot open it.
The job files are `4d_viewer/serve_viewer4d.py` and `serve_viewer4d.sbatch` (claude_scripts commit 1a1d61f).
They run from `~/PycharmProjects/scripts/2026/1001/4d_viewer_trial/` on Gautschi.  The run artifacts sit in
`~/Desktop/data/output/2026/1001/4d_viewer_trial/`: a git archive of mbirtorch 010043e, the tornado link, and
two small test volumes.
The job shows two full (99, 260, 260, 728) recons of Phantom_30s_Run1 that differ in the dejitter and in the
init.  The first is `0924/sor_stage1/4d_nominal_nofilter` (job 16674482, --no_dejitter, FDK init).  The second
is `0917/phantom_mbirtorch_full_slab2gb` (job 16484769, DCT dejitter, MBIR init).  Both used mbirtorch 7a80bbe,
10 MACE iterations, and the nominal offset.  Correction of 2026-10-02: this entry first said that the two recons
differ in the dejitter only.  The run_info of job 16674482 gives the init source as "computed (99 frames, direct
reconstruction)", and the two init files differ by 83% in relative norm on frames 0, 49, and 98.
A smoke test on a login node, with two (12, 48, 48, 24) test volumes, found three faults of the 4D viewer.
Playback blanked the panels on a canvas that cannot blit, such as the WebAgg and notebook canvases.  Drawing an
ROI and then choosing a space-time plane raised "repeated axis in transpose" on every backend.  The ROI plot's
line colors changed each time the plot was recomputed.  The fixes are commit 010043e, with one test each that
fails without its fix.  The full suite passed (216 passed, 92 skipped), and 010043e was pushed to origin/4D_viewer
on Ziyun's go.  The smoke test also found that the job's --notes option consumed the volume paths, so the volumes
became a named option.  Jobs 16761406 and 16761468 were cancelled before they started, for these fixes and for
moving the package copy out of the scripts repository.
The ai partition was fully allocated, with 239 jobs pending.  Job 16761899 (1 GPU, 14 cores, 3 hours) is pending,
and Slurm estimated a start on 2026-10-04.  The bouman account has no grant on the cpu partition.  The highmem
partition takes only jobs of more than 48 cores, smallgpu was full, and profiling is for hardware profiling.

### 2026-09-29 (4D viewer: design decided, step 1 implemented)
Ziyun and I went through the fifteen choices and the design; every decision, alternative, and reason is in
`4d_viewer/decisions.md`.  Ziyun's rule: the 3D viewer is kept as it is, so the 4D viewer is a new module,
`mbirtorch/viewers/slice_figure4d.py`, that subclasses `VolumeStack` and `SliceViewer` (`VolumeStack4D`,
`SliceViewer4D`, entry point `slice_viewer4d`, exported as `mbirtorch.slice_viewer4d`).  Step 1: 4D input
`(t, x, y, z)`, a frame slider with Play (space; comma and period step), a plot of the ROI mean against frame,
3D volumes fixed in time, frame index mapping with a shorter volume holding its last frame, whole-volume differences
including 4D minus 3D, and Load of a 4D file as one volume.  Checks: `slice_figure.py` byte-identical; 13 new tests
and the 5 existing viewer tests pass; every name in `mbirtorch.__all__` resolves.  A real `macosx` window played two
260 x 260 panels at 15.2 fps (30 requested; default 5), with the images kept in the drawn buffer.  Committed as
0a9ea35 on Ziyun's go.  Ziyun then found that the right-click menu opened away from the cursor on a Retina
screen.  The inherited in-figure menu divides the click position in physical pixels by the canvas size in
logical pixels, so at a device pixel ratio of 2 it opened at twice the click's distance from the corner.
Fixed in the 4D viewer only (commit 9997a8d, with a test).  The 3D viewer has the same bug and is left for
Greg.  Neither commit is pushed.
Later the same day: step 2's space-time planes (677fa51, with the dialog layout fix and the slider layout),
the tighter slider block (68130fc), and Save movie (4223797).  For the demo, the init slab's mean over its 24
frames was saved as `init_mean_f0-23_z332-396.npy` next to the slabs in
`Slides/2026/0924/Claude outputs/wedge_experiment/real_data/` (README section added; that folder is not in git).
All five commits were pushed to origin/4D_viewer after the full suite passed on the Mac (214 passed, 92 skipped,
2 min 50 s).
Docs: 3b1cff8 (pages, and the Play sentence in the docstrings) and be2d2d4 (figures drawn at build time), pushed
after the full suite passed again (214 passed, 92 skipped).  While rebuilding those two commits, .git/index went
missing, with a stale index.lock left and slice_figure4d.py on disk reverted to the 3b1cff8 version.  PyCharm had
the project open, which is the likely cause.  Repaired with the lock moved aside, `git reset`, and the file restored
from HEAD.  Nothing was lost, and the commits were correct throughout.  Step 2 (space-time planes, differences in time, Save movie) is not started.

### 2026-09-28 (4D viewer: five designs built on the slice viewer)
Ziyun asked for ways to build a 4D viewer from `mbirtorch/viewers/slice_figure.py`, design first.  Nothing was
written in the repository.  Facts found:
(1) The viewer has one shared slice position, so it cannot hold a time position and a space position at once.
(2) `VolumeStack.load_array` splits a 4D array along its LAST axis into separate volumes.  MACE4D returns
`(num_frames, nx, ny, nz)` with time first, so loading one through the menu gives one `(T, nx, ny)` volume per z.
(3) The full recon (99, 260, 260, 728) float32 is 19.5 GB and the Mac has 16 GB of RAM, so on the Mac only slices,
slabs, or a memory-mapped file.  All six planes of a 1.7 GB in-RAM slab (64 z) extract in under 10 ms (t-x slowest, 7 ms).
(4) Agg timing on the Mac (scratch scripts, not saved): one frame step of the current viewer costs 35 / 55 / 80 ms for
1 / 2 / 3 panels, and the partial redraw is no faster, because every panel changes.  Drawing only the two image artists
costs 10 ms at dpi 100 and 20 ms at dpi 200.  The viewer uses its partial redraw only on Agg and TkAgg, so on-screen
playback speed on `macosx` is untested.
(5) Today's viewer already shows a space-time image: on a `(T, nx, ny)` stack, slice axis 1 or 2 displays (t, y) or
(t, x).  Checked on a synthetic square shifting +-2 px with period 6; the edges show the zigzag.
Designs: 1 linked windows plus playback on the current npz slices; 2 a frame slider in `slice_viewer`; 3 any two axes
of a 4D array, with a slider per hidden axis (space-time planes); 4 orthogonal views over time, as a new module; 5
napari (not installed).  Recommended: 1 now, then 3 or 4.  Open for Ziyun: where the viewer runs, 3 or 4, package
feature (Greg's review) or research tool, frame mapping between runs, and the meaning of Load for 4D files.

### 2026-09-28 (Theory note: Ziyun's handwritten notes verified and transcribed)
New Overleaf project `Sensor Orthogonal Reconstruction -- Theory/main.tex` (was the empty template).  Ziyun asked to
verify two pages of handwritten notes and write them down with nothing extra.  Content: y = Ax (A is M x N, M << N);
xhat = A^t (A A^t)^-1 y; xhat = P x, xtilde = P^perp x; R_xhat = P R_x P^t; with F the unitary DFT,
Lambda = F R_x F^H and Lambda_hat = F R_xhat F^H = F P F^H Lambda F P^t F^H.  All steps correct (numpy check in the
session scratchpad, not saved: pinv identity, P symmetric and idempotent, R_xhat by Monte Carlo, the two Lambda_hat
expressions agree).  Added only the definitions P = A^t (A A^t)^-1 A, P^perp = I - P and "F unitary DFT"; F^* is
written F^H throughout.  Raised with Ziyun, not in the note: A^t (A A^t)^-1 needs full row rank (else A^+); Lambda is
diagonal only for a circulant R_x; Lambda_hat is not diagonal in general (random A: 90% of its energy off the
diagonal) and is diagonal only when Range(A^t) is spanned by Fourier vectors (P circulant).

### 2026-09-28 (offset parked on Charlie's direction; the current filter placement has no equilibrium)
Ziyun relayed Charlie's view: the offset is not an issue (the estimate is hacky and needs data), what we have works,
and what is needed is to formulate it, not to improve it.  Ziyun's argument: even if the jitter comes from the
offset, the general formulation would solve it.  Assessment given: right about the jitter, because the constraint
X in S^perp removes a first-harmonic shift whatever its cause; the cost under a wrong axis is a blur instead of a
shift, and it is small here (z364 sharpness of frame 0, corrected/nominal: 1.014 with DCT, 1.008 with no filter;
the DCT filter itself costs about 5%: nominal no filter 1.051 of nominal DCT).
New check `.../0924/Claude outputs/theory_checks/placement/` (README): linear MACE models with three denoisers whose
space-time coupling differs.  Current placement (H o F, G_k o H): no equilibrium in 300/300, spectral radius > 1 in
293/300.  Reason: with H before a denoiser, an equilibrium needs that prior's gradient to have no Null(H) component,
one condition per denoiser on one unknown.  The parts of the denoiser states that H removes never reach the
denoisers, so they can grow without changing the consensus, which matches the 09-25 drift.  H applied once to the
consensus point (W_k += 2 rho (H z - X_k)): equilibrium in 300/300, equal to argmin over S^perp of
mu_0 D + sum mu_k R_k to 1e-11.  Also: the DCT filter's range excludes every static stack, so the formulation
needs H_per.  Proposed to Ziyun (not started): a short formulation note (new file, main.tex untouched), and two
wrapper runs at the nominal offset (convergence arm, 99-frame run) with H on the consensus point.

### 2026-09-25 11:40 (where the nominal offset comes from: the Geometry Report replacement)
The nominal det_channel_offset is not a field of the .nsipro file: `nsi.load_scans_and_params` computes it from the
.nsipro geometry after replacing the first-detector-pixel coordinate r_r[0:2] with the Geometry Report value
(offset_correction=True, the default; nsi.py:197).  `offset_sources.py` (geometry + two radiographs, login node):
Phantom_30s_Run1 report on -1.33845 ALU (r_r x 36.637), report off -1.65645 ALU (r_r x 36.319) -> the .nsipro-only
value is within 0.03 channel of the data estimate -1.66393; the report replacement moves it 1.25 channels (0.318 mm).
Static demo scan: report on -1.79391, off -1.66690 (1.0 native channel apart); the data estimate agrees with the
report-on value (0.2 native channel).  So neither file is reliable alone; estimate from the data.  Also checked for
Ziyun: the corrected-offset runs differ from the nominal ones ONLY in det_channel_offset (set after
get_sino_and_model; set_params stores it and rebuilds the projectors; sinogram (2400, 728, 260) and grid identical;
the FDK init does not depend on the filter: baseline and control nominal inits identical).  For the MBIR, the denoiser
sigma_x estimated from the init differs as a consequence (0.000592 nominal vs 0.000620 corrected).  Opened
slice_viewer on the FDK results (`view_fdk_offset.py`).  Not yet in offset_justification.tex.

### 2026-09-25 08:30 (control run done: the offset alone removes the rotating shift)
Job 16674482 (nominal offset, no filter, 27 min, confirmed in its log: offset -1.33845, FILTER none, --no_dejitter).
Final: wobble 0.720, first-harmonic shift 1.220 (init 1.29: MACE keeps the shift); every frame ~1 voxel from the mean
in every turn; static-edge line ratios k1 244, k2 5.2, k3 22 (k3 absent in the init).  Against corrected no filter
(0.059, 0.020; k1 1.3, k2 3.9, k3 0.9): wobble 12x, first-harmonic shift 61x lower with only the offset changed.
Sharpness 1.051 vs 1.059.  offset_justification.tex: control written into Section 8 (new first paragraph of "The
finals", table row, moving-parts sentence), abstract and summary now quote 0.720 -> 0.059; no \pending left; synced to
Overleaf (12 pp).  Outputs folder and README updated.

### 2026-09-25 07:00 (interior convergence reruns done: the filter placement question answered)
Jobs 16674461/62/63 (62-64 min each, started early).  Interior = axial slices without the first/last 10%.  Consensus
image interior norm stable in all arms (31.2-31.6 from iteration 10 to 150).  Agent states W interior: DCT 65.5 ->
174.3 (2.7x, accelerating), cycle-avg 64.3 -> 84.2 (1.3x), no filter 65.7 -> 67.1 (flat).  So with a filter inside the
loop (H o F, G_k o H) W drifts although the consensus does not; without a filter W has a fixed point in the interior
(matches the theory note's warning).  End slices of the consensus grow in every arm, ~linearly with no filter (8 ->
150); all of the no-filter whole-volume growth is there.  dW_interior floor ~1 after iteration 100 even with no filter:
the data-fit agent draws a new random VCD subset order per iteration (`rng_for(iteration)`, mace.py:739) and warm-starts
from its own previous output, so it is not a fixed map.  Figure `results/convergence/fig_convergence_interior.png`
(`plot_convergence.py`), copied to `Claude outputs/sor_stage1/`.  Not yet written into experiment_status.tex.

### 2026-09-25 later morning (offset justification Section 8 filled; Stage 1 results saved)
Analysis job 16672782 ran early (04:19).  Nominal DCT baseline 16664243 on z364: wobble 0.126, first-harmonic shift
0.140; corrected DCT 0.076 / 0.021; cycle-avg 0.029 / 0.013; no filter 0.059 / 0.020.  FDK init first-harmonic shift
1.29 -> 0.125.  New measurement (`justify/justify_4d.py`): temporal spectra over two masks (static edges, moving parts;
from the cycle-avg final).  Init static edges: harmonic-1 line ratio 296 -> 2.7, harmonic-2 line 238 vs 253 (unchanged
= frame construction, offset-independent).  Finals static edges: energy at 0.8-1.2 cycles/turn 0.065 (corrected DCT)
and 0.082 (corrected, no filter) of the nominal DCT; corrected no filter has no harmonic-1 line (1.3) and a small
harmonic-2 line (3.9).  Moving parts: continuous spectrum = object motion; filters remove part of it (cycle-avg 0.64,
DCT 1.09, no filter 1.45 of nominal DCT).  Nominal DCT keeps a rotating shift up to 0.65 voxel in the first turn (DCT
end effect); corrected runs within 0.07.  Sharpness corrected/nominal 1.012-1.059.  Harmonic shares now computed inside
a disc of radius 0.45 N (corners of FDK frames have large artifacts): FDK init k1 12% -> 1.6%, k2 83% -> 92% (demo
static 5.9/94).  offset_justification.tex updated (12 pp, Section 8 + table + 3 figures, abstract, summary; the
control row is a red \pending) and synced to Overleaf.  Results saved in `4DCT/Slides/2026/0924/Claude outputs/sor_stage1/`
(README).  Still queued: control 16674482 (est. 09-27), interior convergence reruns 16674461/62/63.

### 2026-09-25 morning (4D runs at the corrected offset done; convergence growth is in the end slices)
Jobs 16672777/78/79 done (27, 26, 26 min).  Preliminary metrics on the center axial slice z364 of the corrected runs
(`analysis_prelim/metrics_z_corrected.json`, script `prelim_z.py`): wobble DCT 0.076, cycle-averaging blocks of 12 0.029,
no filter 0.059 voxel.  At the nominal offset the earlier runs gave DCT 0.129 and block H_per 0.063, so the offset
correction ALONE (no filter) leaves less wobble than any filter at the nominal offset.  First-harmonic shift of the finals
0.021 / 0.013 / 0.020; of the corrected FDK init 0.125 (the 24-frame sweep at the nominal offset gave 1.69).  The baseline
job 16664243 z slice is not yet read: the analysis job 16672782 (ai partition; cpu/highmem/smallgpu closed to the
account) was expected to start 07:18.  Vertical slices x130/y130 (`prelim_xy.py`, baseline slices exist): in-plane x
first harmonic of the final 0.133 (nominal DCT) -> 0.006 (corrected DCT) / 0.006 (no filter) / 0.001 (cycle-avg); the
in-plane y component and the axial one keep ~1 voxel of half-turn displacement on x130, which the local real motion of the
phantom explains (it is not a rotating shift; y130 does not show it).
Convergence: the growth of ||W|| in all three arms (dct, cycleavg12, nofilter_full = job 16673975, 62 min) sits in the end
axial slices z=0 and z=181 (z=0 RMS 0.135 DCT, 0.095 cycle-avg, 0.282 no filter, vs 0.064 in the init; max 2-3.7);
interior slices stable, center-slice mean ~0.003 in all arms.  Independent of the filter placement.  The wrapper now also
logs interior-slice norms (INTERIOR_MARGIN 0.1); reruns 16674461/62/63 (RUN=dct/cycleavg12/nofilter, SUFFIX=_interior,
1 GPU each, parallel).
ALSO: all arms drop sharply at iteration 100.  Cause: the data-fit agent starts its 3 VCD iterations at entry
floor(iteration * prox_partition_advance) of the model's partition_sequence (default `[2,4,6] + [7,8,9,10]*25`, 103
entries, `mbirtorch/_utils.py:95`); beyond the end the last entry repeats.  So up to iteration ~100 F cycles through
four 128-subset partitions (a different map each iteration, the residual cannot go to zero), and from ~101 it is one
fixed map.  Only iterations 101-150 test the fixed point of a stationary operator; there DCT dW rises 3.5 -> 4.4,
no filter flat 3.66, cycle-avg 2.7 -> 3.0.  A clean test would set prox_partition_advance = 0 (not a driver option;
would need the wrapper) -- not submitted, to discuss with Ziyun.
Control added: job 16674482, 99-frame run at the NOMINAL offset with no filter (4d_nominal_nofilter), so that the
offset is the only difference to 4d_corrected_nofilter.  analyze_stage1.py updated to include it, the nofilter_full
arm and the interior reruns; figure script for the justification doc Section 8: `scratchpad/justify/justify_4d.py`
(harmonic-1/2 amplitude maps over 96 frames, shift traces, numbers_4d.json).

### 2026-09-25 early (FDK sweep done; first convergence arm shows drift)
FDK offset sweep job 16673415 (2.5 min): V fit h = sqrt((s(d-d0))^2 + c^2) over d = -3..+3 channels, first 24 frames:
phantom d0 -1.28 (s 2.24, floor 0.46), Kwikpen_4D_2mms -0.58 (2.29, 0.13), Tella_15cP -0.34 (2.31, 1.00; view comparison
said -0.84, biased by motion; harmonic-1 shift 0.70 -> 0.23 at -0.5), Tella_30cP -0.43 (2.31, 0.54).  All four scans have
a nonzero offset error; slopes within 5% of 2beta = 2.34.  Added to offset_justification.tex (figure justify_offset_sweep.png).
Convergence job 16672780: DCT arm (binning 4, 24 frames, corrected offset, 150 its, 65 min) does NOT converge: ||W|| grows
79 -> 276, ||xbar|| 38 -> 70, per-iteration change stays 1.7-5.5 %, dW plateau ~7 then ~4.  cycleavg12 arm running; the
nofilter arm would be cut by the 2.5 h limit, so it was resubmitted alone as job 16673975 (convergence/nofilter_full).
4D run 16672777 (corrected, DCT) started 02:06.

### 2026-09-25 (offset justification draft in Overleaf; survey done; FDK sweep submitted)
Survey job 16672781 done: offset estimate minus nominal (channels) phantom -1.28 (FDK half-turn 2.91->0.15), Kwikpen_4D_2mms
-0.56 (consistent over 27 turns; 1.28->0.10), Tella_15cP -0.84 but unreliable (outlier turns -12; FDK 1.30->1.54 worse),
Tella_30cP -0.40 unreliable (outliers -19/+2.9; 1.15->0.42).  Tella_30cP restored from depot tgz.  Kwikpen/Tella folders
have no Geometry Report (loader skips the report's offset correction, as the driver does).  On Ziyun's suggestion added an
FDK-only offset sweep (-3..+3 channels, job 16673415, `offset_sweep.py`, V-fit h = sqrt((s(d-d0))^2 + c^2)).
New doc `offset_justification.tex` in the Overleaf folder (DRAFT, red placeholders for the sweep and the 4D runs), framed
per Ziyun as: frame construction = direct cause of the period-6 jitter, axis offset = fundamental cause; NO null-space
wording (Ziyun: "dont mention anything about null yet").  New figures justify_{jitter_pattern,patterns,harmonics}.png
(script `scratchpad/justify/justify_figs.py`; copy to static_tests when finalizing).  Key numbers: frames t and t+3
deviation correlation +0.89 (static demo, correct geometry) vs -0.46 (moving phantom); harmonic-1 share 0.0% (Shepp-Logan),
5.8% (demo FDK), 72.7% (moving-phantom MBIR init, slab mean); rigid shift 1.3-1.7 voxels (slab-mean estimate).

### 2026-09-24 late (Stage 1 of the sensor-orthogonal plan submitted, on Ziyun's go-ahead)
Items 1-3 of Stage 1.  Code `~/PycharmProjects/lilly_exp/nsi/2026/0924/sor_stage1/` (wrapper `run_4d_stage1.py` sets
det_channel_offset via a patched get_sino_and_model, swaps the filter for H_per blocks of 12, records ||W_i - W_(i-1)|| by
patching MACE.step, and saves center slices of every saved 4D array; nothing in mbirtorch or mbirtorch_applications
changed).  Outputs `~/Desktop/data/output/2026/0924/sor_stage1/` (one folder per run + analysis/ + slurm_logs/).
Corrected offset -1.66393 ALU (nominal -1.33845).  Jobs: 16672776 smoke test (binning 8, 12 frames, 2 its); 16672777/78/79
full 99-frame 4D runs at the corrected offset with DCT / cycle-averaging blocks of 12 / no filter (branch fdk_init_4dmace,
driver defaults, baseline = job 16664243 at the nominal offset with DCT, same code); 16672780 convergence check (binning 4,
24 frames, 150 its, three filters); 16672781 offset survey (phantom_30s, Kwikpen_4D_2mms, Tella_15cP, Tella_30cP restored
from depot; Kwikpen_4D_0.5mms skipped: no archive on depot 4DCT); 16672782 analysis (afterany).  Full runs and
convergence depend afterok on the smoke test.

### 2026-09-24 (Sensor Orthogonal Reconstruction note rewritten; axis-offset cause of the jitter confirmed; static null-space test)
UPDATE: on Ziyun's request added `experiment_status.tex` (18 pp) to the same Overleaf folder: 13 experiments E1-E13 (wedge parts 1-5, real-data diagnosis, 99-frame filters, full 4D runs, calibration sweep, static per-frame and MACE4D null tests, numpy checks, linear MACE models), each with What / Purpose / What we learned / Supporting figure / Status and files, plus a summary table and the list of experiments not yet run.  New figures in `figures/`: realdata_shift, part5_center_offset, final_dct_vs_cycleavg (relabeled from final_dct_vs_tsa by `real_data/full99/compare_finals_cycleavg.py`), init_comparison_fdk_vs_mbir, theory_checks_harmonics.  A numbers/clarity check led to two corrections in main.tex too: the constraint-inside-prox convergence holds only with plain denoisers (with G_k o H kept: no fixed point in 200/200), and the demo axis offset is 0.025 mm at the detector.
Ziyun asked for a full rewrite of `Overleaf/Sensor Orthogonal Reconstruction/` around the idea "x independent of the sensor
and the system matrix": status/settings/frames first, then the DCT filter and the cycle-averaging dejitter (H_per.tex
merged in), then theory incl. what A and A^T give, then formulations/methods; plus a static-object test of null-space
removal (demo data; `/depot/bouman/data/Lilly/demo_data_nsi.npz` does not exist, the `.tgz` of 200 radiographs of the
static JB-033 artifact phantom was used).  New main.tex (24 pp) + figures `static_nullspace.png`, `calib_sweep.png`; copies of the test outputs, job and plot scripts in `4DCT/Slides/2026/0924/Claude outputs/static_tests/` (README there).
Backups of the old main.tex and H_per.tex in the session scratchpad (`backup_2026-09-24`).  H_per.tex left in place.
THEORY (all propositions checked in independent numpy models, `.../0924/Claude outputs/theory_checks/`): exact error
split xhat-x = A+Ex (mismatch) + A+n - A+r (residual) + Q(xhat-x) (null); sensor independence + data consistency needs
frame coupling; removal of the null component helps iff the null fill is worse than zero; data-preserving maps
(P xhat + Q z, McKinnon-Bates) cannot remove a range-space jitter; axis error delta -> each 120-deg frame shifted by
beta*delta along its central view, beta = 1.170 (explains 97% in the continuous model), pure first harmonic; parallel-beam
parity: null term even harmonics, odd-order mismatch odd harmonics (at delta~1 the even part of the mismatch is 30-60%);
space-time sampling (Willis-Bresler): per-direction Nyquist = turn frequency.  H o F and G o H are NOT firmly nonexpansive:
in small linear models of the MACE loop the current placement diverged slowly in 82% of instances / no fixed point in
75/200; constraint inside the prox converged always (a warning, not a prediction for production).  The earlier
"1.7-voxel full-turn shift" of wedge part 5 is most likely a cross-correlation estimator artifact (ring-shaped peak).
TESTS (Gautschi, code `~/PycharmProjects/lilly_exp/nsi/2026/0924/static_nullspace/`, outputs `~/Desktop/data/output/2026/0924/`):
(1) static per-frame test, jobs 16665554 (ds8+ds4, 12 min): per-frame MBIR null fill error = 0.83 of zero fill (central
slab); removing it 0.172 -> 0.208 NRMSE; FDK frames have ~no null content; null from the frame mean 0.076.
(2) static MACE4D test, job 16666651 (ds8, 3 identical turns, 17 frames): null fill error 0.24-0.26 of zero fill in the
central slab (caveat: the reference x_ref shares data, noise and prior with the frames); removing it 0.083/0.067 -> 0.205/0.195; no filter beat the DCT
filter on this static case (0.067 vs 0.083; frame deviation 4.8% vs 6.4%).
(3) calibration, job 16665608: estimate_det_channel_offset per turn on Phantom_30s_Run1 = -1.24..-1.45 channels from the
nominal -1.3385 ALU (median -1.281; channel 0.254, magnification 2.124, 1 channel = 1.00 voxel at iso); FDK sweep of 24
frames: half-turn displacement 2.91 -> 0.15 voxels, first-harmonic shift 1.69 -> 0.13 at the estimate, slope 2.1-2.2
vs predicted 2.34.  Demo data offset is fine (-0.10 channel).  The 4D run with the corrected offset has NOT been done.
Reviews: three review workflows (technical/numbers/style/completeness); fixes applied (the '3/4 recovered' wording, the 1.65/1.23 ratio inference and the H_per sinusoid claim were corrected).  Runs table now includes job 16664243.  Mac MPS debug run caught a
get_params('angles') bug before the cluster jobs ran.  NOTE: the literature subagent sent Ziyun's email once as the
Crossref 'mailto' parameter (reported to Ziyun).

### 2026-09-24 (Gautschi: branch fdk_init_4dmace checked out, job 16664243 submitted)
Gautschi checkout `~/PycharmProjects/mbirtorch` switched from `mace_4d_dev` (7a80bbe, clean) to `fdk_init_4dmace` (157deaa);
editable install imports the recon_direct init.  Job 16664243 (ai, 4 H100, 1.5 h,
`~/PycharmProjects/scripts/2026/1001/submit_fdk_init_branch.sbatch`): part 1 the full-size 99-frame run of Phantom_30s_Run1
with the unmodified driver (mbirtorch_applications 4dct_script 9a965ed, defaults, downsampling 1, 10 iterations); part 2
`pytest tests` serially.  Recon first so the suite cannot cost it the time limit.  Output, logs, init cache, pytest log and
slurm logs all in `/home/li5273/Desktop/data/output/2026/1001/` (new, so the FDK init is computed there).  CAUTION: the
package on this branch differs from 7a80bbe in 43 files (main/prerelease changes, ~450 changed lines in mace4d.py/mace.py),
so this is NOT a one-factor comparison with job 16626806 (09-23).  Previous suite: 38 min on 1 GPU at 7a80bbe.
DONE 17:35 (47 min, h001, exit 0).  Recon 0.46 h: FDK init computed in 28.8 s, 'init source = computed (99 frames, direct reconstruction)'; init BIT-IDENTICAL to the 09-23 wrapper's FDK init (x130 and y130 slices, max diff 0); sigma 0.005993, sigma_x 0.000608 (same as 09-23); 10 iterations, change 57.5% -> 1.15%, steady iterations 160-190 s.  Final vs 09-23 final: 0.39% (x130) and 0.36% (y130) relative RMS, max abs 0.0036; cause not separated (different seed and the 43-file package difference).  pytest: 277 passed in 17.9 min on 4 GPUs, 0 failed.  Figures fdk_init_vs_final_{x130,y130}.png and center_slices_x130_y130.npz (539 MB) in the 1001 folder.  Gautschi checkout still on fdk_init_4dmace.

### 2026-09-24 (mbirtorch branch fdk_init_4dmace: the computed 4D init is now a direct reconstruction)
On Ziyun's request, `MACE4DModel._compute_init_recon` now calls `agent.model.recon_direct(agent.sinogram)` per frame
(FDK for cone beam, FBP for parallel beam) in place of `recon(..., max_iterations=15)`.  Caching (`init_dir/init_recon.npy`,
same name, option (a): an existing cache of either kind is loaded), worker grouping and the rest of recon unchanged.
`_INIT_ITERATIONS` removed; run_info 'init source' now 'computed (N frames, direct reconstruction)'; weights unused by the init.
Ziyun's reason: FDK and MBIR inits give the same final recon (09-23 comparison, 1.3% RMS), FDK is much faster.
New test `test_computed_init_is_the_direct_reconstruction_of_each_frame`; tests/test_mace4d.py 7 passed on cpu+mps.
`prox_stop_threshold` kept as an accepted no-effect parameter (docstring says so, dropped from run_info), because the Lilly driver in mbirtorch_applications (4dct_script, 9a965ed; same on Gautschi and in mbirtorch_applications_4dct) always passes it and Ziyun does not want that repo touched; deleting it would make set_params raise.  Driver's set_params call verified; tests 7 passed.  Committed and pushed as 157deaa to origin/fdk_init_4dmace.

### 2026-09-23 (deck: the filter is now the Turn-Matched Dejitter, TMD; slide 5 introduces the block form directly)
Ziyun simplified the deck to 12 slides (port slides removed, serif body font) and asked slide 5 to introduce the block
form and to rename the filter again.  New name: Turn-Matched Dejitter (TMD): frames matched by their position in the turn,
the matched pair's mean is what is subtracted; blocks of two turns.  Slide 5 rewritten in their Times New Roman 14/13 pt;
"TSA" -> "TMD" in 20 runs on the other slides.  Backup of their version in the scratchpad (Ziyun_26_0924_user_v1_backup).
Ziyun rejected TMD; FINAL NAME (Ziyun's choice): the cycle-averaging dejitter, written out, no acronym (CAD is taken);
'cycle averaging' as the short form in running text.  Applied through the deck (12 runs) on top of Ziyun's concurrent
edits (deck now 10 slides, their simplified wording on slides 5 and 6).  Backups in the scratchpad: _user_v1 (before TMD),
_tmd (before the final rename).  Names so far: H_per (notes, code, legends) = TSA = TMD = cycle-averaging dejitter.
H_per.tex still says H_per; the 99-frame slide's last bullet still says 'now running' and should carry the 09-22 result.

### 2026-09-23 (FDK-initialized full run submitted, for comparing initializations)
Job 16626806 (ai, 4 H100, 2 h): `scripts/2026/0923/submit_4dmace_fdk_init.sbatch` runs `run_with_fdk_init.py`, which replaces
`MACE4DModel._compute_init_recon` with a copy whose per-frame call is `model.recon_direct(agent.sinogram)` (FDK) instead of
`model.recon(..., max_iterations=15)`; caching, worker grouping, the DCT filter and every driver default unchanged, so
against job 16484769 (09-17) the ONLY difference is the initialization.  Own init dir (no symlink): the FDK init is
computed and cached at `output/2026/0923/phantom_mbirtorch_fdk_init/init/.../init_recon.npy` for later comparison with the
MBIR init of 09-17.  Package tree untouched (7a80bbe).
DONE 16:07: FDK init computed in 31 s (values -1.07 to 0.71, so negatives from the 120-degree FDK), denoiser sigma
0.00599 and sigma_x 0.000608 (MBIR init gave 0.00713 and 0.000200), 10 iterations 108-156 s each, final change 1.15%
(DCT/MBIR-init 0.99%, cycle-avg/MBIR-init 0.95%), 0.4 h.  Center slices of the FDK init and this final copied to
`real_data/full99/center_slices_fdk.npz`; GIFs `final_fdkinit_dct_{x130,y130,z364}.gif`.
COMPARISON (`compare_inits.py`, `init_comparison_fdk_vs_mbir.png`, z364): the two DCT finals differ by 1.3% RMS; wobble
0.129 (MBIR init) vs 0.126 (FDK init), other shift 0.31 vs 0.32, sharpness 0.572 vs 0.581, intensity swing equal,
negative voxels 24% vs 18%.  The initialization barely matters after 10 iterations; the filter matters more (cycle-avg
final differs by 6.5% and halves the wobble).  FDK init: 32% negative voxels (120-degree short-scan FDK), values to -1.07,
8.7x the gradient energy (noise).  CAUTION on the estimator: the adjacent-frame cross-correlation shift read 0.004 voxels
on the raw FDK frames (noise/streaks dominate the correlation of neighbors); with smoothing + object mask it reads 1.1, and
half-turn pairs read 2.9 voxels for FDK against 3.0 for MBIR, so the rotating shift IS in the FDK init and the axis-offset
hypothesis stands.  The wobble is not created by the MBIR iterations.

### 2026-09-23 (one-period variant submitted: TSA with blocks of 6 frames)
Job 16625309 (`scripts/2026/0922/submit_4dmace_hper_block6.sbatch`, HPER_BLOCK=6, output
`output/2026/0922/phantom_mbirtorch_hper_block6/`, same init symlink and settings as the block-12 run).  With one turn per
block each group has one frame, so the filter replaces every frame by the mean of its turn: a block average, temporal
resolution one turn, steps at block boundaries.  Told Ziyun before submitting; it is a reference point, not a dejitter.
CANCELLED by li5273 at 10:50, 46 s after submission, before it ran; no logs, no output.  Not resubmitted.

### 2026-09-22 (full-resolution 4D MACE run with H_per block-12 in place of the DCT filter, submitted)
Job 16612533 on Gautschi (ai, 4 H100, 2 h): `~/PycharmProjects/scripts/2026/0922/submit_4dmace_hper_block12.sbatch` runs
`run_with_hper.py`, a wrapper that sets `mbirtorch.mace4d.temporal_filter_matrix` to the block-12 H_per (same signature,
extra args ignored) and then runs `mbirtorch_applications/nsi_4d/Lilly_recon_4d.py` with the 0917 defaults (99 frames,
10 iterations, downsampling 1).  The mbirtorch tree stays at 7a80bbe, unmodified.  Init read through a symlink
`output/2026/0922/phantom_mbirtorch_hper_block12/init` -> the 0917 cached init, so the ONLY difference from job 16484769
(phantom_mbirtorch_full_slab2gb, 26 min) is the filter.  Output dir `output/2026/0922/phantom_mbirtorch_hper_block12/`,
Slurm logs in `scripts/2026/0922/slurm_logs/`, run_info in `scripts/2026/0922/logs/`.  DONE 2026-09-22 23:04: 0.44 h, 10 iterations, change 49% -> 0.95%, log confirms "H_per in blocks of 12 frames ... dims kept 59".
Compared with the 0917 DCT final on the z364 slice (`real_data/full99/compare_finals.py`, `final_dct_vs_tsa.png`,
`final_center_slices.npz` has z364/x130/y130 of both finals): wobble (period-6 part of the frame-to-frame shift)
init 1.30 -> DCT final 0.129 -> TSA final 0.063 voxels; non-periodic frame-to-frame shift 0.31 -> 0.16; sharpness of
frame 0 identical (0.57 of the init, the loop's prior smooths both); the two finals differ by 6.5% RMS; total slice
intensity swings 22% in both (real motion), with the DCT final 0.4% low at multiples of 6 and the TSA final 0.4% high
there (block starts at 12k are a candidate; not yet separated).  New GIFs `final_tsa_block12_{x130,y130,z364}.gif`.

### 2026-09-22 (the 09-24 deck: ten slides on the jitter and the TSA filter, single column)
`Lilly/4DCT/Slides/2026/Ziyun_26_0924.pptx` modified in place (six-slide original backed up in the session scratchpad as
Ziyun_26_0924_original_backup.pptx; `scratchpad/deck/build_slides2.py` rebuilds from it).  NAME: Ziyun asked for a real
name; the filter is now the Turn-Synchronous Average (TSA) filter in the slides (H_per stays as the symbol in the notes
and in plot legends, which the slides point out).  Ziyun's rules: one column top to bottom, bullets fine, under every plot
say what each line/image is, what is compared, and the conclusion; method first, then what the DCT filter does not
guarantee; the missing-wedge slide dropped ("everyone knows the missing wedge").  Slides 7-16: what we see; what we
assume; the TSA idea; what DCT does not guarantee and TSA does (text); the constant-sequence plot; result 1 static
phantom; result 2 real 24 frames; the real jitter is a rigid shift; an axis offset reproduces it; all 99 frames and the
block form.  QA through PowerPoint's AppleScript PDF export (quit PowerPoint between exports).  H_per.tex not renamed yet.

### 2026-09-22 (H_per.tex: locality section added)
New Section 5 "Averaging over a shorter span: the block form" in `Overleaf/Sensor Orthogonal Reconstruction/H_per.tex`:
why whole-scan averaging leaks the object's motion at the turn period as a displaced copy (99 frames, phantom moves tens of
voxels), Definition of the block form (H_per inside consecutive blocks of B frames, B a multiple of P, last block takes the
leftovers), its inherited properties (orthogonal projection, passes constants, removes P-1 dims per block; 59 of 99 kept at
B = 12), the choice of B (B = 2P smallest useful), the sliding form as a diagnostic only (not symmetric), and the unmeasured
seam.  Measurements section gained the 99-frame paragraph with the wobble numbers (1.30 / 0.26 / 0.14 / 0.08 voxels) and
Figure fig:ghost = figures/full99_variants.png (copied into the Overleaf figures folder).  Abstract and implementation
updated.  graphicx added to the preamble.  v2 kept in the scratchpad.

### 2026-09-22 (Gautschi: DCT and H_per on all 99 init frames; motion ghosts; local H_per)
Slurm job 16595683 (ai, 1 GPU, 7 min after fixing the slab axis; first try 16592987 cancelled: slabs along the fastest
axis made 6.7M small reads per slab) applied temporal_filter_matrix(99,6) and H_per to the whole init
(99,260,260,728) -> `~/Desktop/data/output/2026/0922/dejitter_init_compare/` (two 19 GB .npy, GIFs x130/y130/z364 with
init|DCT|H_per, montage, summary).  FINDING: over 30 s the phantom moves by tens of voxels; the turn-period content of
that real motion is put back as a GHOST (displaced copy of the object) by any filter averaging over all 99 frames:
clear for full H_per, fainter for DCT.  Fix: form the groups locally.  On the z364 slice, wobble left (period-6 part of
frame-to-frame shift; init 1.30 voxels): DCT 0.26, H_per all 0.14 (ghost), H_per sliding ±6 0.10 (no ghost, not a
projector), H_per in blocks of 12 frames 0.08 (no ghost, orthogonal projector, passes constants).  Recommendation: block
H_per over two turns; check block seams.  H_per.tex not yet updated with this (needs a "locality" section).
Also answered: Slurm charges elapsed time x allocation for batch and interactive alike; batch ends when the script ends.
Job 16598843 (9 min, limit cut to 30 min with scontrol) added the block-12 stack and remade the movies with
mbirtorch.save_volume_as_gif (Ziyun found my side-by-side GIFs weird): 12 GIFs, 4 stacks x 3 axes, copied to
`real_data/full99/`.  main.tex Section 3.3: 'window operator' (my term) replaced by a sentence defining R_Theta first.

### 2026-09-22 (H_per.tex: the residue class projector as a standalone formulation)
Wrote `Overleaf/Sensor Orthogonal Reconstruction/H_per.tex` (5 pages, compiles alone with the note's preamble): setting and
the periodicity A_{t+P} = A_t; Definition of H_per = I - E(E^T E)^{-1}E^T + 11^T/T; Propositions with proofs (orthogonal
projector removing P-1 dims, constants pass, every zero-mean period-P sequence removed incl. harmonics, non-harmonic
frequencies pass when P | T, nonexpansive); relation to S_T and S_G; comparison with the DCT filter (leakage counts,
constant response numbers at T=12 and 25, parameters); use in the Mann loop (drop-in matrix for apply_temporal_filter);
what it cannot do (gantry-locked motion; non-multiple views per turn); evidence tables (phantom T=12, real init T=24,
production dips at T=99); implementation snippet (requires T >= P, refuse otherwise).  Not yet in the note's main.tex;
Ziyun may merge or keep separate.  paths.md not changed (same Overleaf folder).
Rewritten the same day in plain language per writing_style_charlie.md on Ziyun's request: no 'trace' (now 'the sequence of
a voxel'), no 'residue class' (frames sorted into P 'groups' by t mod P), no 'nonexpansive'/'leakage' (said in words); title
'The filter H_per: removing the gantry period from a 4D reconstruction'; 6 pages, compiles clean.  v1 kept in the scratchpad.

### 2026-09-22 (real data: what the 4D init jitter actually is)
Ziyun asked for a real-data comparison of frame-axis filters on the jittered init of the 0917 run (24 frames, 64-slice
slab around z=364; slabs cut on Gautschi at `~/Desktop/data/output/2026/0921/wedge_realdata/`, analysed on the Mac in
`mbirtorch/Claude outputs/wedge_experiment/real_data/`, README there).  FINDING: the jitter is NOT a missing-wedge
pattern.  It is a rigid shift of every frame by 1.2-1.6 voxels (0.17 mm) in a direction rotating 60 deg per frame,
period-6 fraction 1.00; frames half a turn apart differ more than adjacent ones.  Part 5 simulation: a det_channel_offset
error of 1.5 channels reproduces a rotating per-frame shift of 1.8 voxels with period 6.  Likely cause: a center of
rotation error of about one detector pixel in the reconstruction geometry -> check with the calibration tools.
The final MACE recon still wobbles 0.2 voxels and its total intensity dips 2% at t = 0, 6, 12, 18: the DCT filter's
constant-response defect in production output.  Method table in the README: DCT baseline leaves 0.44 voxel shift, blurs
12%, and changes frame intensities by 16% at T=24; H_per removes the wobble exactly (0.04 voxel) with 6% blur; wedge
projectors do nothing (jitter not in the wedge); 3-frame blends smear; register + H_per is sharpest (0.98) with no
periodic residual.  Open: what the phantom really does (any real period-6 motion is indistinguishable from the
artifact by a filter); the unexplained full-turn shift in the part 5 simulation; run the geometry calibration.

### 2026-09-21 (Sensor Orthogonal Reconstruction note: the wedge experiment written into the Overleaf note)
On Ziyun's request the experiment is now in the note itself (`Overleaf/Sensor Orthogonal Reconstruction/main.tex`,
20 pages): a paragraph in Section 5.3 (labelled `sec:temporal_projector`) on the transform filter not passing a
constant sequence (0.79 at the end frames at T = 12; 0.914 at t = 6, 12, 18 at T = 25; 3.8 percent RMS), one sentence
in the Summary, a closing note in Appendix B saying which checks were run, and a new Appendix C "The wedge experiment"
(`app:experiment`) with four subsections, Table tab:part3 (the three filters), Table tab:part4 (the operator metric
r_k by geometry and fan angle), and the four figures.  Figures copied to `Sensor Orthogonal Reconstruction/figures/`
(part1_wedges, part2_jitter, part3_filters, part4_multiturn; 6 MB total).  Section 3.6 now points at the appendix.
Compiled three passes, no errors, no undefined references, no overfull lines.  Backup `main.tex.before_2026-09-21_appendix`
in the session scratchpad.  Overleaf sync is through Dropbox; if the link still misbehaves, main.tex AND the figures
folder must be uploaded by hand.

### 2026-09-21 (wedge experiment part 4: the wedge across turns with the real scan's angles)
Added `wedge_part4.py` and `wedge_part4_checks.py` to `mbirtorch/Claude outputs/wedge_experiment/` (README has
the numbers).  Angles as `nsi.py` stores them for Phantom_30s_Run1: (j x -2.5 deg) mod 360, 2400 views.
`construct_time_frame_models` gives 99 frames / 48 views / stride 24 on them, as the note now states.
Parallel slab, 13 frames (2.3 turns): the wedge axis measured from the spectrum is within 1 deg of the
accumulated-angle prediction in every frame, including frames 0, 5, 6, 11, 12 where the stored angle restarts;
||Q_{t+3} d - Q_t d||/||Q_t d|| and the k = 6 value are 1e-3 to 5e-3, equal to the floor from solving one frame
twice (MPS kernels nondeterministic, CG amplifies), so the half-turn symmetry is exact to measurement.
Cone beam (64 ch x 32 rows, source 128 from the axis, fan half angle 7.2 deg at the field edge): the
difference-of-estimates metric read 0.70 even in the midplane, but that was CG convergence error plus empty end
slices.  The operator metric r_k = ||A_k q||/||A_k d|| (q = Q_0 d) gives: parallel r_3 = floor; cone r_3 = 3.6%
(7.2 deg), 1.3% (1.8 deg), 0.7% (0.4 deg) over a 0.5% floor, adjacent frames 10 to 12%.  So the half-turn symmetry
fails in cone beam by an amount roughly proportional to the fan angle, midplane included.
NOTE CORRECTED (Section 3.6): "except in the midplane" was wrong; the two fans share only the central ray, a ray at
fan angle gamma is seen again from the source pi + 2 gamma farther on, and the sliver argument plus the measured
numbers are now in the note.  Backup `main.tex.before_2026-09-21_conebeam` in the session scratchpad; compiled OK.
Also: an energy-weighted wedge-axis estimator is biased 3 deg toward the vertical by the horizontal skull ellipse;
dividing by the phantom spectrum fixes it.  Runtime: the first part 4 run took 1 h 38 min (kernel compilation for 20
frame models, 12 s per cone projection pair during the run vs 0.02 s after); WEDGE_REPLOT=1 redraws from arrays.

### 2026-09-21 (Sensor Orthogonal Reconstruction note: the scan description corrected)
Ziyun flagged "the angle is a monotone function of the view index" as wrong, since a 4D scan takes many turns.
Checked the dataset on Gautschi (`~/Desktop/data/Phantom_30s_Run1_Dec2024`, key login works without BoilerKey):
2400 radiographs, angleStep 2.5 deg, Rotation range 6000 deg (16.7 turns), continuous, 80 fps, 12.5 ms integration,
counter-clockwise, 30 s total (mtimes 16:32:25 to 16:32:57), 144 views per turn, no per-view angle in the .nsipro.
`preprocess/nsi.py:335` assigns angles = (j * angle_step) % 360 with the step sign flipped for counter-clockwise, so the
stored angle is a decreasing sawtooth restarting every 144 views.  With P = 6, overlap 2: stride 24 views (0.3 s), span
48 views (0.6 s), 99 frames available, the runs so far used 25; 144 = 6 x 24 so Q_{t+6} = Q_t is exact in angle.
Rewrote Section 2.1 of the note: the NSI table rotates (not a gantry; the note keeps "gantry" for the rotation seen from
the object), accumulated angle vartheta_j = j Delta theta vs stored angle theta_j = vartheta_j mod 2pi (new eq:wrapped),
frames defined by view index J_t with s and v rounded from the angles (eq:window), Theta_t as the stored angles of J_t,
the dataset numbers, and a paragraph stating that Q_{t+P} = Q_t is exact only when views per turn is a multiple of P.
Two downstream sentences fixed: the Section 3.2 window is contiguous modulo 2pi; Section 3.5 rotates by t s Delta theta.
Backup of the previous main.tex in the session scratchpad.  Compiled with pdflatex, no errors, no undefined references.
"gantry" still appears throughout (harmonics, period, locked to); a global rename to "turn" or "view direction" is
Ziyun's call.

### 2026-09-21 (Sensor Orthogonal Reconstruction note: the wedge experiment)
Built a three-part phantom experiment on the missing wedge of the note
(`Overleaf/Sensor Orthogonal Reconstruction/main.tex`), in `mbirtorch/Claude outputs/wedge_experiment/`
(scripts, arrays, figures, README; untracked in git; nothing in the package changed).  Setting: parallel beam,
360 views per rotation, 128x128x4 Shepp-Logan, P = 6, overlap 2, MPS.
Part 1 splits the phantom into P_t d = A_t^+ A_t d (60 CG iterations) and Q_t d per frame: 94 to 96 percent of
the spectrum energy of Q_t d lies in the predicted missing wedge (29 to 36 percent of the plane); in image space
Q_t d is the two skull arcs tangent to the missing directions; the wedge repeats after 3 frames (parallel beam).
Part 2 reconstructs a static phantom frame by frame (12 frames, init = full-scan recon, 15 iterations): the
frame deviation is 8.3 percent of the static part, with its temporal spectrum peaked at period 3 only, as the
note predicts for parallel beam (period 6 needs cone beam).
Part 3 FINDING: `temporal_filter_matrix` does not pass a constant sequence.  Its orthonormal DCT-I weights the
end frames by sqrt(2), so a constant has components in the removed modes.  At T = 12 the filtered constant is
0.79 at the end frames; at T = 25 it dips to 0.914 at t = 6, 12, 18 and 0.939 at t = 0, 24 (3.8 percent RMS).
The filter's range contains no static stack.  mbirjax `_dejitter_4d_dct` and the 4DCT original share the
normalization.  On the part 2 stack the mace4d filter (band 1) left 15 percent of the jitter but changed the
static part by 1.23x the jitter norm (frames 0 and 11 at NRMSE 0.26); the note's residue-class projector H_per
left 3 percent of the jitter, changed the static part by zero, and cut the per-frame NRMSE from 0.115 to 0.084
in every frame.  T = 12 is also a leakage case (2(T-1)/P = 3.67 not an integer; 8 of 12 modes removed).
Open: measure whether the production consensus shows the dips at t = 0, 6, 12, 18, 24 (mean attenuation of a
static region against t on an existing Gautschi recon); consider H_per in place of the DCT filter (needs Greg).

### 2026-09-18 (mbirtorch MACE4D port, API deck revised after Greg's comments)
Revised the Overleaf deck (`MBIRTorch_4DCT_API/main.tex`, now 22 frames) after Greg's 11 comments. Slide
changes: a new slide "Devices, workers, and tasks: what they are and who owns them" (definitions plus a
made-by/owned-by/lives-for table), the step-distribution slide reworded, "What an agent is" rewritten to
explain tasks and fold_after_all in plain words, a new example slide with a SlabDenoiser agent that provides
tasks, Sphinx-style signature boxes (tcolorbox) for MACE, Task, the three agents, MACE4DModel, and recon,
the recon diagram's consensus box now spans all four agents, parameters shown as name=default, Pygments
default colors for code, "makespan" defined on the log slide, band_width and the mirrored ends of the DCT-I
filter explained, titles now say m4d.recon, imports as grouped bullets. Items 2 (coarse-to-fine partition
setting) and 3 (jax vs torch memory) are discussion questions, not slide fixes; not addressed in the deck.
Overleaf's Dropbox link misbehaved on 09-17 (upload then file removed); Ziyun uploads main.tex by hand.
Later the same day: the deck gained a closing status slide with the 2026-09-17 timing on Phantom_30s_Run1 (25 frames,
four H100s, 10 iterations): mbirtorch 25.8 min against mbirjax 68.0 min, 2.64x FASTER (earlier in this session I had
read the other session's title as "2.6x over mbirjax" meaning slower; that was wrong). Per steady-state iteration:
total 172.5 s vs 387.2 s, makespan 170.2 vs 201.6, denoise worker time 67.6 vs 421.8 (6.2x less), data-fit worker
time 609.2 vs 202.4 (3x more), non-task overhead 2.3 s vs 185.6 s. Numbers from Ziyun's screenshot of the other
session's summary. To-do on the slide is now docs and a demo only; Ziyun dropped the timing study for now.

### 2026-09-17 (mbirtorch MACE4D port, API summary deck)
Wrote a 19-frame beamer deck summarizing the MACE and MACE4DModel API, at
`~/Library/CloudStorage/Dropbox/Apps/Overleaf/MBIRTorch_4DCT_API/main.tex` (Overleaf project, synced by
Dropbox; pdfLaTeX, metropolis theme, same look as Greg's September update deck). Part 1: the consensus idea,
the MACE class (two slides), what an agent is and the Task class, the three agents, the device pool, and two
examples (one-call form; class form with a pool and a checkpoint). Part 2: the 4D problem, MACE4DModel
(constructor and methods, two slides), the seven steps inside recon, the set_params table, a two-GPU
example, the return value and log files, and the two filter functions. Every fact is from the docstrings on
`mace_4d_dev` at 7a80bbe; no figures, tikz only. Compiled locally with no errors; each slide checked as an
image. The user has not yet reviewed it.

### 2026-09-16 (mbirtorch MACE4D port, the decided questions: increments a and b, and the cluster)
Went through the open questions in `mbirtorch_plans/plans/features/mace4d/decisions.md` with Ziyun and settled seven;
the answers and two corrections to that document are appended to it.  Corrections: the check against mbirjax cannot
pin one sigma_x through a public scalar, because mbirjax uses two values (0.003951 for XY-t volumes, 0.003823 for the
other two), so the m4d7 compare script keeps a subclass that pins per volume shape; and `nbr_weight_time` is the only
neighbor-weight knob, because a three-element `qggmrf_nbr_wts` would name x in one hyperplane volume and y in another.
Pushed to `mace_4d_dev`: `0b3eab0` (refuse a repeated GPU in a device pool, honor MBIRTORCH_NUM_DEVICES),
`1dec63b` (sigma_noise, sigma_x, sharpness, nbr_weight_time public; ONE sigma_x for the whole 4D volume, estimated
from the initial image read as a stack of frames; qggmrf_nbr_wts raises; denoiser stop threshold 0.2 -> 0.05 percent),
`364e5d0` (test fix, below).  Whole suite 1124 passed / 143 skipped on the Mac.
MEASURED, needs Greg: (i) the 0.05 threshold alone moves the m4d7 agreement from 7.045e-07 to 2.846e-03, because the
torch denoisers then run ~9.8 sweeps where mbirjax runs ~6.2; the compare script now sets the threshold back to
mbirjax's 0.2, as it already does for the partition advance and both warm starts, and the pinned variant reproduces
7.045e-07 on cpu and mps.  (ii) the single sigma_x estimated from frames is 0.00163754 against mbirjax's ~0.0039, i.e.
a 2.4x STRONGER prior (smaller sigma_x = stronger), which roughly doubles denoiser sweeps per call; with the tighter
threshold the sweeps reach the cap of 15.  Denoise dominates production runtime, so increment (a) may cost about a
factor of two in wall clock; Stage 8 must measure sigma_x, the threshold, the denoiser warm start and nbr_weight_time
together, since all four move the same quantity.  Note: nbr_weight_time 1.0 weights a frame neighbor 1.5x a spatial
one (time is in all three hyperplane volumes, each spatial direction in two); 2/3 is the isotropic point.  Verified
numerically with the library's own weight functions and checked against mbirjax's permutations.
CLUSTER (Gautschi): the `mbirtorch` conda env exists at `~/.conda/envs/mbirtorch` (python 3.11.16, torch 2.14.0+cu130,
mbirtorch installed editable against `~/PycharmProjects/mbirtorch`); the `mbirjax` conda env is GONE (deep_clean.sh
wipes ~/.conda).  Pulled `mace_4d_dev` to `364e5d0`; `greg_dev` untouched (`efeca90` before and after).  No reinstall
needed: editable install, pyproject unchanged.  FOUND: `test_fold_after_all_folds_the_agents_pieces` could never pass
on Python 3.11, because it keyed a dict by a tuple of slices and slices became hashable only in 3.12; the package
declares requires-python >= 3.11 and the Mac runs 3.14, so this surfaced only on the cluster.  CI does cover 3.11 but
runs only on pull requests into prerelease/main, and this branch has opened none.  Fixed in `364e5d0` by holding the
pieces as (region, output) pairs; the package itself never keyed anything by a region.  Suite submitted as job
16468227 on partition `ai` (script `~/mbirtorch_jobs/suite_py311.sh`).  Slurm notes: the `bouman` account has NO grant
on the `cpu` partition (AssocGrpGRES), and `ai` requires 14 CPUs per GPU.  The job points TORCHINDUCTOR_CACHE_DIR and
TRITON_CACHE_DIR at a job-scoped directory, because the caches under ~/.mbirtorch were built on 2026-08-28 by an
earlier torch and a stale cache makes the first compiled kernel fail; nothing was deleted.
NOT committed: everything in `mbirtorch_plans` stays local, since Ziyun has no push rights there.

### 2026-09-15 (mbirtorch MACE4D port, Stage 5: the tests)
Implemented from `stage5_prompt.md`, unstaged: tests/test_mace4d.py 14 -> 24 tests. Unit groups ported from mbirjax
(prior weights, device pool, construction, parameters, init cache); reconstruction group on the 3-frame run; one run
for the other settings (warm starts flipped, sigma_prox given, list prior weight, verbose); data-fit agent without a
stack; the ONE-FRAME EQUALITY GATE: 64-view Shepp-Logan 32x32x4, one full-rotation frame (fpr=1, overlap 1.0; a
21-view limited-angle frame does NOT converge: ref100 vs ref200 1.5%), reference recon(200) (vs recon(100) 3.8e-3),
start recon(30) 5.9% away, denoiser sigma = sigma_prox*sqrt(1.5) and sigma_x pinned via a test-only subclass;
NRMSE 3.0/1.6/0.82/0.45% at 10/20/30/40; Ziyun chose 40 iterations for the margin. Gate test 91 s alone.
One frame gives 1 denoiser subset by the rule, so the scan model keeps default partitions. Plan status row + review
page updated. Committed and pushed 2026-09-15 as ef13956.

### 2026-09-15 (mbirtorch MACE4D port, Stage 4 panel and fixes)
Opus panel of Stage 4 (4 reviewers, all "merge after fixes"): `mbirtorch_plans/plans/features/mace4d/stage4_panel_review.md`
+ `_reports.md`. Fixes taken one by one with Ziyun, committed and pushed 2026-09-15 as d7112b8 (mace4d.py, mace.py, test_mace4d.py):
(2) filter turns itself off with a warning when frames < period or the matrix is zero (Ziyun chose this over an error);
(3) compile-budget check is now a fresh-process test (mps: <=5 variants of 64; cpu: eager, toolchain errors only);
(5) data-fit agent adopts recon's own init image as its stack (plan 2.6 counts hold; +1 when caller supplies init);
(6) filter decided before any computation; (7) short last slab padded to the batch size (one compiled shape);
(8) `dejitter_verbose` logs "removes periods of 6, 3, 2 frames; 8 of 30 modes removed, 22 kept", also in run_info;
small items (task_log column `worker`, set_params returns nothing, pinned sigma denoiser, num_frames check first,
4 new tests) and the writing pass on code, tests, progress.md, m4d7 record.
NOT done: (1) partition redraw in denoise_stack — fix built (optional `partition` arg) then ROLLED BACK by Ziyun
(doubts about changing Stage 0 interface); decision 13 for Greg; class verified only at 1 subset/hyperplane volume.
(4) two-worker nondeterminism from prox_map partition draws on worker threads — documented as decision 17.
(6/7 small) private-attribute coupling and duplicated filter application left as is; Ziyun: filter functions stay in mace4d.py.
Whole suite rerun and m4d7 compare rerun after the fixes (see progress.md review page).

### 2026-09-14 (mbirtorch MACE4D port, Stage 4: MACE4DModel)
Implemented from `stage4_prompt.md`; on Ziyun's instruction committed as two commits and pushed to
origin/mace_4d_dev 2026-09-14: 7893f22 (filter move) and 8304b25 (MACE4DModel + tests). New `mbirtorch/mace4d.py` (MACE4DModel,
private _DataFitAgent, temporal_filter_matrix + apply_temporal_filter moved in from mace.py; mace.py keeps
a private `_filter_along_axis`), `tests/test_mace4d.py` (10 tests incl. the 3 moved filter tests), edits to
`mbirtorch/mace.py`, `mbirtorch/__init__.py` (two lazy exports now point at mace4d), `tests/test_mace.py`.
Results: 3-frame run passes on cpu+mps; two CPU workers == one worker exactly (rel 0) with one pixel subset;
data-fit filter path exact vs filtered stack; mps compiles with 3 variants of budget 64.
m4d7 mbirjax check (`plans/experiments/features/mace4d/m4d7_mace4d_check.md`): one-subset case with mbirjax's
shared XZ-t sigma_x -> 7e-7 after 3 iterations (both devices); own sigma_x -> 1.5e-3; default partitions ->
1.1e-1, which is mbirjax's own partition-redraw noise (two identical mbirjax prox calls differ by 9.3e-2 on
this 100-pixel problem).
Findings for Greg: (1) this Mac cannot compile CPU inductor kernels (clang finds no C++ std headers), so ALL CPU
tests of this repo here run eagerly; MPS compiles. (2) two worker threads on one MPS device segfault in Metal;
one worker per MPS device is fine. (3) mbirjax shares one denoiser between YZ-t and XZ-t (cache keyed by volume
shape; cone-beam frames are square in x,y), so XZ-t runs with the YZ-t sigma_x; the port computes its own.
Whole suite: 1104 passed, 143 skipped, 1 wall-clock geometry-viewer gate failed under -n 8 load (passes alone,
52 ms vs 100 ms; same flake as before the Stage 3 push).
Warm-start measurement (64-view Shepp-Logan, 3 frames, 60 iterations): prox warm start off -> loop never
converges (change stuck at 7%); denoiser warm start on -> sweeps 15 -> 3.4 iterations/volume but consensus
stalls at 0.04% change, 2.5% from the default's limit, because the 0.2% stop threshold suits a cold start.
Stage 8 experiment: tighter threshold with warm start on. Script in the session scratch dir, not a record yet.
Plan status row for Stage 4 and `progress.md` (review page) updated. Stage 5 waits for Greg's review.

### 2026-09-14 (mbirtorch MACE4D port, Stage 3: the shared MACE module)
Implemented from `stage3_prompt.md`: new `mbirtorch/mace.py` (temporal_filter_matrix + apply_temporal_filter,
resolve_device_pool, Task protocol, MACE class with the folding update / one worker thread per pool device /
shared queue / fold_after_all / state_dict-load_state_dict / context manager, `mace` wrapper, ForwardProxAgent
with device + partition_advance + use_warm_start, QGGMRFDenoiserAgent, HyperplaneAgent with per-worker stack
denoisers). Lazy exports added in `__init__.py` (module `mace` + 7 names; the wrapper stays `mbirtorch.mace.mace`
because the module takes the package attribute). `experiments/drunet/mace.py` and `agents.py` now re-export
from the package (DRUNetAgent stays there, its __call__ gained `iteration=0`). 29 tests in `tests/test_mace.py`
pass on cpu+mps (folding vs plain formulas 6e-7 on W; checkpoint round trip exact; two workers verified);
`run_qggmrf_gate.py` passes from the package at 0.00647 (unchanged value). Key finding while sizing the gate
test: a 30-iteration `recon` is 2.5% from a 100-iteration one on the 64-size problem and MACE overtakes it, so
the test uses a 100-iteration reference and starts from recon(30) -> 0.60% after 30 MACE iterations (~50 s).
Old drunet loop and new loop agree to 4 digits on the same problem. Defaults taken: denoise_stack's compiled
instance key left as is (Greg's ruling pending; the ['cpu','cpu'] tests ran without incident), one stack
denoiser per worker (keyed by thread+device), batch_size None = one task per orientation, change = inf at a
zero previous average, state_dict saves x_bar only (the accumulation buffer is zero between steps; deviation
from the plan's "two buffers", noted). Plan status row updated; nothing staged or committed.
Opus panel on Stage 3 (4 reviewers): all "merge after fixes". Five confirmed defects, all fixed the same day
with tests: run() handed out the average buffer that the next step zeroed (now copied into stable storage);
a failed step left the state corrupt (now marked inconsistent; step/state_dict raise until load_state_dict);
HyperplaneAgent warm start passed zeros on the first call with several tasks (flag set when the last task of
a call completes); the spread term allocated two region-sized temporaries under the lock (now chunked
outside it); multi-device model output crashed the agents (now refused by name). Also: denoise_stack
compile key changed to id(self) (the Stage 3 prompt default), Task exported, canonical devices, filter
refuses 1 frame, flaky two-worker denoiser test fixed. After fixes: 35 tests in test_mace.py, suite with
-n 8: 1099 passed. Synthesis `stage3_panel_review.md`, raw reports `stage3_panel_review_reports.md`, gate
log `results/stage3_qggmrf_gate_from_package.txt` (all untracked). Two decisions for Greg: auto_batch_size
in HyperplaneAgent vs explicit size in Stage 4; warn on mu/rho mismatch at resume.
Ziyun decided the first: MACE4DModel computes the batch size once per orientation from that orientation's
configured denoiser (`auto_batch_size()` on the pool's first device) and passes it to HyperplaneAgent;
the agent keeps None = one task per orientation (docstring now says so). Goes into the Stage 4 prompt.
Ziyun decided 2026-09-14: both `temporal_filter_matrix` and `apply_temporal_filter` move to mace4d.py
in Stage 4 (HyperplaneAgent keeps `filter_matrix`, applies it with a private helper); Greg to confirm.
Stage 4 prompt written 2026-09-14: `mbirtorch_plans/plans/features/mace4d/stage4_prompt.md` (untracked,
not staged). Step 0 is the filter move; steps 1-8 build MACE4DModel, the exit checks in tests/test_mace4d.py,
and the advisory m4d7 mbirjax check. Stage 4 implementation waits for Greg's review of Stages 0-3.
A review page for Greg summarizing Stages 0-3 (deliverables, test values, design choices, open decisions,
follow-ups) is at `mbirtorch_plans/plans/features/mace4d/progress.md` (untracked).
Docstrings shortened per Charlie's writing guide (mechanism removed from MACE, HyperplaneAgent,
ForwardProxAgent, temporal_filter_matrix, module docstring); 76 tests in the three affected files pass.
On Ziyun's instruction Stage 3 was committed as two commits and pushed to origin/mace_4d_dev:
42e0991 (module, tests, exports, drunet shims) and 2763640 (denoise_stack compile key by denoiser object).
Full suite before push: 1098 passed, 143 skipped, 1 failure = the geometry-viewer slider timing gate
(113 ms vs 100 ms) under the load of two concurrent runs; alone it passed at 50.6 ms; unrelated to Stage 3.
Second decision: load_state_dict warns (UserWarning) when saved mu/rho differ from the loop's and keeps
the loop's; tested. Third: keep the new trace definitions in the `mace` wrapper (spread and change
against the previous average); dated notes added to plans/nn_priors/mace_poc_findings.md and
multi_slice_fusion_findings.md saying pre-move traces are not comparable.

### 2026-09-14 (mbirtorch MACE4D port, Stage 2: frame construction and device helpers)
Implemented from `stage2_prompt.md`. `construct_time_frame_models` in `mbirtorch/utilities.py` (median
angle step, int(round()) span/stride, trailing views discarded, four ValueErrors, plus a clear refusal of
models without a 1D angle vector: MultiAxis, Translation); `gpu_devices`/`cpu_devices`/`default_devices`
beside `_resolve_device` in tomography_model.py. Tests in `tests/test_utilities.py`: 24-view case, a
parametrized pinned-literal test (240 views at 2.5 deg wrapped mod 360 AND monotonic -> same 9 frames;
36 views fpr=4 fof=1.5 -> [(0,14),(9,23),(18,32)]; 100 views fpr=5 fof=3 -> 3 frames of 60), error
paths, device helpers. Literals from the m4d5 generator run in mbirjax_ref
(`plans/experiments/features/mace4d/m4d5_time_frames_check.{py,md}`, results txt); torch reproduced all
five cases exactly. Defaults taken: no verbose suppression (mbirtorch prints nothing at construction),
helpers ignore MBIRTORCH_NUM_DEVICES, no package export. Surprises: fpr=48 on 15-deg views sits on a
0.5 rounding boundary and gives 24 one-view frames in both libraries; at default overlap a sub-view
stride is reported as a sub-view span (span check first). Plan status row updated. On Ziyun's
confirmation the three mbirtorch files were committed as 3c6236a and pushed to origin/mace_4d_dev. The
plans-repo files (m4d5 script, record, txt, plan status row, stage2_prompt.md) stay untracked for Ziyun/Greg.

### 2026-09-14 (mbirtorch MACE4D port, Stage 0 follow-up: sigma_x from whole volumes)
Greg's ruling on the 09-13 sigma_x finding: `denoise_stack` now sets its regularization parameters with a
new `QGGMRFDenoiser.auto_set_regularization_params_from_stack(stack)`: ~20 whole volumes chosen by the
`subsample_views` rule (all volumes up to 39, every P//20-th above), merged, estimator at stride one,
sigma_x floored at 1e-6 inside the method (Stage 4 applies no floor of its own). `denoise` keeps its row
subsample (golden test). 8 new tests; 41 pass in test_denoiser.py on cpu+mps; full suite passes.
m4d4 rerun with a 4th case (60 volumes of (6,16,16)): torch's own sigma_x now equals mbirjax's exactly for
P<=39 and the result difference at it fell from 4.6-7.9% to ~1e-7; for 60 volumes the 20-volume sample
gives sigma_x 0.32% low and a 2.8e-4 result difference. New outputs in `results/*_20260914.txt`; the
09-13 outputs kept. Plan v2 updated (Sections 2.1 with a dated note, 3.2, Stage 4, Section 5, status
table). Everything staged by name in both repos; nothing committed. Stage 0 still awaits review.
Later the same day, on Ziyun's instruction: committed and pushed. mbirtorch `mace_4d_dev`: 79d5321 (Stage 0)
and b80f6f5 (sigma_x follow-up), pushed to origin. mbirtorch_plans `main`: ef24e89 (Stage 0 record) and
47e39ef (follow-up record + plan), committed locally but NOT pushed: `ZiyunLiiii` has no write permission
on cabouman/mbirtorch_plans (403). Those two commits were UNDONE on Ziyun's instruction (git reset to the
base, files kept unstaged in the working tree; recoverable from the reflog), and main was fast-forwarded to
origin d23fad2. Rule from now on: Claude never commits in mbirtorch_plans; the mace4d files sit there as
one modified (plan v2) and ten untracked files for Ziyun/Greg to handle.
Opus panel (4 reviewers: correctness, design, tests, style) reviewed the pushed Stage 0. All four: "merge
after fixes"; no numerical defect. Synthesis in `mbirtorch_plans/plans/features/mace4d/stage0_panel_review.md`,
raw reports in `stage0_panel_review_reports.md` (both untracked, not staged). Three decisions for Greg:
(1) the whole-volume statistics have no point cap and peak at ~16x their input in host memory (measured
390 MB for a 24 MB stack; ~10 GB per orientation at 30 frames of 512^3; the shared estimator's np.where +
gather is the cause); (2) `maybe_compile(..., instance_key=str(device))` shares one compiled instance among
all denoisers on a device, which two workers on `['cpu','cpu']` will hit in Stages 3/4; (3) a denoiser
object cannot serve two workers (set_params on every call) -> Stage 3 needs one denoiser per worker.
Follow-up fixes: tests for sigma_noise=None and for the auto_batch_size sizing branch (reachable on CPU by
patching device_budget_bytes), stale row-subsample wording in the record's first section and compare.py:104,
stack_ell1 exact only below one chunk (docstring says "equals"), ~12 long sentences, nits.
Also wrote the Stage 2 prompt, `mbirtorch_plans/plans/features/mace4d/stage2_prompt.md` (untracked; Ziyun
stages and commits on their own decision):
frame construction (`construct_time_frame_models` in utilities.py) and the device helpers, with the m4d5
view-slice check against mbirjax. Open points it carries with defaults: drop the verbose suppression
(mbirtorch prints nothing at construction), gpu_devices ignores MBIRTORCH_NUM_DEVICES, no package export yet.

### 2026-09-13 (mbirtorch MACE4D port, Stage 0)
Implemented Stage 0 of the v2 plan on mbirtorch branch `mace_4d_dev`: `qggmrf_gradient_and_hessian_batched`,
`vcd_subset_denoiser_batched`, `QGGMRFDenoiser.auto_batch_size`, `QGGMRFDenoiser.denoise_stack`, plus
`stack_ell1` and the batch-size rule in `_memory_ledger.py`; 15 new tests in `tests/test_denoiser.py`.
Results: `denoise_stack` vs a loop of `denoise` agrees to 5.9e-8 (gate 1e-6) on cpu and mps with equal
per-volume iteration counts; whole suite 1051 passed, 143 skipped. Check against mbirjax 0.7.3
(`plans/experiments/features/mace4d/m4d4_denoise_stack_check.md`): worst 2.0e-7 against a gate of 1e-3,
partitions and iteration counts identical.
Two findings raised for Greg: (1) CPU float rounding in the elementwise qGGMRF chain differs between a 3D
and a 2D tensor when the element count is not a multiple of 8 (about 5e-8), so exact CPU equality is not
achievable; MPS is bitwise. (2) The row-subsampled `sigma_x` path the plan specifies for the hyperplane
agents gives 1.6-2.2x mbirjax's whole-stack `sigma_x` on the test ramp, moving the denoiser output by 5-8%.
The estimator itself matches mbirjax exactly on the whole stack; only the rows differ. This affects the
Stage 4 expected agreement (plan says 1e-3 to 1e-2). Interface decisions to confirm: `auto_batch_size`
returns None on cpu/mps (whole stack) and has an `init_supplied` flag.
Files staged by name in both repos; nothing committed.

### 2026-09-01
Validated the mbirjax merge on real data and real GPUs. **The merge is sound: the
reconstruction is numerically unchanged and there is no performance regression.** The one
thing still not established is voxel-level agreement with the pre-merge output.

**What passed.** mbirjax's own tests (58, on CPU); the real NSI preprocessing path at
25 frames on one H100; multi-GPU concurrency at 25 frames on four H100s (`task_log.csv`
shows 4 distinct devices with work spread 12/16/14/14 over 56 tasks, no hang); and full
resolution, 99 frames, 10 iterations.

**The performance scare was node contention, not code.** Three full-resolution runs of the
same commit gave steady-state denoise times of 421 s (`h004`), 752 s (`h013`, sharing the
node with four other jobs), and 312-329 s (`h011`, `--exclusive`) against the Aug-25
reference's 272 s. `prox` stayed flat at 194-206 s across all of them, and within the
contended run denoise swung 594-1188 s while prox held to a 2% spread — a variation no
source-level difference can produce. On the exclusive node the run finished in 1:04:37
against the reference's 1:00:34, with makespan 147-158 s against 152-160 s. Denoise is the
phase exposed to a shared node because of its memory traffic; prox stays resident on its
own GPU.

A code audit agreed independently: `qggmrf.py` and `tomography_model.py` are untouched
since v0.7.1, and comparing the two `mace4d.py` files at AST level (docstrings stripped)
found the entire denoise path and task scheduler byte-identical — 11 functions including
`_get_qggmrf_denoiser`, `_configure_denoiser`, `_batched_hyperplane_denoise`,
`_denoiser_wrapper`, `_run_denoise_task`, `_run_task_set`, `_assign_tasks`. The 13
functions that do differ differ only in accessor style (`self.x` -> `get_params('x')`),
renames, and the sinogram-at-`recon()` API split.

**Frame count differs from the reference: 99 now, 97 then.** Both from the same 2400-view
sinogram. The scanner metadata (`.nsipro`: `angleStep 2.5`, `Rotation range 6000`,
`Number of projections 2400`) gives 2.5 deg/view over 16.7 revolutions, so
`frames_per_rotation=6` + `frame_overlap_factor=2.0` is a 120 deg / 48-view frame and 99
frames. 97 frames requires 96 views/frame, i.e. an effective overlap factor of 4.0 — a
240 deg frame. **2.0 is the value consistent with the scanner geometry and with both
drivers' defaults; the reference run's 97 remains unexplained**, since its own
`run_info.txt` recorded a 120 deg span and the frame-construction arithmetic is identical
in every version of the code. Consequence: the two recons cannot be differenced, so the
NRMSE comparison against the pre-merge output was never done.

**Still open**
- Voxel-level agreement with the pre-merge recon (needs matched frame geometry).
- Which overlap factor is intended for production — 2.0 halves the temporal integration
  window relative to the Aug-25 reference. This is a modelling decision, not a bug.
- Full-resolution peak RSS is ~484 GiB against a 503 GiB limit at 56 CPUs (~4% headroom),
  measured on two completed runs. More frames or less `auto_crop` will OOM, hours in.

### 2026-09-03 (Opus panel review of the two PRs)
Three-member Opus panel reviewed mbirjax PR #228 (4DCT_for_merging -> prerelease) and
mbirjax_applications PR #49 (adding_4d_script -> prerelease). All 35 tests pass; no BLOCKERs.
Correctness reviewer: merge-ready. API reviewer: merge after fixes — wants a maintainer decision
on `set_device_pool` vs `configure_devices` naming, and explicit acknowledgment that
`save_volume_as_gif` breaks positional callers (`(vol, name, 0, 1)` now means frame_axis=0,
slice_axis=1). Tests reviewer: `_dejitter_4d_dct` has zero coverage and its imports in
test_mace4d.py are dead (lines 15, 24); constant-init and num_frames<1 error paths untested.
Other notables: dejitter with small num_frames can zero the whole spectrum silently (no guard);
MACE4DModel uses print() instead of the per-instance logger this PR adds. PR #49: merge-ready
(nits: ./logs cwd-relative, ".tgz" help text). Cross-PR check: driver runs against clean
prerelease+#228, no dependence on other local branches.

Ziyun's decisions on the panel findings (2026-09-04): no dejitter tests and no small-num_frames
guard — a better dejitter is in the works, so don't over-invest in something that may be replaced;
`set_device_pool` name stays (deliberately different from `configure_devices` to avoid conflating
task dispatch with array sharding). Do NOT re-raise these. Both remaining items done 2026-09-04: dead imports removed from
tests/test_mace4d.py (commit a2d9488, 17 tests pass, pushed), and the PR #228 description's
save_volume_as_gif bullet expanded (via Chrome) to spell out the positional-arg break, the
vmin/vmax default change, and the 3D layout change. PR #228 has cabouman and gbuzzard as
requested reviewers; panel follow-ups are complete.
### 2026-09-02 (dejitter output silenced)
`MACE4DModel._dejitter` passed `verbose` to `_dejitter_4d_dct`, not `dejitter_verbose`.
`dejitter_verbose` was declared in the param list and defaulted to 0 but never read -- dead since
the merge. Since `_dejitter` runs once on the prox stack plus once per prior orientation every
iteration, a driver running at the normal `verbose=1` reprinted the same mode list four times per
iteration, burying the iteration progress. Now keyed to `dejitter_verbose`, so the default is
silent and the detail is still reachable with `set_params(dejitter_verbose=1)`.
Measured on a 2-iteration toy recon: 16 dejitter lines out of 53 total before, 0 out of 13 after.

### 2026-09-02 (nt -> num_frames)
Renamed the `MACE4DModel.nt` attribute to `num_frames` (Ziyun: "i dont like the name nt").
It now shares a name with the constructor argument, which reads as request vs. result: the
argument asks for at most N frames (or None for all), the attribute reports how many there are.
The docstring says so explicitly so the two are not conflated.
Also renamed the `(nt, nx, ny, nz)` shape notation in mace4d.py docstrings/comments, since `nt`
would otherwise have no referent, and dropped the now-redundant parenthetical from the
`run_info.txt` key `time frames (nt)` -> `time frames`.
NOT renamed: `save_volume_as_gif` still documents `(num_times, nx, ny, nz)`, its own convention.
Call sites updated: `tests/test_mace4d.py` (2), `mbirjax_applications/nsi_4d/Lilly_recon_4d.py`
(3), `4DCT/recon_4d.py` (2), `4DCT/README.md` shape line.
Verified: 27 replacements in mace4d.py, no bare `nt` left in any touched file,
`pytest tests/test_mace4d.py tests/test_utilities.py` = 31 pass, and the Lilly driver runs end to
end against the stub, writing the recon and all three plane GIFs.

### 2026-09-02 (Sphinx docs for MACE4DModel)
Added `docs/source/usr_mace4d.rst` and registered it, following the brief half of
`4DCT/plans/mbirjax_docs_plan.md` (Ziyun asked for brief and compact, so the demo script,
`usr_parameters.rst` section, `usr_multi_gpu.rst` subsection, index feature bullet and release
notes from that plan are NOT done). Modeled on `usr_denoising.rst`: prose only where autodoc
cannot generate it, then autoclass/automethod.

The prose covers the three things no docstring says: the frame decomposition and that `nt`
follows from scan length rather than being set; the agent structure (one prox_map per frame plus
three batched qGGMRF denoisers on the XY-t/YZ-t/XZ-t hyperplanes) and the DCT-I dejitter; and a
note that `weights=None` means unit weights while `transmission_root` is the validated choice,
which is the trap a reader would otherwise hit.

Also fixed the stale `save_volume_as_gif` sentence in `usr_utilities.rst`, which still described
the pre-redesign fixed-axis behavior. `construct_time_frames` / `construct_time_frame_models` are
documented on the 4D page only, not also under Utilities, to avoid duplicate autodoc targets.

**Not verified by a Sphinx build**: no environment on this Mac has sphinx plus the mbirjax docs
extras, and installing them was not mine to do. Checked instead by script: all 7 autodoc/role
targets import and resolve, no broken `:ref:` anywhere in `docs/source`, both cite keys exist in
`refs.bib`, page in the toctree and bullet list exactly once. Still open: whether the build emits
an unresolved-reference warning for `MACE4DParamNames` (plan section 1). It should not, since
`autoclass` without `:members:` never renders the `get_params` overload, but only a build proves
it. To check: `pip install -e ".[docs]"` then `cd docs && make clean html`.

### 2026-09-02 (gif writer redesign)
Redesigned `save_volume_as_gif` in `mbirjax/utilities.py` to take `frame_axis` (3D and 4D) plus
`slice_axis` / `slice_index` (4D only), reversing part of the same-day cut to dispatch-on-ndim.
The cut's premise was that a caller could index and transpose before calling; that fails for 4D
because the frame titles are generated inside the function and cannot be recovered by
pre-transposing. `titles` and `cmap` stayed out: expose what to show, not how to style it.

**Design points**
- Reduction is `volume[..., slice_index, ...]` then `np.moveaxis(frame_axis -> 0)`. Both are
  views, so the ~19 GB Lilly 4D recon is never copied. No transpose of the displayed pair.
- Dropping one axis and moving another to the front leaves the surviving two in ascending order
  automatically, so the `slice_viewer` layout rule holds for free in all 12 axis combinations.
- `frame_axis` is given in the ORIGINAL numbering, so it must shift down by one when it sits
  above `slice_axis`. That renumbering is the only real trap; it lives in one expression.
- `frame_axis` cannot default to a literal 0: `slice_axis=0` (fix time, walk the volume of one
  time frame, the x-y-z case) would collide. It defaults to 0, or 1 when axis 0 is held fixed.
  Ziyun tried the literal 0 and it made the x-y-z case raise; restored.
- No range/type checking helper: numpy already raises for an out-of-range axis or index, so those
  checks were redundant (Ziyun: "too safe"). The one thing worth keeping is wrapping an in-range
  NEGATIVE axis, since the equality check, the renumbering and the title lookup all assume a
  non-negative number. Without it `slice_axis=-1` silently looped y while the title said t.
  Wrap by adding ndim, never a modulo, so an out-of-range axis stays out of range for numpy.
- The frame writer is nested inside `save_volume_as_gif`; it closes over nothing, so this is
  organizational only.
- `slice_axis` defaults to 1, which is what keeps the two existing 4D callers byte-identical.
- 3D with `slice_axis` raises; it would leave a single image, not a movie.

**Behavior change**: 3D output now carries a frame title (e.g. `x = 12`) where it had none, since
a selectable frame axis makes an untitled movie ambiguous. 4D titles are unchanged.

**Verification** (no tests added -- commit `b9db9c8` had removed the four GIF tests, so the
prerelease branch has none, and Ziyun's rule is not to add retroactive coverage): sha256 equality
against the pre-change writer for the 4D default in both the pinned and auto vmin/vmax paths; all
12 axis combinations give the right frame count; default resolution for `slice_axis=0`; negative
axes; view-not-copy assertion; six error paths. `pytest tests/test_utilities.py tests/test_mace4d.py`
= 31 pass.

### 2026-09-02 (device pool rename)
Renamed `MACE4DModel.configure_devices` -> `set_device_pool` in mbirjax (`4DCT_for_merging`).
Ziyun's reasoning: `MACE4DModel` is a `ParameterHandler`, not a `TomographyModel`, so the shared
name was a coincidence with no base-class contract, and the two mechanisms differ (sharding one
array vs. dispatching whole tasks to a pool of devices, one worker thread each). "Pool" over
"list" because the method describes the role, not the container, and callers pass ints or
platform strings more often than lists. The argument forms are unchanged and the docstring says
so. The per-frame `ConeBeamModel` / `QGGMRFDenoiser` pinning calls keep `configure_devices`
(those are real `TomographyModel` methods). Updated: `tests/test_mace4d.py`,
`mbirjax_applications/nsi_4d/Lilly_recon_4d.py`, `4DCT/recon_4d.py`, `4DCT/README.md`,
`4DCT/plans/mbirjax_docs_plan.md`. Left as historical record: `4DCT/plans/mbirjax_merge_plan.md`,
dead `4DCT/mace4d.py`. `pytest tests/test_mace4d.py`: 17 pass.

### 2026-09-02 (later)
Renamed `mbirjax_applications/nsi_4d/Lilly_recon.py` -> `Lilly_recon_4d.py` (commit 22f0f89) and
aligned its outputs with the 3D `nsi/Lilly_recon.py` so Lilly finds the 4D recons the same way:
- `--output_path` defaults to `./output/lilly`; logs go to `./logs/<stem>/` (run_info, timing, task csv).
- One stem names everything: `recon_4d_<dataset_tag>_voxel_pitch_<um>um_frames_<nt>` (Ziyun chose
  to always append the frame count rather than only on truncation). Recon `<stem>.npy`,
  GIF `<stem>.gif`, init cache `output/lilly/init/<stem>/init_recon.npy`. Wall time dropped from the
  filename (still in run_info.txt).
- Init cache keyed by stem fixes a latent hazard: `_load_cached_init` checks shape only, so two
  datasets with the same geometry shared one `output/init/init_recon.npy`.
- `Lilly_recon_4d.py` now writes ALL THREE spatial planes as GIFs by default, each playing over
  time. Rationale: the recon takes hours, the GIFs take seconds, and picking a single plane up
  front means paying for another full run to see a different one. `--gif_slice_axis` (0=t, 1=x,
  2=y, 3=z) narrows it to one and can fix time instead, which walks one frame's volume;
  `--gif_slice_index` (default middle) needs that flag and argparse-errors without it.
  The fixed axis and index go in the GIF name (`<stem>_x130.gif`), so runs differing only in the
  plane shown do not overwrite each other. The index is resolved in the driver rather than left
  to the library default, because the name needs it. Both flags are hidden from the shell script
  and listed in its Advanced comment.
- Shell script: tee log moved to `~/mbirjax_notes/Lilly_4d_ds1_run.log`; `--output_path` hidden (still a Python flag, listed in the Advanced comment); the `cd "$(dirname ...)"` line removed, so like the 3D scripts it runs from the script's directory and writes `./output/lilly` and `./logs` there.
- Recon stays `.npy`: `mj.export_recon_hdf5` is 3D-only (unpacks 3 dims, fixed (2,1,0) transpose).
  Extending it to 4D is a possible follow-up if Lilly wants `.h5` parity.
- Not touched: `4DCT/recon_4d.py` and `4DCT/plans/lilly_interface.md` still describe the old
  `output/recon_4d_<time>h.npy` layout; `nsi_4d/simplify_cli_plan.md` lines 1, 19, 157 still say
  `Lilly_recon.py`. Verified with a stubbed end-to-end run (three argv cases), not on real data.

### 2026-09-02
Merged the two GIF writers in `mbirjax/utilities.py` into one.  `save_4d_volume_as_gif` is gone;
`save_volume_as_gif(volume, filename, vmin=None, vmax=None, fps=5)` dispatches on `ndim` and
takes no axis arguments: a 3D volume steps over axis 0, and a 4D volume plays over time at the
middle slice of axis 1, titled with the slice and time index.

**Why the 2026-08-31 split was wrong.**  That decision held that a 3D and a 4D writer cannot
share a function because axis 0 means different things in each.  The real conflict was narrower.
For the same physical plane, `save_4d_volume_as_gif` and `slice_viewer` both display the two
surviving axes in ascending order (lower axis vertical); only `save_volume_as_gif` transposed
them.  `slice_viewer`'s `_get_perm_from_slice_ind` is `list({0,1,2} - {s}) + [s]`, which is that
same ascending rule.  So the outlier was the older 3D writer, not the 4D semantics.  Once 3D
adopts the ascending order the two cases share one display path, and the split has no reason to
exist.

Merging was cheap only because `save_4d_volume_as_gif` had never reached `main` -- it existed
only on `4DCT_for_merging`, with callers we own.  After that branch lands it would have been a
public name.  `save_volume_as_gif` has been public since v0.6.5 but had no callers anywhere in
mbirjax (either branch), its docs, mbirjax_applications, or 4DCT.

**Keep the interface small.**  The first version exposed `frame_axis`, `slice_axis`,
`slice_index`, `titles` and `cmap`, which was more surface than the two call sites need.  Cut
back to dispatch-on-`ndim`; anyone wanting a different slice or axis order transposes or indexes
the array before calling.

**Behavior changes**
- 3D output is transposed relative to before (now ascending, matching `slice_viewer`).
- `vmin`/`vmax` default to the range of the frames actually shown, not a fixed (0, 1), which was
  a poor window for attenuation data around 0.01-0.1.  Computed once over the whole stack, so
  intensity changes along the movie stay visible, and a hot voxel outside the displayed slice
  cannot darken it.  Guarded: NaNs ignored, no finite values falls back to (0, 1), and a
  zero-width range widens as `slice_viewer` does.
- 4D output is byte-identical to the old writer -- verified by sha256 against the pre-merge
  function reconstituted from git, with `vmin`/`vmax` pinned.

**Fixed in passing**
- Dropped the `try/except ImportError` around `imageio`.  It is a declared dependency as of
  `f6262ca`, and the guard is what turned a missing install into a run that finished normally
  and silently wrote no GIF.
- `mimsave` now gets `duration=1000/fps`; `fps=` is deprecated in imageio 2.28+ (confirmed on
  2.37.4).  It still produced correct 200 ms frames, so this was a warning, not a live bug.
- One figure reused across frames instead of one per frame: 6.2 -> 4.1 ms/frame measured, and it
  guarantees every frame is the same size, which a GIF requires.  The RGBA buffer is reused on
  each draw, so frames must be copied out, not viewed.

**Callers updated**: `mbirjax_applications/nsi_4d/Lilly_recon.py:174` and `4DCT/recon_4d.py:186`
drop `slice_axis=1`, which is now automatic; the `hasattr` check in
`4DCT/plans/cluster_test_prompt.md`; the Step 4 note in `4DCT/plans/mbirjax_merge_plan.md`.
`save_volume_as_gif` added to `docs/source/usr_utilities.rst`, where neither writer had appeared.

**Tests**: `TestSave4DVolumeAsGif` -> `TestSaveVolumeAsGif`, held at the same four tests, each a
successor to one that existed or a pin on behavior changed here: both shapes write a file and the
3D layout is ascending, not transposed; a 4D volume reads only the middle x slice (changing a
hidden slice leaves the GIF identical, changing the shown one does not); the data-range defaults
including a constant volume; bad arguments raise.  No retroactive coverage was added for the
previously untested 3D writer, per Ziyun's rule that an untested function was a deliberate
developer choice -- noting against it that `f6262ca` records that same gap as why the 3D writer's
silent no-op went unnoticed.  Verification was `pytest tests/test_utilities.py` (25 pass) plus the
sha256 comparison against the pre-merge writer, not a full-suite run.

### 2026-08-31
Merged the 4D MACE code into **mbirjax**, following `4DCT/plans/mbirjax_merge_plan.md`.
mbirjax branch `4DCT_for_merging` (6 commits, `ba42ee6`..`a9e13e8`); 4DCT branch
`refactor_for_mbirjax` (7 commits, `1f07db6`..`d76fd42`).

**What moved**
- `mbirjax/mace4d.py`: `MACE4DModel(ParameterHandler)`. Operator in the constructor
  (`ct_model` + `frames_per_rotation`, `frame_overlap_factor`, `num_frames`), data at
  `recon(sinogram, weights=None, init_recon=None, max_iterations=10,
  stop_threshold_change_pct=0.2, init_dir=None, log_dir=None)` -> `(recon, recon_dict)`.
  `configure_devices()` replaces the old `devices=` argument to `recon`.
- `mbirjax/utilities.py`: `construct_time_frame_models(model, ...)` (model-only primitive,
  returns models + view slices) and `construct_time_frames(sinogram, model, ...)` (wrapper
  that also slices the sinogram, as NumPy views).
- `mbirjax/utilities.py`: new `save_4d_volume_as_gif(volume, filename, slice_axis=1,
  slice_index=None, ...)`. Axis 0 is time; `slice_axis` picks the fixed spatial plane.
  `save_volume_as_gif` is left **unchanged** — its axis 0 is spatial and shown transposed,
  so folding the 4D behavior into it would have misled existing 3D callers. This reversed
  Step 4 of the merge plan.
- `mbirjax/parameter_handler.py`: model loggers are now per instance, not per class. Fixes a
  real race — concurrent models rebuilt each other's handlers, and one thread could close a
  log file another was writing to. Replaces the old `_silence_model_logging` hack.

**Interface changes that break old commands**
- `--max_mace_itr` -> `--max_iterations`; new `--stop_threshold_change_pct` (default 0.2, so
  a run can now stop before 10 iterations — pass 0 to force all of them).
- `weight_type` is gone from the model: `weights=None` means unit weights, as in
  `TomographyModel.recon`. The driver applies `transmission_root` itself via the new
  `--weight_type` flag, so defaults reproduce the old behavior.
- Init cache renamed `init_image.npy` -> `init_recon.npy`. An old cache is not found and is
  recomputed (15-20 min) unless renamed.

**Defects found by the port**
- A constant `init_recon` (e.g. all zeros) gave a zero noise estimate that divided through to
  the qGGMRF forward-model constant — surfaced as `ZeroDivisionError` three calls deep.
  `recon` now checks and names the cause.
- The pre-merge prior-weight test compared floats exactly; `[0.1, 0.2, 0.3]` normalizes to
  `0.3999999999999999`.
- `num_frames=0` emptied the frame list and failed later on `model_list[0]`. Rejected at
  construction now.

**Verification**
- 44 new CPU tests; 58 pass across `test_mace4d.py` (29), `test_utilities.py` (25, 11 new),
  `test_logging.py` (4).
- Threaded multi-device path runs on 2 virtual CPU devices, asserting both devices ran tasks.
- `recon_4d.py`'s `main()` runs end to end against a stubbed NSI preprocessor.
- Full mbirjax suite: 394 pass, 4 fail. The 4 failures (`test_qggmrf` alpha_derivative /
  loss_and_gradient, `test_pallas_kernels` cone_fwd_matches_xla x2) reproduce identically at
  base commit `b74ffc8` — pre-existing, not from this work.

**Still unverified** — see `4DCT/plans/cluster_test_prompt.md` for the staged cluster plan
- Multi-GPU concurrency: only 2 virtual CPU devices tested, and the deadlock that the device
  pinning prevents cannot occur on CPU.
- Agreement with a pre-merge full-resolution reference recon.
- Whether the new default `stop_threshold_change_pct=0.2` ends a production run early.

**Docs**
- `4DCT/plans/lilly_interface.md` updated to the merged interface (it still described
  `--max_mace_itr`, `init_image.npy`, and a weighting fixed inside the model).
- Sphinx docs plan written to `4DCT/plans/mbirjax_docs_plan.md`; **not yet implemented**.
- `4DCT/mace4d.py` and `4DCT/tests/` are now dead code, kept and labeled in the README;
  deletion is an open decision.

### 2026-08-27 to 2026-08-31
- Built and validated the MAR + multi-slice fusion pipeline (new sub-project) on `Autoinjector_HighRes_Horizontal` and `Connected_Autoinjector_Vertical`. Full log, gotchas, and open questions in `mar_fusion/{progress,rules,goal}.md`.

### 2026-08-17
- Added `compute_bin_params(data_path, angle_span_per_recon, angle_overlapping)` to `utils.py`
  - Finds the `.nsipro` file via glob, parses `<angleStep>` from `<Object Radiograph>` section (same approach as mbirjax NSI preprocess)
  - Returns `views_per_bin = round(span/step)`, `stride = round((span-overlap)/step)`
  - Replaces hardcoded `views_per_bin=48, stride=24` in both `Lilly_recon.py` and `dev_recon.py`
  - Validated: 120° span, 60° overlap, 2.5°/view → views_per_bin=48, stride=24 ✓

### 2026-08-07
- 4D MACE script shared; DCT-I dejittering (period=6, harmonics) applied in forward + prior agents
- Issue identified: direct dejitter may violate AX = y → null-space projection idea: x + (I - A⁺A)(Px - x)
- Single-view project scoped: plume in pork belly, fixed-angle + steady-state CBCT reference
- Created Claude_scripts/4Drecon tracking folder; Lilly proposal draft started in Overleaf
