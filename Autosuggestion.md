  When the user types a few letters of a word, the keyboard prompts the suggestions which are autosuggestion and allows the user to choose the word they desired.  
<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/auto1.JPG" height="333" width="162" ></a>  
As long as the user picks the word from autosuggestion, we keep the KeyTypeData(top) and TouchTypeData(bottom) in the database. 
<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/auto2.JPG" height="120" width="700" ></a> 
 
<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/auto3.JPG" height="120" width="700" ></a>  

**_CandidateView_** class is a view which responsible for autosuggestion, and its **__onTouchEvent(@NonNull MotionEvent me). _ _** which be called as a touch screen motion event occurs. Since **_MotionEvent.ACTION_UP_** only occurs when uses choose the word, we put our probes here. The following is the code logic for TouchTypeData saving.  
```  
                        final int index = MotionEventCompat.getActionIndex(me); 
                        long eventDownTime;  
                        int pointerId;  
                        HashMap<Integer, Long> idToDownTimeMap = new HashMap<>();  
                        pointerId = me.getPointerId(index);  
                        idToDownTimeMap.put(pointerId,me.getDownTime());  
                        eventDownTime = idToDownTimeMap.get(pointerId);  
                        BiAManager.getInstance(AnyApplication.getAppContext()).addMasterEntry(eventDownTime, me.getEventTime(), action, me.getPressure(index),
                                me.getX(index), me.getY(index), me.getTouchMajor(index), me.getTouchMinor(index), me.getPointerCount());
 ```  
First, by using _**MotionEventCompat.getActionIndex(me)**_ we get the pointer index portion and the point id of the MotionEvent me, then obtain the eventDownTime and save it in a HashMap **_idToDownTimeMap_**. In order to be consistent with other keyboard data, we assign eventDownTime as MotionEventDown by **_getDownTime()_** which returns the time (in ms) when the user originally pressed down to start a stream of position events. Finally, we call the probe _**addMasterEntry**_ to store the **_eventDowntime_**, **_MotionEvent_**, _**pressue**_, **_x coordinate_**, **_y coordinate_**, **_majoe axis_**, and **_minor axis_** by MotionEvent methods.  
On the other hand, the logic of KeyTypeData saving is as following:  
```
float  keyCentre_X = totallength[mSelectedIndex- 1] + mWordWidth[mSelectedIndex]/2;
                       float keyCentre_Y = getTop() + getHeight()/2;
                       float keyWidth = mWordWidth[mSelectedIndex];
                       float keyHeight = getHeight();
BiAManager.getInstance(AnyApplication.getAppContext()).addKeyDataOnlyAuto(eventDownTime, keyCentre_X, keyCentre_Y, keyWidth, keyHeight);
```
_**totallength[]**_ is an int array, and it saves the distance between the left border of the screen and the right border of the specific word choice. _**mWordWidth[]**_ is also an int array, which stores the length of each word suggestion. Also, mSelectedIndex is the index of the specific word selection. With these fields, we are able to obtain _**keyCentre_X**_ and **_keyWidth_** by **_totallength[]_** and **_mWordWidth[]_**. Moreover, **_keyHeight_** can be directly achieved by the view method **_getHeight()_**, and **_keyCentre_Y_** can be acquired by **_getHeight()_** and **_getTop()_** which also a view method. Finally, we store everything by the probe **_addKeyDataOnlyAuto_**.

 

