# ARM Architecture
ARM Cortex-M3: STM32F103C8T6

## ISA: Thumb-2

### Harvard Arch.
Comparison with Von Neumann Model:  
1. V: Instruction and Data share the single bus.  
2. H: There're I-Code, D-Code and System buses.

### Bus  
1. I-Code Bus: Fetch the Instruction in Flash.
2. D-Code Bus: Access the Data in Flash.
3. System Bus: All others. (SRAM, Peripherals, External RAM/Device)

### Mode
Thread/Handler Mode
1. Thread Mode
    Default, the main task and normal RTOS tasks.  
    Unprivileged or Privileged Mode.
2. Handler Mode  
    Switch into this mode as Exception/Interrupt triggered.
    Privileged Mode.  

Privileged/Unprivileged Mode
1. Privileged Mode
  