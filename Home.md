### Abstract
Photon pairs stemming from an annihilation event which undergo Compton scattering, are correlated in their azimuthal scattering angle. Within the Monte-Carlo framework Geant4 there is no model which takes into account the effects that quantum entanglement of annihilation photons has on Compton scattering. Thus, Geant4 simulations do not yield the theoretically predicted scattering angle correlation. Within this project, a model was developed in Geant4 to describe the Compton scattering of annihilation photon pairs accounting for their entanglement. This model was validated using a simple geometry, yielding a distribution of correlated scattering angles in agreement with the theoretical prediction. 

# Scattering of coincident photons

## Compton scattering

Compton scattering consists of an elastic collision between an incident photon and a charged particle (usually an electron), resulting in the deflection of the photon by an angle $\theta$ from it's original direction and a decrease in energy of the photon. The energy difference is carried away by the recoiling charged particle.

The differential cross section of photons undergoing Compton scattering on an electron is given by the Klein-Nishina formula

$$\frac{d\sigma}{d\Omega} = \frac{r_{e}^2}{2} \left( \frac{E_{f}}{E_{i}} \right)^{2} \left[ \frac{E_{f}}{E_{i}} + \frac{E_{i}}{E_{f}} -\sin^{2} \theta \right],$$

where $r_{e}$ is the classical electron radius, $E_{i}$ and $E_{f}$ are the energies of incident and scattered photon, respectively, and $\theta$ is the scattering angle. The energy of the scattered photon depends on the incident energy and the scattering angle

$$\frac{E_{f}}{E_{i}} = \frac{1}{1+\gamma (1-\cos \theta)},$$

where $\gamma = \frac{E_{i}}{m_{e}c^{2}}$ is the ratio of incident energy of the photon and the rest energy of the electron $m_{e}c^{2}$. Thus, the Klein-Nishina differential cross-section can be rewritten as a function of $\gamma$ and $\theta$

$$\frac{d\sigma}{d\Omega} = \frac{r_{e}^2}{2} \frac{1}{\left[ 1+\gamma (1-\cos \theta)  \right]^{2}} \left( 1+\cos^{2} \theta +  \frac{\gamma^{2} (1-\cos \theta)^{2}}{1+\gamma (1-\cos \theta)} \right).$$

The differential cross section is shown in figure \ref{fig:kleinNishina} for photons of 511 keV, i.e., for the case that $\gamma$ equals unity. For unpolarized photons, scattering over the azimuthal angle has unifrom probability. 

<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/36526008-5468-42ab-8f73-56f46fd7c338" alt="Figure 1: Differential cross section for Compton scattering of 511 keV photons over the scattering angle θ." align="center" width=50% height=50%> 

## Polarization of photons

Pair theory, as proposed by Dirac in 1930, predicts that a positron-electron annihilation pair have zero net angular momentum. In order to conserve angular momentum, the 511 keV photons that are produced in an annihilation event will have orthogonal linear polarisations, in addition to their opposite momentum.

A photon with definite momentum and polarization is in a pure quantum state and can be described completely in terms of a wavefunction (\citep{harpen2004positronium}),

$$\ket{\Psi} = e^{i(\mathbf{k \cdot r}-\omega t)}\ket{\mathbf{\hat{\mathbf{\epsilon}}}},$$

where $\mathbf{k}$ is the momentum, $\mathbf{r}$ is the position, $\omega$ is the frequency, $t$ is the time and $\mathbf{\hat{\mathbf{\epsilon}}}$ is the polarization vector. 

The Klein-Nishina equation was adapted to account for polarized photons (\cite{heitler1984quantum}), yielding

$$\frac{d\sigma}{d\Omega} = \frac{r_{e}^2}{2} \left( \frac{E_{f}}{E_{i}} \right)^{2} \left[ \frac{E_{f}}{E_{i}} + \frac{E_{i}}{E_{f}} -2\sin^{2} \theta \cos^{2} \phi \right],$$

