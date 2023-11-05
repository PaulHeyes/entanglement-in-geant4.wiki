# Abstract
Photon pairs stemming from an annihilation event which undergo Compton scattering, are correlated in their azimuthal scattering angle. Within the Monte-Carlo framework Geant4 there is no model which takes into account the effects that quantum entanglement of annihilation photons has on Compton scattering. Thus, Geant4 simulations do not yield the theoretically predicted scattering angle correlation. Within this project, a model was developed in Geant4 to describe the Compton scattering of annihilation photon pairs accounting for their entanglement. This model was validated using a simple geometry, yielding a distribution of correlated scattering angles in agreement with the theoretical prediction. 

# 1 Scattering of coincident photons

## 1.1 Compton scattering

Compton scattering consists of an elastic collision between an incident photon and a charged particle (usually an electron), resulting in the deflection of the photon by an angle $\theta$ from it's original direction and a decrease in energy of the photon. The energy difference is carried away by the recoiling charged particle.

The differential cross section of photons undergoing Compton scattering on an electron is given by the Klein-Nishina formula

$$\frac{d\sigma}{d\Omega} = \frac{r_{e}^2}{2} \left( \frac{E_{f}}{E_{i}} \right)^{2} \left[ \frac{E_{f}}{E_{i}} + \frac{E_{i}}{E_{f}} -\sin^{2} \theta \right], \tag{1}$$ 

where $r_{e}$ is the classical electron radius, $E_{i}$ and $E_{f}$ are the energies of incident and scattered photon, respectively, and $\theta$ is the scattering angle. The energy of the scattered photon depends on the incident energy and the scattering angle

$$\frac{E_{f}}{E_{i}} = \frac{1}{1+\gamma (1-\cos \theta)},\tag{2}$$

where $\gamma = \frac{E_{i}}{m_{e}c^{2}}$ is the ratio of incident energy of the photon and the rest energy of the electron $m_{e}c^{2}$. Thus, the Klein-Nishina differential cross-section can be rewritten as a function of $\gamma$ and $\theta$

$$\frac{d\sigma}{d\Omega} = \frac{r_{e}^2}{2} \frac{1}{\left[ 1+\gamma (1-\cos \theta)  \right]^{2}} \left( 1+\cos^{2} \theta +  \frac{\gamma^{2} (1-\cos \theta)^{2}}{1+\gamma (1-\cos \theta)} \right). \tag{3}$$

The differential cross section is shown in figure 1 for photons of 511 keV, i.e., for the case that $\gamma$ equals unity. For unpolarized photons, scattering over the azimuthal angle has unifrom probability. 

<p align="center">
<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/36526008-5468-42ab-8f73-56f46fd7c338" alt="Figure 1: Differential cross section for Compton scattering of 511 keV photons over the scattering angle θ." align="center" width=50% height=50%> 
</p>

Figure 1: Differential cross section for Compton scattering of 511 keV photons over the scattering angle $\theta$.


## 1.2 Polarization of photons

Pair theory, as proposed by Dirac in 1930, predicts that a positron-electron annihilation pair have zero net angular momentum. In order to conserve angular momentum, the 511 keV photons that are produced in an annihilation event will have orthogonal linear polarisations, in addition to their opposite momentum.

A photon with definite momentum and polarization is in a pure quantum state and can be described completely in terms of a wavefunction ([Harpen, 2004](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography)),

$$\ket{\Psi} = e^{i(\mathbf{k \cdot r}-\omega t)}\ket{\mathbf{\hat{\mathbf{\epsilon}}}}, \tag{4}$$

where $\mathbf{k}$ is the momentum, $\mathbf{r}$ is the position, $\omega$ is the frequency, $t$ is the time and $\mathbf{\hat{\mathbf{\epsilon}}}$ is the polarization vector. 

The Klein-Nishina equation was adapted to account for polarized photons ([Heitler, 1984](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography)), yielding

$$\frac{d\sigma}{d\Omega} = \frac{r_{e}^2}{2} \left( \frac{E_{f}}{E_{i}} \right)^{2} \left[ \frac{E_{f}}{E_{i}} + \frac{E_{i}}{E_{f}} -2\sin^{2} \theta \cos^{2} \phi \right], \tag{5}$$

