
## Setup instructions

setup involves:
- uploading firmware,
- connecting serial terminal,
- balancing idle sensor pressure,
- adjusting rail screws to target force

target values for slow average S:
- bed temp @ 25C: S=600 +- 100 
- bed temp @ 85C: S=300 +- 50 

target values for leveling pulse duration P:
- bed temp @ 25C: P=25 +- 7 
- bed temp @ 85C: P=30 +- 10

### Connect terminal

* clone project repository

* connect arduino nano to octopi via usb

* upload firmware via octopi with `script/octopi-m168.sh`

* connect serial terminal session to the arduino nano with `script/terminal.sh`

observe initial connect prompt:
```
make: Jul 31 2017 19:13:26
form=8
fsr_fast=4
fsr_slow=7
fsr_lo=7
fsr_hi=14
fsr_inv=1
log_fsr_event=0
log_fsr_stats=0
srv_ini_clr=0
---
cmd >
```

### Enable logging for fsr events and fsr stats

type commands:   
```
cmd> log fsr event
cmd> log fsr stats
```

observe controller starts to print fsr stats:
```
T@542515   | L=224  | C0 S=1023/0 | C1 S=1023/0 | C2 S=1023/1 | C3 S=1023/0 | 
T@543518   | L=225  | C0 S=1023/0 | C1 S=1023/0 | C2 S=1023/0 | C3 S=1023/0 | 
T@544522   | L=224  | C0 S=1023/0 | C1 S=1023/0 | C2 S=1023/1 | C3 S=1023/0 | 
```

### Connect FSR-402 sensors to the board @ 25C

- observe system led blinking on touch
- place glass sheet on the plate, open hands
- place 300 g weight on the glass, in the center
- use aluminum foil shim on one channel to equalize all 4 points
- remove weight

adjust rail screws to even S reading 600 +- 100 among all 4 channels:
```
T@742515   | L=224  | C0 S= 568/0 | C1 S= 680/0 | C2 S= 653/1 | C3 S= 521/0 | 
T@743518   | L=224  | C0 S= 569/1 | C1 S= 680/0 | C2 S= 654/0 | C3 S= 522/0 | 
T@744522   | L=225  | C0 S= 567/0 | C1 S= 681/0 | C2 S= 654/0 | C3 S= 522/0 | 
```

### Heat bed to maximum fsr temperature @ 85C

adjust rail screws to even S reading 300 +- 50 among all 4 channels:
```
T@338088   | L=224  | C0 S= 332/1 | C1 S= 316/0 | C2 S= 336/0 | C3 S= 311/0 | 
T@339093   | L=224  | C0 S= 331/0 | C1 S= 315/0 | C2 S= 335/0 | C3 S= 311/0 | 
T@340097   | L=224  | C0 S= 331/0 | C1 S= 315/0 | C2 S= 335/1 | C3 S= 310/0 |
```

### Issue custom commands/auto-home

```
  #define USER_DESC_1 "Auto Home"
  #define USER_GCODE_1 "G28 X0 Y0" "\n" "G90" "\n" "G0 X100 Y100 F3000" "\n" "G28 Z0"
```

observe two Z-homing events, first long and then short:
```
T@347106   | L=224  | C0 S= 428/0 | C1 S= 410/1 | C2 S= 530/1 | C3 S= 408/0 | 
T@348112   | L=224  | C0 S= 428/1 | C1 S= 409/1 | C2 S= 530/0 | C3 S= 407/0 | 
B@349091   | C0 F= 421/2  S= 427/1  D=-6  | C1 F= 404/1  S= 408/1  D=-4  | C2 F= 526/1  S= 529/1  D=-3  | C3 F= 401/1  S= 406/1  D=-5  | 
T@349124   | L=232  | C0 S= 427/1 | C1 S= 408/1 | C2 S= 529/1 | C3 S= 406/1 | 
E@349150   | P=59   | 
T@350097   | L=226  | C0 S= 425/1 | C1 S= 406/1 | C2 S= 526/1 | C3 S= 405/1 | 
T@351095   | L=225  | C0 S= 422/1 | C1 S= 405/1 | C2 S= 524/1 | C3 S= 404/1 | 
B@351647   | C0 F= 416/1  S= 421/2  D=-5  | C1 F= 400/1  S= 404/1  D=-4  | C2 F= 518/1  S= 523/2  D=-5  | C3 F= 397/1  S= 403/1  D=-6  | 
E@351672   | P=25   | 
T@352106   | L=226  | C0 S= 420/1 | C1 S= 403/1 | C2 S= 522/2 | C3 S= 402/1 | 
T@353102   | L=226  | C0 S= 419/0 | C1 S= 401/0 | C2 S= 521/0 | C3 S= 400/0 |
```

### Enalbe logging for fsr events only

type commands:
```
cmd> log fsr off
cmd> log fsr event
```

### Issue custom command/auto-level 

```
  #define USER_DESC_2 "Auto Level"
  #define USER_GCODE_2 "G28 Z0" "\n" "G29 P1" "\n" "G29 T"
```

observe multiple leveling events:
```
B@773933   | C0 F= 330/0  S= 333/1  D=-3  | C1 F= 297/0  S= 302/1  D=-5  | C2 F= 340/0  S= 349/1  D=-9  | C3 F= 316/0  S= 317/1  D=-1  | 
E@773963   | P=30   | 
B@775577   | C0 F= 322/0  S= 332/2  D=-10 | C1 F= 296/0  S= 302/1  D=-6  | C2 F= 348/0  S= 350/1  D=-2  | C3 F= 316/1  S= 317/1  D=-1  | 
E@775612   | P=35   | 
B@777213   | C0 F= 323/0  S= 333/1  D=-10 | C1 F= 300/0  S= 302/1  D=-2  | C2 F= 349/0  S= 349/0  D=0   | C3 F= 312/1  S= 317/1  D=-5  | 
E@777245   | P=32   | 

```

### Review auto-level report in the octopi terminal

this is a result of `G29 T` command 

observe resulting mesh:
```
Recv: Bed Topography Report:
Recv: 
Recv: (0,4)                           (4,4)
Recv: (0,200)                        (200,200)
Recv:  -0.255   -0.192   -0.117   -0.112   -0.242
Recv: 
Recv:  -0.137   -0.112   -0.047   -0.057   -0.180
Recv: 
Recv:  -0.090   -0.077  [-0.007]  -0.052   -0.177
Recv: 
Recv:  -0.120   -0.077   -0.057   -0.107   -0.187
Recv: 
Recv:  -0.202   -0.117   -0.082   -0.110   -0.227
Recv: (0,0)                            (200,0)
Recv: (0,0)                             (4,0)
```

### Configure initial z offset

this adapts for controller systemic error and filament tolerance for "squish"

insert into octopi gcode scripts:
```
; M851 Z+0.075 ; probe offset PLA
M851 Z+0.150 ; probe offset NYLON
```

### Use burn-in

it may require several warmup / cooldown cycles with adjustments 
for sensors/mounts to stabilize value ranges;
also, over time difference between values in hot and cold states
will also shrink
 

