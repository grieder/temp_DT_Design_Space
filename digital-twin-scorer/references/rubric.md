# Digital Twin Design Rubric (v0.10)

Source: Grieder et al., "What Makes a Digital Twin?", Appendix A. Six axes; rules R1–R10.

## Background: the four criteria of a digital twin
1. A specific, live physical counterpart being monitored, not a general class of systems.
2. Automated data flow in both directions, physical to virtual and virtual to physical.
3. Continuous updating as the physical system evolves.
4. Genuine predictive capability that informs a real decision.

Axis 1 is the graded form of these criteria. Its scores 0, 1, and 2 correspond to Kritzinger's Digital Model, Digital Shadow, and Digital Twin, and a score of 2 corresponds to meeting the four criteria. Whether the forward model is physically grounded is read from Axis 2. Automation of data flow (Axis 1) and autonomy of decisions (Axis 6) are scored separately.

The axes are diagnostic dimensions and not components of a weighted quality score: they are not summed or ranked, and a low score on one axis marks a different design choice and not a deficiency.

## Scores and basis codes
- Scores are given to one decimal place. The levels below are reference points; a system between two of them receives an intermediate value.
- Every score carries a basis:
  - **E (explicit):** the source states the evidence.
  - **I (inferred):** follows from the technique or system type.
  - **T (theoretical):** Axis 3 only, when no physical counterpart was run; reflects the estimated cost of the corresponding experiment.
  - **U (user-provided):** the paper lacks the evidence and the user supplied it.

## Axes

### 1. Bidirectional coupling (loop closure), 0 to 2
Is a specific live physical instance in an automated two-way loop with the model?
- **0, Digital Model:** no automated flow to a specific physical instance; built and validated offline against static or historical data (precomputed library, offline design model).
- **1, Digital Shadow:** automated flow in one direction only, or the loop is closed for a non-scientific subsystem (e.g. robot motion) while the chemistry stays open.
- **2, Digital Twin:** automated bidirectional flow, in which measurements update the model and model predictions steer the next physical action, continuously, on one live instance.

### 2. Forward-model fidelity (surrogate to mirror), 0 to 2
How much physics does the forward map carry? The axis separates physically grounded models from purely descriptive ones, not first-principles models from learned ones.
- **0, Surrogate (purely descriptive):** fast data-driven or statistical approximator with no physical structure or constraint in the forward map (discrete-event simulation, pure ML or GP emulator).
- **1, Hybrid (physically grounded):** the physics enters through structure, constraints, or reduced models, such as a reduced-physics or coarse-grained model with learned components, a physics-informed or physically constrained data-driven model, or a physics engine with approximate kinetics.
- **2, Faithful mirror:** first-principles or ab initio forward calculation (DFT, resolved electrochemical–thermal PDEs, mechanistic CRN) meant to reproduce the physics and not just the observable.

### 3. Cost Side (Is Digital or Physical side more costly), −2 to +2 (diverging)
Is the digital or the physical side the costly one, per iteration (or per use, R7), once the twin exists?
- **−2:** digital side dominates; each evaluation is an expensive simulation, and the physical measurement is cheap or absent.
- **−1:** digital-leaning.
- **0:** both comparable and non-trivial.
- **+1:** physical-leaning.
- **+2:** physical side dominates (scarce beamtime, robotic synthesis, real QPU time); model evaluation is cheap by comparison.

Score by reported wall-clock time or cost per iteration. Only the running cost is scored; one-time costs of building the twin (simulation libraries, model training, calibration data) are not.

### 4. Model dimensionality, log₁₀ N (0 to 9)
N is the number of parameters in the twin's forward and inverse models (R1) fitted or fine-tuned to the system's own data (R8). Because log₁₀ is undefined at N = 0, a twin with no parameters fitted to its own data (a purely first-principles model, or one that reuses pretrained weights unchanged) is assigned the score 0, as is a twin with N = 1. Pretrained weights, parameters fitted to literature or community data, hand-set constants, and first-principles quantities are excluded.
- **0–1:** N ≤ 10 (rate constants, bond energies); identifiable from one campaign.
- **1–3:** 10 < N ≤ 10³ (physics model with calibrated parameters, small neural terms).
- **3–6:** 10³ < N ≤ 10⁶ (neural surrogates, deep-kernel feature extractors trained on own data).
- **> 6:** N > 10⁶ (large networks fine-tuned on own data; not identifiable from a single campaign).

