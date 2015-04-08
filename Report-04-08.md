# Hour Summary #

| Name             | Alone    | Group | Total   |
|:-----------------|---------:|------:|--------:|
| Xi Han           |     12   |     8 |    20   |  
| Seimei Matsusaki |     10   |     8 |    19.5 |

# Group Contributions #

- Did the weekly meeting with the sponsor
- Discussed how to deal with 'category' attribute
- Discussed how to keep X/Y axises consistent
- Created a list of questions with answers

# Individual Contributions #

## Xi Han 

- **3 hr** Updated linking behavior
- **3 hr** Added customized category
- **3 hr** Added sorting on heatmap
- **2 hr** Refactoring
- **1 hr** Updated website

## Seimei Matsusaki

- **2 hr** Implemented a function to find the maximum value(s) out of the dataset
- **0.5 hr** Fixed the decimal point issue
- **0.5 hr** Preprocessed the dataset ('category' attribute)
- **2 hr** Changed the size of GPLOM from 3x3 to 4x4
- **1 hr** Fixed label issues (e.g., use \u2265 instead of <= )
- **1 hr** Modified the design of barcharts
- **3 hr** Bug fix & Tweaks


# Discussion #
How to show values of 'category' attribute in charts?  
Currently, we use integers instead of original values since space is very limited.  
  
We narrowed the 12 values down to 8:  

Original values (Numbers represent the frequency of each value in the dataset):  
Sports: 11  
Film_Animation:34  
News_Politics:15  
Entertainment:31  
Comedy:25  
Music:32  
People_Blogs:36  
  
/* The following values were grouped together as 'Others' */  
Howto_DIY: 6  
Pets_Animals: 7  
Autos_Vehicles: 1  
Gadgets_Games: 3  
Travel_Places: 1  
  
New values:  
1. Comedy  
2. Entertainment  
3. Film & Animation  
4. Music  
5. News & Politics  
6. People & Blogs  
7. Sports  
8. Others  