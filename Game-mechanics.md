## Environment characteristics and phenomena - Each characteristic influences life cell according to their genes and another characteristics
### 1. Humidity range of units from -100 to 100
### 2. Food
## * Phenomena
### 1. Radioactive cloud
## Cell: genes, they have range of units from -100 to 100
#### 1. moisture-lovingness
#### 2. Radioactive resistance 
## Dividing and living of cells
### 1.Rules of dividing in matter of number of neighbors are the same as in Game of life. 
### 2. Each cell passes its genes to neighbors. How wide its genes are distributed depends on humidity parameter. We have 3 stages: bad stage - cell gives genes only to 4 neighbors by edge. normal stage: everyone around cell. Perfect stage: everyone around cell + 4 cells at the distance of 2.
### 3.When new cell is born, It is given mean value of parent genes. After that there is a chance of mutation. Each parameter can change its value in range -3 to 3 points. 
### 4. What stage is now is decided looking at abs. value of the difference between humidity and humidity lovingness. If difference < 10 then stage 3. 10< dif <40 - stage 2, >60 - stage 1.
### 5. In order to be born, ground cell has to have at least 2 points of food. If cell dies, it drops 1 point of food. If cell stays alive during one step, it consumes 2 points of food. 
### 6. Radioactivity kills cells if the difference between radioactivity and resistance > 50. Else it causes severe mutations in humidity gene and also resistance increases. If the difference < -50 then nothing changes, cell has immune to radiation
## Environment
### Humidity - Covers all map, Mostly with high rate of humidity.
### Radioactive cloud. Moves through map
### food. If ground has less then 20 points of food, 0.3 points is added each step.