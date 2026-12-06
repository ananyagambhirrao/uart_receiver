UART Receiver
The project consists of a UART Receiver implementing a 4 state FSM. Inputs to the module are clk, rst, rx, data[7:0], data_valid, framing_error.
It also uses the 2 flip flop synchronizer and a negative edge detector for detecting negative edge of rx input. The sample_ticks are sample at the midpoint of data_bit.
The project yet lacks the frame_checker module. 
