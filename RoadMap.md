Scacchi Painter Universal - Roadmap
===================================

### Version 0.0.3
* [ ] Read only access to Online DB (http://www.yacpdb.org)

### Version 0.0.2

* [ ] Solving problems with `direct-mate` stipulation
* [ ] Solving problems with `help-mate` stipulation
* [ ] Load and display positions from `*.sp2` file

### Version 0.0.1 (February 2018)

* [ ] Move generations
  * [X] Single Piece move generation
    * [X] Pawn
      * [X] Standard moves
      * [X] Standard captures
      * [X] en-passant
    * [X] King
      * [X] Standard moves
      * [X] Standard captures
      * [X] Castling (king part)
    * [X] Rock
    * [X] Bishop
    * [X] Horse
    * [X] Queen
  * [X] Bitboard to List of Moves
  * [X] Generation of useful bitboard on Move
  * [ ] After-Moves (Multi piece moves, castling rock move, moves with change of piece type like promotions)
  * [ ] Recursive Move generation
* [X] API - Board structure
* [X] API - Import board from FEN
