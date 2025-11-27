# Basic operation

```
mkdir -p catkin_ws/src
cd cakin_ws/src
git clone https://github.com/PurpleWildRose/mavlink
```

or
git clone https://github.com/mavlink/mavlink.git --recursive
```
cd ..
catkin build mavlink
```

##########################################################################

# if you want to create libraries (v2/v1      C/C++/JS...)   *****use GUI*****
cd mavlink
python -m mavgenerator.py
