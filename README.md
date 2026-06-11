README
Problem

Given the initial bomb configuration and a time n, determine the state of the grid after n seconds according to Bomberman's planting and explosion rules.

Approach
If n = 1, return the initial grid.
If n is even, the grid is full of bombs.
For odd times greater than 1, the pattern repeats every 4 seconds.
Simulate one explosion and two explosions, then choose the correct state based on n % 4.
Complexity
Time: O(r × c)
Space: O(r × c)
