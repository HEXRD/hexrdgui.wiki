# Geometric Model
The geometric model in hexrd consists of 5 fundamental coordinate systems interconnected by affine transformations.

# Beam Configuration {#firstchap}
The propagation direction of the incident X-ray beam can be specified several ways in the GUI:
1. Using spherical coordinates;
2. By specifying the X-ray source location; or
3. By specifying the propagation vector directly.

On the `hexrd.instrument.HEDMInstrument` class, the `beam_vector` is stored as the unit propagation vector, with `source_distance` defaulting to `np.inf` (_i.e._, perfect collimation).

![image](https://user-images.githubusercontent.com/1154130/199340007-d583324c-9e49-4c69-8b63-76d7906a4cb1.png)
### Figure 1: Schematic of the X-ray source position and spherical angle definition in hexrd.  Before you get angry, be aware that the convention was chosen so that most configurations were far from the $\psi=0$ degeneracy, which causes numerical issues in an optimization context.

# Sample Frame (_a.k.a._ "Osciallation Stage")
The sample frame is primarily used in the X-ray microscopy setting, although there are occasions where specifying a non-trivial sample orientation is advantageous (_e.g._, reflection geometry, gas gun experiments).  `{#firstchap}`

# Crystal Frame


