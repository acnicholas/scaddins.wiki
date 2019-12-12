# Solar Analysis #

## Summary ##

*Solar Analysis*[SCaos] is a Revit addin that will rotate one, or many isometric views so that each view's camera is at the location of the sun.

![Main dialog.](./angle_of_sun.png)

## Modes ##


#### 1. Rotate Current View ####

This mode will rotate the current view (if it is a isometric view).

**NOTE:**  The user needs to set the time, date and location settings before running this.


#### 2. Create Multiple Angle of Sun Views ("Sun Eye Views") ####

This will automagically create 3d views for the selected date and times.
see [Multi View Creation Options](#markdown-header-multi-view-creation-options)

New views will be named:

    SOLAR ACCESS - *DATE* - *TIME* 
    
#### 3. Create Multiple Shadow Plans ####

This will automagically create plans for the selected date and times.
see [Multi View Creation Options](#markdown-header-multi-view-creation-options)

New plans will be associated with the highest level found in the current mode.
Currenty users will need to adjust the view range after creation.

New views will be named:

    SHADOW PLAN - *DATE* - *TIME* 

#### 4. Create Solar Analysis View ####

This will *attempt* to create a nice coloured analysis view.

To enable this option set the sun settings of the current Revit view to be a "Single Day".

![Solar Analysis.](./solar_analysis.png)
![Solar Analysis Output.](./solar_analysis_output.png)


## Multi View Creation Options ##

* Date
* Start Time - Note the Sunrise in "Current View Information".
* End Time - Note the Sunset in "Current View Information".
* Interval - select beween 15min, 30min or 1hr time intervals






