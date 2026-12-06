# MACS 401 Final Project: Fidalgo Bay PUA and Diatom Community Analysis
## Ava Arleo


### Goals 
The goal of my final project is to experiment with data visualizations and the time-series correlation tools that I will use for my MACS capstone. For this project, I will use a test dataset to simulate the data I will collect during Winter 2027. My capstone project, under the supervision of Dr. Karin Lemkau and Dr. Brady Olson, aims to answer the scientific question: What is the relative composition of the diatom population in Filago Bay, and which species are present during the highest peaks in Polyunsaturated Aldehydes (PUAs)? 

### Motivation
Diatoms are a ubiquitous group of phytoplankton that serve as a food source for many marine organisms and produce polyunsaturated aldehydes (PUAs) as a chemical defense (Leflaive & Ten‐Hage, 2009; Pohnert, 2000). PUAs have been shown to negatively impact the fecundity of copepod grazers and decrease the hatching success and survival of surf smelt, a vital forage fish (Kim et al., 2026; Leflaive & Ten‐Hage, 2009). Fidalgo Bay, an important smelt spawning ground (Haase et al., n.d.), is a target site for PUA and forage fish research because preliminary data have confirmed the presence of dissolved and particulate PUAs. 
To understand which diatom species may be producing PUAs in the bay and possibly impacting smelt populations, my capstone project is being supervised by Dr. Brady Olson and completed as part of Nikayla Jefferies' graduate thesis in Dr. Karin Lemkau’s lab. My final project for MACS 401 helps me get a head start on data analysis and visualization while I complete the necessary training to start data collection on the Leica iDM6000 inverted automated microscope. 

### Data
I will use a Western Washington University (WWU) Master’s thesis by Blair M. Paul to simulate my final dataset (Paul, 2010). The thesis is accessible through the WWU database [Mabel](https://mabel.wwu.edu/do/0ae15318-a8bb-4aac-811f-a9fe34ae8b0e#mode/2up) and my GitHub Repository [Fina Project Repo](https://github.com/Space-Pirate-Capt-Harlock/MACS401_Final_Project_Repo). I will specifically be using the total PUA concentration (fmol PUA/mL) data from Table 8 of the thesis and the relative diatom abundance (cell/mL) in tables from Appendix D. After I have begun playing with the data, I will make a judgment of whether values need to be made up to fill gaps in the thesis and assist with smoother practice. 

### Analysis Methods
Using Python’s date-time functionality, I will create time series to visualize temporal fluctuations in total PUA concentration and diatom biomass. Using the test data, I will experiment with different visualizations (such as scatter plots, stacked bar charts and line graphs) until I have a fleshed-out template that I can use for future data I collect. Lastly, I will use the Stats Model module to explore a linear regressions and non-linear regressions to determine if there is a relationship between PUA concentrations and the diatom species present. This will also help identify which species are present during peak PUA concentrations.

### Take Aways or Conclusions
During my project, I was able to create line graphs that display chlorophlyll or PUAs overtime. I was also able to create a stacked bar chart for species abundance (cells/mL) and scatter plots displaying the individual species abundance. I was also able to create a linear and non-linear regression with graphs using Stats Model and Seaborn. I was sucessful in using pytesseract to complete the OCR (optical character recognition) to add text over a scanned image PDF and make obtaining a test data set from a western thesis.

The topics that gave me the most difficulty was managing the pandas indexs, using PDF plumber, and figuring out how to do a non-linear regression. For indexes, it really helped me to learn you can use df.set_index(drop = false) if you want to keep the column while assigning it as an index. I also learned the difference betweeen a Range index and a datetime index, which can making graphing difficult. The issue with ranges is solved by remembering to save "df.set_index('Date', parse_dates=[]" back into the the original dataframe. However, I was unsucessful at using PDF plumber to harvest a test data set from a old WWU thesis because it involved a lot of python skills I still need to practice like loops. I decided to move on from PDF plumber and copy data over manually so I could focus on the aspects of the project that would help my future capstone data analysis. Lastly, I struggled to understand how to make a non-linear regression despite watching/reading multiple online tutorials and looking at the canvas regressions demo. I ended up using parts of the google AI suggestion in order to complete this part of my project. I believe my non-linear regression could use more polishing in the future if I were to use it for my project but I am unsure about what trends are present between PUAs and species. 
In the end, I learned a lot about graphing, manipulating data and statistical analysis in python. What I am completed in my final project with undoubtedly speed up my future data processing.


### References
Kim, J., Eisenlord, M. E., Cooper, W. J., Lemkau, K. L., Zinkgraf, M., Cobb, J., Clelland, G., & Olson, M. B. (2026). Deleterious effects of diatom-derived polyunsaturated aldehydes on early life stages of a marine forage fish. *Journal of Experimental Marine Biology and Ecology*, 604, 152221. https://doi.org/10.1016/j.jembe.2026.152221

Leflaive, J., & Ten‐Hage, L. (2009). Chemical interactions in diatoms: Role of Polyunsaturated Aldehydes and Precursors. *New Phytologist*, 184(4), 794–805. https://doi.org/10.1111/j.1469-8137.2009.03033.x

Haase, P. (n.d.). Surf Smelt Spawning in the Fidalgo Bay Aquatic Reserve: Findings from the analysis of twice-monthly samples taken from beaches, Jan 2013 – Dec 2018. *Department of Natural Resources*. https://dnr.wa.gov/sites/default/files/2025-03/aqr_ar_fb_csc_foragefish_report_2013_2018.pdf

Paul, B. M. (2010). Polyunsaturated aldehyde production by a temporally varying field assemblage of diatoms in the San Juan Island Archipelago: Can diatom metabolites affect microzooplankton grazing? (No. 693772709) [Master’s thesis, Western Washington University]. Mabel. 

Pohnert, G. (2000). Wound-activated chemical defense in unicellular planktonic algae. *Angewandte Chemie*, 39(23), 4352–4354. https://doi.org/10.1002/1521-3773(20001201)39:23&lt;4352::aid-anie4352&gt;3.0.co;2-u
