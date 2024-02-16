If you want to debug the browser, you will need to have 2 Visual Studio instances open.

The first one, where you'll be running EO itself, needs to have the "Browser Debug" configuration enabled. The different configuration is required so the EO and browser projects don't try to access the same dlls at the same time, which won't work. It also uses a hard-coded port, so that the browser can connect to it.  
![image](https://github.com/ElectronicObserverEN/ElectronicObserver/assets/40002167/ed10fc8a-74f8-4ee1-8161-2bef7d4e213b)

The second one, where you'll be running the browser, needs to have the "Debug" configuration enabled, and you need to run the "Browser debug" settings. These settings are needed to connect to the correct port which is specified in the EO project.  
![image](https://github.com/ElectronicObserverEN/ElectronicObserver/assets/40002167/4af44b95-2ed6-4414-bd40-1d22d3eb5c60)
