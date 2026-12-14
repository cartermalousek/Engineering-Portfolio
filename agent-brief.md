# Carter Malousek: suspension engineering portfolio

Agent brief exported from the portfolio site. Use only the facts here when writing applications; don’t add numbers, tools or claims that aren’t listed.

Portfolio: https://cartermalousek.github.io/Engineering-Portfolio/
Last published: 2026-12-14

## Profile

I designed, simulated, and built a Baja desert race truck.

In addition to being a full-time engineering student at Northeastern University, I am building a Baja Class 3 truck on a Toyota Prado frame in my garage. This portfolio documents its development from CAD and kinematic analysis to the parts as fabricated.

I am a student at Northeastern University, originally from Texas, pursuing a degree in Mechanical Engineering and a minor in Aerospace Engineering. I have a passion for motorsports and automotive design. When I am not wrenching on cars in the garage, I enjoy off-roading, skiing, tennis, and sim racing.

Current role: Novanta, Design Verification and Prototyping. Design Verification team testing force/torque transducers, quick tool changers, and servo motors against client specifications, while designing custom test fixturing and tooling to perform tests and recommend design changes.

Skills:
- CAD and simulation: SolidWorks, Fusion, AutoCAD
- Design and verification: Force/torque transducers, Quick tool changers, Servo motors, Testing against client specifications
- Fixturing and fabrication: Custom test fixture design, Tooling design, Building parts from my own CAD

## Projects

### Long-Travel Front Suspension
Link: https://cartermalousek.github.io/Engineering-Portfolio/#front-long-travel
One-liner: Designed and built trophy-truck-style IFS for my Toyota truck.
Vehicle: Baja Class 3 truck, Toyota Prado frame
Role: Designer, Engineer, Fabricator
Timeframe: January 2025 – December 2026
Tools: SolidWorks, SolidWorks Motion, CNC plasma cutter
Tags: front suspension, kinematics, long travel, fabrication, desert racing

The front suspension of the Baja truck: hardpoint layout, CAD, kinematics, damping, and the fabricated parts.

Problem: The truck needed a long-travel suspension that used the factory frame mounts for the control arms, stayed within the 85-inch track width limit of the Class 3 regulations, and still outperformed every long-travel kit currently on the market in articulation.

Approach: I began with measurements and dimensions from a 3D scan of the vehicle's frame. Next, I made the hardpoint mounts in CAD and then the structure between them, using a fully boxed tab-and-slot design for high strength and easy fabrication.

Outcome: With fiberglass fender flares, this kit achieves 16 inches of vertical wheel travel. Under full compression, the roll center moves below the ground contact surface, making it highly stable under big landings and harsh bottom-outs. Additionally, the tires reach -5.9 degrees of camber at full compression, creating a wide, stable footprint. Under droop, the camber becomes slightly positive before becoming negative at full droop, making sure the tires will not scrub laterally while compressing.

Lessons: In the next version, I will use machined 6061-T6 aluminum for the knuckles and upper control arms to reduce unsprung weight; however, at the time, this was not financially feasible. I would also like to fabricate adapters for a Land Cruiser 300 steering rack with heim joint tie rod ends. This rack has larger-diameter pistons and a larger power steering pump, making steering easier against the large leverage of 37-inch tires.

Design decisions:
- A36 steel: -$$$ (trade-off: Stiffness)
- 4130 hardpoint interfaces: Yield strength (trade-off: +$$$)
- Tab-and-slot design: Self-fixturing (trade-off: Tube is simpler)
- Fully boxed design: Higher inertia (trade-off: Weight)

Specifications:
- Wheel travel: 16 in
- Tires: 37 in on 17 in wheels
- Track width: 84 in
- Upper arm length: 11.09 in as set, pivot axis to outer joint (front view); heims threaded in 2.5 turns from the CAD length
- Lower arm length: 18.25 in as built, pivot axis to outer joint (front view); 0.25 in longer than the CAD for weld fitment
- Camber change over travel: 6.7°
- Bump steer over travel: 0.6°
- Shock: King RS2510-COHR 2.5 x 10 in coilover (hose reservoir) plus bypass
- Upper shock mount: In the tower channel, about 6 in directly above the upper arm pivot
- CV axles: RCV
- Knuckle joint spacing: 19.86 in center to center
- Joints: Heim joints with horizontal bores
- Upper arm inner pivots: Adjustable 3/4-16 rod ends with jam nuts, about 0.04 in of adjustment left
- Lower arm construction: A36 and 4130 chromoly tab-and-slot plate weldment
- Lower arm inner sleeves: 2.00 in OD, 1.50 in bore
- Lower arm frame mount: Slotted, 0.80 in of lateral adjustment (about 2.3° of camber), set fully outboard
- Lower shock mount: 8.98 in outboard of the inner pivot axis, 0.88 in above the arm line

Results:
- 16 inches of vertical wheel travel
- 60.4 degrees of total steering angle
- Accommodation for a 3-zone triple bypass shock
- Improved geometry lowers the roll center for stability
- Improved bump steer over stock