where $\phi$ is the angle between the plane of scattering and the direction of polarization of the incident photon.

The shape of this cross-section is shown in figure 2. The dependence on the polar scattering angle $\theta$ remains similar to the unpolarized case. However, there is a higher probability for linear polarized photons to scatter at a 90° azimuthal angle with respect to the polarization vector of the incident photon.

<p align="center">
<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/74be90cc-c9a2-459b-b0e3-db02100e39bc" alt="(a) Differential cross section for Compton scattered polarized photons of 511 keV" align="top" width=45% height=45%><img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/1140656c-6696-461f-ad59-c4939a37a6e7" alt="(b) Differential cross section for Compton scattered polarized photons of 511 keV as a function of azimuthal angle, for select polar scattering angles." align="top" width=45% height=45%>
</p>

Figure 2: Differential cross section for Compton scattered polarized photons of 511 keV as a function of the polar and azimuthal scatterings angles $\theta$ and $\phi$.

This dependency on polarization is valid for a single photon with linear polarization. In itself, this result is not very useful considering an incident photon with a random direction of polarization, which results in a likewise random azimuthal angle. However, due to the correlated polarization between the two annihilation photons, the azimuthal scattering angles also exhibit a correlation. 

Considering the intitial 90° seperation between the polarisation of the two annihilation photons, and the fact that scattering most likely occurs at an azimuthal angle of $\phi = \pm \ 90°$, the most likely seperation in azimuthal scattering angle between the two scattered annihilation photons, is also $\Delta \phi = \phi_{1} - \phi_{2} = \pm \ 90°$. 

Figure 3a shows the asymmetry ratio $\rho = \frac{N_{\Delta\phi=\pi/2}}{N_{\Delta\phi=0}}$, the ratio between coincidences scattered with 90° seperation and 0° separation in the azimuthal angle of the scattered annihilation photons. $\rho$ is plotted with respect to the polar angle $\theta = \theta_{1} = \theta_{2}$, for the case that both photons are scattered under the same polar angle. The maximal asymmetry ratio of $\rho = 1.63$ is found at a polar angle of $\theta = 82°$.

<p align="center">
<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/f07efcec-76da-43c2-8311-53247f328639" alt="(a) Asymmetry ratios over the polar scattering angle $\theta$, calculated from the polarized Klein-Nishina equation ($\rho_{pol}$) and derived from a quantum-entangled wave function of both photons ($\rho_{QE}$), respectively." align="top" width=45% height=45%><img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/9fee7439-889b-4c79-99e1-a8289d822d79" alt="(b) Asymmetry ratio $\rho_{QE}$ as a function of both polar scattering angles $\theta_{1}$ and $\theta_{2}$." align="top" width=45% height=45%>
</p>

Figure 3: (a) Asymmetry ratios over the polar scattering angle $\theta$, calculated from the polarized Klein-Nishina equation ($\rho_{pol}$) and derived from a quantum-entangled wave function of both photons ($\rho_{QE}$), respectively. (b) Asymmetry ratio $\rho_{QE}$ as a function of both polar scattering angles $\theta_{1}$ and $\theta_{2}$.

However, these theoretical predictions do not agree with experimental results. Measurements carried out by [Wu and Shaknov [1950]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography) resulted in an asymmetry ratio of 2.04 +/- 0.08 for a scattering angle of approximately 82°. Note, however, that this ratio does not represent the maximum possible value due to geometrical limitations. 

## 1.3 Quantum entanglement of photons

In the previous section the correlation between the azimuthal scattering angles of the two annihilation quanta was calculated describing each photon by a wave function, respectively, with the boundary condition of orthogonal polarization. Such a description is valid for individual photons with known polarization. In the case of an annihilation, however, the polarization of both photons is not known (while the condition of conservation of net angular momentum holds). Thus, the quantum state of the two individual annihilation photons cannot be described independently. They can only correctly be described by a wave function that is a superposition of the states of the individual particles within the quantum entangled system, i.e., ([Harpen, 2004](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography)),

