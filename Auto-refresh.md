# Overview

You can create a new auto refresh rule by selecting a map from the dropdown menu (1) and click the add button (2).

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/AutoRefresh/CreateNewRule.png)

After you create the rule, you can expand it to see the cell adding controls. To add new cells to a rule, you can select the cell from the dropdown menu (1) and click the add button (2). Note that the dropdown menu will only be populated if you sortied to the selected map after this feature was implemented. For cases when you don't want to sortie to the map first and already know which cell IDs you want, you can manually enter the cell ID (3) and click the add button (4).

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/AutoRefresh/AddCellsToRule.png)

The list of allowed cells will be displayed at the bottom of the rule.

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/AutoRefresh/AllowedCells.png)

Rules can be removed via the right click menu.

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/AutoRefresh/RemoveRule.png)

Cells can also be removed via the right click menu.

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/AutoRefresh/RemoveCell.png)

Normally, rules will only apply to their specific map. So a rule that's made for 1-1-1 as in the pictures above, will let you sortie to the first cell in 1-1, but will cause a refresh if you try to advance. This rule will have no effect if you sortie to any other map.
If you want to make sure that you can only sortie to a single map, you can make use of the single map mode. When enabled, you will only be able to sortie to the map specified in the first enabled rule. In this example, you could only sortie to the first cell in 1-1. Advancing in 1-1 or sortieing to any other map will cause a refresh.

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/AutoRefresh/SingleMapMode.png)

When there's no enabled rule, automatic refresh won't happen.