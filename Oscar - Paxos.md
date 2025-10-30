# Oscar - Paxos
*Created:* 22-11-2022 16:01 

---

Paxos is one og 

It specifies an agreement between a group of participants.
- This is crucial when one of the participants experiences a failure

 **Paxos has 3 roles**
 1. Client -  issues requests to the paxos system
 2. Proposer - Accepts the client request and publicizes it
 3. Acccptor - exectuutes the the agreeemt and records the state change
 4. Learner - Answers




**Simple overview of the algorithm**

![[Pasted image 20221122161006.png]]

