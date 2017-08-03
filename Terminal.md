
## Terminal commands and responses

available controller commands, see `cmd.h`
```
void cmd_help() {
  log_println(F("---help---"));
  log_println(F("fsr fast NN # set avg fast rate to NN"));
  log_println(F("fsr slow NN # set avg slow rate to NN"));
  log_println(F("fsr lo NN # set avg event lower trigger to NN"));
  log_println(F("fsr hi NN # set avg event upper trigger to NN"));
  log_println(F("fsr inv B # change output invert mode to 0 or 1"));
  log_println(F("srv clr NN # rotate cleaner servo to NN degrees"));
  log_println(F("log mode NN # change logger mode to NN"));
  log_println(F("rom # report settings"));
}
```

### Initial report

when controller starts, it will report current settings (kept in eeprom):
```
make: Jul 31 2017 19:13:26
form=8
fsr_fast=4
fsr_slow=7
fsr_lo=7
fsr_hi=14
fsr_inv=1
log_fsr_event=1
log_fsr_stats=0
srv_ini_clr=0
```

### Log mode command

```
log mode NN
```

#### Available log modes

Effective mode is obtained from a bit mask enabling specific fields

See `log.h`

```
// on-demand fsr event reporting
#define LOG_FSR_EVENT_ALL   31 // all event fields
#define LOG_FSR_EVENT_TRIG  1  // event trigger value
#define LOG_FSR_EVENT_FAST  2  // fast average and deviation
#define LOG_FSR_EVENT_SLOW  4  // slow average and deviation
#define LOG_FSR_EVENT_DIFF  8  // difference between fast and slow average
#define LOG_FSR_EVENT_PULSE 16 // sensors event single pulse duration time

// periodic fsr status reporting
#define LOG_FSR_STATS_ALL   32 // all stats fields
#define LOG_FSR_STATS_LINE  32 // default status line

// enable all available fsr fields
#define LOG_FSR_ALL         63 // both event and stats
```

#### Sample log output

`log mode 63`

event:
```
B@6237     | G=14 | C0 F=1022/4  S=1021/1  D=+1  | C1 F=1014/1  S=1014/1  D=+0  | C2 F=1018/6  S=1003/2  D=+15 | C3 F= 998/58 S= 988/8  D=+10 | 
E@6244     | G= 3 | P=7    | 
B@6250     | G=15 | C0 F=1022/3  S=1021/1  D=+1  | C1 F=1014/1  S=1014/1  D=+0  | C2 F=1016/13 S=1003/3  D=+13 | C3 F=1003/49 S= 988/9  D=+15 | 
E@6267     | G= 5 | P=17   | 
B@6277     | G=19 | C0 F=1021/1  S=1021/1  D=+0  | C1 F=1013/2  S=1014/1  D=-1  | C2 F= 991/19 S=1001/4  D=-10 | C3 F= 961/39 S= 986/11 D=-25 | 
E@6285     | G= 6 | P=8    | 

```
stats:
```
T@465403   | L=217  | C0 S= 316/0  | C1 S= 277/0  | C2 S= 287/0  | C3 S= 283/0  | 
T@468408   | L=216  | C0 S= 316/0  | C1 S= 278/0  | C2 S= 286/0  | C3 S= 283/1  | 
T@471427   | L=217  | C0 S= 316/0  | C1 S= 278/0  | C2 S= 287/0  | C3 S= 283/0  | 
```

`log mode 30`

event only:
```
B@6237     | C0 F=1022/4  S=1021/1  D=+1  | C1 F=1014/1  S=1014/1  D=+0  | C2 F=1018/6  S=1003/2  D=+15 | C3 F= 998/58 S= 988/8  D=+10 | 
E@6244     | P=7    | 
B@6250     | C0 F=1022/3  S=1021/1  D=+1  | C1 F=1014/1  S=1014/1  D=+0  | C2 F=1016/13 S=1003/3  D=+13 | C3 F=1003/49 S= 988/9  D=+15 | 
E@6267     | P=17   | 
B@6277     | C0 F=1021/1  S=1021/1  D=+0  | C1 F=1013/2  S=1014/1  D=-1  | C2 F= 991/19 S=1001/4  D=-10 | C3 F= 961/39 S= 986/11 D=-25 | 
E@6285     | P=8    | 
```

periodic stats from fsr averages:
```
T@347106   | L=224  | C0 S= 428/0 | C1 S= 410/1 | C2 S= 530/1 | C3 S= 408/0 | 
```
mean the following:
- `T@347106` : time stamp, milliseconds since restart
- `L=224` : loop time or sample period, microseconds
- `C0 S= 428/0` : each channel: (slow average) / (slow deviation)

on-demand event logging of fsr averages:
```
B@351647   | C0 F= 416/1  S= 421/2  D=-5  | C1 F= 400/1  S= 404/1  D=-4  | C2 F= 518/1  S= 523/2  D=-5  | C3 F= 397/1  S= 403/1  D=-6  | 
E@351672   | P=25   | 
```
mean the following:
- `B@351647` : beginning of detected plate touch
- `G=14` : summary trigger value at the event
- `C0 F= 416/1  S= 421/2  D=-5` : for each channel:
- `F= 416/1` : (fast average) / (fast deviation)
- `S= 421/2` : (slow average) / (slow deviation)
- `D=-5` : difference between (fast average) vs (slow average)
- `E@351672` : ending of detected plate touch
- `P=25` : event pulse duration, milliseconds