$$\ket{\Psi_{pair}} = \frac{1}{\sqrt{2}} \left[\ket{\hat{\epsilon_{a}}(1)} \ket{\hat{\epsilon_{b}}(2)} - \ket{\hat{\epsilon_{b}}(1)} \ket{\hat{\epsilon_{a}}(2)} \right] \times \left[ e^{i(\mathbf{k \cdot r}-2\omega t)} - e^{i(-\mathbf{k \cdot r}-2\omega t)} \right], \tag{6}$$

where $\mathbf{r} = \mathbf{r_{1}}-\mathbf{r_{2}}$, and $\hat{\epsilon_{a}}$ and $\hat{\epsilon_{b}}$ are orthogonal polarization vectors. The two photons with momenta $\mathbf{k}$ and $-\mathbf{k}$ are denoted with $1$ and $2$. The polarization of both photons remains unknown, until the measurement of the polarization of one of the photons results in the other having perpendicular polarization (i.e., the collapse of the wave function). 

Based on such an entangled wave function, both [Snyder et al. [1948]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography) and [Pryce and Ward [1947]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography) derived the double differential cross-section for scattered annihilation radiation, yielding

$$\frac{d\sigma^{2}}{d\Omega_{1}d\Omega_{2}} = \frac{k_{1}^{2}k_{2}^{2}\left( \gamma_{1}\gamma_{2}-\gamma_{1}\sin^{2}\theta_{2}-\gamma_{2}\sin^{2}\theta_{1}+2\sin^{2}\theta_{1}\sin^{2}\theta_{2}\sin^{2}\Delta\phi \right)}{4\pi^{2}k_{0}^{4} \left( \frac{40}{9}-3 \log3 \right)^{2}}, \tag{7}$$

where $k_{i}$ is the momentum of the scattered photon $i$, $k_{0}$ is the momentum of the incident photon(s), $\gamma_{i} = \frac{k_{i}}{k_{0}}+\frac{k_{0}}{k_{i}}$, and the index $i \in \left\lbrace 1,2 \right\rbrace$ denotes the two annihilation photons.

The asymmetry ratio emerging from equation 7 is also shown in figure 3a. The maximum remains at an angle of $\theta = \theta_{1} = \theta_{2} = 82°$, but the effect is larger compared to the results obtained from equation 5, reaching a maximum of 2.84. Equation 7 predicts an asymmetry ratio of 2.0 for the experimental setup of [Wu and Shaknov [1950]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography) (taking into account geometrical effects), which is within the measurement uncertainty. The differences between different approaches to the angular correlation of scattered annihilation radiation are further discussed in [Bohm and Ahranov [1957]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography). 

Figure 3b shows the asymmetry ratio as a function of both $\theta_{1}$ and $\theta_{2}$. For different polar scattering angles, i.e., $\theta_{1} \neq \theta_{2}$, $\rho$ remains larger than 1.5 for any angles $\theta_{1}$ and $\theta_{2}$ between roughly 54° and 112°. Assymetry ratios larger than 2 are found for $\theta_{i}$ between 62° and 100°, and larger than 2.5 between 72° and 92°.

<p align="center">
<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/8dacf915-8e43-42a1-9858-4f01600984a5" alt="(a)" align="top" width=45% height=45%><img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/f47b3459-c4e8-4305-92fe-95b7a9af7de8" alt="(b)" align="top" width=45% height=45%>
</p>

Figure 4: Normalized probability distribution for Compton scattering of both quantum-entangled annihilation photons under identical polar angles.

Figure 4 shows the probability distribution for both scattered photons to have a seperation $\Delta\phi$ in azimuthal angle at identical polar angles, i.e., the normalized equation 7 for $\theta = \theta_{1} = \theta_{2}$. Scattering at small polar angles is almost an order of magnitude more probable than at polar angles for which the effects of the azimuthal seperation become relevant. Scattering for which $\rho > 1.5$ around $54° < \theta_{i} < 112°$ only makes up approximately 13.4\% of all Compton double-scattering events. 

