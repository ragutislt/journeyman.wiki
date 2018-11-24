An entity is an abstraction of some real world element.  
In object oriented programming (OOP), ideally, the code should reflect real-life entities, their behaviour and interactions.
***

* User/Customer
* Visit Object  
    Refers to an interesting object to visit - castle, museum, maybe even village?, ...  
    The idea is that this object would have information associated with it, like description, location/coordinates (?), ... what else?
* Trip  
    This can be the entire trip to be sold, including many different Visit objects, a description of itself, a price, estimated duration, useful links, ...
    Or, this would be a collection of visit objects with routes drawn between them (in selective order)? This entity might be called an Itinerary
* Cart