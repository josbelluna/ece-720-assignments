FL: 
Input: Bug report, Code
Output: Ranked list

Top-N: 100 bugs: For 100 bugs we were able to detect a faulty method withing N rank.

AP per bug.
MAP: Mean across all bugs.
RR: 1/ranking

Bug #1: [m1, m2, m3], faulty: m2, m3
Bug #2: [m4, m5, m6], faulty: m10
Bug#3: [m7] 

P@2: 1/2
P@3: 2/3

AP = (P@1 + P@2 + P@3) / 2

MAP = mean AP for all


RR: 1/top ranking: 1/2
MRR: mean RR for all

Intuition: 
- Top-N: Care at certain extends of the rank.
- Accuracy at: Top-N (used on BR tracer paper)
- MRR: As a developer I'd like to find as fast as possible.
- MAP: Whether or not my FL is able to detect all the relevant items.


[m1] m1...m10