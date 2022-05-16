Welcome to the GGSE-Wiki wiki! <br/>

**Agile in distributed settings** 

Agile is a well-known term in software engineering, but what is it exactly? Based on the article (), call software development methodology is agile when software development is incremental (small software releases, with rapid cycles), cooperative (customer and developers working constantly together with close communication), straightforward (the method itself is easy to learn and to modify, well documented), and adaptive (able to make last moment changes) [https://arxiv.org/abs/1709.08439]. 

While lots of companies are adopting agile methodology, globalisation is also taking place in the IT industry. Tight budgets, limited resources, and time constraints have motivated many companies to explore global sourcing [https://link.springer.com/chapter/10.1007/978-3-642-12442-6_1]. As a result, companies could gain more benefits, but also need to face new problems related to communication, coordination, collaboration, etc.

Unfortunately, there is no fixed agile method to apply to distributed setting as of yet  [https://link.springer.com/chapter/10.1007/978-3-642-12442-6_1] due to compatibility issues. We can still learn from additional tips suggested by [https://ieeexplore.ieee.org/abstract/document/4777400?casa_token=G94JtAZngJkAAAAA:exaDOHPgLeTaiKyxCqWhTWCgAgbWVZoj4AO6mcOJiNtvMMbdIhIgxpET9CBVjnKPR9fk3Odk_g].
1. Document appropriately whenever necessary.
2. Customer Proxy should interact and communicate well with both technical and business project members.
3. Adjust work schedules to reduce time-related issues coming from the time differences.
4. Use message boards or Wiki instead of email.
 
**Challenges in agile development in a distributed setting** 

There are challenges coming from the distributed environment itself. Distributed settings bring problems such as Strategic issues, Cultural issues, Inadequate communication, Knowledge management, Project and process management issues, Technical issues, and Risk Management [https://arxiv.org/ftp/arxiv/papers/1006/1006.1955.pdf]. 

There are also challenges coming from the compatibility between agile and distributed setting [same as above]. 
1. Documentation: Offshore organizations favor the detailed requirements or designs are sent offshore to be constructed while agile teams tend to downplay documentation.
2. Pair programming: This is not possible in distributed environment.
3. Different working hours: No overlapping working hour can be a problem.
4. Training on teams: It is hard to train new people when it is fully remote. Cultural differences can also make it more difficult.
5. Distribution of work: Work distribution should not take place according to the location.

Besides these issues, there are other challenges such as lack of team cohesion, formal and informal agreement, and so on [https://cacm.acm.org/magazines/2006/10/5816-can-distributed-software-development-be-agile/fulltext].

**Common cultural differences in distributed SE development**  
Distributed software engineering comes with the collaboration of people with different cultures and habits. This means that the ability to cover these cultural differences can lead to better understanding within a team..
Hofstede made a distinction of six types of cultural dimensions (Van Solingen, 2022).
* Power distance index: to what level do individuals accept hierarchy and use of powers within the organisation?
* Individualism vs. collectivism: do the employees/individuals in the organisation have a goal together or is it focused on personal goals?
* Masculinity vs. femininity: the level of “toughness” in an organisation and attitude towards sexuality equality
* Uncertainty Avoidance Index: cultures with a high UAI have a low tolerance for uncertainty, are risk-averse and vice versa. 
* Long-term orientation: to what extent is the focus of the organisation and its employers on the long-term horizon?
* Indulgence: focuses on to what level personal needs and the concept of “enjoying life” are accepted in a culture or organisation (Dafoulas & Macaulay, 2002).

Another general cultural difference is language. While English is the standard language, not everyone speaks it fluently. It is possible that people have different interpretations of, for example, written requirements. This can result in various understanding of client’s requirements as a development team relies on written or spoken communication (Patel, Lawson-Johnson & Patel, 2009).

From research it can be concluded that the attitude towards time spent on working and deadlines are opposed to each other. At the start  of a project, people from the Middle-East will spend time getting to know each other, while people from the US are more focused on the deadline and start working quickly with less focus on getting to know their colleagues (Patel, Lawson-Johnson & Patel, 2009). This influences the outcome of the final product as the team did not understand each other from the beginning and thus leads to complexities in communication and collaboration.

**Mitigation of cultural differences related to communication, coordination and control**

**Scrum phases affected by cultural differences** 
Agile is a manifesto that is like a compass. One can always adhere to the Agile methodology, by following its principles, no matter the method. One of the agile methods is Scrum. 

Scrum is an empirical approach, that uses a backlog, containing a list of items that need to be implemented. The whole development process consists of sprints which are development cycles. The Sprint consist of Scrum events; in the Sprint planning, the issues that are to be worked in during the sprint are discussed. At the end of each Sprint is the Sprint review and Sprint retrospective. During the review the outcome of the Sprint is inspected and future adaptations are determined. The purpose of the Sprint retrospective is to plan ways to increase quality and effectiveness. Lastly, there are daily scrums during which progress toward the Sprint Goal is inspected and the Sprint Backlog is adapted as necessary, adjusting the upcoming planned work. 
During each of these cycles cultural differences between teams or individuals in teams can impact the productivity of the method. [https://billlewistraining.com/wp-content/uploads/2017/02/PMP-Agile-Study-Materials.pdf]

In the following cultural differences are commonly present in distributed SE development Scrum events:
| Scrum event | Cultural difference | Effect | Solution|
|-----|---------|--------------------------|-----------------------------|
| Backlog | Misunderstandings of requirements. | In the worst case the misunderstanding may not have been noticed until the demo. | Product owners have to ask follow-up questions. |
| Daily Scrum   | During the daily scrum meetings, specifically at the beginning of the development, people from an Asian cultures take time to open up and tell about their tasks and impediments. Whereas people from Western cultures are more open. | This can result in short daily meetings, that take only a couple of minutes | Encourage the team to open up and communicate outside of the the meetings. |
| Sprint planning | Cultural and language differences can cause silence of some participants. | People from Asian cultures tend to not ask enough. Whereas people from Western cultures see the Sprint planning as an opportunity to transfor business-related knowledge. | Give a possibility for team members from all sites to participate, to ask clarifications, to understand tasks and to commit to common goals. |
<!--| Sprint retrospective |  | | | -->


[https://onlinelibrary.wiley.com/doi/abs/10.1002/spip.402?casa_token=d8IgrRjctt0AAAAA:XthAK8YYhyJA4gzyUF-ikku49cqJyslddaPmtOQC4FGl8A6YUoD-kgFcCw7Dz9uJhXK534N0yIvygkk]
[https://ieeexplore.ieee.org/document/6606664?arnumber=6606664]
[https://www.researchgate.net/publication/221016340_Using_Scrum_in_Distributed_Agile_Development_A_Multiple_Case_Study]

**References** <br/>
Dafoulas, G., & Macaulay, L. (2002). Investigating cultural differences in virtual software teams. The Electronic Journal of Information Systems in Developing Countries, 7(1), 1-14. <br/>
Patel, D., Lawson-Johnson, C., & Patel, S. (2009, August). The effect of cultural differences on software development. In 5th Annual International Conference on Computing and ICT Research (ICCIR) 2009 (pp. 250-263). <br/>
Van Solingen, R. (2022). GSE101x - Cultural Differences [PowerPoint slides]. Brightspace. https://brightspace.tudelft.nl/d2l/le/content/400588/viewContent/2421271/View <br/>


