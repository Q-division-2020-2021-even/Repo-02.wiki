![WhatsApp Image 2021-06-16 at 4 42 11 PM](https://user-images.githubusercontent.com/83570046/122209205-e6bba800-cec1-11eb-87ea-2f86bbc72c21.jpeg)


### Task-1 Assign weights to objectives 
| Objectives | Weights |
|------------|---------|
| Portability | 8  |                                                 
| Offline mode| 7 |
| Single player |  7 |
| Medium level| 5 |



### Task-2 Write Pugh for the 4 alternative designs shown in figure

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-------------------|---------|----------|----------|----------|----------|
| Portability           | 8  |   + +   |    +   |  Datum      |   +     |
| Offline mode          | 7  |    +    |    +   |  Datum      |    +    |
| Single player         | 7  |    +    |    + - |  Datum      |   + -   |
| Medium level          | 5  |   +     |    +   |  Datum      |    +    | 
| Score(+)              |    |    35   |    27  |    0        |   27    |  
| Score(-)              |    |   +0    |   -7   |    0        |   -7    |
| Total                 |    |   35    |   20    |     0       |    20   |


| Design no | Objective | Score allocated | Justification for the score |
|-----------|-----------|-----------------|-----------------------------|
| 1 | Portability  |16|  As it is not connected to any electronic devices it is easily portable  |
|   | Offline player | 7| No internet connectivity is needed  | 
|   | Single player  |7| It would be easy for player because of joystick control  |
|   | Medium level    |5| Simple medium level with players friendly | 
| 2 | Portability   |8  |As it is not connected to any electronic devices it is easily portable | 
|   | Offline player |7 |No internet connectivity is needed |
|   | Single player  |0  | It would be difficult for players to play as it is connected to tab |
|   |  Medium level   |5 |Simple medium level with players friendly | 
| 3 | Portability   |0| |
|   | Offline player |0| |
|   |  Single player |0|   |
|   | Medium level   |0|   |
| 4 | Portability  |8|  As it is connected to mobile its would be slight difficult for portability|
|   | Offline player |7|  No internet connectivity is needed|
|   |  Single player |0| It would be difficult for players to play as it is connected to tab |
|   |  Medium level  |5|  Simple medium level with players friendly | 



# Concept selected 
![20210616_090132](https://user-images.githubusercontent.com/83573258/122154053-c8ce5300-ce81-11eb-91e4-8fcd8b108bf8.jpg)

## Function clustering 
![CaptGYYure](https://user-images.githubusercontent.com/83581278/122426689-12b45780-cfae-11eb-8588-5f9088736285.PNG)



| Maze holding unit | Notification | Controlling unit |
|-------------------|--------------|------------------|
| Medium level branching|Red light when game gets over|Move front|
|Maze board should move front|Beep sound when game gets over|Move back|
|Maze board should move back|"Good luck next time when player fails to complete game in 100 second|Move left|
|Maze board should move left|Light should on when game gets started|Move right|
|Maze board should move right|Lighting to work in night|Restart game|
| |Sound effect while playing game||







## Subsystem list 
| Sl.no | Subsystem |
|-------|-----------|
|1|Maze holding unit|
|2|Notification|
|3|Controlling unit|




### Interaction details between subsystems 

|Maze holding unit|Notification|Controlling unit|
|-----------------|------------|---------------|
|Energy|![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right
|Data|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|
|Material|![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|



|Notification|Controlling unit|Maze holding unit|
|------------|----------------|-----------------|
|Energy|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|
|Data| ![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |
|Material| ![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right

        
|Controlling unit|Maze holding unit|Notification|
|----------------|-----------------|------------|
|Energy|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |

                               
|Data| ![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|

          
|Material|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |

      
