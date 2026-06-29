## Beyond Human Eyes: Statistical Detection of True UFO Anomalies

### 📌 Project Overview

This project investigates whether the observed patterns in UFO sightings reflect genuine anomalous phenomena or merely human observational behavior. By analyzing the National UFO Reporting Center (NUFORC) database spanning U.S. records from 1990 to 2023, this study systematically quantifies and removes human observational biases such as sky darkness, seasonality, and latitude.

### 👥 Team Members

* Joonoo Kwak


* Sehwan Cheon


* Jungwoo Choi



### 🔍 Core Research Question

"What factors drive UFO sighting report counts, and after statistically removing human observational bias (solar elevation, season, latitude), what genuine anomalous signals remain?"

### 🚀 Methodology

* **Phase 1: Time-Series Analysis:** Established the baseline structure using Spectral Analysis, STL decomposition, Fourier regression, and SARIMA modeling, which revealed a strong 12-month seasonal cycle peaking in summer evenings.


* **Phase 2: Quantifying Bias:** Constructed a regression model to isolate the effects of sky darkness (solar elevation), state-level climate baselines (latitude), and seasonal variations on reporting frequencies.


* **Phase 3: Re-Analysis After Bias Removal:** Applied Phase 1 techniques to the debiased residuals. Results showed that 67-82% of the seasonal variation was mathematically driven by human observational conditions rather than actual phenomena.


* **Phase 4: Recommendations:** Proposed a paradigm shift in UAP monitoring from reactive, observer-dependent civilian reporting to continuous, automated detection networks.



### 💡 Key Findings

* **The Observational Illusion:** The majority of the annual cycle in UFO reporting is an artifact of human behavior, such as more people being awake and outdoors during summer nights.


* **Identifying True Anomalies:** After fully debiasing the dataset, the Phoenix Lights incident (Arizona, March 1997) successfully survived as a highly anomalous signal $(z > 2)$ without a clear behavioral explanation, validating the pipeline's ability to filter out noise and preserve genuine events.



### 🛠 Tech Stack & Libraries

* **Language:** R


* **Key Packages:** `lubridate`, `suncalc`, `forecast` (auto.arima)


  
### 📥 Downloads 
* [Final Presentation (PPT) - Google Drive]([여기에 복사한 링크 붙여넣기](https://drive.google.com/file/d/1oJuqJ024Y4aBkw2L2cADZWDZg23R3gcp/view?usp=sharing
))
