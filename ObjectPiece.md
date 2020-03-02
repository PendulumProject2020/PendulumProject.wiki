Version: 0.1.9+

`public class ObjectPiece extends Piece`

A Piece subclass that allows the creation of objects under its class. Each ObjectPiece instance has the data storage variables `pieceSpecificDataSets` and `nameSpecificDataSets`. The latter allows variables to be named and declared in runtime. Each instance can carry out commands given to it (via the methods `executeCommand` and `executeCommandWithDataSet`) and evaluate instance-specific information (via the methods `evaluateInstanceInformation` and `evaluateInstanceInformationWithDataSet`). What it does in response to commands and information requests are governed by the instance-specific Functional Interfaces 

# Field Summary

# Constructor Summary

# Method Summary