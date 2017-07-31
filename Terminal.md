
## Terminal commands and responses

available controller commands, see ```cmd.h```
```
void cmd_help() {
  Serial.println(F("---help---"));
  Serial.println(F("fsr fast NN # set avg fast rate to NN"));
  Serial.println(F("fsr slow NN # set avg slow rate to NN"));
  Serial.println(F("fsr lo NN # set avg event lower trigger to NN"));
  Serial.println(F("fsr hi NN # set avg event upper trigger to NN"));
  Serial.println(F("fsr inv B # change output invert mode to 0 or 1"));
  Serial.println(F("srv clr NN # rotate cleaner servo to NN degrees"));
  Serial.println(F("log fsr event # enable on-demand report of avg"));
  Serial.println(F("log fsr stats # enable periodic report of avg"));
  Serial.println(F("log fsr off # disable all fsr reports of avg"));
  Serial.println(F("rom # report settings"));
}
```

### initial report

when sensor starts, it will report current settings (kept in eeprom):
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

### log fsr stats

periodic stats from fsr averages:
```
T@347106   | L=224  | C0 S= 428/0 | C1 S= 410/1 | C2 S= 530/1 | C3 S= 408/0 | 
T@348112   | L=224  | C0 S= 428/1 | C1 S= 409/1 | C2 S= 530/0 | C3 S= 407/0 | 
```

mean the following:
- `T@347106` : time stamp, milliseconds since restart
- `L=224` : loop time or sample period, microseconds
- `C0 S= 428/0` : each channel: (slow average) / (slow deviation)

### log fsr event

on-demand event logging of fsr averages:
```
B@351647   | C0 F= 416/1  S= 421/2  D=-5  | C1 F= 400/1  S= 404/1  D=-4  | C2 F= 518/1  S= 523/2  D=-5  | C3 F= 397/1  S= 403/1  D=-6  | 
E@351672   | P=25   | 
```

mean the following:
- `B@351647` : beginning of detected plate touch
- `C0 F= 416/1  S= 421/2  D=-5` : for each channel:
- `F= 416/1` : (fast average) / (fast deviation)
- `S= 421/2` : (slow average) / (slow deviation)
- `D=-5` : difference between (fast average) vs (slow average)
- `E@351672` : ending of detected plate touch
- `P=25` : event pulse duration, milliseconds
