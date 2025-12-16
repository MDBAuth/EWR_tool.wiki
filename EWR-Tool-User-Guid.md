# Introduction
## EWR assessment method 
The EWR_tool contains the standalone Python package called py-ewr. This Python package takes daily flow data in the form of observed flows or modelled scenario flow data. It then accesses the EWR parameter sheet to look for all the EWRs available at the sites that were loaded in with the flow data and calculates the achievement of each applicable EWR using the supplied flow time series. This calculation involves a number of statistics outlined in the EWR assessment categories section of this document. When using the installable py-ewr package or jupyter interface, EWR results are provided via 6 Pandas dataframes. These are described in more detail below. The EWR tool is version controled via open source GitHub repository.  

<img width="306" height="182" alt="EWR Tool work flow" src="https://github.com/user-attachments/assets/d8ea0ba8-8237-4137-a035-83439fd46bd7" />

