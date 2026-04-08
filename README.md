# Level_Detection_Circuit
I designed an electronic circuit for the measurement of the liquid level in a 275 cm container.
The project was realised in LTspice and OrCad.

## Key features ## 

* Sensor resistance domain: 1k-10k
* Level Indications (cm): < 50, 50 - 100, 100 - 150, 150 - 220, > 220

## Block Diagram ## 
  <img width="1004" height="693" alt="Screenshot 2026-04-08 204518" src="https://github.com/user-attachments/assets/78e84a6e-5bdb-4044-9101-8e078093ada6" />

  The circuit includes:
  * LEDs (different colors for different levels)
  * operational amplifiers: LT1013 (used for a current source), TL082 (used for comparators)
  * MOS transistor (for current source)
  * Resistors (E24 and E96 series)

 ## Circuit Schematic ## 
  <img width="981" height="449" alt="image" src="https://github.com/user-attachments/assets/c0f473ad-adbe-4da0-b246-0faf2e2f3cc6" />

 ## Simulations performed ## 

 * Transient
 * Parametric Sweep
 * Monte Carlo
 * Worst Case

  

