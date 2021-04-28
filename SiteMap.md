Section 1: Definitions

There are two classes of people who will have access to our website, namely our volunteers and the users. The volunteer class would include anyone within the CoVolNet, including its founding admins and the developers of this website. The user class is divided into two subclasses, namely providers and beneficiaries. I shall use these terms from here on within this document. 

### 

Section 2: The Website Architecture

The website is to be designed keeping in mind the ease of beneficiaries and the providers. We do not collect their personal info unless necessary. Therefore, the site shall be designed in such a way that no authentication shall be needed for beneficiaries or providers. 

The admins and the volunteers will have unique log-in credentials which they will have to use in case they have to add/modify records. Under no circumstances shall some user be allowed to modify our records at free will.  Volunteers shall exercise utmost caution in verifying providers. 

###

Section 3: Database Management

The CoVolNet website is to be designed to provide easy access to provider's info to people in need. Therefore, the website will need to host a list of services, wholly shown to the beneficiary. However, it is our responsibility to make sure that the beneficiaries only see verified providers from our records. Therefore, it is necessary to have a specific procedure setup for handling verified and unverified records. 

Any information that is entered by a provider or a volunteer-to-be is by default, treated as unverified data. Volunteers can enter data on behalf of providers/beneficiaries too. Volunteers in charge of data entry will have a choice whether a specific record they are entering is verified or not. In case the volunteer clicks 'verified', that specific record is moved to a suitable table, and the timestamp of verification is noted. In case a volunteer enters a data record by clicking 'unverified', the data is entered into another table, waiting for verification. 

When a user tries to see our records, only the verified records shall be shown in the website. However, in case the number of verified records for a particular query is too low while there are some unverified but potential records, they are shown too, but with an explicit flag that these records are unverified. 

CoVolNet has been operating based out of WhatsApp mainly, and it is a known fact that there are a lot of beneficiaries who contact the volunteers directly rather than visit any website. Therefore, it is necessary to have tables of beneficiaries. The table of volunteers will have entries entered by volunteers. The beneficiary data will also have to be flagged as ‘unverified’ or ‘verified’ upon entry. It can also occur that a beneficiary vising CoVolNet website not see any providers. Such beneficiaries also need to be given a user form to enter their data so that CoVolNet volunteers can arrange provisions as soon as relevant provisions get verified.

All the volunteers should have access to a dashboard, showing key information like the volunteers-to-be waiting to be verified, beneficiaries waiting to be verified, provisions waiting to be verified, provisions flagged as ‘unsatisfactory’ or ‘fake’.

### 

Section 4: Flags

Each entry coming to the website needs to have the following flags: verified / unverified, satisfactory/unsatisfactory/fake, enabled/disabled. All the entries are to be verified by the volunteers. In the event that an entry is verified to be not genuine or not interested, that entry shall be flagged disabled. All entries made by users are by default enabled, unverified and satisfactory. Volunteers will have access to choose a flag accordingly when they make a record entry. Additionally, all the beneficiary entries shall have a flag not attended, open, closed. All beneficiary entries are not attended by default. 

Entries marked with the flags ‘fake’ and ‘disabled’ shall not be visible to any users without login access. Entries marked with ‘unverified’ shall be displayed to users only in case of non-availability of verified provisions. 

###


Section 5: Forms

CoVolNet forms shall be used to collect user information like new volunteer registrations, new provider registrations, and new beneficiary registrations. Same designs shall be used for provider info registration and beneficiary info registration. However, the UI/UX for the provider registration form and the Beneficiary registration form needs to have a distinguishing feature, like the color of background. 

To reduce the workload for both the CoVolNet volunteers as well as the beneficiaries, the link to beneficiary registration form shall be used only if a particular query by some beneficiary does not have enough verified provisions.   

###

Section 6: Dashboard

All the people with a login access will log in to a dashboard where they get infographics related to all the flags mentioned in section 4. Volunteers should be able to sort by different flags and the relevant results be displayed to them. Volunteers should also be able to search for providers or beneficiaries and then have respective info displayed to them. Each entry in such a table visible to the volunteers in this dashboard should have a radio button or a check button which can be clicked to display a popup containing info regarding that particular entry alone, and a bunch of buttons to accomplish the tasks he or she will have to do in order to attend to that entry.

Section 7: Experimental features

This section shall list out all the features the CoVolNet website doesn’t have at present but can be useful to the users and/or the volunteers.
•	Automated provider – beneficiary matching 
This feature makes use of provider records and beneficiary records. If there is a beneficiary records that is flagged as not attended or open, and if at any point at least a verified entry comes to the corresponding provider records, the automated matching service needs to identify such pairs of entries from tables so that a volunteer can manually attend to the case and mark the beneficiary record as closed.
•	Pin code matching
In case a beneficiary is unable to get any verified or unverified provider records, relevant info from nearby locations can also be shown to the beneficiary. This facility can make use of the distance calculations on the basis of pin codes of relevant regions.   