Kinematic curves (plotted on the page, computed from the CAD geometry):
- Camber and caster change (degrees): Camber: −1.1° at full droop, 0.0° at ride, −5.9° at full bump, highest +0.8° at −3.9 in; Caster change: −6.4° at full droop, 0.0° at ride, +5.3° at full bump
- Roll center height and track change (in): Roll center height: +10.8 in at full droop, +5.1 in at ride, −2.4 in at full bump, highest +12.1 in at −6.9 in; Track change: −2.11 in at full droop, 0.00 in at ride, +0.19 in at full bump, highest +0.31 in at +4.7 in
- Coilover motion ratio (in per in): 0.51 at full droop, 0.47 at ride, 0.47 at full bump

Keywords: suspension kinematics, SolidWorks, motion simulation, fabrication

Evidence on the page: 3 CAD views, 4 drawings, 15 build photos

### 4-Link Rear Suspension
Link: https://cartermalousek.github.io/Engineering-Portfolio/#rear-suspension
Vehicle: Baja Class 3 truck, Toyota Prado frame
Role: Designer, Engineer, Fabricator
Timeframe: August 2025 – December 2026
Tools: SolidWorks, SolidWorks Motion
Tags: rear suspension, axle location, anti-squat, shocks, desert racing

The rear suspension of the Baja truck: hardpoint layout, CAD, kinematics, damping, and the fabricated parts.

Problem: The truck needed a rear suspension capable of ~27 inches of travel that stayed within the 85-inch track width and used the factory frame rails, per the Class 3 regulations.

Approach: I used a generic tubular 4-link kit, which was cut and modified to meet my geometric requirements. The suspension was built in CAD for motion analysis and kinematics. Mounting points were made with a boxed tab-and-slot design, and the links are of tubular construction.

Outcome: Without enlarging the fender flares, this setup achieves ~26.5 inches of vertical rear suspension travel, with a maximum pinion angle change of 4.3 degrees. At maximum droop, the anti-squat ratio reaches ~80%, allowing the suspension to take big hits and whoops even while accelerating. Near ride height, the anti-squat ratio is ~25%, allowing the bypass shock to do most of the work and prevent any rear-end jacking from hard hits. The triangulated links keep the axle centered through all 26.5 inches of travel, a benefit a Panhard bar setup would not have.

Lessons: Next time, I might experiment with a parallel, equal-length 4-link design. This would put the anti-squat ratio at 0% at ride height, but it has the benefit of no pinion rotation, even with larger travel numbers.

Design decisions:
- A36 steel: -$$$ (trade-off: Stiffness)
- 4130 heim joints: Yield strength, handling (trade-off: +$$$)
- Tab-and-slot mounts: Self-fixturing (trade-off: Tube is simpler)
- DOM tubular links: -$$$ (trade-off: Unsprung weight)

Specifications:
- Wheel travel: 26.5 in: 9.3 in bump (axle tube to frame) and 17.2 in droop (bypass extension), from ride with the lower links level
- Lower link length: 48.00 in center to center
- Upper link length: 41.25 in center to center
- Link layout: 4-link with triangulated upper links
- Anti-squat: 26% at ride; 10 to 50% from full bump to 9 in of droop; 79% at full droop (106 in wheelbase, about 32 in center of gravity height)
- Pinion rotation: Flange aimed 1.9° up at ride; -4.3° to +0.7° through the travel
- Roll center: 26.0 in at ride; 25.5 to 26.3 in through the travel
- Roll steer: 0 at ride; about ±0.12° of axle steer per degree of roll at ±6 in of travel
- Shock: King RS2516-COHR 2.5 x 16 in coilover plus King RS3018-BP4H 3.0 x 18 in 4-tube bypass, both on the lower link and mounted in the cage
- Axle: Fabricated tubular housing with a Ford 9" center section

Results:
- 26.5 inches of vertical wheel travel
- Accommodation for a 4-zone bypass shock
- Improved geometry prevents lateral axle movement
- Improved anti-squat ratio

Kinematic curves (plotted on the page, computed from the CAD geometry):
- Anti-squat (%): 79% at full droop, 26% at ride, 15% at full bump
- Pinion rotation (degrees): −1.9° at full droop, 0.0° at ride, −4.3° at full bump, highest +0.7° at −5.9 in
- Wheelbase change and roll center height (in): Wheelbase change: −3.23 in at full droop, 0.00 in at ride, −0.86 in at full bump; Roll center height: 25.5 in at full droop, 26.0 in at ride, 26.3 in at full bump
- Shock motion ratios (in per in): Coilover: 0.54 at full droop, 0.54 at ride, 0.54 at full bump; Bypass: 0.69 at full droop, 0.68 at ride, 0.68 at full bump
- Roll steer (deg per deg of roll): −0.39 at full droop, 0.00 at ride, +0.19 at full bump

Keywords: suspension design, SolidWorks, motion simulation

Evidence on the page: 4 CAD views, 2 drawings, 6 build photos

## Contact

Email: malousek.c@northeastern.edu
LinkedIn: https://www.linkedin.com/in/cartermalousek

