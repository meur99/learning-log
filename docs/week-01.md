# Week 1: Git, Shell, parametric CAD
*Dec 2026 · about 6.5 hours*

## Goals
- Develop fluency in git
- Increase shell usage for daily / repetitive tasks
- Learn parametric CAD 

## What I did
- **Shell:** First Lecture of The Missing Semester (completed), Terminus (completed), Bash Quest (levels 1–40, in progress). Can now write scripts to automate basic tasks.
- **Git:** Oh My Git (completed). Created `maze-solver-robot`, opened and squash-merged [my first PR](https://github.com/meur99/maze-solver-robot/pull/1).
- **CAD:** Rebuilt a motor plate with 10 variables, including slot_offset dependent on plate_w.  
![motor-plate-feature-tree](/media/motor-plate-feature-tree.png) ![motor-plate](/media/motor-plate.png)

## What surprised me / what I got wrong initially
- Git interactive rebasing can rewrite past history, which made me realize why rebasing shared branches is dangerous.
- I assumed `uniq -c` counts all duplicates, but it only counts adjacent ones, so you have to `sort` first.
- I linked `mount_spacing` to the hole diameter, but a motor's mounting pattern is fixed by the motor, not by the pilot hole.

## Open questions
- How do I pick a buck converter and a motor driver from datasheets with real thermal margins?
- When is rebasing safe, and when should I use merge instead?

## Next week
- Write the bill of materials with design calculations (I2C plan, motor stall current vs driver rating, battery and regulator, encoder rate).
- Build a Python maze prototype: simulate a grid and explore it with DFS.
- Continue with The Missing Semester course and Bash Quest.