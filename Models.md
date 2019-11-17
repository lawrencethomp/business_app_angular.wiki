[Campaign](https://github.com/lawrencethomp/business_app_angular/tree/master/src/app/models/campaign): The Mediator between the Graph Model and the Frontend Logic.
* Takes in Selected Contacts from the Campaign.
* Contacts are able to be parsed by pagination
* Handles the beginning and the end of the graph properly.

[Contact](https://github.com/lawrencethomp/business_app_angular/tree/master/src/app/models/contact): The Angular representation of the Contact Model.
* firstName: string;  
* lastName: string;  
* address: string;  
* email: string;  
* phoneNumber: string;  
* pronoun: string;  
* additionalNotes: string;  
* geoLocation_lat: string;  
* objectID: string;  
* city: string;  
* state: string;  
* lastEdited: string;  
* geoLocation_lng: string;  
* zipcode: string;  
* addedBy: string;  
* timeAdded: string;  
* preferredName: string;  
* _id: string;  

[Contact Handler](https://github.com/lawrencethomp/business_app_angular/tree/master/src/app/models/graph): Handles the Graph implementations of the ContactGraph, Contact, Node
* Uses the Hannaford location as an introductory location (getting current location is not supported)
* Handles a Graph Dataset and uses the Haversine formula to calculate distance.
* Does not handle roads currently (however, MiniVAN and ecanvasser do not handle roads in distances either).