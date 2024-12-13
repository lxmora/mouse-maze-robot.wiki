# Class Maze

## Variables

- server : WebHandler()
   Handles server requests

- maze_buffer : list
   Stores the most recent maze string 

- max_depth : int
   Determines the size of the maze_array

- maze_array : numpy.ndArray
   A 2D array that contains all maze nodes

## Methods

- save()
   saves the max_depth, current_position and maze_array, into the maze.dat file using pickle serialization

- load() -> Maze
   loads and returns a Maze object from the maze.dat file using pickle serialization

- update_maze()
   refreshes the maze_buffer from the server

- move_up()/move_down()/move_left()/move_right()
    moves the position and maze view once in the corresponding direction

- check_edges(maze_string : str, edge_list : list) - > list
    returns a list of edges that are present in the maze_string

- process_maze_string()
    finds edges on the maze_buffer and opens them on the maze_array

- check_adjacent()