In practice, most detector designs will not yield a high scattering angle resolution. The probabilities calculated for a couple of scattering angle intervals are given in table 1. The probability for obtaining a $\Delta\phi$ of $90° \pm 45°$, $90° \pm 15°$ and $0° \pm 15°$ are given for polar scattering angle intervals of different magnitude centered around 90°. While not explicitly added, the same probabilites apply for $\Delta\phi + 180°$ due to the symmetry of the Klein-Nishina equation. 

<p align="center">
Table 1: Scattering probability for specific $\theta$ and $\Delta\Phi$ intervals.
|                       |$P_{\Delta\Phi=90°\pm45°}$|$P_{\Delta\Phi=90°\pm15°}$|$P_{\Delta\Phi=0°\pm15°}$|
|---                    |---                       |---                       |---                      |                 
|$30°<\theta_{i}<150°$  |55                        |19                        |14                       |
|$45°<\theta_{i}<135°$  |58                        |20.5                      |12.5                     |
|$75°<\theta_{i}<105°$  |63.5                      |23.5                      |10                       |
</p>


# 2 Geant4

Geant4 (GEometry ANd Tracking) is a platform for simulating the passage of particles through matter using Monte Carlo (MC) methods. MC methods describe the numerical solution of an underlying problem by random sampling over a large number of repititions. Originally developed for high energy physics, the applications of Geant4 include accelerator, nuclear, space and medical physics. 

In Geant4 primary and secondary particles are tracked through a user-specified geometry until zero kinetic energy, where the production of secondary particles can be prevented or multiplied by a cut off value in terms of residual range (production cut). The interactions along the particle track are governed by the user-selected physics model, on which the simulation results are consequently strongly dependent. The workflow of Geant4 is outlined in figure 5. 

<p align="center">
<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/e9f2835b-d410-48b6-b4b1-3a8af2e5f866" alt="Figure 5: Diagram of the rough workflow and main classes of the Geant4 toolkit. Image amended from [Banerjee [2013]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography)">
</p>

Figure 5: Diagram of the rough workflow and main classes of the Geant4 toolkit. Image amended from [Banerjee [2013]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography)

In Geant4, a single simulation corresponds to a run, consisting of multiple events, during which the physics and detector geometry are not changed. Each event within a run consists of a primary particle and all the consequences due to interactions of this particle, for example changes to the primary particle itself and generation of secondary particles. Each individual particle travelling through the geometry is described by a track, which stores the particle's position and geometrical information. The associated class has further access to static (e.g. mass, charge) and dynamic (e.g. energy, momentum direction, polarization) particle information. The track does not record the particle's past, it only stores the physical quantities of the current instance, which are updated by steps. Steps are the smallest unit describing the particles passage through matter. A step consists of two points, a _PreStepPoint_ and a _PostStepPoint_, from which the delta information may be extracted. 

When a run is started with the _beamOn_ command, the generation, processing and subsequent termination of each event is handled in a loop over all events by the _G4RunManager_. 
Particles are generated by the primary generator. Specifications on generator type and, if applicable, primary particle type, initial position, energy, momentum direction, polarization, etc., are made in the _G4VUserPrimaryGeneratorAction_ class. 

In order for any physical interactions to take place in the application, the desired physics must be added in the physics list (within _G4VUserPhysicsList_). All particles (of interest) are registered together with their applicable interaction processes. In Geant4 different models for the same process exist (in some cases), hence a specific model must be selected for a process. Geant4 provides a number of pre-defined physics lists from which the user can choose the most suitable. 

The entire geometry of the simulation is defined by the user in _G4VUserDetectorConstruction_, including the materials, and possible electromagnetic fields. In order to record data, sensitive detectors must be registered with the volumes of the geometry, for which data acquisition is desired. For this purpose, a sensitive detector class, inherited from _G4VSensitiveDetector_, must be constructed by the user. To save the acquired data, a further class derived from _G4VHit_ must be created. If a step occurs inside the volume a sensitive detector is attached to, the sensitive detector extracts information from this step and saves it to a hit object. All hits from one event are subsequently stored in a collection. The data to be saved is specified by the user in the _G4VSensitiveDetector_ and _G4VHit_ classes. 

