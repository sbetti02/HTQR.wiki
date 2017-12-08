(The progress reports for the past two weeks have been combined here because of Thanksgiving break)

This past week, we have met with Fahad Dogar and Srijith Rajeev about various aspects of the final project. We spoke to Fahad about the architecture of the project - how the doctors will interact with a Raspberry Pi and how the Raspberry Pi will interact with the server. We came to a couple final conclusions: 
1. We will use a fingerprint scanner that will communicate wirelessly to the mobile phone or to the Raspberry Pi directly. 
2. To reduce the amount of memory (from the medical record database) and processing power (to create feature vectors from fingerprint scans) being used by the doctors’ phones, we are thinking of moving everything (database and fingerprint scan processing) to the Raspberry Pi
3. The Raspberry Pi will work at a hotspot so that doctors’ mobile phones can connect to it wirelessly. Doctors will be able to access and modify medical records on their phones, and the data will be sent to the Raspberry Pi using a SYN/ACK protocol. 

If an acknowledgment from the Raspberry Pi is not sent back to the mobile phone, the mobile phone will store the data until it is able to connect to the Raspberry Pi again. Once connection is restored, the phone will send information to the Raspberry Pi, and then clear it from its own memory. 

4. At the end of a specified period of time, and whenever there is adequate connection to the internet, the Raspberry Pi will update the online server with the medical records

5. At any given point, the Raspberry Pi will contain all the medical records of everyone in a given camp so that doctors are able to access relevant records without internet connections. The server will contain all medical records of refugees at all camps


We talked to Srijith about fingerprint scanners and the difficulties we may have using them in refugee camps. For now, we’ll only be using a database of fingerprints to test with. We learned that:
* Srijith’s colleague worked on fingerprint recognition and achieved an error rate of 1.5%. This is promising and we’re excited to be able to work with this in our project. 
* Converting fingerprints to feature vectors is already dealt with and this should save us a lot of space when creating and using our database. 
* Fingerprints are not the best way to identify individuals (e.g. cuts, burns on fingers) so our identification system may not be as accurate when used in refugee camps. However, Srijith mentioned work being done with facial recognition which we may consider using in the future along with the fingerprint recognition to more accurately identify individuals.
* The fingerprints we’ll use for testing is in a NIST database (grayscale images of fingerprints) which we’ll convert into feature vectors. 


We also met with a member from last year’s team, Ethan Donowitz, who walked us through a bit of the code base and where exactly their team left off.  Out of the discussion, we walked away with a list of next steps to work to best move forward with the development process:

1. Move from MongoDB to a SQL database, and develop the database schema for it
2. Build our own Heroku instance to have more control of the environment
3. Move some of the backend code from a Heroku-connected git repository to a repository downloaded by a person who downloads the app. This will allow the app to operate more autonomously, without needing constant access to the Internet to access the backend code.  Right now, the only code a person receives on download is the front end code.
4. While not absolutely necessary, we want to migrate from NodeJS to Django for what we think would allow for a cleaner, more reusable code base
5. Get the equivalent functionality of the current app up and running built with the changes listed above up and running.
6. Password security was never implemented in the current version, so we want to get that up and running.
7. Data is getting submitted in raw form over the internet, we should at the least upgrade to an HTTPS encrypted transfer connection as a first step to a more secure app
