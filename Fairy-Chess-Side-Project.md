This article is about the **Tangible layer**.

The Fairy Chess side-project serves as a test to the [Epifyte model](https://github.com/PendulumProject2020/PendulumProject/wiki/Epifyte-Model) and demonstrates its range of uses.

A typical chess game setup modeled using epifytes is illustrated below. It should be read from bottom to top. A light blue arrow from A to B represents that A binds to B.

![](https://1.bp.blogspot.com/-5QfbDbTo2Ac/Xnl4L-Wh_wI/AAAAAAAAABk/ANhx3blkSNA1JC64D5YMTccVUqyECbi9gCLcBGAsYHQ/s1600/2020-03-24.png)

In the below explanation, in the case where the board is a square board, we denote the side length of the board (in terms of the number of cells) as N. 

There are several main things to understand and take note of:

1. The first thing that we have to decide is the relations between the board and the cells. There are three most intuitive approaches, and we can only choose one of them:
i) The board is an object, but the cells are not. That is, cells are represented solely by coordinates.
ii) The cells are objects, but the board is not. That is, the board is nothing more than the collection of cells.
iii) The board is an object, and the cells are also objects.
The approaches (i) and (ii) each has its flaws. For (i), it is difficult if you want to change the board structure in the middle of the game. For example, if you have a "Space destroyer" piece that destroys cells instead of pieces, erasing cells from the board, it will be difficult to enforce the idea that a cell is gone and cannot be used anymore. Consider another situation where you want to put a teleportation portal. In (iii), we can simply implement a quotient map by having two coordinate pairs map to the same cell. In (i), since the cells are indistinguishable from the coordinates, it is difficult to convey to the program the fact that two different coordinates now refer to the same cell. It is also not possible to accommodate the special situation where one cell contains two different pieces. Even more difficult are maneuvers like stuffing another chess board into a cell. For (ii), it is difficult to code the relations between the cells. Presumably, the cells will be connected to one another using a graph. For a square board, if one cell wants to access another cell on the board based on a location, the time complexity is O(N), since all edges between them must be traversed. This is unlike the case of (iii) where the time complexity is O(1) since there is a map from the set of coordinates to the set of cells. If we code a coordinate set into every one of the cells, there will be N^2 many coordinate sets, and therefore every change in the cell structure will take O(N^2) time. If we have the coordinate set as a static field or some other implementation of global variable, that would be logically more similar to (iii) than (ii). On the rationale of maximizing flexibility, we choose (iii) instead of the other two. The board is an epifyte, while each cell is an epifyte binding to the board.
2. The intuitive idea of a chess piece is separated into two components in this side-project: The Chess Piece and the Identity Bundle. The Chess Piece component merely represents the fact that the cell has an occupant, as well as links the piece to the controller (the player). The Identity Bundle is what determines 