First of all go the script attached to the player. It's called collisionScript. 

The structure to detect which button is clicked is : 
`func _on_left_hand_button_released(name):`
     `print(name)`

But if you already now which button is clicked you can use : 
`func _on_left_hand_button_released(name):`
`if name == "ax_button":`
`(your code)`

This code detect if the button a is released. 


However you'll need to add a signal. Because if you don't do it, the button won't be detected. 

In order to do it, go to Player scene, then the hand where you button is. For instance left hand. 
Now just go to node, select the signal you want, edit it and connect it to the scene you want. Which corresponds to the scene where you wrote the previous functions. Here we go, the button is detected.



<img width="191" alt="mario" src="https://github.com/user-attachments/assets/e2420c14-72ca-48d7-af25-72ffe5807383" />


