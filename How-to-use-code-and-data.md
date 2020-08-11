Current code with the simulation function is found here:    
[IPM_vs_MPM.Rmd](https://github.com/DenverBotanicGardens/Seed_Harvest_Modeling/blob/master/IPM_vs_MPM.Rmd)  

Data example for IPM is here:     
[Sclerocactus glaucus formatted as year 1 and year 2](https://github.com/DenverBotanicGardens/Seed_Harvest_Modeling/blob/master/size_scgl.Rda)    
You can download the 'raw' data and save as an .Rdata file and change my code in the first chunk of the IPM_vs_MPM.Rmd working directory from "C:/Users..." to the folder where you've saved the data. 

Data examples for MPM are here:     
[COMPADRE download ](https://compadre-db.gettingbuilt.net/Data/Compadre)       
and from the Ellis et al. 2012 Matrix population models from 20 studies of perennial plant populations saved in the GitHub:     
[Transition matrices for the 20 species](Mx_all)      
[Transition matrices without fecundity for 20 species](https://github.com/DenverBotanicGardens/Seed_Harvest_Modeling/blob/master/TMx_all.Rda)     
[Vector of observed stage structures (counts in each stage)](https://github.com/DenverBotanicGardens/Seed_Harvest_Modeling/blob/master/Nx_all.Rda)     
Download the 'raw' data of each of these, save in a folder to which you set your working directory. *If running code in Rmarkdown (the chunks) instead of an R script, the working directory will only be set for that chunk and will reset elsewhere. 
