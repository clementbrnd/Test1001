# Test1001
suis-je seulement obligé d'en mettre une ?


Code de la recrue 1:

while get_x () != get_target_x () :
2 if get_x () < get_target_x () :
3 while get_direction () != EAST :
4 turn_left ()
5 else :
6 while get_direction () != WEST :
7 turn_left ()
8 while is_in_front_of_enemy () or not can_move () :
9 turn_left ()
10 if can_move () :
11 move ()
12 turn_right ()
13 move ()
14
15 while get_y () != get_target_y () :
16 if get_y () < get_target_y () :
17 while get_direction () != SOUTH :
18 turn_left ()
19 else :
20 while get_direction () != NORTH :
21 turn_left ()
22 while is_in_front_of_enemy () or not can_move () :
23 turn_right ()
24 if can_move () :
25 move ()
26 turn_left ()
27 move ()
28
29 destroy_voldemort ()