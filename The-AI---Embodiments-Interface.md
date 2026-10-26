Here is a log of an interesting discussion at HBRobotics.org. It focuses on the interfaces needed for an AI to talk to robots (a.k.a. embodiments).

**Contents:**

- [1. A wishlist for a home robot](#question-1)
- [2. A milk shake example](#question-2)
- [3. A minimalistic patrolling case](#question-3)

-------------

Here is how it started: https://groups.google.com/g/hbrobotics/c/EuKgqc7Rejk/m/_OzoI3ciBwAJ

Below are ChatGPT Q/A logs.

-------------

#### Question 1:
Here is a wishlist for a home robot. (long list attached from an [email](https://groups.google.com/d/msgid/hbrobotics/A2DDE451-1DE8-4AB4-8E21-1FE131531792%40gmail.com?utm_medium=email&utm_source=footer)).

Please scan the list and shortly describe which of the items can be better done by a modern home security and automation system. Assume that such system can have elements of AI like OpenCLAW.

**A:** 
https://chatgpt.com/s/t_6adeafb96dc48191a24b0c8c947d4c29

-------------

#### Question 2:
Consider a milk shake example, keeping in mind the wishlist analysis. 

Assumptions:

Home automation system is present, knowing where I am. It also knows where the milk shaking machine is.

The machine is fetcher-friendly, a fetcher robot (a.k.a. Smart Table) can dock to it and the machine places the cup on the tray.

The home AI interprets my voice command, makes a plan:
- for the fetcher to drive and dock
- for the machine, when ready, prepare the drink
- the house listens to feedback and plans the next phase 
- for the fetcher to undock and deliver

All commands and feedback are the subject of our discussion - the AI/embodiments interface.

Anything here that cannot be done with modern AI?

**A:** 
https://chatgpt.com/s/t_6adeb70ac6e48191bf4e463940a8220d

-------------

#### Question 3:
Let's consider a very minimalistic approach and a simple use case: 
- We don't have a smart home (no cameras, sensors, etc.), but we have a floor plan (rooms have names like kitchen,
living room, music room, bedroom, etc.)
and a single robot capable of safely navigating Nav2-style. 
- There is a house AI system.

We want it to plan random patrolling sequences around the house.
Each sequence starts and ends at the dock.

Describe the overall architecture, focusing on the AI/embodiment interfaces

**A:**
https://chatgpt.com/s/t_6adf6f936d888191ad21fed2abccdd6a

-------------

#### Question 4:

**A:** 

-------------

#### Question 5:

**A:** 

-------------

#### Question 6:

**A:** 

-------------

#### Question 7:

**A:** 

-------------

#### Question 8:

**A:** 

-------------

#### Question 9:

**A:** 

-------------

#### Question 10:

**A:** 

-------------

#### Question 11:

**A:** 

----------------

**Back to** [Home](https://github.com/slgrobotics/articubot_one/wiki)

