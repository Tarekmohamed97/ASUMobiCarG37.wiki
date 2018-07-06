# components we used with the car
1. arduino mega R3
2. L298 motor driver (for two back wheels)
3. L293D motor driver (for two front wheels)
4. blutooth module 
5. fou4r small toys dc motor with gear box
6. car body chasis
7. three lithium ion battery (3.7V each)
8. ultra sonic sensor
9. three ir sensor (black color detector)
# base techniques
the car using four fixed separate controlled motors ( two driver ) for robust handeling
## Steering technique
we use Differential Steering as one side is opposite the other in rotation direction so the whole car rotate in its position
## obstacles avoid technique
as this piece of code
`
digitalWrite(33,HIGH);
delayMicroseconds(10);
digitalWrite(33,LOW);
intevral = pulseIn(35, HIGH);
if(intevral<2000)
{
car_backward();
delay(20);  
car_stop();
delay(1);
car_right();
delay(200);
car_stop();
}
`
we use ultra sonic sensor to calculate the distance as a wave intevral timing (we try it practical with out convert time to distance ) and save the time in intevral variable.
when the condition is true we use `
car_backward();
delay(20);  
`for braking then `car_stop()` then car `car_right();delay(200);` reposition it self in free obstacles direction.
and this repeat until intevral is >2000 then the control back to user.

## line following technique
it's very simple, when the middle detect black it goes forward , when right detect black it goes right until the middle detect black it goes forward again and the same with left ,and when 3 detect black at cross section it goes also forward.
 
 there is the function internal:
`bool sensor_R , sensor_M , sensor_L ;
  sensor_R = digitalRead(r_sensor);
  sensor_M = digitalRead(m_sensor);
  sensor_L = digitalRead(l_sensor);
   if( sensor_R == 0&& sensor_L == 0 && sensor_M == 0)
    car_forward(120,120);
   else if((sensor_R == 1 && sensor_L == 0 && sensor_M== 0) or(sensor_R == 1 && sensor_L == 0 && sensor_M == 1 ))
   car_left  (150);
   else if( sensor_R == 1&& sensor_L == 1 && sensor_M == 0)
    car_forward(90,90);
   else if ((sensor_R ==0 && sensor_L ==1 && sensor_M == 0 )  or (sensor_R == 0 && sensor_L ==1 && sensor_M ==1))
   car_right (150);`
## shapes technique
we used calibration at const speed and full battery to calculate the standard time of each 1 cm (1 degree with rotation) ,then multiplied by wanted distance (wanted degree in rotation).

for rectangle we used 1 m distance and 90 degree rotation .

for circle we made on side faster than the other side .

for infinite we use two circle with diffrent sides setup .
