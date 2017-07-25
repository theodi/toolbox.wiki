### Labels 
The ODI Toolbox utilises Github labels for organising tickets. Colour coding and prefixing of labels are employed to aid navigation. There are 10 parent labels, with each possessing subcategories that further specify the labels function. The Labels categories and subcategories are as follows.

[Administrative](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#administrative)  
[Status](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#status)  
[Estimate](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#estimate)  
[Priority](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#priority)  
[Severity](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#severity)  
[Feedback](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#feedback)  
[Improvements](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#improvements)  
[Problems](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#problems)  
[Functionality](https://github.com/theodi/toolbox/wiki/Labels-In-Use-Across-the-ODI-Toolbox/#functionality)  

All the labels common to each toolbox tool are duplicated within this repository **even though** not all of them will be utilised in this repository in order to provide an overview of labels you can expect to encounter across the Toolbox.

In the labels below the convention (unless noted otherwise) is to prefix labels with the first initial of the category to which they belong. This keeps related labels group when assigning and filtering by labels. Where more than one initial is used as a prefix usually owes to repetition of primary initials among the categories. Where the character of a category can be captured in a truncated number of characters this is employed as an alternative to initials.  

#### Administrative  
`admin:<subcategory>`  
>Subcategories: - admin:invalid; admin:duplicate; admin:relocate; admin:specification  

#### Status   
`st:<subcategory>`  
>Subcategories  
> st:blocked; st:requires-replication; st:on-hold; st:in-progress; st:ready

The Status and Administrative categories are utilised to manage the ticket flow and will usually be assigned to tickets by the team responsible for a given repository.  These labels have been preserved more or less as is across each of the repositories.

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-estimate-priority-severity.png)

#### Estimate
`est:<subcategory>`
> Subcategories - est:minor; est:moderate; est:major  

Estimate labels are an additional category available for managing issue work flow. They are assigned to indicate how much work is estimated in order to complete an issue. The subcategories ascend from minor to major in terms of urgency

#### Priority
`p:<subcategory>`  
> Subcategories - p:low; p:medium; p:high

Priority labels should be used to manage issue triage.

#### Severity
`s:<subcategory>`
> Subcategories - s:moderate; s:serious; s:critical;  

The severity category is applied exclusively to bugs. Its a nominal scale increasing from Moderate to Critical in terms of urgency.
- A critical bug would be one resulting in loss of system responsiveness  
- A serious bug would be one resulting in such an impeded user experience as to deter the user from continued use  
- A moderate bug is one occurring at the cosmetic level of user experience, an irritant which does not impede system functionality  
_________________________________

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-anchor-labels.png)

This group of three categories are envisioned as the anchor labels insofar as all issues filed against a repository are likely to contain one of the following. Accordingly it is also envisioned that no more than one subcategory of each parent category will apply to a given issue ticket.

#### Feedback
`f:<subcategory>`

> Subcategories - f:feature-request; f:question; f:help-wanted

The feedback category has two important functions - feature requests and discussions. Any issue which isn't an enhancement or a bug that amounts to a request for a feature addition should be labelled with `f:feature-request`. Any issue which escapes categorisation from the other main categories should be labelled as either `f:question` or `f:help-wanted`.  
It's important to note that feature requests should lead on the technical detail and motivation for the addition. Discussion on which feature requests to prioritise takes place on the [ODI Public Roadmap](https://trello.com/b/2xc7Q0kd/labs-public-toolbox-roadmap) - linking a card on that board to a ticket on the repo is the desired workflow.   

#### Improvements  
`i:<subcategory>`

>Subcategories - i:enhancement; i:optimisation; i:tests

The Improvements category is intended to capture issues relating to enhancing or optimising User Experience. For example user facing or user encountered improvements should be labelled with `i:enhancement` whereas improvements that pertain to non-user facing code should be labelled `i:optimisation`. Any issues with this label should utilise the functionality labels for greater granularity of specifying the issue  

#### Problems  
`problem:<subcategory>`

>Subcategories - problem:bug; problem:security;

The problems category captures any errors reported on a toolbox. Bugs refers to user facing or user encountered errors. Production refers to errors that developers working on the code may encounter while setting up a local dev environment or while they are working on a separate issue - these are generally problems that an end user will not encounter. 
_____________

The following parent categories are envisioned as descriptive supplements to the above three categories of `feedback` `improvements` `problems`. Whereas no more than one child category of each of the preceding will apply to a given ticket it would be permissible for multiple functionality labels to apply to a given issue ticket

#### Environment
`env:<subcategory>`
>Example Subcategories- env:linux; env:OSX; env:windows; env:IE

We use environment to capture what might otherwise be noted as `platform`. We do this for purposes of brevity and to reflect that for majority of the Toolbox tools (web hosted services) the platform category should include the Browser utilised by the end-user

#### Functionality  
`fn:<ChildTerm> / fn:<child-term>`  

**Subcategories**  
The Functionality Category is distinct in having two tiers of subcategory. It departs from the convention across the preceding labels in employing different casing conventions for the respective tiers of subcategory.

Subcategories labelled in the convention eg `fn:SnakeCaseCategory` captures Functionality common to all apps across the Toolbox. These categories have the colour #0e8a16, and currently include;

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-functionality.png)

These functionality labels are intended to be paired with the Type labels from earlier. For instance `i:enhancement` and `fn:Usability` would be paired to capture a User Experience enhancement. `i:optimisation` would be most commonly paired with `fn:Operations` or `fn:Development`

![](https://github.com/theodi/toolbox/blob/master/assets/screenshots/gh-labels-functions.png)

There are additionally a number of functionality subcategories labelled in the convention `fn:hyphen-cased-category`. Rather than Functionality these labels can be considered functions specific to the app/tool in question. These labels have the colour #c2e0c6 and apply only to selected toolbox applications. An example of this would be the category `fn:questionairre` which is a suitable label for both Open Data Certificates and Open Data Pathway but less applicable to the Data Publication Applications in the Toolbox.

### All Labels in Use

The following represents all labels in use across 5 of the Tools - Certificates is being reviewed and triaged and subsequent to that processes completion it will likewise be included here.

The currently active labels within the Toolbox can be found [here](https://github.com/theodi/toolbox/blob/master/.github/labels.json)

### Copying Labels for Use Across Other Repositories

If you'd like to copy our labelling convention please do this

Download the [label's master file]((https://github.com/theodi/toolbox/blob/master/.github/labels.json))  
Install [Github Label Manager](https://www.npmjs.com/package/github-label-manager), following instructions for generating tokens  
execute `glm import <organisation-name:repo-name> <path-to-json-file>`  
Note that if you are importing to a personal repository you will not need to include `organisation-name:` in the above command