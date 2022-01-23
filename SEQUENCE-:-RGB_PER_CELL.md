SEQUENCE : RGB_PER_CELL

# CLASS
```SystemVerilog
class rgb_per_cell extends rgb_set_cell;
```

# NEW CONSTRUCT
```SystemVerilog
function new(string name = "rgb_per_cell");
    super.new(name);
    selected_box = gre_rand_select;
endfunction: new
```

# METHOD
```SystemVerilog
function void pre_randomize_call(input cell_set choices,int set_increment,set_cell_red,set_cell_gre,set_cell_blu);
    selected_box = choices;
    pre_call_set(set_increment,set_cell_red,set_cell_gre,set_cell_blu);
endfunction: pre_randomize_call
```