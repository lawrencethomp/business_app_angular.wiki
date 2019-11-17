## Angular Components
As compared to Django, Angular uses [MVVM - Model-View-ViewModel](https://www.htmlgoodies.com/beyond/javascript/the-model-view-viewmodel-pattern-and-angular-development.html), which is different from MVC - Model View Controller, in that it is easier to implement two-way binding. The Business App now uses 2 way binding, so that it can easily pass updates to the contacts.

## Development
Over the course of development of the Business App, component functionality has moved from being utilized in the components themselves, to occurring in services, being transferred to components. This allows for the components to be the views, rather than having controller and model logic.

### [Contacts](https://github.com/lawrencethomp/business_app_angular/tree/master/src/app/components/contact-related)
* contact: View for the Contact information for an individual person
* list of contacts: Holds multiple contacts.
* contact detail: The contact, indepth.
* create contact: View to create a new contact.
* edit contact: View to edit a contact.

### [Structural](https://github.com/lawrencethomp/business_app_angular/tree/master/src/app/components/structural)
* campaign: code for the campaign page.
* home: the front page.
* random-quote: holds the quote at the bottom

### [Misc](https://github.com/lawrencethomp/business_app_angular/tree/master/src/app/components)
* generate-turf: Pagination logic for a list of contacts.
* search: holds the search logic and results. Will be transferred to the contact list page in a future iteration.