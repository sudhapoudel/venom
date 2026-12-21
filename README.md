
# Snake Venom Simulation 🐍
### BSCI432 | Group 3

An agent-based simulation built with **NetLogo 7.0.4** that explores how tissue cells and the immune system respond to cytotoxic snake venom.
-----

## I. Introduction 🧬 

This simulation focuses on how cytotoxins from snake venom affect tissue cells and how the immune system responds. It depicts the interactions between three primary components:

- **Venom:** Damages tissue cells.
- **Antibodies:** Tag venom toxins.
- **Macrophages:** Clear toxins that have been tagged.

The model was developed using **NetLogo 7.0.4**.

**To run the simulation:**
- Open `code_v10.nlogox` in [NetLogo](https://ccl.northwestern.edu/netlogo/).
- Alternatively, upload the file to [NetLogo Web](https://www.netlogoweb.org/).

## II. Setup & Instructions ⚙️

1. Adjust the simulation sliders to your desired parameters.
2. Press `setup` to initialize the model.
3. Press `go` to start the simulation.
4. Use `inject venom` and `inject antivenom` at any time to introduce additional **venom** or **antivenom**.

**The simulation stops when either:**
- All tissue cells have died.
- All venom toxins have been eliminated.

## III. Agents & Behaviors 🔬

| Agent | Appearance | Behavior |
|:---|:---:|:---|
| **Cell** | 🟢 Green circles | Stays in place. Loses health when hit and dies at 0 health or when reaching `max-age`. |
| **Toxin** | 🔴 Red sad faces | Wanders randomly and damages nearby cells. Weakens with each hit and over time. |
| **Antibody** | 🔵 Blue bugs | Produced by healthy cells (health ≥ 50). Tags one toxin before being used up. |
| **Macrophage** | 🟠 Orange cow | Moves toward tagged (yellow) toxins and destroys them. |

## IV. Simulation Parameters 🎛️

The following sliders control the behavior and populations of each agent:

| Group | Parameters |
|:---|:---|
| **Cells** | `num-cells`, `max-age` |
| **Venom** | `num-toxins`, `venom-potency`, `max-toxin-attacks`, `toxin-speed`, `attack-range`, `toxin-decay-rate`, `inject-venom-amount` |
| **Antibodies** | `num-antibodies`, `antibody-speed`, `antibody-range`, `antibody-production-rate`, `antibody-degradation`, `max-antibody`, `inject-antivenom-amount` |
| **Macrophages** | `num-macrophages`, `macrophage-speed`, `macrophage-range` |

**Key parameters:**
- `venom-potency`: Determines the amount of damage inflicted per hit.
- `max-toxin-attacks`: Determines how many hits a toxin can land before it runs out.

## V. Outputs & Measurements  📊

The simulation monitors:
- **Living Cells:** Number of surviving tissue cells.
- **Living Toxins:** Number of active venom toxins remaining.
- **Average Cell Health:** Average health of the surviving cells.

Additionally, the simulation generates plots measuring:
1. **Population Over Time**
2. **Average Cell Health Over Time**

Venom lethality is evaluated based on the number of surviving cells and their overall health.

## VI. Experiments Using BehaviorSpace 🧪

BehaviorSpace experiments sweep `venom-potency` across different values and record cell counts over time.

Additional experiments can be configured by:
- Setting the number of simulation runs.
- Testing different parameter values and ranges.
- Exporting experimental results to an Excel file.

The exported data provides quantitative measurements of how different variables affect cell health, toxin populations, and other simulation outputs.

Use the `profile` command to measure the execution time of individual procedures.

## 🤖 VII. AI-Assisted Development

AI tools, including **Claude** and **ChatGPT**, were used throughout the development process to support:
- NetLogo code development and refinement.
- Debugging and troubleshooting simulation behaviors.
- Exploring agent interactions and biological mechanisms.
- Improving code organization and documentation.

AI tools served as development resources to support the implementation and refinement of the simulation.

## VIII. Model Limitations ⚠️

The simulation does not currently account for:
- Neurotoxins
- Hemotoxins
- Myotoxins
- Immune memory (prior exposure)

Although these mechanisms are not included, the model maintains its primary focus on observing how cytotoxic venom affects tissue cells and the immune response, particularly the interactions between venom, antibodies, and macrophages.

## IX. References 📚

- [Repressilator 1D – NetLogo](https://www.netlogoweb.org/launch#https://www.netlogoweb.org/assets/modelslib/Sample%20Models/Biology/Repressilator%201D.nlogox)
- [Bacterial Infection – NetLogo](https://www.netlogoweb.org/launch#https://www.netlogoweb.org/assets/modelslib/Sample%20Models/Biology/Evolution/Bacterial%20Infection.nlogox)
- [Cell Culture in NetLogo (arXiv:1808.09499)](https://arxiv.org/pdf/1808.09499)


## 🎥 Simulation Demo

Watch the video demonstration to see the simulation in action, including venom injection, antibody tagging, macrophage activity, and changes in tissue cell health.
▶️ **[placeholder link here]**


---

## 👥 Authors
Joey, Julian, Abby, Charles, Sudha

---

**BSCI432 | Group 3**  
*Developed using NetLogo 7.0.4*
