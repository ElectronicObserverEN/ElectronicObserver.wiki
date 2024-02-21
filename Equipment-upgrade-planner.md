# Introduction
Equipment upgrade plans allows you to list the equipments you want to upgrade in the game and set an upgrade goal for them.
This feature comes with a window to manage the plans and a view you can add to your layout.

# How to use

![image](https://github.com/ElectronicObserverEN/ElectronicObserver/assets/40002167/ff64b3a6-4997-40e8-ab7f-f21d874c0a90)


2 ways to add plans : 
1. Create plan from an equipment in your arsenal

![AddPlanFromArsenal](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/AddPlanFromArsenal.png)

2. Create plan from equipment library 

![AddPlanFromLibrary](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/AddPlanFromLibrary.png)

   - Useful if you don't have the equipment in your arsenal yet
   - Also useful if you have multiple of the same equipment and don't know which one will be upgraded yet
   - See "Auto assignment of equipment" for more informations

You can set an upgrade goal and a priority for your plans.
Priority can be used to sort plans in the upgrade plan viewer.

You can choose if you want to display the finished plans in the viewer [1] and in the manager [2].

![DisplayFinishedFilterViewer](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/DisplayFinishedFilterViewer.png)
![DisplayFinishedFilterManager](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/DisplayFinishedFilterManager.png)


# Auto assignment of equipment
In case you create a plan from equipment library, it won't have any equipment assigned to it upon creation.
The "real" equipment will be assigned to the plan the moment you start upgrading it.

Here plan [1] was created for an equipment that the user have. 
Plan [2] was created from the equipment library.

When the user starts upgrading any "Combat ration", the upgraded equipment will be assigned to this plan.

![AutoAssignmentExample](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/AutoAssignmentExample.png)


# Cost calculation
Equipment upgrade planner calculate remaining upgrades cost for your plans.

Total cost is displayed on the right.

For each plan, cost calculation requires some information : 
   - From which level will you start using the upgrade slider ? (7~ means you will use slider starting from the 7 to 8 upgrade)
   - Which helper will you use for the upgrade

      - Helper will be used to display the equipment you will get after conversion (if you're planning to convert it)

      - Some upgrades have different cost depending on helper 

![CostDisplay](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/CostDisplay.png)

# Helpers & upgrade days
You can see for each plan which helper you can use to upgrade the equipment.
For each helper "group" you can see :
   - In dark blue, the days they can be used
   - In light blue, the current day (JST time) if the helpers can be used today (JST time again)

![HelpersDetailed](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/HelpersDetailed.png)

You can also enable a "compact mode" for the display of helpers.

When this mode is enabled, the days will still be colored according to the rules above.
But the helpers will only be displayed when you hover a day.

![HelpersCompact](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/HelpersCompact.png)

You can filter plans depending on the upgrade days :
   - "All" means all plans will be displayed
   - "Today" means only plans of equipments that can be upgraded today will be displayed

![DaysFilters](https://raw.githubusercontent.com/ElectronicObserverEN/Wiki/main/Tools/EquipmentUpgradePlanner/DaysFilters.png)
