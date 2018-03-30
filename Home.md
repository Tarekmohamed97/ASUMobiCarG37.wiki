# components we used with the car
1. arduino mega R3
2. L298 motor driver (for two back wheels)
3. L293D motor driver (for two front wheels)
4. blutooth module 
5. fou4r small toys dc motor with gear box
6. car body chasis
7. three lithum ion battery (3.7V each)
8. ultra sonic sensor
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


