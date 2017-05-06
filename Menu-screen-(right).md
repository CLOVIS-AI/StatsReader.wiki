The menu screen contains all the buttons and customization.

## Buttons

### Open from file

Prompts the user to open a file.

### Show / Hide the grid

Displays or hides the grid on the main Screen.
![Without the grid](https://3.bp.blogspot.com/-dklYdNvuULY/WOaaOe71fjI/AAAAAAAAAH4/PDf-HIvtFHER0n1TfKZKrzhZmdXrDde-ACEw/s1600/Screenshot_6-4-2017_9-39-34_430.png)
![With the grid](https://1.bp.blogspot.com/-d188kaCGfBE/WOaaOsPm5eI/AAAAAAAAAH4/Rp-J4S9DRcQO_QB__hpPHZuSj6ImSAjgACEw/s1600/Screenshot_6-4-2017_9-39-5_281.png)

### Show / Hide the cursor

Shows or hides the exact values of the position where the mouse is pointing.
![Cursor demo](https://1.bp.blogspot.com/-LGk3vE64aHY/WOadC24Yr2I/AAAAAAAAAIY/4vPjEXdFVLI7HIzN4i_xPgboYcV2lOGXgCLcB/s1600/Capture%2Bdu%2B2017-04-06%2B21-54-28.png)

### Scale

* Automatic scale : each channel is independant and uses the best Y scale they can find, so that the max value is the top of the Graph and the min value is the bottom.
* Same scale : the best Y scale that can be found, so that every channels use the same scale.

### Curves / lines

By default, the Graph smooths lines between data points to make it prettier. However, sometimes one can want to have straight lines between data points ; this is the button to do so. Also, when dealing with a really large array, drawing lines instead of curves can improve performance and reduce lag.

### Connect to Stepper

This is currently in developpement, and doesn't work perfectly yet.

Connects via HTTP to your stepper so you can retrieve data from it.

## Channel list

The channel list (left part of the screen) is where you can manage the channels. You can scroll through it using your mouse's scroller button.

### Left mouse button

Click on a channel to show/hide it in the main screen. All the shown channels are highlighted.

### Right mouse button

In 'automatic scale mode', the graph can display multiple channels, but can only display one Y axis. Most of the time, the displayed one is the one you want, but sometimes it isn't. Right-click on a channel in the channel list to choose it as the vertical axis.