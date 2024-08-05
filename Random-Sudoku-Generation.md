I have C source for a random puzzle generator.

enum cell_info { YES, NO, MAYBE };
struct sudoku_info
{
    int grid[9][9];
    cell_info info[9][9][9];
    int known;
};

// sets all cells to 0 and info to MAYBE
init(&sudoku);

// randomly tries to assign a value to a cell. Tries to solve from the suggestion and recursively calls fill until a unique solution is found. 
fill(&sudoku);

display_grid(&sudoku);
thin(&sudoku);