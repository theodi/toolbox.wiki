The ODI Toolbox utilises Github labels for organising tickets. Colour coding and prefixing of labels are employed to aid navigation. There are N parent labels, with at most 3 children/subcategories per parent/category (with the exception of the functionality categories). The Labels categories and subcategories are as follows.

All the labels common to each toolbox tool are duplicated within this repository **even though** not all of them will be utilised in this repository in order to provide an overview of labels you can expect to encounter across the Toolbox

[pics to indicate colour coding]  

**Administrative**  
`admin:<child-term>`  
Example Subcategories: - admin:invalid; admin:duplicate; admin:wont-fix  

**Status**   
`status:<child-term>`  
Example Subcategories - status:requires-replication; status:on-hold; status:in-progress 

The Status and Administrative categories are utilised to manage the ticket flow and will usually be assigned to tickets by the team responsible for a given repository.  These labels have been preserved more or less as is across each of the repositories.

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-anchor-labels.png)

This group of three categories are envisioned as the anchor labels insofar as all issues filed against a repository are likely to contain one of the following. Accordingly it is also envisioned that no more than one subcategory of each parent category will apply to a given issue ticket.

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-feedback.png)  
**Feedback**  
`feedback:<child-term>`

Example Subcategories - f:feature-request; f:question; f:help-wanted

The feedback category has two important functions - feature requests and discussions. Any issue which isn't an enhancement or a bug that amounts to a request for a feature addition should be labelled with `f:feature-request`. Any issue which escapes categorisation from the other main categories should be labelled as either `f:question` or `f:help-wanted`.  
It's important to note that feature requests should lead on the technical detail and motivation for the addition. Discussion on which feature requests to prioritise takes place on the [ODI Public Roadmap](https://trello.com/b/2xc7Q0kd/labs-public-toolbox-roadmap) - linking a card on that board to a ticket on the repo is the desired workflow.   

**Improvements**  
`enhance:<child-term>`

Example Subcategories - i:enhancement; i:UX; i:UI; i:optimisation

The Improvements category is intended to capture issues relating to enhancing or optimising User Experience. For example user facing or user encountered improvements should be labelled with `i:enhancement` whereas improvements that pertain to non-user facing code should be labelled `i:optimisation`. Any issues with this label should utilise the functionality labels for greater granularity of specifying the issue  

**Problems**  
`problem:<child-term>`

Example Subcategories - problem:bug; problem:production; problem:security;

The problems category captures any errors reported on a toolbox. Bugs refers to user facing or user encountered errors. Production refers to errors that developers working on the code may encounter while setting up a local dev environment or while they are working on a separate issue - these are generally problems that an end user will not encounter. 

The following parent categories are envisioned as descriptive supplements to the above three categories of `feedback` `enhancement` `problems`. Whereas no more than one child category of each of the preceding will apply to a given ticket it would be permissible for multiple functionality labels to apply to a given issue ticket

**Environment**

Example Subcategories- env:Linux; env:OSX; env:Windows; env:IE

We use environment to capture what might otherwise be noted as `platform`. We do this for purposes of brevity and to reflect that for majority of the Toolbox tools (web hosted services) the platform category should include the Browser utilised by the end-user


**Functionality**  
`fn:<child-term>`  

Subcategories  
The Functionality Category is distinct in having two tiers of subcategory

There are a set number of subcategories labelled in this conventions `fn:SnakeCaseCategory` that apply across all of the toolbox. This captures Functionality common to all apps. These categories have the colour #0e8a16, and currently include;

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-functionality.png)

- fn:Documentation 
- fn:Performance
- fn:Styling
- fn:Usability
- fn:UserManagement
- fn:Notification 
- fn:Localisation

These functionality labels are intended to be paired with the Type labels from earlier. For instance `i:enhancement` and `fn:Usability` would be paired to capture a User Experience enhancement. `i:optimisation` would be most commonly paired with `fn:Operations` or `fn:Development`

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-functions.png)

There are additionally a number of functionality subcategories labelled in the convention `fn:hyphen-cased-category`. Rather than Functionality these labels can be considered functions specific to the app/tool in question. These labels have the colour #c2e0c6 and apply only to selected toolbox applications. An example of this would be the category `fn:questionairre` which is a suitable label for both Open Data Certificates and Open Data Pathway but less applicable to the Data Publication Applications in the Toolbox.

