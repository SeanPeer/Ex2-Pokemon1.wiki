# The algorithm    
## 1 Enter game data -   
### 1.1 - Initialize the given graph for the game
### 1.2 - Initialize Pokemon Lists - (Location and Value)
### 1.3 -  Initialize the number of agents

## 2 Pokemon first  
### 2.1 Suitable for any fruit agent (according to the highest fruit value).  
### 2.2 Determine for each agent an initial location.  
### trajectory at the root of the rib and the target of the rib
### of the Pokemon.
  
## 3 Pokemon Matching  
### 3.1Waiting for all the agent to reach the nearest junction.
 ### From the second loop we &quot;stop&quot; them.    
### Matching Pokemon to each agent according to the following
### algorithm.  
### 3.2 Finding the most worthwhile Pokemon-agent
### Go through all the agents and check on all the Pokemons - 
### who Agent-Pokemon is better match.
### According to Dijkstra and other considerations.  
### 3.2.1 Remove the minimum pair from the list of agents and Pokemon  
### 3.3 If - Agent list is empty Continue to Return Else - 3.2.  

## 4 Route guidance -  
### 4.1 Matching the list of route nodes to each agent.  
### according to the match we made and their algorithm Dijkstra  

## 5 Sending the agent to the next junction  
### 5.1 If - time runs out – game over-ends game.  
### 5.2 If - one of the agents reached the fruit (finished track) - Return to 3.1  

### Else - Repeat 5