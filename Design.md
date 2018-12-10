# [Class Diagram](https://github.com/ZilanZ/cs5200_fall2018_drunkerland/blob/master/project_files/UMLClassDiagram.jpg)

# Reification Process
## Naive UML diagram
A naive UML diagram is designed at first by going through the project statement. In this naive UML diagram, there exist two many-to-many relationships. One is between consumer and reviewer, for which one consumer can follow multiple reviewers, and one reviewer can be followed by several consumers. Another is between article and wine. Similarly, different kinds of wine can be mentioned in a review article, while a specific type of wine can be reviewed by many articles. Furthermore, one relationship has been missed out that supplier can sponsor a reviewer to write review articles for supplier's interest.
## Reify many-to-many relationships
For reification, we generated a table named Follow to records the relationship between consumer and reviewer. Similarly, the relationship between wine and article is recorded in the table named "WineReviewRelationship". Therefore, which wine in a particular article is sponsored by the supplier can be tracked from this table too.
## Schema Simplification
In this step, we removed the ShoppingCart table since the data structure is similar to the SoldItem table. We merge the two table into one called Item. Denote that in database level, shopping cart items and sold items are store in same table. However, in application level, shopping cart items and sold items are two different notion in the system.