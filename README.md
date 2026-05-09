# fifo
# TEST CASE:

# write operation:

<img width="1919" height="1015" alt="Screenshot 2026-05-07 160633" src="https://github.com/user-attachments/assets/9e84c777-b131-43e5-abc0-ef518f3b9f5d" />

#SCENERIO:

In write operation after the 10 sec delay, the reset is set to 1 and the write enable is made 1 and the FIFO 
reads the value of 170 which is given as 8’hAA in the TB. The FULL and EMPTY stays 0.

# Read Operation:

<img width="1919" height="1015" alt="Screenshot 2026-05-07 160633" src="https://github.com/user-attachments/assets/a4116bcd-17db-48fb-8fb3-3db176adb837" />

#SCENERIO:

In Read Operation the input data AA was written into the FIFO when wr_en became HIGH. Later, when rd_en became
HIGH, the FIFO read the stored data and the output became AA. 

# FULL CONDITION:

<img width="1919" height="1011" alt="Screenshot 2026-05-07 160737" src="https://github.com/user-attachments/assets/910f9019-29d5-4278-9e4e-46b61b3992fc" />

#SCENERIO:

In full condition different data values were continuously written into the FIFO when wr_en became HIGH repeatedly.

# EMPTY CONDITION:

<img width="1919" height="1013" alt="Screenshot 2026-05-07 155831" src="https://github.com/user-attachments/assets/42c054ca-a92e-44a2-a580-763d4bfb6895" />

#SCENERIO:

In empty condition Initially, no data was written into the FIFO (wr_en = 0) and no read operation occurred (rd_en = 0).

# SINGLE ELEMENT:

<img width="1919" height="1015" alt="Screenshot 2026-05-07 160633" src="https://github.com/user-attachments/assets/8a831823-f6c3-4714-8924-2d45badce38c" />

#SCENERIO:

In single element a single data value 55 was written into the FIFO when wr_en became HIGH. Later, when rd_en
became HIGH, the same data 55 was read from the FIFO and appeared at data_out.

# MULTIPLE WRITES:

<img width="1919" height="1015" alt="Screenshot 2026-05-07 160438" src="https://github.com/user-attachments/assets/8b399438-e1bb-487b-b82f-0e6470ede093" />

#SCENERIO:

In multiple writes multiple data values (00 to 0F) were written into the FIFO as wr_en became HIGH repeatedly. Since
no read operation occurred (rd_en = 0).

# MULTIPLE READS:

<img width="1919" height="1016" alt="Screenshot 2026-05-07 155926" src="https://github.com/user-attachments/assets/52d3c834-55b8-4fcd-a055-4abf25d7ed80" />

#SCENERIO:

In multiple reads the waveform shows a FIFO performing multiple write and read operations. Inputs are clk, rst_n,
wr_en, rd_en, and data_in[7:0]; outputs are data_out[7:0], full, and empty. 

# WRAP AROUND:

<img width="1919" height="1015" alt="Screenshot 2026-05-07 160438" src="https://github.com/user-attachments/assets/365d997c-4ae6-47e7-9f58-d680b67c9551" />

#SCENERIO:

In wrap around the waveform, the FIFO successfully writes a data sequence from 00 to 0f (hex), filling its total
depth of 16 slots. After the address wraps around, the data_in returns to 77, but the internal count
and full flags show a red X, indicating a logic error or an uninitialized state in the counter.

# SIMULTANEOUS READ WRITE:

<img width="1919" height="1020" alt="Screenshot 2026-05-07 160539" src="https://github.com/user-attachments/assets/26c17243-2b4d-460b-af7e-dde6fb0a1803" />

#SCENERIO:

In simultaneous read write both read and write are active, the FIFO should ideally maintain its current
level, but the X on the count bus suggests the pointer logic is failing to calculate the net change of
zero during concurrent pulses.

# RESET:

<img width="1919" height="1015" alt="Screenshot 2026-05-07 160633" src="https://github.com/user-attachments/assets/97ddcefd-6daf-4c94-8c0c-816dc178cf53" />

#SCENERIO:

In reset the active-low reset rst_n is high (inactive), but the FIFO remains in an uninitialized
state with the count signal showing a red X. Even though a write operation is attempted at 10ns
with data_in at ff, the internal logic fails to resolve, indicating that the FIFO was likely never properly
cleared by a low pulse on the reset line.

# OVERFLOW:

<img width="1919" height="1011" alt="Screenshot 2026-05-07 160737" src="https://github.com/user-attachments/assets/60164977-f81e-47b8-b70d-7bebe0b36cf6" />

#SCENERIO:

In overflow test case, the wr_en remains high while a continuous stream of data (from 24 to aa)
is pushed into the FIFO, eventually exceeding its defined depth of 16. The empty flag correctly stays
low, but the full flag fails to assert high, indicating that the overflow protection or status logic is not
functioning as intended.

# UNDERFLOW:

<img width="1919" height="1013" alt="Screenshot 2026-05-07 155831" src="https://github.com/user-attachments/assets/2a1580ec-859b-44f4-9e1d-a26095dac14b" />

#SCENERIO:

In underflow At 10ns, the rd_en (read enable) is pulled high while the empty flag is already at 1, indicating
no data is available to be read.
Resultant Output: The data_out remains at 00, and since there is no data to remove, the empty flag











