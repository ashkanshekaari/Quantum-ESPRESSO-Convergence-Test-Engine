# Quantum-ESPRESSO-Convergence-Test-Engine
An automated graphical tool for performing and analyzing convergence tests in Quantum ESPRESSO, including cutoff energies, k-point meshes, smearing, mixing parameters, and SCF convergence thresholds. Supports serial and MPI execution.

[![https://doi.org/10.5281/zenodo.25418008](https://doi.org/10.5281/zenodo.25418008.svg)](https://doi.org/10.5281/zenodo.25418008)

**Version:** 1.0.0  
**Developer:** Ashkan Shekaari  
**ORCID:** [0000-0002-7434-467X](https://orcid.org/0000-0002-7434-467X)  
**License:** CC BY-ND 4.0

### Overview
Quantum ESPRESSO Convergence Test Engine automates systematic convergence tests essential for reliable electronic-structure calculations. It allows users to evaluate the effects of computational parameters on total energy and SCF convergence, helping identify optimal settings for accurate and reproducible simulations. Supports multiple test configurations and both serial and MPI execution.

### System Requirements

- Linux x86_64
- Quantum ESPRESSO

### Input Data
The engine requires a valid Quantum ESPRESSO SCF input file (e.g., scf.in) as the primary input. It automatically reads the system configuration and computational parameters, allowing users to select and configure the desired convergence tests.

### Output Results
For each convergence test, the engine generates a two-column data file named `<test_name>_test.dat`, containing the corresponding computational parameter and calculated total energy. These files can be directly plotted and analyzed using tools such as Gnuplot.

### Example Files
The `example` directory contains a sample Quantum ESPRESSO SCF input file (`scf.in`) for graphene, along with its corresponding pseudopotential file, ready to use for testing the engine.

### How to run
Make the executable file runnable and launch the application:

```bash
chmod +x QE_Convergence_Test_Engine
./QE_Convergence_Test_Engine
```

Alternatively, right-click the `QE_Convergence_Test_Engine` file and select **Execute** to launch the application.

Then, browse your SCF input file and the QE pw.x executable, click **Run**, and **Confirm**.

### Author
**Ashkan Shekaari, Ph.D.**
ORCID: https://orcid.org/0000-0002-7434-467X

### Video Tutorial
Watch the following video to learn how to use QE Band Structure Viewer:

[How_to_Run](https://github.com/user-attachments/assets/edf901b9-ab9c-4924-96ca-34b181989e49)















