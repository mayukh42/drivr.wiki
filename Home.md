# Drivr
### A driving assistant

### Status: Not started

Drivr is an event-tracker and assistant for drivers on the road. It tracks road conditions (potholes, speed bumps), pit-stops, toll plazas, fuel bunks, and similar such stuff as a trip is made. Drivr is intended to be used the old-school way, i.e. by input from the driver (except data that can be obtained from device sensors). In essence, its design philosophy is to be self-contained; provide assistance without using GPS/ proprietary maps. 

In good old days, drivers on long road trips used to log events manually, whatever and whenever they felt like. A manual log can be preferred for several reasons: 

* There is absolute freedom on what to log and not - this keeps information concise hence more helpful. In contrast, a GPS/ map based application logs too much information, and the driver can be easily bewildered. 
* Old school long distance drivers actually rely on their manually updated log files because the information contained is more apt for them. Each driver is unique, hence such data reflects the individual choice. 
* Different drivers have different priorities - when it comes to driving long distances, brand of fuel, type of restaurants, time of the day preferred to drive, etc. 
* Drivers are of variable endurance - some can drive for 3-4 hours at a stretch, whereas some require breaks every couple of hours. 
* GPS/ map based apps rely on network connectivity - which may not be sufficient everywhere. Also, they consume an enormous amount of power - hence devices running them have to be plugged in to the car battery. The devices also get quite heated. 
* GPS/ map based apps have several dependencies, some of them proprietary. All these, for vast amounts of information of which 90% is unused anyway. 
* From personal experience, it is observed that memorizing maps beforehand is easier and faster than run-time stopping and checking the map. And completely relying on GPS for directions takes the fun out of the drive. 
* For long drives, information about road conditions is often looked up in community forums before starting the trip. GPS/ maps are anyway inadequate for that.

This repository is put up to track the changes and add new ideas. 

As of now, the app is expected to 
* Log events on the road - place, odo, start time, stoppage time, fuel, toll charges, etc. These will help calculating average speed for a distance, and other metrics. 
* Use device sensors to track road conditions - like potholes, speed bumps, etc. Already several phones use sensors to track whether a person is driving; the same technique can be extended to track potholes and bumps.
* Route-wise display reports and statistics for easy reference. For the same route, store only the last trip data, because those before that are often useless. 
* Since each time the car is taken out, it is actually a trip, the app can be generalized to a car maintenance app as well, without much overhead.
* Social network extension for community driven information on road segments/ fuel bunks/ pit-stops (in future).
* Ability to plug in to self-drive car software (in future).

**User platform: Phones/ Tablets**

**Development platform: Linux**

**Languages/ Frameworks: TBD**