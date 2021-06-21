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
|Data| ![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |
|Material| ![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right

        
|Controlling unit|Maze holding unit|Notification|
|----------------|-----------------|------------|
|Energy|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |
|Data| ![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|
|Material|![tick](https://user-images.githubusercontent.com/83573258/122713578-88a51100-d283-11eb-946b-af0c4bc15b28.png) Right|![wrong](https://user-images.githubusercontent.com/83573258/122713579-88a51100-d283-11eb-8c5e-13f4e857b47b.png) Wrong |

      
