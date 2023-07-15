# Overview
The High Altitude Balloon Experiments in Technology (HABET) project in Make to Innovate (M:2:I) designs, builds and launches high-altitude balloons. HABET is a Service project in M:2:I, which means it is designed to carry out client missions. These can be internal or external clients. HABET has flown missions for faculty, staff, and students at ISU, but also missions for the University of Iowa, NASA, Stanford, ISGC, and many others.

This documentation serves for onboarding new team members to the HABET program. It provides an overview of the project, a common knowledge database, and training materials students should read. Most of the training programs also have requirements to take and pass quizzes to demonstrate your understanding of the material. These can be found on Canvas and will be linked here.

_Please note that links to Canvas require that you are an enrolled student at ISU and that you have been added to the HABET Training Module._

# About HABET
## HABET Basics
HABET designs, builds, launches, and recovers spacecraft that will carry out a variety of missions. HABET designs and builds the spacecraft and all support hardware needed for a mission. HABET also executes the operations required to launch, track, and recover both the spacecraft and any data or payloads carried on board the spacecraft. 


## History
HABET is the oldest project in Make to Innovate and even pre-dates Make to Innovate itself. The project began in 1996 under the Iowa Space Grant Consortium. It was a collaboration between ISGC and a local amateur radio group with experience doing High Altitude Balloons (HAB). Later, HABET would be moved under the Spacecraft Systems and Operations Lab (SSOL). In 2006, Prof. Matthew Nelson took over the SSOL and its associated projects (HABET and CySat). Later, the SSOL would become the Spacecraft Systems and Controls Lab (SSCL), and a new project, MAVRIC, would join the lab. In 2011, the SSCL was shut down, and those existing projects, plus others in the department, were all moved to under Make to Innovate under Prof. Nelson's leadership. 

HABET has conducted over 250 flights, and Prof. Nelson has overseen at least 150 of those flights. The project has continued to have an excellent track record with about a 90% success rate in flying and recovering spacecraft. It has a near-perfect safety record in executing all phases of a flight.


## Glossary
### FAA - Federal Aviation Administration
The FAA is the federal government entity that oversees the National Air Space (NAS). As our flights are conducted in the NAS and under Federal Aviation Regulation (FAR) 101, we often work with and coordinate with the FAA.

### Avionics
Avionics are the electronics used to support all aspects of a mission for a HABET flight. Avionics have the following core responsibilities:

* Monitor, process, and relay data as needed
* Collect and transmit information used to track the spacecraft
* Monitor and relay power information
* Monitor and control payloads as needed

HABET refers to its avionics system as the HABET Electrical System (HES). Additional information on HES can be found here - [HABET Electrical System](https://github.com/M2I-HABET/HABET_Documentation/wiki/HABET-Electrical-System-(HES))

### Backup Emergency Recovery Transmitter (B.E.R.T.)
BERT is a backup unit flown on all HABET flights. It is an independent unit with its own GPS, processor, radio, and power system independent from the main avionics system. BERT is designed to also survive hard landings and is in a water-tight enclosure in case of water landings. An iridium modem is used so that tracking can be done from just about anywhere. 

### High Altitude Report (HAR)
HAR is the main avionics system that allows us to track, receive telemetry data, and control various aspects of the spacecraft. HAR uses the Sparkfun MicroMod system to swap out different processors depending on the mission and attach different sensors through the QWIIC connector. 

### Spacecraft
The mechanical infrastructure and avionics that allows for the execution of a mission. A spacecraft must have the following capabilities:

* Protect Avionics from hard shocks and insulate from the harsh near-space environment
* Protect payloads (if required) from the harsh near-space environment
* Provide a support structure for Avionics to be mounted to
* Provide a support structure for payloads to be mounted to

More information on our current Spacecraft configurations can be found here - [HABET Spacecraft](https://github.com/M2I-HABET/HABET_Documentation/wiki/HABET-Spacecrafts)

### Payload
A Scientific instrument or object of interest that is flown on a HABET spacecraft.


***

## Project Organization
HABET is divided into three teams, Operations, Engineering, and Research, Development, and Payload Integration (RD&PI).

### Operations
The operations team develops and carries out all operations to successfully launch, track, and recover the spacecraft. This includes setting up and conducting all readiness reviews, preparing and filling out all documents, coordinating with the FAA, and conducting the flights. Operations play a major role in making sure that all flights are conducted to be safe and successful. 

### Engineering
The engineering team develops and builds the essential hardware for safe and successful missions. This includes the spacecraft's mechanical and electrical aspects and much of the support equipment. Engineering works closely with both the Operations and the RD&PI team to develop hardware that is flown or used to support a HABET mission.

### Research, Development, and Payload Integration (RD&PI)
The RD&PI team is there to develop cutting-edge technology for future HABET missions. This can be for developing new technology that improves or enhances any aspect of a HABET mission. In addition to R&D work, this team is also responsible for integrating payloads into the current HABET spacecraft. This requires collecting all client information and working with the client regularly to ensure the payload can be integrated into the spacecraft. 

### Anatomy of a Spacecraft
HABET has three different types of spacecraft. Gemini, Orion, and Regel. All spacecraft use a 3D-printed interior to support our avionics and payloads and an outer shell that uses foam to help protect and insulate the spacecraft. The spacecraft is designed to protect and insulate and be easy to use and modify based on the mission at hand. 

### Payloads
HABET has designed its spacecraft and avionics to help support multiple types of payloads. HABET can provide both power and data through a single USB connector. This USB connector can provide up to 5 watts of power (5V @ 1A) and data speeds up to 19,200 bps. Information is then sent down through our high-speed 5.8 GHz link.

# Conclusion and next steps
This concludes an overview of what HABET is, some basics on our spacecraft, and how we conduct our missions. Students wanting to participate in upcoming missions should now visit the Canvas HABET Training page. You will need to take the HABET Basic Training and then at least one other team training, depending on which team you wish to help. Students are encouraged to do all pieces of training so they are familiar with all aspects of a HABET flight.



***