where $\phi$ is the angle between the plane of scattering and the direction of polarization of the incident photon.

The shape of this cross-section is shown in figure \ref{fig:kleinNishinaPol}. The dependence on the polar scattering angle $\theta$ remains similar to the unpolarized case. However, there is a higher probability for linear polarized photons to scatter at a 90° azimuthal angle with respect to the polarization vector of the incident photon.

IMAGE

This dependency on polarization is valid for a single photon with linear polarization. In itself, this result is not very useful considering an incident photon with a random direction of polarization, which results in a likewise random azimuthal angle. However, due to the correlated polarization between the two annihilation photons, the azimuthal scattering angles also exhibit a correlation. 

Considering the intitial 90° seperation between the polarisation of the two annihilation photons, and the fact that scattering most likely occurs at an azimuthal angle of $\phi = \pm 90°$, the most likely seperation in azimuthal scattering angle between the two scattered annihilation photons, is also $\Delta \phi = \phi_{1} - \phi_{2} = \pm \ 90°$. 

Figure \ref{fig:asymmetryRatios_polVsQE} shows the asymmetry ratio $\rho = \frac{N_{\Delta\phi=\pi/2}}{N_{\Delta\phi=0}}$, the ratio between coincidences scattered with 90° seperation and 0° separation in the azimuthal angle of the scattered annihilation photons. $\rho$ is plotted with respect to the polar angle $\theta = \theta_{1} = \theta_{2}$, for the case that both photons are scattered under the same polar angle. The maximal asymmetry ratio of $\rho = 1.63$ is found at a polar angle of $\theta = 82°$.

IMAGE

However, these theoretical predictions do not agree with experimental results. Measurements carried out by \cite{wu1950angular} resulted in an asymmetry ratio of 2.04 +/- 0.08 for a scattering angle of approximately 82°. Note, however, that this ratio does not represent the maximum possible value due to geometrical limitations. 

## Quantum entanglement of photons

In the previous section the correlation between the azimuthal scattering angles of the two annihilation quanta was calculated describing each photon by a wave function, respectively, with the boundary condition of orthogonal polarization. Such a description is valid for individual photons with known polarization. In the case of an annihilation, however, the polarization of both photons is not known (while the condition of conservation of net angular momentum holds). Thus, the quantum state of the two individual annihilation photons cannot be described independently. They can only correctly be described by a wave function that is a superposition of the states of the individual particles within the quantum entangled system, i.e., (\citep{harpen2004positronium}),

$$\ket{\Psi_{pair}} = \frac{1}{\sqrt{2}} \left[\ket{\hat{\bm{\epsilon}_{a}}(1)}\ket{\hat{\bm{\epsilon}_{b}}(2)} - \ket{\hat{\bm{\epsilon}_{b}}(1)}\ket{\hat{\bm{\epsilon}_{a}}(2)}\right] \times \left[e^{i(\mathbf{k \cdot r}-2\omega t)} - e^{i(-\mathbf{k \cdot r}-2\omega t)}\right],$$

where $\mathbf{r} = \mathbf{r_{1}}-\mathbf{r_{2}}$, and $\hat{\epsilon}_{a}}$ and $\hat{\epsilon}_{b}}$ are orthogonal polarization vectors. The two photons with momenta $\mathbf{k}$ and $-\mathbf{k}$ are denoted with $1$ and $2$. The polarization of both photons remains unknown, until the measurement of the polarization of one of the photons results in the other having perpendicular polarization (i.e., the collapse of the wave function). 

Based on such an entangled wave function, both \cite{snyder1948angular} and \cite{pryce1947angular} derived the double differential cross-section for scattered annihilation radiation, yielding

