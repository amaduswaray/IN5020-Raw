# Haakon - Time and coordination
*Created:* 25-11-2022 15:46 

---

Time in DS sucks
- They are not synchronized

2 ways of having clocks that are introduced in this course.

**Logical clocks**
- This has 2 rules
	- It always has a simple time
		- As simple as local_clock +=1
	- .... 


**Vector clocks**
- "happened before"
-  A -> B is the same as A happended before B
- A -

Has 4 rules



**Vector clock vs logical clock**
- vector clocks works better for smaller systems
- When larger systems come in that require more time procerssing, then vector clocks is better