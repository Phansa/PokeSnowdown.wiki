In order to add an item you will need to incorporate the correct logic into battle_controller.ml then edit several other files so that all aspects of the game will recognize your new item. For this tutorial I will use a very basic item, Zap Plate, to demonstrate how the process works.

These files are all found in the game folder.

In info.mli add the move to the list of moves that starts with the line 
"type item =
  Nothing | Leftovers | ... | ZapPlate"

In Pokemon.mli you will need to add three lines -

let item_list = ["leftovers";"choice band";..."zap plate"]

let getItemFromString str =
  match str with
  ...
  | "zap plate" -> ZapPlate"

let string_of_item item =
  match item with
  ...
  | ZapPlate -> "zap plate"

Implement the correct logic in the battle_controller.ml. This process could be trial and error for most items, so please test your item extensively before trying to add it into the game by giving it to a Pokemon in the Poke Editor and observing its effects.