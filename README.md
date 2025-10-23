# object-pickup-detection-using-hand-gestures
#This project detects object pickup actions using hand gestures from live video input. It leverages YOLOv8 for object detection, Deep SORT for tracking, and a custom hand detection module to determine whether a person has picked up an object using their hand (based on finger proximity)
#Detect Objects using YOLOv8 and track them with Deep SORT.
#Detect Hand/Fingers from each frame using a custom function detect_hand().
#Check if fingers are close to an object.
#If yes, find the closest person and label them as the picker.
#Draw green bounding boxes for picked objects and blue/red for person/object otherwise.
#Print log of all picked objects at the end.
