# 1690-Final-Clustering-Simulation
Applying the DMOC methods to synthetic energy data for my STAT 1690 final project.

## Goal
The goal of this repository is to implement the method outlined in Decision-making Oriented Clustering: Application to Pricing and Power
Consumption Scheduling by Zhang et. al. for the Real Time Pricing (RTP) application. Then, I aimed to apply the clustering method to a small simulation study. The plan for the simulation study was to assess the applicability of the new clustering method to skewed data and data of larger variation by generating consumer satisfaction parameters from different distributions, rather than continuing with the papers random sample from a uniform distribution [2,3]. To measure the success of the new method (DMOC), I plan to compare the optimality gap introduced by DMOC and K-means clustering (KMC) when applied to the same data. Multiple simulations of the study should be done to confirm any superiority in optimality gaps is not due to chance. Below, I will discuss some bugs that impeded my work, and I will share how to use the repository.

## Outline and Repository Use
All code needed to run the data generation, DMOC implementation, testing, and simulation are found in the gen_data_final.ipynb notebook. The notebook is split into 8 code chunks. 
1. Read in the first code chunk to load the necessary libraries! The random seed will be set later to 123 when doing the data generation, per the suggestions in the paper "Using simulation studies to evaluate statistical methods" by Tim P. Morris, Ian R. White, and Michael J. Crowther.

   numpy
   pandas
   scipy
   matplotlib.pyplot
   
3. Data Generation Functions - functions gen_data() and get_simulate_dataset(), set seed = 123

   gen_data(), takes in upper and lower bounds for data generation, the K number of customers, the T number of time slots, and the setting value. At later iterations, the setting value will be modifiable to allow for other data generation scenarios, the function returns a synthetic dataset of customer satisfaction parameters to be clustered

   get_sumulate_dataset(), takes in the settings of gen_data() and the additional n_sims setting, this function will call gen_data n_sims times and return a dataframe of the compiled simulated data
4. Parameter Settings - no functions, this code chunk sets all of the arguments to the trial settings! These may be updated later on, but are a good place to look for test cases.

5. Helper Functions - functions get_load(), util(), total_load()

   get_load returns the load for a given price profile, time, and consumer satisfaction score per equation 8 in the paper

   util corresponds to the benefit function from equation 9 in the paper

   total_load returns the total energy load for all customers at the given time, it calls get_load() to complete this calculation

6. Define Clustering Methods - functions: kmc(), dmoc()

   kmc takes in x_rep_pts (the initialized random representative decision points), g_data (the consumer satisfaction data), Q int (max number of updates or iterations) and M (number of clusters). The function is mostly used to format the built in k means function and ensure it is running over the transposed data for the purposes of the simulation.

   dmoc takes in the same parameters as kmc - the function prints the final representative decision points, the cluster assignments, the number of updates, the reason for stopping, and the number of clusters and decision points that were no longer updating at the termination of updates. Please note there are some issues with the tracking of decision point updates, so these values should not be used in analysis as the program currently stands. The function stores and returns the objective values calculated after each update, which are called on later on in the repository.

7. Run Implementation - for this code chunk to run, all prior code chunks must be run first, this code generates data and clusters it with the kmc and dmoc methods

8. Test Cases and Indexing Py - look here for some test cases used to look at potential edge cases and issues with indexing in python. This code chunk also holds previous iterations of the code implementation.

## Simulation and Settings
Time constraints limited the scope of my simulation. However, plans for future simulation based on the supplied code are outlined below:

setting 1: standard data generation

* lb_g = 2, ub_g = 3, K = 5, T = 4, data generated from a uniform distribution from 2, 3

setting 2: skewed data generation
* data generated from a log normal distribution with mean 3, sigma 1

setting 3: large variation in data
* lb_g = 1, ub_g = 10, data are still generated from a uniform distribution

## Prediction
When comparing the optimality gap of the DMOC and the KMC on the three settings, I expect the DMOC to perform better and have a smaller optimality gap because it will be able to vary better to fit the data.  

## Bugs
There are issues tracking the cluster updates and the decision point updates. Similarly, the current implementation finds and gets stuck in local optimums. The implementation of the x inequality constraint should be updated in future versions of this repository. 

## Next Steps
Though there are many bugs with the implementation, the current code - especially blocks 5 and 6 - highlight how the DMOC method can be applied to relevant applications. To better carry out the simulation and implementation, next steps should focus on the follwoing:
1. Update the x inequality constraint
2. Trace through additional test cases by hand and by algorithm
3. Add additional simulation settings
4. Plot clustering results with larger simulations and larger sample sizes, note my clustering is based on time rather that customers and time to create a simpler implementation, so sample sizes will need more time slots

After these steps, even more work can be done based on this project. 
