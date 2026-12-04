# Math IA topic ideas

IB Mathematics AA and AI mathematical exploration for the first-2021 course through the November 2028 assessment. Choose a route you can explain at your own SL or HL level.

**Assessment edition**  Math AA and AI (2021 courses)  
**Reviewed by EduNinja**  2026-12-04

[Writing template](../../templates/math/README.md) · [Topic data](topics.json) · [All topic boards](../README.md) · [EduNinja IA Planner](https://eduninja.net/ib/ia-planner)

## Before choosing

- Choose a concrete aim and make at least one meaningful mathematical decision, such as choosing a model, deriving a relationship or comparing competing methods.
- Fit mathematical techniques to your level. Explain assumptions and interpretation, and test with an independent measurement, held-out observations, sensitivity analysis or a contrasting model where useful.
- Where only AA or AI is listed, the label describes the suggested approach. Confirm methods and scope with your teacher. This board does not cover the first-2029 assessment framework.

## Editor’s picks

- [Container volume from a photo](#container-volume-from-a-photo)
- [Shortest routes on campus](#shortest-routes-on-campus)
- [Day length across latitudes](#day-length-across-latitudes)
- [Detecting imbalance in a spinner](#detecting-imbalance-in-a-spinner)
- [Designing a smooth accessible turn](#designing-a-smooth-accessible-turn)
- [A recurrence for repayment deadlines](#a-recurrence-for-repayment-deadlines)
- [Where should a refill point go?](#where-should-a-refill-point-go)

## Familiar starting points

<a name="container-volume-from-a-photo"></a>
### Container volume from a photo

Familiar starting points · Editor’s pick · Math AA / AI

**Question starter**  
How accurately do cylindrical and piecewise profiles estimate the capacity of one nearly rotationally symmetric bottle?

- **What you need**  Phone, ruler and measuring jug
- **Evidence or research instrument**  Photograph a perpendicular side profile with a scale and compare with independently measured water capacity.
- **Analysis to plan**  Compute frustum and integration-based estimates, then test sensitivity to small changes in traced radii.
- **Before committing**  Choose a clear container with a measurable inside profile and check perspective distortion.
- **Ways to make it your own**
  - Compare the same modelling choices for the volume of two differently shaped vases.
- **Useful references**  [Math AA student’s account of modelling two racket shapes](<https://www.reddit.com/r/IBO/comments/1qcnnq8/im_so_lost_in_maths_i_dont_even_know_how_to_start/>)

<a name="a-basketball-shot-s-safe-release-window"></a>
### A basketball shot’s safe release window

Familiar starting points · Math AA / AI

**Question starter**  
How does the range of successful release angles for a fixed shooting spot change with release height?

- **What you need**  Measuring tape and phone video
- **Evidence or research instrument**  Obtain hoop distance, release height and a small set of trajectory observations from a consenting player or yourself.
- **Analysis to plan**  Use a quadratic model to derive the angle-speed relationship and analyse the geometric clearance at the hoop.
- **Before committing**  Treat a shot as an interval of acceptable trajectories. Check whether image scale and camera angle recover plausible flight coordinates.

<a name="a-cooling-model-for-a-travel-mug"></a>
### A cooling model for a travel mug

Familiar starting points · Math AA / AI

**Question starter**  
Which of two simple cooling models better predicts when a mug first reaches a chosen drinking temperature?

- **What you need**  Thermometer and a supervised hot-water setup
- **Evidence or research instrument**  Time-stamped water temperatures in one mug and ambient room-temperature readings.
- **Analysis to plan**  Estimate Newton-model parameters, compare residuals with a piecewise alternative, and predict the threshold time on a separate trial.
- **Before committing**  Avoid comparing different ambient conditions or reading while the probe has not equilibrated.

<a name="shortest-routes-on-campus"></a>
### Shortest routes on campus

Familiar starting points · Editor’s pick · Math AA / AI

**Question starter**  
How much extra walking does a step-free route add between one entrance and several teaching rooms?

- **What you need**  Public maps or a campus map
- **Evidence or research instrument**  Measure route segments, stairs and ramps in a small network with labelled nodes.
- **Analysis to plan**  Run a shortest-path method on unrestricted and step-free graphs, then vary the access or delay assumptions.
- **Before committing**  Ask permission for any internal map and check route closure and ramp status by observation.

<a name="packaging-that-fits-a-fixed-quantity"></a>
### Packaging that fits a fixed quantity

Familiar starting points · Math AA / AI

**Question starter**  
How much sheet area could a one-piece carton save for a fixed internal volume under a maximum shelf height?

- **What you need**  Cardboard and ruler
- **Evidence or research instrument**  Measure dimensions and glue margins on one selected carton and set a fixed target volume.
- **Analysis to plan**  Derive the constrained surface-area function and compare its minimum with the best feasible discrete dimensions.
- **Before committing**  Include flap and seam allowances or label the calculation as a simplified surface-area model.
- **Useful references**  [Math AA student discussion of exploration scope](<https://www.reddit.com/r/IBO/comments/1d51lnr/what_are_your_topics_of_exploration_for_maths_aa/>)

<a name="day-length-across-latitudes"></a>
### Day length across latitudes

Familiar starting points · Editor’s pick · Math AA / AI

**Question starter**  
How do single-sinusoid models of daylight duration differ for two cities with different latitudes?

- **What you need**  Spreadsheet and public day-length data
- **Evidence or research instrument**  Record computed daylight duration at regular dates, with a common sunrise convention and no clock-time conversion.
- **Analysis to plan**  Fit and interpret amplitude and phase, then compare seasonal residual patterns between latitudes.
- **Before committing**  Avoid places with polar day unless the model explicitly accounts for it.

<a name="bike-gearing-on-a-regular-climb"></a>
### Bike gearing on a regular climb

Familiar starting points · Math AA / AI

**Question starter**  
Which available gear keeps cadence nearest a chosen range at measured speeds on one climb?

- **What you need**  Bicycle data or a safe stationary setup
- **Evidence or research instrument**  Record tooth counts, measured wheel circumference and several representative speeds.
- **Analysis to plan**  Derive gear-to-speed relationships, find cadence intervals and assess the overlap between adjacent gears.
- **Before committing**  Use stationary measurements or an existing recording. Resist estimating effort directly from gear ratio.

<a name="when-an-exponential-forecast-breaks"></a>
### When an exponential forecast breaks

Familiar starting points · Math AA / AI

**Question starter**  
How much does a price index forecast change when a recent break is modelled separately?

- **What you need**  Public statistical series
- **Evidence or research instrument**  Download one official monthly index with consistent definition and identify one justified candidate break.
- **Analysis to plan**  Compare a simple exponential with a piecewise model on withheld periods and inspect residual bias.
- **Before committing**  Choose the break from contextual evidence or training data, then keep test months separate.
- **Useful references**  [Student exploration of word frequency (classroom-hosted PDF)](<https://mrurbanc.weebly.com/uploads/4/4/2/6/44267585/ia_example_01_2018.pdf>)

<a name="optimising-a-photograph-s-crop"></a>
### Optimising a photograph’s crop

Familiar starting points · Math AA / AI

**Question starter**  
What crop dimensions minimise foreground loss while delivering a fixed aspect ratio and required margin?

- **What you need**  Own photograph and coordinates
- **Evidence or research instrument**  Digitise the boundaries of one subject and two protected areas inside an original photograph.
- **Analysis to plan**  Write crop constraints as inequalities and compare feasible crops using area or weighted lost area.
- **Before committing**  Choose a scene with enough geometry for real trade-offs and state what each weight represents.

<a name="where-should-a-refill-point-go"></a>
### Where should a refill point go?

Familiar starting points · Editor’s pick · Math AI

**Question starter**  
Which candidate refill-point location reduces weighted walking distances to classrooms the most?

- **What you need**  Site map and anonymous room counts
- **Evidence or research instrument**  Digitise occupied room entrances, existing points and feasible additions.
- **Analysis to plan**  Compare straight-line Voronoi allocation with route-distance assignment and assess demand-weighted distance.
- **Before committing**  Use pedestrian network paths where barriers matter and avoid using identifiable student schedules.
- **Useful references**  [IB Mathematics AI guide (2021 course)](<https://ibo.org/globalassets/new-structure/university-admission/pdfs/dp-mathematics-applications-and-interpretation-guide-en.pdf#page=88>)

<a name="a-serve-strategy-under-uncertain-success"></a>
### A serve strategy under uncertain success

Familiar starting points · Math AI

**Question starter**  
For a fixed rule and observed success rates, when does an aggressive second serve improve expected point wins?

- **What you need**  Anonymised public match or self-collected practice data
- **Evidence or research instrument**  Collect enough comparable serve attempts to estimate success and outcome probabilities.
- **Analysis to plan**  Use a conditional probability tree and sensitivity plot to find a break-even success rate.
- **Before committing**  Match serving conditions and report how uncertain estimates shift the conclusion.

## Less obvious starting points

<a name="a-faster-school-junction-traffic-release"></a>
### A faster school-junction traffic release

Less obvious starting points · Math AA / AI

**Question starter**  
Which of two simple arrival-and-service models best predicts queue length at one school entrance?

- **What you need**  Safe observation point and stopwatch
- **Evidence or research instrument**  Time anonymous arrivals and service completions for several separate observation windows.
- **Analysis to plan**  Derive a cumulative-arrival model and compare its queue estimates with observed queue lengths under a small service change.
- **Before committing**  Record from a safe location, avoid identifiable footage, and show whether arrivals arrive in groups.

<a name="tide-predictions-at-one-harbour"></a>
### Tide predictions at one harbour

Less obvious starting points · Math AA / AI

**Question starter**  
How much does a second periodic term improve short-horizon water-level predictions at one station?

- **What you need**  NOAA records and spreadsheet
- **Evidence or research instrument**  Download observed hourly water levels for one window to fit and a separate window to test.
- **Analysis to plan**  Compare one- and two-term trigonometric models and inspect test errors around high and low water.
- **Before committing**  Keep timestamp and datum consistent and flag extreme weather rather than forcing a periodic fit.
- **Useful references**  [NOAA CO-OPS observed water levels](<https://api.tidesandcurrents.noaa.gov/api/prod/>)

<a name="detecting-imbalance-in-a-spinner"></a>
### Detecting imbalance in a spinner

Less obvious starting points · Editor’s pick · Math AA / AI

**Question starter**  
How sensitive is a trial-frequency method to systematic imbalance in a low-cost spinner under a fixed trial budget?

- **What you need**  A physical spinner, tally sheet and spreadsheet
- **Evidence or research instrument**  Collect repeated blocks of spins across nominally equal sectors and retain separate blocks for testing predictions.
- **Analysis to plan**  Compare empirical and null multinomial proportions, then simulate how different trial totals affect the ability to detect a visible bias.
- **Before committing**  Control initial position and analyse blocked counts to check whether operator effects dominate.

<a name="choosing-a-fair-event-point-system"></a>
### Choosing a fair event point system

Less obvious starting points · Math AA / AI

**Question starter**  
How sensitive is a school-tournament ranking to the weights attached to wins, draws and other measurable criteria?

- **What you need**  Published or synthetic tournament results
- **Evidence or research instrument**  Use public team-level results or clearly declared simulated outcomes for one fixed set of entrants.
- **Analysis to plan**  Map ranking changes across weight ranges and identify breakpoints at which two teams tie.
- **Before committing**  Define fairness criteria independently of who wins, and choose a data set with genuine ranking reversals.

<a name="comparing-bus-stop-spacing-rules"></a>
### Comparing bus-stop spacing rules

Less obvious starting points · Math AA / AI

**Question starter**  
How would two stop-spacing rules change the total combined walking and in-vehicle time for a fixed route?

- **What you need**  GTFS or operator timetables and a map
- **Evidence or research instrument**  Collect stop distances, segment times and defensible walking-demand assumptions for one route.
- **Analysis to plan**  Build a cost function and compare time assumptions and sensitivity for discrete stop-removal configurations.
- **Before committing**  Treat rider locations as an explicit model. If demand is available, check the fit against it.

<a name="finite-radius-viewing-of-a-mural"></a>
### Finite-radius viewing of a mural

Less obvious starting points · Math AA / AI

**Question starter**  
Where on a constrained pavement does the angular size of a mural reach its maximum?

- **What you need**  Tape measure and safe public vantage points
- **Evidence or research instrument**  Measure mural dimensions and perpendicular and lateral distances from accessible points.
- **Analysis to plan**  Derive the angle function and compare its optimum with measured or discretised sight lines.
- **Before committing**  Check whether obstructions or a heavily tilted wall invalidate the planar model.

<a name="calibrating-a-low-cost-kitchen-scale"></a>
### Calibrating a low-cost kitchen scale

Less obvious starting points · Math AA / AI

**Question starter**  
Which correction model gives the best estimates across loads near the lower end of one scale?

- **What you need**  Kitchen scale and independently known masses
- **Evidence or research instrument**  Measure repeated readings at several known masses, with separate check masses.
- **Analysis to plan**  Compare additive bias, proportional bias and a fitted linear correction using held-out error.
- **Before committing**  Do not infer true mass from the same scale. Confirm the reference masses are accurate enough.

<a name="designing-a-smooth-accessible-turn"></a>
### Designing a smooth accessible turn

Less obvious starting points · Editor’s pick · Math AA

**Question starter**  
How can one alignment be joined to another with matched direction and smaller peak curvature in a model of a turn?

- **What you need**  Graph paper or graphing software
- **Evidence or research instrument**  Set entry/exit coordinates and slopes from a map or scaled test layout.
- **Analysis to plan**  Compare two polynomial joins satisfying endpoint conditions and investigate their derivative or curvature behaviour.
- **Before committing**  Keep the result a geometric model. A real accessible installation requires separate standards and approval.

<a name="curved-paper-versus-printed-map-distance"></a>
### Curved paper versus printed map distance

Less obvious starting points · Math AA

**Question starter**  
Which sampling rule best estimates the length of a drawn winding route from coordinates?

- **What you need**  Own hand-drawn curve or map extract
- **Evidence or research instrument**  Digitise a reference curve at a fine set of points and at several coarser spacings.
- **Analysis to plan**  Compare polygonal lengths with a differentiable model’s arc length and analyse convergence as spacing shrinks.
- **Before committing**  Choose a curve without jagged digitisation noise or your apparent limiting length can be algorithm-dependent.

<a name="a-recurrence-for-repayment-deadlines"></a>
### A recurrence for repayment deadlines

Less obvious starting points · Editor’s pick · Math AA

**Question starter**  
How does the smallest fixed repayment that clears a balance by a chosen date change when interest varies in two periods?

- **What you need**  Spreadsheet and published or synthetic interest terms
- **Evidence or research instrument**  Define a starting balance and two time blocks of interest rates, then simulate a sequence of feasible fixed repayments.
- **Analysis to plan**  Derive a recurrence and a closed-form expression for constant blocks, and compare the threshold with numerical iteration.
- **Before committing**  State compounding frequency and how the final partial repayment is treated. Use fictional examples or public terms.

<a name="how-evenly-does-a-hand-drawn-rosette-fill-space"></a>
### How evenly does a hand-drawn rosette fill space?

Less obvious starting points · Math AA

**Question starter**  
How does changing one parameter of a polar curve alter its enclosed area and overlaps?

- **What you need**  Graphing software and a chosen design constraint
- **Evidence or research instrument**  Generate curves from a small set of parameter values and retain the design constraints.
- **Analysis to plan**  Show periodicity and symmetry, integrate one region with justified bounds and compare against numerical areas.
- **Before committing**  Distinguish one traced petal from a union of overlapping regions.

<a name="a-better-transition-between-musical-notes"></a>
### A better transition between musical notes

Less obvious starting points · Math AA

**Question starter**  
Which mathematical interpolation makes pitch change smoothly under fixed starting and ending slopes?

- **What you need**  Audio software or graphing software
- **Evidence or research instrument**  Use starting and ending frequencies and compare synthetic glides over one fixed duration.
- **Analysis to plan**  Derive polynomial and sinusoidal interpolation, then compare their instantaneous rates of change with a defined objective.
- **Before committing**  Distinguish pitch frequency from the sound-wave amplitude and state how frequency values map to perceived pitch.

<a name="how-robust-is-a-logo-s-geometric-reconstruction"></a>
### How robust is a logo’s geometric reconstruction?

Less obvious starting points · Math AA

**Question starter**  
Which combination of line segments and circle arcs recreates an original icon with the least deviation under a tangent constraint?

- **What you need**  Your own drawing and coordinate grid
- **Evidence or research instrument**  Digitise sampled contour points and reserve several points for checking fit.
- **Analysis to plan**  Solve constraints for joining curves, then compare perpendicular distance errors at held-out points.
- **Before committing**  Use your own geometry or public-domain artwork and avoid treating plotted appearance as accuracy.

<a name="timing-electricity-use-against-grid-demand"></a>
### Timing electricity use against grid demand

Less obvious starting points · Math AI

**Question starter**  
How does shifting a fixed flexible load change its contribution to peak demand in one balancing area?

- **What you need**  EIA hourly data and spreadsheet
- **Evidence or research instrument**  Download demand for one balancing area, then define a transparent fixed-energy load schedule.
- **Analysis to plan**  Estimate peak overlap under several schedules and test robustness across weekdays and weekends.
- **Before committing**  Demand is a measured load quantity and cannot be used alone as an emissions factor.
- **Useful references**  [EIA electricity grid monitor](<https://www.eia.gov/electricity/gridmonitor/>)

<a name="how-much-runway-does-an-everyday-emergency-fund-need"></a>
### How much runway does an everyday emergency fund need?

Less obvious starting points · Math AI

**Question starter**  
What is the probability a given cash buffer runs out under a transparent set of irregular-expense scenarios?

- **What you need**  Synthetic data or an anonymised personal aggregate
- **Evidence or research instrument**  Construct expense categories and modest frequency and size assumptions without submitting private transactions.
- **Analysis to plan**  Build a monthly simulation and compare shortfall probabilities with a simple deterministic rule.
- **Before committing**  Separate uncertain assumptions from actual risks. Show a sensitivity range for the frequency of larger shocks.

<a name="checking-a-transit-reliability-claim"></a>
### Checking a transit reliability claim

Less obvious starting points · Math AI

**Question starter**  
How different are median and upper-tail delays along one route at two times of day?

- **What you need**  Public transit performance data or manual observations
- **Evidence or research instrument**  Use actual and scheduled headways for one route and direction across comparable days.
- **Analysis to plan**  Report quantiles and bootstrap differences using days as the resampling unit where appropriate.
- **Before committing**  Timetables alone cannot establish reliability. Confirm actual headway records or collect observations.

<a name="when-a-voting-rule-changes-the-result"></a>
### When a voting rule changes the result

Less obvious starting points · Math AI

**Question starter**  
At what patterns of voter preferences do two voting methods choose different options in a four-option contest?

- **What you need**  Synthetic ranked ballots and spreadsheet
- **Evidence or research instrument**  Generate interpretable voting profiles with one varied subgroup.
- **Analysis to plan**  Compare plurality and runoff methods, constructing boundaries or frequencies of disagreements.
- **Before committing**  Report how profiles were generated before drawing conclusions about robustness.
- **Useful references**  [Student exploration of Sudoku algorithms (classroom-hosted PDF)](<https://mrurbanc.weebly.com/uploads/4/4/2/6/44267585/ia_example_05_2018.pdf>)

## Sources used to select topics

The IB sources establish the assessment requirements. Community discussions and examples informed feasibility and scope. The topic questions are EduNinja starting points.

### IB requirements

- [IB Mathematics AA guide (2021 course)](<https://www.ibo.org/globalassets/new-structure/university-admission/pdfs/dp-mathematics-analysis-and-approaches-guide-en.pdf#page=89>). Check the exploration expectations and distinguish the course level from the complexity of the topic.
- [IB Mathematics AI guide (2021 course)](<https://ibo.org/globalassets/new-structure/university-admission/pdfs/dp-mathematics-applications-and-interpretation-guide-en.pdf#page=88>). The 2021 exploration can use mathematical modelling, investigations or applications.
- [IB 2026 Math AI examiner instructions](<https://ibpublishing.ibo.org/exinst/apps/exinst/index.html?chapter=2&doc=EX_instructions_2026_e&part=12>). Emphasises the mathematics, communication, and thoughtful reflection.

### Student and teacher discussions

- [Math AA student discussion of exploration scope](<https://www.reddit.com/r/IBO/comments/1d51lnr/what_are_your_topics_of_exploration_for_maths_aa/>). One participant described modelling shapes and packaging, and stopping another line of inquiry when it became too complex.
- [Math AA student’s account of modelling two racket shapes](<https://www.reddit.com/r/IBO/comments/1qcnnq8/im_so_lost_in_maths_i_dont_even_know_how_to_start/>). A participant described comparing two physical objects through their functions, areas and volumes.
- [Math AI SL student discussion of topic selection](<https://www.reddit.com/r/IBO/comments/1p7o3g2/struggling_with_math_ia_topic/>). The student described difficulty choosing an interesting applied context with sufficient mathematical depth.

### Public work and teaching examples

- [Student exploration of word frequency (classroom-hosted PDF)](<https://mrurbanc.weebly.com/uploads/4/4/2/6/44267585/ia_example_01_2018.pdf>). The student defines a bounded problem and fits a power-law model to frequency data. A legacy classroom exemplar for exploration structure.
- [Student exploration of Sudoku algorithms (classroom-hosted PDF)](<https://mrurbanc.weebly.com/uploads/4/4/2/6/44267585/ia_example_05_2018.pdf>). A legacy student exploration that turns an interest into a comparative mathematical investigation of procedures.

### Data and measurement resources

- [NOAA CO-OPS observed water levels](<https://api.tidesandcurrents.noaa.gov/api/prod/>). The provider documents station, product, datum and interval parameters for water-level observations and predictions.
- [EIA electricity grid monitor](<https://www.eia.gov/electricity/gridmonitor/>). US balancing-area hourly demand and other grid metrics. Confirm the series and its geographic scope before assigning an emissions factor.

© 2026 EduNinja. CC BY-NC 4.0. Commercial use requires separate permission. [Licence and attribution](../../LICENCE.md).
