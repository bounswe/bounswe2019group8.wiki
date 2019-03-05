what(req) -> how(UML)


# 1. use case diagram: 
* define actors and use cases
* highly connected to requirements document
* draw actors as stickmen, actions as ellipses, arrows from actors to actions
* content is important, but also the format
* create relations between use cases. two types: include (in order to realize one use case, other use case should be realized as well.) extend (cancel reservation extends modify reservation; draw an arrow from cancel to modify. another example: export as pdf extends export)
* there can be hierarchy among users. inheritance 


# 2. class diagram:
* divide a class square to 3: class name, class fields (including variable type), methods 
* example: Karpuz
* numbers on arrows: relationship type


# 3. sequence diagram:
* how?
* in order to satisfy a requirement from beginning to end show what happens in background (in order).
* multiple sequence diagrams
* all key use cases (not login)
* 10-15 
* must be compatible with class diagram
* most effort here 
* objects on top (format= object name:class name)
* messages from top to bottom
* lifetime of an object: thin line goes from top to bottom
* some objects might be created afterwards, so put them on lower
* use methods that are predefined in class diagram
* if there's a return, use dashed line.
