Note: this is still a work in progress, more tasks and conditions will be added as needed, visual design still needs some work too, suggestions are welcome

# Introduction
Quest tracker manager allows you to create custom trackers for quests. A tracker consists of tasks[1] and conditions[2]. Tasks are things getting an S rank on a certain boss node or finishing an expedition. Conditions are checks for your fleet composition, for example, having a certain number of destroyers in your fleet.

<img src="https://cdn.discordapp.com/attachments/873257507794079764/901457001362649128/unknown.png" width="400">
<img src="https://cdn.discordapp.com/attachments/873257507794079764/901457611667419166/unknown.png" width="410">

# How to use
Select a quest from the dropdown list[1] and click the add button[2] to create a tracker for that quest.

<img src="https://cdn.discordapp.com/attachments/873257507794079764/901477187436281856/unknown.png" width="400">
<img src="https://cdn.discordapp.com/attachments/873257507794079764/901478900289396797/unknown.png" width="410">

Add tasks by selecting a task type from the dropdown list[1] clicking the add button[2].

<img src="https://cdn.discordapp.com/attachments/873257507794079764/901477691998474240/unknown.png" width="400">
<img src="https://cdn.discordapp.com/attachments/873257507794079764/901479285041279106/unknown.png" width="420">

Conditions get added the same way as tasks.

<img src="https://cdn.discordapp.com/attachments/873257507794079764/901478171235475476/unknown.png" width="400">
<img src="https://cdn.discordapp.com/attachments/873257507794079764/901479647441748038/unknown.png" width="430">

# Tasks
1. Boss kill task
   - tracks progress for boss victories (for example, 5-5 boss node S rank)
   - this task can not be used for maps with multiple boss nodes, use battle node ID task for those
2. Expedition task
   - tracks expedition progress (for example, do A2 3 times)
3. Battle node ID task - tracks victories for any battle node, specified by ID
   - 1 - map
   - 2 - required battle rank
   - 3 - current progress
   - 4 - required count
   - 5 - add new node ID
   - 6 - node ID
   - 7 - remove node ID
   - 8 - task display (-2 here means the task will be displayed as 7-3-2)
![](https://cdn.discordapp.com/attachments/873257507794079764/901483176856268810/unknown.png)
4. tasks 7-2-1, 7-2-2, 7-3-1 and 7-3-2 are all battle node ID tasks

# Conditions
1. Group condition
   - used for combining multiple conditions
2. Ship condition
   - used when a specific ship is required (for example, use Kamikaze as flagship)
3. Ship type condition
   - used when specific ship types are required (for example, use 3 or more destroyers)