# FIXED Q TARGET

Our environment

    [ A ] → [ B ] → [ C ] → [ Goal ]

The agent starts at A and wants to reach Goal.

Assumptions:

    - Moving Right gives reward 0.
    - Reaching Goal gives reward +10.
    - Discount factor \(\gamma=0.9\).
    - Target Network updates every 3 training steps.
    - We'll focus on the Right action to keep things simple.

Initially, create two networks
We create:
1. Main Network: learns continuously.
2. Target Network: calculates targets and stays frozen temporarily.
Initially, both networks have identical weights.

Initial Q-values

    State   	Main Network	  Target Network
     A	           5	              5
     
     B           	 8               	8
     
     C	          10	             10
     
     Goal	         0               	0

### Training Step 1
The agent takes the transition:

    [ A ] → [ B ]

Reward = 0.

We calculate the target using the Target Network:

$$
Target(A) = 0 + 0.9 \times Q_{\text{target}}(B)
$$

$$
= 0 + 0.9(8) = 7.2
$$

Our Main Network currently predicts:

$$
Q_{\text{main}}(A) = 5
$$

So the Main Network learns to move its prediction towards 7.2.

Suppose after updating its weights, the values become:

    State	    Main Network	  Target Network
    A	          6	                  5
    B	          12                 	8
    C	          14                	10
    Goal      	0	                  0

Notice: Main Network's Q(B) changed from 8 to 12.

But Target Network's Q(B) is still 8.

### Training Step 2

Now suppose the agent takes:

    [ B ] → [ C ]

Reward = 0.

Calculate the target for B using the Target Network:

$$
Target(B) = 0 + 0.9 \times Q_{\text{target}}(C)
$$

$$
= 0.9(10) = 9
$$

Main Network currently predicts Q(B) = 12.

It learns to move its prediction towards 9.

Suppose after training:

    State  	Main Network	 Target Network
    A	       6	             5
    B	      10	             8
    C	      16	            10
    Goal  	0	               0

Again, the Target Network doesn't change.

### Training Step 3

Now the agent takes:

    [ C ] → [ Goal ]

Reward = +10.

Because Goal is terminal:

$$
Target(C) = 10
$$

Main Network currently predicts Q(C) = 16.

It learns towards 10.

Suppose after training:

    State	Main Network	Target Network
    A	     6              	5
    B	    10	               8
    C	    12	              10
    Goal	0               	0
    
Three training steps are complete.

Now copy the weights!

We copy the entire Main Network into the Target Network:

$$
\boxed{\theta^- \leftarrow \theta}
$$

Now:

    State	    Main Network	   Target Network
    A	         6	               6
    B	        10	                10
    C	        12	                12
    Goal	    0                   	0

### Training Step 4

The agent again takes:

    [ A ] → [ B ]

Reward = 0.

Now we calculate the target using the updated Target Network:

$$
Target(A) = 0 + 0.9(10)
$$

$$
\boxed{Target(A) = 9}
$$

Main Network currently predicts Q(A) = 6.

It now learns towards 9.

Suppose the updated values are:

    State	     Main Network     	Target Network
    A	          7                    	6
    B	         11	                   10
    C	         13	                   12
    Goal      	0	                    0
    
The Target Network remains frozen again.
