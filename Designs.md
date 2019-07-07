# EDA design

EDA designs are in the folder `CAD/EDA`. We used `KiCAD` version 5.1.2.
PCB routing is done using `FreeRouting` which is part of [LayoutEditor](https://layouteditor.com/) suite.
After installation on `OpenSUSE/Ubuntu` , you can find FreeRouting java binary at `/opt/layout/bin/freeRouting.jar`

## How to do create single sided PCB routing using FreeRouting.

[This video](https://www.youtube.com/watch?v=LDC5TLkJEqI) explains how to force
single sided PCB when KiCAD and FreeRouting is used. 

## Commands

After exporting PCB to `Specctra DSN` (`File->Export`), I used the following command to invoke
FreeRouting (assuming you saved your export to `AnimalBehaviour.dsn` file)

```
java -jar /opt/layout/bin/freeRouting.jar -de AnimalBehaviour.dsn 
```
If routing is successful, export final result to a session file. And import
this session file back into KiCAD. Routing is done!