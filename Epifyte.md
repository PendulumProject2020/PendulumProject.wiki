Version: 0.1.9+

`public class Epifyte extends Agent`

This class belongs to the `fairyChessPack1` package. This class belongs to the **Metaphysical** layer.

Piece Properties:
* Class Hierarchy: `Piece > ObjectPiece > Agent > Epifyte`
* Possible Fits: `Chronos-Agent/_OBJECTMEGASLOT`
* Method Piece Slots: `"BINDINGVALIDITYEVALUATORSLOT", "DETACHMENTVALIDITYEVALUATORSLOT", "EVENTINTERPRETERSLOT"`
* Object Piece Slots: `(none)`
* Dependent Piece Names: `"EpifyteModifier", "EpifyteArm"`

The Epifyte piece is a major part of the metaphysical basis of the project (see also: [Epifyte Model](https://github.com/PendulumProject2020/PendulumProject/wiki/Epifyte-Model)).

The Epifyte is a highly flexible object, allowing the modification and differentiation of its behaviors to a large extent. This is due to the fact that its behaviors are contained in [Functional Interfaces](http://tutorials.jenkov.com/java-functional-programming/functional-interfaces.html), while its methods are programmed to invoke the said Functional Interfaces instead of carrying out the actions directly. There are more specific types of Epifytes:
* The EpifyteModifier, which handles information and carries out the process of information propagation as well as command propagation.
* The EpifyteArm, a more specific type of EpifyteModifier which handles commands.

As well as one more type of Epifyte that has yet to be programmed:
* The EpifyteTrap, which reacts to events such as binding and unbinding.