Further base classes exist, from which the user may optionally derive their own user classes. _G4UserRunAction_ and _G4UserEventAction_ are typically used for analysis after a run and after each event, respectively. Information about a track and a step may be extracted using _G4UserTrackingAction_ and _G4UserSteppingAction_, respectively. Typically multiple tracks are created within one event and processed in succession. Within _G4UserStackingAction_, the user may prioritize, postpone or kill a track. 

# 3 Implementation of QE in Geant4

Geant4 is designed to simulate particles in succession, their interactions being independent of previously simulated particles. On an application level, including quantum entanglement is inherently not possible. Hence, small changes to allow for the desired correlations were made on a developer level, i.e., by altering the Geant4 kernel. 

A new physics model was created to correctly handle Compton scattering of an entangled photon pair ([section 3.1](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#31-quantum-entangled-compton-scattering-model)). In contrast to typical Geant4 physics models, the model implemented here is not independent of the application design, which becomes more apparent in [section 3.2](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#32-validation-of-the-model).

## 3.1 Quantum entangled Compton scattering model
In order to distinguish between ordinary gamma particles, and those correlated to each other, a new particle type _QEgamma_ was defined. Apart from the name, this particle is identical to the standard _gamma_ particle type.

The physics of interest already included in the Geant4 framework are contained in the _EmLivermorePolarizedPhysics_ class, which consists of low-energy electromagnetic models describing the interactions of electrons and photons with matter down to about 250 eV, including models for polarized photons ([GEANT Collaboration [2016]](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography)). 
Specifically the Compton-scattering of polarized photons, as in equation 5, is incorporated within this physics class, i.e., _G4LivermorePolarizedComptonModel_. A detailed description can be found in [Depaola, 2003](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#bibliography). Briefly outlined, the workflow of the main method of the class (_SampleSecondaries_) is as follows:

* Sampling of the energy of the scattered photon (and thereby the polar scattering angle).
* Sampling of the azimuthal scattering angle following equation 5.
* Handling of Doppler broadening of the Compton scattered photon.
* Resetting the photon's momentum direction, polarization and energy, based on the previous calculations.
* Generation the scattered electron. 

The physics class created within this work to correctly describe the angular correlation of annihilation photons, further referred to as _QEComptonModel_, is based closely on the class _G4LivermorePolarizedComptonModel_. Within the _QEComptonModel_, a differentiation between the 'first' and 'second' correlated photon is made. This distinction is purely based on which of the particles is tracked first in Geant4. For the first photon, sampling of both scattering angles is done identically to the approach in _G4LivermorePolarizedComptonModel_. 

To correctly handle the second photon, certain information must be passed on, namely the polar and azimuthal scattering angles of the first gamma, $\theta_{1}$ and $\phi_{1}$, and the relationship between the polarization vectors of both annihilation photons. These values are saved in external variables, which must be defined outside the model and are reset to zero before each annihilation. The angles $\theta_{1}$ and $\phi_{1}$ are necessary for the calculation of $\Delta\phi$ using equation 7. In Geant4, the frame of reference of a polarized gamma is defined by its momentum direction and polarization vector. In order to convert between the reference frames of the two annihilation photons, the relative orientation of the polarization vector ($\phi_{pol} = \pm \ 90°$) must therefore be known (along with the momentum direction, which is invariably rotated by 180°). 

The scattering angles $\theta_{1}$ and $\phi_{1}$ of the first photon are passed to the corresponding external variables. An if statement checks the existence of a polar angle greater zero, allowing for a distinction between first and second gamma. In the case of the statement being true (the scattering angles of the first photon have been sampled), the handling of Compton scattering of the second photon is invoked. Sampling of the energy of the scattered photon, and thereby implicitly the polar scattering angle $\theta_{2}$, remains unchanged. Obtaining the azimuthal angle, incorporating the double differential cross-section (equation 7), is done as follows:

1. Select random numbers $\Delta\phi$ \in (0,2\pi) and $r$ \in (0,1),
2. calculate $P(\Delta\phi,\theta_{1},\theta_{2})$ using the previously sampled polar angles,
3. if $P(\Delta\phi,\theta_{1},\theta_{2}) > r$, accept $\Delta\phi$, otherwise go to step 1.

The acquired $\Delta\phi$ is at random either added or subtracted from $\phi_{1}$, yielding $\phi_{2}$. This is, however, in the reference frame of the first photon. In order to correctly calculate the momentum direction of the scattered photon, the respective coordinates are transformed into the reference frame of the second photon by a rotation around z-axis of $\phi_{pol} = \pm \ 90°$ ( $R_{z}(\phi_{pol})$ ) followed by 180° rotation around x-axis ( $R_{x}(\pi)$ ). This corresponds to a transformation of the azimuthal scattering angle of $\phi_{2}^{\prime} = \phi_{pol} - \phi_{2}$, where \textsuperscript{$\prime$} denotes the reference frame of the second photon. This angle is passed on to the method _SetNewPolarization_, adopted unchanged from the class _G4LivermorePolarizedComptonModel_. Likewise, Doppler broadening and the scattered electron are handled identically to this class. 

For both first and second _QEgamma_ particle, the change of energy, direction and polarization is not implemented via the typical method _GetParticleChangeForGamma()_. Instead, the original _QEgamma_ particles are killed, and the scattered photons are created as _G4DynamicParticle_ objects of type _gamma_, with the calculated energy, momentum direction and polarization. As such, they can be further tracked as non-entangled photons.

The created _QEComptonModel_ describes the way an interaction, in this case Compton scattering of quantum entangled photon pairs, is to be processed by Geant4. A physics list based on that of _EmLivermorePolarizedPhysics_ was introduced to encompass the 'special' Compton scattering of the _QEgamma_ particle type. The _QEgamma_ was added to the constructed particles, and the _QEComptonModel_ was registered as the specific model for the _G4ComptonScattering_ process in the case of _QEgammas_. The physics models for processes of other particles (most notably the _gamma_), were handled identically as in the _EmLivermorePolarizedPhysics_ list. A small change was further necessary in the class _G4ComptonScattering_, namely, the applicability of the process was extended from solely particles of type _gamma_ to _QEgamma_ in addition. 

## 3.2 Validation of the model

For validation of the implemented entanglement only a simple detector geometry is needed. Most experimental setups for measuring the correlation of annihilation photons consist of two scatterers on opposite sides of the radiation source, and detectors around the scatterers for measurement of the angular distribution of scattered photons. In Geant4, scattering and detection of particles can be done by the same element, i.e., the scatterers may simultaneously be used as detectors. Hence, two cylindrical volumes made of sodium iodide (NaI), with a height of 50 cm and radius of 30 cm, were placed at opposite sides of the primary-source, both at an arbitrary distance of 25 cm from it. Such a large volume was chosen so that no photon would pass through without scattering. A sensitive detector was attached to each of these volumes, returning the position and momentum of both the _PreStepPoint_ and _PostStepPoint_ of hits, that were recorded in the volume. The world volume was filled with vacuum (_G4\_GALACTIC_) to suppress any scattering other than in the detectors. 

For the sake of simplification it was decided to directly generate pseudo annihilation photons, rather than generating positrons which would then lead to annihilations. For this purpose the _G4RunManager_ was adapted such, that for every event in the run an additional second event is was started, corresponding to the two pseudo-annihilation photons (the number of events per run specified by the user thus corresponds to the number of virtual annihilations). These were tied to two different primary generators (derived from the _G4VUserPrimaryGenerator_ class), creating photons of 511 keV, with momenta in opposite directions toward the center of the detectors, and orthogonal polarization. 

Within the event loop, the external variables were set to zero before every two correlated events. The orientation of the polarization of the second photon in relation to the first, $\phi_{pol}$, was passed on to the corresponding external variable when the second photon's polarization is set.

The designed physics list as introduced in the previous section, was used. However, only Compton scattering was activated as a possible interaction, since other interactions were not of further interest. By the same reasoning, particle tracks not belonging to particles of type _gamma_ or _QEgamma_ were killed in the _StackingAction_ class. 

The scattering angles were extracted from the hits collection within the method _EndOfEventAction_ of the class _EventAction_. The only particles that were tracked were photons, therefore the hits could be directly associated with these particles of interest. From the first and second hit, the initial and scattering directions were obtained, from which the scattering angles were calculated and saved in histograms with bin sizes of 1° (which were previously initialised in the _RunAction_ class). 
A differentiation between first and second annihilation photon was made here as well. Since each primary particle is tied to an event identified by an event number, the respective photons could be distinguished by even and uneven event numbers. For every first photon the azimuthal scattering angle was saved in another external variable, which was then used to calculate the difference between both scattering angles for the following second photon. The obtained $\Delta\phi$ was also saved in a histogram. 

Two simulations as described were run, once using primaries of the _QEgamma_ particle type, and once the generic Geant4 _gamma_ type. Thus, one case tested the created entangled Compton scattering, while the other lead to results obtained using the conventional Geant4 Compton scattering. In both cases sampling of the energy of the scattered photon was prohibited. Instead, the energy was set to a constant value resulting in a constant polar angle (this required a minor temporary change in the _G4LivermorePolarizedComptonModel_; other than that, this class was not altered). This was done due to poor computational power and larger interest in specific cases, such as $\theta_{1} = \theta_{2} = 82°$, yielding the largest asymmetry ratio.


# 4 Results

Figure 6 shows histograms of the simulated $\Delta\phi$ normalized to $\Delta\phi = 0$, obtained using the _QEComptonModel_ and the _G4LivermorePolarizedComptonModel_, respectively, for the case of identical polar scattering angles of 82°. Both simulations consisted of \num{5e4} annihilation events. The analytical distribution, equation 7 normalized to $\Delta\phi = 0$, is included too. 
In agreement with the theory introduced in [section 1](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#1-scattering-of-coincident-photons), the _G4LivermorePolarizedComptonModel_ yields a maximal asymmetry ratio of approximately 1.5, while the _QEComptonModel_ yields roughly 2.8.

<p align="center">
<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/acaeea06-d4d9-4b8d-bdc5-7d7ec8d93cc3" alt="Figure 6: Number of annihilation photon pairs yielding a difference in azimuthal scattering angle of $\Delta\phi$ in relation to $\Delta\phi = 0$ for polar scattering angles of 82°, simulated using the _QEComptonModel_ (denoted $Sim. \ KN_{QE}$) and the _G4LivermorePolarizedComptonModel_ ($Sim. \ KN_{pol}$), including the theoretical prediction for the quantum entangled case." align="center" width=50% height=50%> 
</p>

Figure 6: Number of annihilation photon pairs yielding a difference in azimuthal scattering angle of $\Delta\phi$ in relation to $\Delta\phi = 0$ for polar scattering angles of 82°, simulated using the _QEComptonModel_ (denoted $Sim. \ KN_{QE}$) and the _G4LivermorePolarizedComptonModel_ ($Sim. \ KN_{pol}$), including the theoretical prediction for the quantum entangled case.</figcaption>

In figure 7 $\Delta\phi$ normalized to $\Delta\phi = 0$, simulated using the _QEComptonModel_ and calculated analytically, is shown for various polar scattering angle scenarious. The MC simulation meets the theoretical prediction to a satisfactory degree for all tested angles, for the cases of $\theta_{1} = \theta_{2}$ and $\theta_{1} \neq \theta_{2}$. 

<p align="center">
<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/7219f761-0dbc-416f-86df-c1f50fe3d537" alt="Figure 7: Number of annihilation photon pairs yielding a difference in azimuthal scattering angle of $\Delta\phi$ in relation to $\Delta\phi = 0$ for different polar scattering angles simulated using the _QEComptonModel_, including the theoretical prediction." align="center" width=50% height=50%>
</p>

Figure 7: Number of annihilation photon pairs yielding a difference in azimuthal scattering angle of $\Delta\phi$ in relation to $\Delta\phi = 0$ for different polar scattering angles simulated using the _QEComptonModel_, including the theoretical prediction.


# 5 Discussion

The quantum entangled Compton scattering model was developed with the aim of versatility while keeping the changes to the Geant4 kernel to a minimum, such that any loss of compatibility with future Geant4 releases is reduced. As shown in [section 4](https://github.com/PaulHeyes/entanglement-in-geant4/wiki#4-results), the model succesfully reproduces the theoretically predicted distribution of $\Delta\phi$ for various scattering angles $\theta_{1}$ and $\theta_{2}$. 

Validation was performed by direct simulation of entangled gammas. The possibility of applying the same model to simulated annihilation processes was kept in mind during development. In theory, this is as simple as replacing the two secondary _gammas_ in the annihilation model with _QEgammas_ and setting the external variables accordingly (i.e., setting the scattering angles to zero and defining the angle of relative polarization within the annihilation model), with the caveat that these particles are taken care of immediately, so there is no ambiguity concerning the entangled annihilation partners in the event of multiple annihilations. 
This emphasizes the main disadvantage of this implementation of QE in Geant4, in that the user must generally take extra caution that the external variables are set correctly and the particles are stacked in such a way that each annihilation pair has a well-defined set of correlated variables. Further noteworthy points in this context are the track and parent ID. The _QEgamma_ particle type is killed within the QE Compton model, and subsequently replaced by the scattered photon of type _gamma_, thus creating a new track with different track and parent ID. For example, in the case of the initial _QEgamma_ being a primary particle, the scattered gamma would lose this property, in contrast to all other Compton scattering models in Geant4. 

Due to the use of external variables it seems likely that multi-threading would not work successfully, though it was not investigated within the scope of this work. This may be the largest disadvantage of the implementation, limiting its usability in computation intensive simulations. 

Within the implementation here, the _QEgamma_ particles were only associated with the physical interaction of Compton scattering. For a more complete simulation, all other physical process models of interest would need to be enabled for the _QEgamma_ particle type, and be adapted, such that the _QEgamma_ track is killed and a standard _gamma_ is created (representing the loss of entanglement). 

One could argue that sampling the azimuthal scattering angle of the first photon using the Klein-Nishina equation is conceptually wrong, since it assumes a known polarization state. The effect of this is only relevant when the initial polarization is held constant, leading to angular distributions which are experimentally not achievable. For a random distribution of polarization vectors, as is the case for any annihilation process, sampling of the azimuthal angles using the Klein-Nishina equation would yield likewise distributions as sampling using a uniform distribution. The only benefit of the sampling method done here was for testing and debugging purposes, and could hence be replaced with a random sampling method for a small improvement in computational efficiency. Assigning a direction of polarization at creation is still necessary for having well defined reference frames, and necessary in the case of other polarization-dependent interactions taking place instead of Compton scattering. 

# Bibliography

[1] S Banerjee. Eee nuclear science symposium and medical imaging conference short course the geant4 simulation toolkit. 2013.

[2] David Bohm and Yakir Aharonov. Discussion of experimental proof for the paradox of einstein, rosen, and podolsky. Physical Review, 108(4):1070, 1957.

[3] GO Depaola. New monte carlo method for compton and rayleigh scattering by polarized gamma rays. Nuclear Instruments and Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated Equipment, 512(3):619–630, 2003.

[4] GEANT Collaboration. Geant4 physics reference manual. Version: geant4, 10(9), 2016.

[5] Michael D Harpen. Positronium: Review of symmetry, conserved quantities and decay for the radiological physicist. Medical physics, 31(1):57–61, 2004.

[6] Walter Heitler. The quantum theory of radiation. Courier Corporation, 1984.

[7] MHL Pryce and JC Ward. Angular correlation effects with annihilation radiation. Nature, 160(4065):435, 1947.

[8] Hartland S Snyder, Simon Pasternack, and J Hornbostel. Angular correlation of scattered annihilation radiation. Physical Review, 73(5):440, 1948.

[9] Chien-Shiung Wu and Irving Shaknov. The angular correlation of scattered annihilation radiation. Physical Review, 77(1):136, 1950.

**WiP**