Count parameters from the architecture when the paper or its code gives one, and show the arithmetic in the rationale.

### 5. VVUQ maturity, 0 to 4 (ladder)
How strong is the evidence that the model's predictions can be trusted? Levels climb from no comparison with data to a documented credibility assessment.
- **0, None:** no comparison with independent data; no uncertainty quantified.
- **1, Point agreement:** outputs compared with data (overlays, parity, success rates, benchmark values), with no held-out split and no UQ.
- **2, Validation or UQ:** either validation against data not used to build or fit the model, or quantified predictive uncertainty (GP posterior, ensemble variance, functional bracketing).
- **3, Validation and UQ:** both, with uncertainty propagated from inputs or measurements to predictions, or checked against data (calibration or coverage tests).
- **4, Credibility:** a structured credibility assessment for a stated context of use (e.g. ASME V&V 40), or an error budget covering measurement, data, modeling, and interpretation errors.

### 6. Autonomy, 0 to 2
How much of the decide–act–update cycle runs without a person? This is scored separately from automation of data flow (Axis 1).
- **0, Human-in-loop:** a human picks the next step and interprets results.
- **1, Semi-autonomous:** the system decides some steps (e.g. acquisition picks the next sample) with human oversight.
- **2, Autonomous or agentic:** runs the decide–act–update cycle over many iterations with essentially no human intervention.

## Decision rules
- **R1, Model scope (Axis 4):** only the twin's forward and inverse models are counted. Planner, perception, and analysis models (LLM agents, pose-estimation networks, diffraction-classification networks) are noted separately and excluded.
- **R2, Human-mediated steps (Axis 1):** if a person must transfer data or proposals between the virtual and physical sides on the timescale of the decisions being made, coupling is capped at 1.5. Human oversight without a transfer step is scored on Axis 6.
- **R3, No single physical instance (Axis 1):** an automated two-way loop whose counterpart is a sequence of new samples or an infrastructure, rather than one monitored instance, is capped at 1.5 (criterion 1).
- **R4, Demonstrated, not designed:** score systems as they ran in the source publication. Capabilities that are described, planned, or demonstrated only against a simulated or emulated physical side are noted but not scored. Against a simulated physical side, score Axis 1 as if no live counterpart exists, plus up to 1.0 for a closed two-way architecture.
- **R5, No virtual model:** systems whose decisions come from heuristics, rule sets, or planners, with no predictive model of the physical system, score 0 on Axes 1, 2, and 4 and are identified as autonomous laboratories rather than digital twins.
- **R6, In-silico autonomy (Axis 6):** autonomy is capped at 1.0 when the decide–act–update cycle never acts on physical hardware.
- **R7, Offline twins (Axis 3):** for twins with no running loop, the cost side compares the cost per use of the twin (a lookup or prediction) with the physical measurement it informs or replaces.
- **R8, Own data (Axis 4):** own data are data from the twin's physical counterpart or campaign, including the same group's archival data on the same system. Literature, community databases, pretraining sets, and synthetic or emulated data are excluded.
- **R9, Structure search (Axis 4):** if an inverse solver demonstrably searches over model structures using own data, add log₁₀ of the number of candidate structures to the score, and report both terms.
- **R10, Uncertainty of inferred scores:** inferred and theoretical scores carry ±0.3 on linear axes and ±0.5 on Axis 4, and are not used as the sole anchor for a decimal comparison.

## Classes
The manuscript's Table 3 also gives each anchor a class, read from Axis 1 together with rules R2–R4 and the system type.
- **Demonstrated twin:** coupling above 1.5, an automated two-way loop on one live instance.
- **Shadow:** a two-way architecture but, as demonstrated, one-way or simulated data flow (R4).
- **Partial:** the loop is closed for one subsystem, or over a sequence of samples and not one monitored instance (R2, R3).
- **Offline:** no automated flow to a physical counterpart.
- **Infrastructure:** simulates the setting around many twins, such as a quantum cloud, and not a single twin.

## Rules with no worked example among the anchors
R6 and R9 are applied from the rule text alone. When either one determines a score, say so in the rationale.
