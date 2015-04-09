Goal models are represented using the modelling language i*, that allows representing, modelling and reasoning about socio-technical systems. 
#i* Language
The i* language is composed basically of a set of graphic constructs which can be used in two diagrams. Firstly, the **Strategic Dependency (SD) diagram**, which allows the representation of organizational **Actors**, specialized on **Roles**, **Positions **and **Agents**. Actors can be related by **is-a**, **is-part-of**, **covers**, **instance-of**, **plays** and **occupies** relationships. Actors can also have social **dependencies**. A Dependency is a relationship between two actors, one of them, named **Depender**, who depends for the accomplishment of some internal intention from a second actor, named **Dependee**. The dependency is characterized by an intentional element (**Dependum**) which represents the dependency’s element. The primary intentional elements are: **Resource**, **Task**, **Goal** and **Softgoal**. A softgoal represents a goal that can be partially satisfied, or a goal that requires additional agreement about how it is satisfied. Softgoals are usually used for representing non-functional requirements and quality concerns.
Secondly, the **Strategic Rationale (SR) diagram** represents the internal actors’ rationale. The separation between the external and internal actor’s worlds is represented by the actor’s boundary. Inside this boundary the rationality of each actor is represented using the same types of intentional elements described above. Additionally these intentional elements can be interrelated by using relationships such as **Means-end** (e.g., a task can be a mean to achieve a goal), **Contributions** (e.g., some resource could contribute to reach a quality concern or softgoal) and **Decompositions** (e.g., a task can be divided into subtasks).

![](https://github.com/RISCOSS/riscoss-risk-modeling/wiki/images/iStarExample.png)

Detailed information about the language can be found in:
* Yu, E.:*Modeling strategic relationships for process reengineering*. Ph.D. dissertation, Univ. Toronto, 1995.
* Yu, E.: *Social Modeling for Requirements Engineering*. Cambridge, Mass.: The MIT Press, 2011. Cooperative Information Systems Series.
* [i* Quick Guide](http://istar.rwth-aachen.de/tiki-index.php?page=iStarQuickGuide) provided by the i* Wiki
* [i* Guide](http://istar.rwth-aachen.de/tiki-index.php?page=i%2A+Guide) provided by the i* Wiki

#i* Metamodel
This metamodel is based in the seminal Yu’s definition [Ph.D dissertation 1995] although the different types of contributions proposed in its wiki evolution have been incorporated into the definition since they provide more expressive power to the models with several types of positive and negative contributions and also the ability to decompose softgoals using And and Or.
* **Actors**. We include the concept of generic actor and three specializations, which different relationships among them. Also, we consider the typical modeling constructs of aggregation (part-of) and inheritance (is-a).
* **Actor boundaries**. Defined by a set of Strategic Rationale elements, which can be of the four typical types of intentional elements: goals, softgoals, tasks and resources. These elements may be linked through three types of links: means-end (OR-decomposition), task decomposition (AND-decomposition) and contribution to softgoal (with 9 types of contributions).
*  **Dependencies**. In our work, we just need dependencies among pairs of elements, either actors or intentional elements inside actors’ boundaries. Dependums may be of the same types than intentional elements.
* Other classes appear for modeling support (e.g., DependableNode).

![](https://github.com/RISCOSS/riscoss-risk-modeling/wiki/images/iStarMetamodel.png)

#i* Persistency

