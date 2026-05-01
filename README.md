# Verification of Dual Port RAM using UVM  

## Dual Port RAM – Design Specification  
### Overview 
 This module implements a true dual-port RAM with independent access on both ports. Each port supports simultaneous read and write operations with separate clocks, enabling concurrent memory transactions.

The design is fully parameterized and suitable for FPGA/ASIC synthesis.

### Key Features 
  *True dual-port memory (Port A & Port B operate independently)
  *Separate clocks for each port (clk_a, clk_b)
  *Byte-enable support for partial writes
  *Synchronous read operation
  *Fully parameterized data width and depth
  *Concurrent read/write capability

3. PARAMETERS

Parameter Name : DATA_WIDTH
Description    : Width of data bus in bits
Default Value  : 32

Parameter Name : ADDR_WIDTH
Description    : Address width (Depth = 2^ADDR_WIDTH)
Default Value  : 8

---

4. MEMORY ORGANIZATION

* Depth       : 2^ADDR_WIDTH
* Word Size   : DATA_WIDTH bits
* Byte Width  : DATA_WIDTH / 8

Memory is implemented as:
reg [DATA_WIDTH-1:0] mem [0:DEPTH-1];

---

5. PORT INTERFACE

PORT A

clk_a   : Input  : Clock for Port A
en_a    : Input  : Enable signal
we_a    : Input  : Write enable
be_a    : Input  : Byte enable (1 bit per byte)
addr_a  : Input  : Address
din_a   : Input  : Write data
dout_a  : Output : Read data

PORT B

clk_b   : Input  : Clock for Port B
en_b    : Input  : Enable signal
we_b    : Input  : Write enable
be_b    : Input  : Byte enable (1 bit per byte)
addr_b  : Input  : Address
din_b   : Input  : Write data
dout_b  : Output : Read data

---

6. FUNCTIONAL BEHAVIOR

WRITE OPERATION

A write occurs on the rising edge of the respective clock when:
en_x = 1 and we_x = 1

Byte-wise write is controlled using be_x:

* Each bit in be_x corresponds to one byte
* Only enabled bytes are updated

READ OPERATION

* Reads are synchronous
* Data is available on dout_x after the rising clock edge
* Read occurs when:
  en_x = 1

If read and write occur to the same address in the same cycle, the design exhibits write-first behavior (new data is returned).

---

7. CLOCKING SCHEME

* Port A and Port B operate on independent clocks
* Supports:

  * Same clock operation
  * Asynchronous clock domains

---

8. CONCURRENT ACCESS BEHAVIOR

Different addresses:

* Fully independent operation

Same address, both read:

* Safe

Same address, one write:

* Read-during-write behavior is implementation-dependent

Same address, both write:

* Undefined behavior (last-write-wins not guaranteed)

---

9. BYTE ENABLE LOGIC

Byte enables allow selective updates using:

mem[addr][8*i +: 8] <= din[8*i +: 8]  (if be[i] == 1)

This enables efficient sub-word writes such as byte or half-word updates.

---

10. RESET BEHAVIOR

* No explicit reset is implemented
* Memory contents are undefined at power-up unless initialized externally

---

11. SYNTHESIS NOTES

* Maps efficiently to:

  * FPGA Block RAM (BRAM)
  * Distributed RAM (for smaller sizes)

* Ensure synthesis tool correctly infers dual-port RAM

* Vendor-specific inference guidelines may apply for optimal results

---

12. LIMITATIONS

* No collision handling for simultaneous writes to the same address
* No ECC or parity support
* No built-in memory initialization

---

13. USE CASES

* Buffers and FIFOs
* Register files
* Shared memory between clock domains
* AXI/AHB memory backends
* Cache or tag storage

---

14. TIMING DIAGRAMS & WAVEFORMS

---

NOTE:

* All operations occur on the **rising edge of the clock**
* `X` denotes don't care / undefined
* `----` indicates stable signal
* `↑` indicates rising clock edge

---

## 14.1 WRITE OPERATION (PORT A)

Condition: `en_a = 1`, `we_a = 1`

