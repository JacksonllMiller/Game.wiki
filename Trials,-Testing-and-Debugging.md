## Trialing

### Video

https://www.youtube.com/watch?v=bwpUX1-f0hs&feature=youtu.be

#### Four Player Functionality 

After trialing the four player functionality within the code, I have made the choice to change the number of players from four to one, while having the other paddle be AI controlled. The overall game design and plan will continue to be the exact same as planned, the only difference is having two paddles. This decision was made based off of two factors, one being the difficulty of pressing 4 different sets of keys on the same keyboard for the players themselves. The other being the difficulty level of the game itself, considering two paddles on each team will take up most of the space, there will be little chance for points to be scored.

#### Timer Functionality 

I have also decided via testing that using timer is not necessary and may restrict the playing experience, having a maximum points scored is a far better alternative.

## Testing Components

### Game Instructions

![](https://i.imgur.com/Jxw5gR0.png)

When the start key is pressed on C# and it launches, the first thing to open is the instruction box without fault before any other processes are allowed to begin.

### Increase Difficulty
![](https://i.imgur.com/SI0HY2X.png)

I have made it so that when the specific score is reached the ball speed will increase making it more difficult to get the last point. 

![](https://i.imgur.com/8syMOoz.png) 

I also made the AI a tad better. This worked perfectly as I wanted it to.

### Draw Objects To Panel
![](https://i.imgur.com/OEhZUKL.png)

I used rectangles to create all the objects needed on the form, also adding colour. This drew the object nicely and worked well.

### Key Events To Move Paddle
![](https://i.imgur.com/LV6Q4Co.png)

Using the keydown event, I made the paddle move up and down the panel smoothly without issues.

### Saving Scores
![](https://i.imgur.com/hqH7Ddx.png)

![](https://i.imgur.com/RCrihtJ.png)

![](https://i.imgur.com/yTxEkdB.png)

I used New list function for txt file so it takes what is on the file directly and places it on the table.