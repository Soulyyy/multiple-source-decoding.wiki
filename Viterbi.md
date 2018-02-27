# Viterbi Algorithm #

The Viterbi algorithm is a dynamic programming algorithm that finds  
the most probable decoding sequence. 

## Input parameters ##
Observation space - the set of all possible encoded values  
State space - the set of all initial values  
Initial probabilities - starting probabilities  
Observations - the encoded string  
Transition matrix - Probabilities of seeing one state after the other  
Emission matrix - probabilities of encoding x to y

##Computing Transition and Emission ##

The main difficulty here is that we are actually working with en error rate
on the states.  
The initial vector is sent over a noisy channel, causing errors with probability p.  

To compute transitions of observing S<sub>n</sub> after S<sub>m</sub> we note that the head  
has moved exactly once. This means that the last number of S<sub>n</sub> will be the first  
number of state S<sub>m</sub>. This means that the probability of a match in the the first element  
is p and uniformly random in the other places. This is due to the assumption that input can be  
uniformly random.  

For computing emissions, we check all the states again. This time we have all state values  
with a probability of bit mismatch. So, we compute the probabilities for each state mismatch.  
So, the correct encoding probability for n=2 is 1 - 2p - p^2. For arbitrary length it is  
a sum of 1 - np - (n-1)p^2 - ... - p^n.