$$\frac{d\sigma^{2}}{d\Omega_{1}d\Omega_{2}} = \frac{k_{1}^{2}k_{2}^{2}\left( \gamma_{1}\gamma_{2}-\gamma_{1}\sin^{2}\theta_{2}-\gamma_{2}\sin^{2}\theta_{1}+2\sin^{2}\theta_{1}\sin^{2}\theta_{2}\sin^{2}\Delta\phi \right)}{4\pi^{2}k_{0}^{4} \left( \frac{40}{9}-3 \log3 \right)^{2}},$$

where $k_{i}$ is the momentum of the scattered photon $i$, $k_{0}$ is the momentum of the incident photon(s), $\gamma_{i} = \frac{k_{i}}{k_{0}}+\frac{k_{0}}{k_{i}}$, and the index $i \in \left\lbrace 1,2 \right\rbrace$ denotes the two annihilation photons.

The asymmetry ratio emerging from equation \ref{eq:doubleDiffCross} is also shown in figure \ref{fig:asymmetryRatios_polVsQE}. The maximum remains at an angle of $\theta = \theta_{1} = \theta_{2} = 82°$, but the effect is larger compared to the results obtained from equation \ref{eq:kleinNishinaPol}, reaching a maximum of 2.84. Equation \ref{eq:doubleDiffCross} predicts an asymmetry ratio of 2.0 for the expreimental setup of \cite{wu1950angular} (taking into account geometrical effects), which is within the measurement uncertainty. The differences between different approaches to the angular correlation of scattered annihilation radiation are further discussed in \cite{bohm1957discussion}. 

Figure \ref{fig:asymmetryRatioQE} shows the asymmetry ratio as a function of both $\theta_{1}$ and $\theta_{2}$. For different polar scattering angles, i.e. $\theta_{1} \neq \theta_{2}$, $\rho$ remains larger than 1.5 for any angles $\theta_{1}$ and $\theta_{2}$ between roughly 54° and 112°. Assymetry ratios larger than 2 are found for $\theta_{i}$ between 62° and 100°, and larger than 2.5 between 72° and 92°.

IMAGE

Figure \ref{fig:kleinNishinaQE} shows the probability distribution for both scattered photons to have a seperation $\Delta\phi$ in azimuthal angle at identical polar angles, i.e. the normalized equation \ref{eq:doubleDiffCross} for $\theta = \theta_{1} = \theta_{2}$. Scattering at small polar angles is almost an order of magnitude more probable than at polar angles for which the effects of the azimuthal seperation become relevant. Scattering for which $\rho > 1.5$ around $54° < \theta_{i} < 112°$ only makes up approximately 13.4\% of all Compton double-scattering events. 

In practice, most detector designs will not yield a high scattering angle resolution. The probabilities calculated for a couple of scattering angle intervals are given in table \ref{tab:dPhiProb}. The probability for obtaining a $\Delta\phi$ of $90° \pm 45°$, $90° \pm 15°$ and $0° \pm 15°$ are given for polar scattering angle intervals of different magnitude centered around 90°. While not explicitly added, the same probabilites apply for $\Delta\phi + 180°$ due to the symmetry of the Klein-Nishina equation. 

TABLE

# Geant4

Geant4 (GEometry ANd Tracking) is a platform for simulating the passage of particles through matter using Monte Carlo (MC) methods. MC methods describe the numerical solution of an underlying problem by random sampling over a large number of repititions. Originally developed for high energy physics, the applications of Geant4 include accelerator, nuclear, space and medical physics. 

In Geant4 primary and secondary particles are tracked through a user-specified geometry until zero kinetic energy, where the production of secondary particles can be prevented or multiplied by a cut off value in terms of residual range (production cut). The interactions along the particle track are governed by the user-selected physics model, on which the simulation results are consequently strongly dependent. The workflow of Geant4 is outlined in figure \ref{fig:geant4Workflow}. 

<img src="https://github.com/PaulHeyes/entanglement-in-geant4/assets/143719605/e9f2835b-d410-48b6-b4b1-3a8af2e5f866" alt="Figure 5: Diagram of the rough workflow and main classes of the Geant4 toolkit. Image amended from Banerjee [2013]">

**WiP**


