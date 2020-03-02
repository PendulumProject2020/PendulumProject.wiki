Version: 0.1.9+

`public class PieceTreeCompiler`

This class belongs to the `main` package.
This class belongs to the **Methodological layer**.

# Field Summary

`private static ArrayList<Class<Piece>> objectPieceList`

`private static ArrayList<Class<Piece>> methodPieceList`

`private static Map<String, Class<Piece>> objectPieceNameToClassMap`

`private static Map<String, Class<Piece>> methodPieceNameToClassMap`

`private static Map<Class<Piece>, Map<Class<Piece>, DataSet>> pieceClassToStaticDataSupersetMap`

`private static Map<Class<?>, Map<String, DataSet>> pieceClassToStaticNamedDataSupersetMap`

`private static Class<Piece> rootClass`

`private static Map<Class<Piece>, PieceProjection> pieceClassToProjectionMap`

# Method Summary

`public static ArrayList<Class<Piece>> findAndAddObjectPieces(ArrayList<String> objectPieceNames)`

`public static ArrayList<Class<Piece>> findAndAddObjectPieces(String...objectPieceNames)`

`public static ArrayList<Class<Piece>> findAndAddMethodPieces(ArrayList<String> methodPieceNames)`

`public static ArrayList<Class<Piece>> findAndAddMethodPieces(String...methodPieceNames)`

`public static boolean loadPieceTree(Class<Piece> rootClass1)`

`public static boolean tryHostingAnyFreePieceToAMegaSlot()`

`public static boolean loadPieceTree(String rootClassName)`

`public static boolean tryToFillAllSlots(PieceProjection pieceProjection)`

`public static PieceProjection GetFitFor(PieceProjection pieceProjection, String slotName)`

`public static Class<Piece> getSingleMethodSlotOccupant(Class<?> host, String slotName)`

`public static Class<Piece> getSingleObjectSlotOccupant(Class<?> host, String slotName)`

`public static DataSet extractAsDataSet(Class<?> requester, Class<?> target)`

`public static DataSet extractAsDataSet(Class<?> requester, String parameterName)`

`public static Class<Piece> getObjectPieceClass(String objectPieceName)`

`public static Class<Piece> getMethodPieceClass(String methodPieceName)`

## Getters and Setters

`public static ArrayList<Class<Piece>> getObjectPieceList()`

`public static void setObjectPieceList(ArrayList<Class<Piece>> objectPieceList)`

`public static ArrayList<Class<Piece>> getMethodPieceList()`

`public static void setMethodPieceList(ArrayList<Class<Piece>> methodPieceList)`

`public static Map<Class<Piece>, Map<Class<Piece>, DataSet>> getPieceClassToStaticDataSupersetMap()`

`public static void setPieceClassToStaticDataSupersetMap(Map<Class<Piece>, Map<Class<Piece>, DataSet>> pieceClassToStaticDataSupersetMap)`

`public static Class<Piece> getRootClass()`

`public static void setRootClass(Class<Piece> rootClass)`

`public static void setPieceClassToProjectionMap(Map<Class<Piece>, PieceProjection> pieceClassToProjectionMap )`

`public static Map<Class<Piece>, PieceProjection> getPieceClassToProjectionMap()`

`public static Map<Class<?>, Map<String, DataSet>> getPieceClassToStaticNamedDataSupersetMap()`

`public static void setPieceClassToStaticNamedDataSupersetMap(Map<Class<?>, Map<String, DataSet>> pieceClassToStaticNamedDataSupersetMap)`