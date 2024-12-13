# Class WebHandler

## Variables

- ssl_context - ssl context to wrap the server socket in, used to load user authentication certificate
- maze_pattern - Regular Expression pattern for retrieving the maze from the website
- clearner_dict - A python translation dictionary for removing unwanted symbols from the maze

## Methods

- send_request(request : str) -> str
    sends a request to the server

- request_page() -> str
    sends a viewing request to the server, returns the page data

- request_movement(direction : str) -> str
    sends a movement request to the server, returns the updated page data

- extract_maze(page_string) -> str
    extracts the maze from the page_string and cleans unwanted symbols

- get_maze() -> str
    requests a page and extracts the maze