Clocked write with byte enable

Time --->

clk_a    :  _**/‾‾‾_**/‾‾‾_**/‾‾‾_**
↑        ↑        ↑

en_a     :  ----1--------1--------1-----
we_a     :  ----1--------1--------0-----
be_a     :  ----1111-----1100------------
addr_a   :  ----A0-------A1--------------
din_a    :  ----D0-------D1--------------

mem[A0]  :  ----OLD------D0 (written)----
mem[A1]  :  --------OLD------Partial D1--

dout_a   :  ----OLD------D0--------------

Explanation:

* At first rising edge → full write to A0
* At second rising edge → partial write to A1 (based on byte enable)
* Read is also updated (write-first behavior)

---

## 14.2 READ OPERATION (PORT A)

Condition: `en_a = 1`, `we_a = 0`

Time --->

clk_a    :  _**/‾‾‾_**/‾‾‾_**/‾‾‾_**
↑        ↑        ↑

en_a     :  ----1--------1--------1-----
we_a     :  ----0--------0--------0-----
addr_a   :  ----A0-------A1-------A2----

mem      :       D0       D1       D2

dout_a   :  ----X--------D0-------D1----

Explanation:

* Read is synchronous
* Data appears **one clock cycle later**
* First cycle output is undefined (pipeline latency)

---

## 14.3 READ-DURING-WRITE (SAME PORT)

Condition: `en_a = 1`, `we_a = 1`, same address

Time --->

clk_a    :  ***/‾‾‾_**/‾‾‾_*_
↑        ↑

addr_a   :  ----A0-------A0-----
din_a    :  ----DNEW------------

mem[A0]  :  ----OLD------DNEW---

dout_a   :  ----OLD------DNEW---

Explanation:

* This design is **WRITE-FIRST**
* New data is visible immediately after write

---

## 14.4 DUAL PORT INDEPENDENT ACCESS

Port A and Port B operate independently

Time --->

clk_a    :  ***/‾‾‾_***_**/‾‾‾_**
↑              ↑

clk_b    :  ******/‾‾‾_******/‾‾‾_
↑              ↑

Port A:
en_a     :  ----1---------------1---
we_a     :  ----1---------------0---
addr_a   :  ----A0--------------A1--
din_a    :  ----D0------------------

Port B:
en_b     :  ----1---------------1---
we_b     :  ----0---------------1---
addr_b   :  ----B0--------------B1--
din_b    :  --------------------D1--

dout_a   :  ----OLD------D0----------
dout_b   :  ----X--------DATA(B0)----

Explanation:

* Completely independent clocks
* Both ports can read/write simultaneously
* No interference if addresses differ

---

## 14.5 WRITE COLLISION (SAME ADDRESS)

Condition: Both ports write to same address

Time --->

clk_a    :  _**/‾‾‾_**
↑

clk_b    :  _**/‾‾‾_**
↑

addr_a   :  ----A0-----
addr_b   :  ----A0-----

din_a    :  ----DA-----
din_b    :  ----DB-----

mem[A0]  :  ----UNKNOWN----

Explanation:

* Simultaneous writes to same address → **UNDEFINED**
* Final stored value depends on:

  * Clock skew
  * Synthesis tool
  * Hardware implementation

---

## 14.6 BYTE ENABLE WRITE EXAMPLE

DATA_WIDTH = 32 → 4 bytes

Time --->

be_a     :  ----1010-----
din_a    :  ----AABBCCDD-
mem[A0]  :  ----11223344-

Result:

* Byte 0 (LSB) → NOT written
* Byte 1 → written (CC)
* Byte 2 → NOT written
* Byte 3 → written (AA)

Final mem[A0]:
AA 22 CC 44

Explanation:

* Only selected bytes are updated
* Useful for sub-word operations

---

15. TIMING SUMMARY

---

## Operation Type        Latency        Behavior

Read                  1 cycle        Synchronous
Write                 0 cycle        On clock edge
Read-after-write      1 cycle        Write-first
Dual-port access      0 cycle        Parallel
Same-address write    Undefined      Avoid in design

