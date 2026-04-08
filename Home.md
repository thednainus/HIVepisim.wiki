# Network simulations for HIV in San Diego:

We used the R package [EpiModel](https://github.com/statnet/EpiModel) to simulate networks based on MSM (men who have sex with other men) population in San Diego, USA. We used an agent based simulation to keep information on who infected whom. The final goal of our simulations was to obtain transmission matrices that we converted to phylogenetic trees. Phylogenetic trees were then used in phylodynamic analyses to estimate parameter of interest.

* By installing this R package, you will find functions to simulate networks for MSM to understand HIV infections. The model framework implemented in described in the [supplementary material](https://links.lww.com/QAD/D87) of our [paper](https://journals.lww.com/aidsonline/fulltext/2024/05010/assessing_transmission_attribution_risk_from.9.aspx). 

* I used three different High-Performance Computing (HPC). For scripts used with the Imperial College London clusters can be found in this [directory](https://github.com/thednainus/HIVepisim/tree/master/Analyses/Imperial_College_Cluster); for the [OSG](https://osg-htc.org/) cluster, you can find it [here](https://github.com/thednainus/HIVepisim/tree/master/Analyses/OSG_cluster); and the scripts used with XSEDE cluster can be found [here](https://github.com/thednainus/HIVepisim/tree/master/Analyses/XSEDE_cluster).
These analyses are very computationally intensive, so we used more than one cluster to split the computational efforts.

* The directory [Testing Data](https://github.com/thednainus/HIVepisim/tree/master/Analyses/Testing_data) comprises the values used for individuals that were tested for HIV in our simulations.

* The directory [post_diagnosis](https://github.com/thednainus/HIVepisim/tree/master/Analyses/post_diagnosis) contain a R scripts to plot the results of the best runs. That is, the runs with best fit to the HIV real data for San Diego.


