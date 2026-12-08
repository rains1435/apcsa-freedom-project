# Tool Learning Log

## Tool: **Phaser**

## Project: **2D Volleyball**

---

### 10/25/26:
* Since I am doing a 2D volleyball game, there are two components (the X and Y axis). Those 2 are very broad variables that is used in many fields such as mathematics. But in this house, it means speed and direction (velocity, gravity, bounce)
* **We are learning BASICS OF ARCADE PHYSICS** (since I'm using Phaser)
* Sources: 
  * [Gravity](https://docs.phaser.io/api-documentation/namespace/physics-arcade-components-gravity) | [Velocity](https://docs.phaser.io/api-documentation/namespace/physics-arcade-components-velocity) | [Bounce](https://docs.phaser.io/api-documentation/namespace/physics-arcade-components-bounce) | [Body](https://docs.phaser.io/api-documentation/class/physics-arcade-body) | [Arcade Physics](https://docs.phaser.io/phaser/concepts/physics/arcade)

* **Direction/Axis**: Upward/leftward = -Y and -X | Downward/Rightward = +Y and +X
* **Velocity** is measured in pixels per second. For vertical velocity, positive means moving down and negative means moving up. So `setVelocityY(-500)` shoots upward.
* **Gravity** has two layers and they add up: The world's gravity and each body has their own. Total gravity is the sum of world and body. A negative body gravity pushes the body up against gravity.
* **Jumping** is only one BURST of a negative `setVelocityY` and world's gravity will drag the player back down. `onFloor()` will control jumping to only WHEN THE PLAYER is on another body or the world's floor (prevents jumping infinitely).
* **Bounce** is how much speed survives when body collides with something (value of 1 is 100% survival and 0 is 0% which means no rebound)
* Let's get into some tinkering! Everything will be explained in the code segment below with comments!

``` js
// game config
physics: { default: 'arcade', arcade: { gravity: { y: 900 }, debug: true } }

// in create()

// ball physics
ball = this.add.rectangle(400, 100, 30, 30, 0xffffff);
this.physics.add.existing(ball);
ball.body.setBounce(0.7).setCollideWorldBounds(true); // has bounce b/c it's a volleyball
ball.body.setGravityY(-600); // gravity of ball (is needed b/c ball needs to be floaty and slower to the ground; makes the game less frustrating): world gravity + ball gravity = 900 - 600 = 300 (300 gravity downwards while the player has gravity full effect of 900; faster falling for player)

// the player physics (notice how there isn't a setGravityY for player? yeah that explains the comment prior to this)
player = this.add.rectangle(200, 500, 40, 40, 0xff4444);
this.physics.add.existing(player);
player.body.setCollideWorldBounds(true);

// in update()
if (player.body.onFloor()) {
  player.body.setVelocityY(-500); // in the video, the player (red square) is constantly hopping after touching the ground each time... this is a good sign because it shows that when the player is on the floor, it will give the player a BURST velocity of -500 in the y-axis which means it's going to jump and jump and jump for eternity each time it's ON THE FLOOR.
}
```

**RESULT:**

https://github.com/user-attachments/assets/f1c6d953-1fd2-4e1b-b9a3-11f3b99efa58

---

### 11/8/26:
* Today I am going to be doing something I've done last year using phaser but adding a new addition... I am going to show you **MOVEMENT and the addition of charging (holding down a key) vs single click (just pressed)**
* Sources:
  * [KeyboardPlugin](https://docs.phaser.io/api-documentation/class/input-keyboard-keyboardplugin) | [Key](https://docs.phaser.io/api-documentation/class/input-keyboard-key) | [Phaser.Input.Keyboard](https://docs.phaser.io/api-documentation/namespace/input-keyboard) | [Input.Keyboard.Events](https://docs.phaser.io/api-documentation/event/input-keyboard-events) | [Phaser.Input.Keyboard.KeyCodes](https://docs.phaser.io/api-documentation/namespace/input-keyboard-keycodes)

* Since this game is two-player, we will give the two players different keys they'll use
  * Player 1 will use W,A,S,D and Left Shift
  * Player 2 will use arrow keys and right slash (/)

* **Holding down** is best for moving horizontally (walking using A or D / left or right arrow) and also it is good for **CHARGING**
  * **Charging:** this will be used on the "s" key and the "down arrow key" as they will be the bumping action in the volleyball game (held long enough before ball contacts, the bump will have more power... otherwise a short hold time will just bump the ball upwards and a bit forward)

* **Single click** is best for jumping (using W or up arrow key) and diving (Shift or "/")
  * Jumping only works when the key for it is pressed and they are on the ground (**body.onFloor()**)
  * Diving, for today, will be tested on whether it works or not (a dive test via printing into console log)

**TINKERING TIME!!!**

``` js
// in create()
this.p1 = this.input.keyboard.addKeys('W,A,S,D'); // Player 1's keys
this.p1dive = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.SHIFT); // Player 1's dive key
this.p2 = this.input.keyboard.createCursorKeys(); // Player 2's arrow keys
this.p2dive = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.FORWARD_SLASH); // Player 2's dive key (/)

---

// in update()
const body = player.body; 

// player one's horizontal movement
if (this.p1.A.isDown) {
    body.setVelocityX(-250); // A held = move left
} else if (this.p1.D.isDown) {
    body.setVelocityX(250); // D held = move right
} else {
    body.setVelocityX(0); // otherwise, don't move
}
// player one's jumping movement
if (Phaser.Input.Keyboard.JustDown(this.p1.W) && body.onFloor()) {
    body.setVelocityY(-500);   // W just pressed AND player is on the ground = jump up
}
// player one's charging (TESTING in console log)
// how long the key is held down for (important to know because later on, time will be used for power charging)
if (this.p1.S.isDown) {
    console.log('charging', this.p1.S.getDuration(), 'ms'); 
} 
if (Phaser.Input.Keyboard.JustUp(this.p1.S)) {
    console.log('released after', this.p1.S.duration, 'ms');
}

// BOTH players' diving (TESTING in console log)
if (Phaser.Input.Keyboard.JustDown(this.p1dive)) {
    console.log('Player 1 dive key pressed');
} 
if (Phaser.Input.Keyboard.JustDown(this.p2dive)) {
    console.log('Player 2 dive key pressed');
}
```

**RESULT:**

https://github.com/user-attachments/assets/ee0b8b02-ee1c-4796-8e8b-c256c5b2610b

---

### 11/22/26:
- In volleyball, we need the ball to be able to be interacted with and mainly with the players, net, and the floor... so we're going to learn about **how things touch!**
- Sources:
  - [Arcade Physics](https://docs.phaser.io/phaser/concepts/physics/arcade) | [Arcade Factory](https://docs.phaser.io/api-documentation/class/physics-arcade-factory) | [Arcade Components](https://docs.phaser.io/api-documentation/namespace/physics-arcade-components) | [Math Distance](https://docs.phaser.io/api-documentation/namespace/math-distance)
- Today's lesson:
  - Collider vs Overlap
    - Collider = when two objects interact, they get pushed away from each other (can be used for ball and net interaction)
    - Overlap = when two objects interact, they dont get pushed away from each other (it's like a sensor)
  - Callback = "call me back when this or that happens" or in other words, Phaser automatically runs when two object touches and it receives information that they touched
  - Static = SOME things that never move
    - A **Static Object** (such as the net or the floor) isn't pushed around and doesn't fall like ball would. It can still bump into other things and make things bounce but it doesn't move.
    - An important thing to remember is that a static object's invisible hitbox doesn't automatically change to fit the picture of the object if the picture is resized. Thus you'll need to use `refreshBody()` -> for example: `floor.refreshBody();`
  - The net is going to be a static, thin, collidable rectangle
  - Player's hitbox for the ball
    - This will be a distance related thing. When the player releases their key for bumps and hits, the game will ask if the player is in reach of the ball.
      - Distance: the distance between the player's center and the ball's center. If the player's reach is smaller than the set distance, then it counts as a hit or bump
      - Circle scanner: place an invisible 'reach' zone around the player and ask Phaser which objects are touching the circle. Even if the ball grazes the the edge of that zone, phaser will count it as hit and include it in their list

**TINKERING TIME!!!**

``` js 
// in create()

// net
net = this.add.rectangle(400, 600, 10, 175, 0xffffff); // a thin white tall rectangle net
this.physics.add.existing(net, true); // give it physics; "true" means static (never moves)
this.physics.add.collider(ball, net); // ball bounces off the net
this.physics.add.collider(player, net); // the player can't walk through the net

// checking for ball-player overlapping
this.physics.add.overlap(ball, player, contactCheck); // creates the relationship

function contactCheck() {
    console.log("ball is touching the player"); // prints message when relationship is true
}

// in update()

// distance based checking system for whether player reaches ball or not
if (Phaser.Input.Keyboard.JustUp(this.p1.S)) {
    const dist = Phaser.Math.Distance.Between(player.x, player.y, ball.x, ball.y);

    if (dist < 80) { 
        console.log("HIT", dist); // only prints when the distance is less than 80 between the player and ball
    } else {
        console.log("miss", dist); // otherwise, 80 or more, prints miss
    }
}

// circle hitbox based checking system for whether player reaches ball or not
if (Phaser.Input.Keyboard.JustUp(this.p1.S)) {
    const nearby = this.physics.overlapCirc(player.x, player.y, 40); // the invisible circle hitbox on the player (40 is the radius of the circle)

    if (nearby.includes(ball.body)) {
        console.log("HIT (for circle check)"); // when 'S' key is released, circle will be drawn around the player to check whether the ball is in the circle's radius or even grazing the circle's edges. If yes, prints message as shown.
    } else {
        console.log("MISS (for circle check)"); // otherwise, not in the circle's radius, prints message as shown
    }
}
```

**RESULT:**

https://github.com/user-attachments/assets/4853ac6d-73f6-4ba7-916f-2d0e798b0bca

---

### 11/29/26

- I learned how to make a scoreboard and different scenes such as the winning screen and the play again screen!
- Sources:
  - [Scenes](https://docs.phaser.io/phaser/concepts/scenes) | [ScenePlugin](https://docs.phaser.io/api-documentation/class/scenes-sceneplugin) | [Time](https://docs.phaser.io/phaser/concepts/time) | [Clock](https://docs.phaser.io/api-documentation/class/time-clock) | [OnScreenText](https://docs.phaser.io/phaser/concepts/gameobjects/text) 
- What I've learned:
  - A **Scene** is like one screen/section of a game. For example, the starting screen, the gameplay/match, or a retry screen. There's no limit to how much you can have and each one needs its own unique name (we call that a key).
  - To move from the current scene to another scene, it can be done with one line of code: `this.scene.start('Win')`. This code shuts down the current scene and starts the one called `Win`.
  - Let's say you want to pass information to the next scene... well you can do it in the same line of code as the previous one as so: `this.scene.start('Win', {winner: 1})`, and the next scene gets the information in a function called `init(data)`. That's how the win scene will know who won the match basically.
  - Also to prevent keeping old scores from previous matches during rematches, go to the first `init()` function and inside it, set it to zero (shown in the code segment below) for both players.
  - To create the scoreboard visually, you just need to do this: `this.add.text(x, y, 'words i guess?', { fontSize: '48px' })` and can be changed later with `setText('1 - 0')`. Just remember not to update every frame; only when point is scored.
  - Players need to catch their breath after each point before the next serve soooooo I decided to be generous and included a `delayedCall`. Yeah it's basically cooldown and maybe also be used when I make my diving feature (you will see the delayedCall code in the code segment below!)

**TINKERING TIME!!!**

``` js
class MatchScene extends Phaser.Scene {
    constructor(){super('Match');} //this scene's name is "Match"

    init() { //runs every time this screen starts
        //reset the scores here, not at the top
        this.p1Score = 0;
        this.p2Score = 0;
        //true during the short pause/break after a point before the next serve
        this.waiting = false;
    }

    create() {
        this.scoreText = this.add.text(330, 50, '0 - 0', { fontSize: '48px' }); //the scoreboard
        this.keys = this.input.keyboard.addKeys('ONE,TWO'); //the 1 and 2 keys; only for today's experiment
    }

    update() {
        if(this.waiting){
            return; //essentially ignores key presses 1 and 2 during the short break/pause
        }

        if(Phaser.Input.Keyboard.JustDown(this.keys.ONE)){
            this.pointFor(1); //that "1" will be transported to the pointFor(player) method below this update; same with the code below this one but it's with "2"
        }

        if(Phaser.Input.Keyboard.JustDown(this.keys.TWO)){
            this.pointFor(2);
        }
    }

    pointFor(player) {
        if (player === 1) {
            this.p1Score++; //+1 point to player 1
        } else {
            this.p2Score++; //+1 point to player 2
        }
        this.scoreText.setText(this.p1Score + ' - ' + this.p2Score); //updates the scoreboard
        this.waiting = true; //freezes scoring for a moment

        if (this.p1Score === 3 || this.p2Score === 3) { //first to 3 wins
            this.time.delayedCall(1500, () => {
                this.scene.start("Win", { winner: player });
            });
        } else {
            this.time.delayedCall(1500, () => {
                this.waiting = false; //serve again after 1.5 seconds pause (there's no serve YET)
            });
        }
    }
}

class WinScene extends Phaser.Scene {
    constructor(){super('Win');}

    init(data){this.winner = data.winner;} //receives the note on who won from the Match scene

    create() {
      // In the video below, you will see this amazingly typed out text after one of the player gets 3 points
        this.add.text(250, 250, 'Player ' + this.winner + ' wins!', { fontSize: '48px' });
        this.add.text(250, 330, 'Press SPACE to play again', { fontSize: '24px' });
        this.space = this.input.keyboard.addKey('SPACE');
    }

    update() {
        if (Phaser.Input.Keyboard.JustDown(this.space)){
            this.scene.start('Match'); //back to the match (play again!)
        }
    }
}

//this has to be at the bottom because it wouldn't work if it were above the scenes at the top
var config = { 
    type: Phaser.AUTO,
    scale: {
        mode: Phaser.Scale.FIT,
        parent: 'game-container',
        width: 800,
        height: 600,
    },
    physics: { 
        default: 'arcade', 
        arcade: { gravity: { y: 900 }, debug: true } 
    },
    scene: [MatchScene, WinScene] // only new addition which is replacing the preload, create, and update with the scene names in brackets
};
```

**RESULT:**

https://github.com/user-attachments/assets/57966c9b-1d9b-4c5c-8428-728e4641996a

---

### 12/5/26
- I think this learning session will be important because I will be adding the Charging or turning hold time into power!

- Sources:
    - [Math](https://docs.phaser.io/phaser/concepts/math) | [Phaser.Math](https://docs.phaser.io/api-documentation/namespace/math) | [Arcade Physics Velocity](https://docs.phaser.io/api-documentation/namespace/physics-arcade-components-velocity) | [Key](https://docs.phaser.io/api-documentation/class/input-keyboard-key)

- Information Time
    - Turn hold time into power (0 second to 1 second). Use `Phaser.Math.Percent(held, 0, 1000)` and this code basically means if you hold down for 500 miliseconds, it gives 0.5, which means 50% power. It's like a railgun
    - POWER LIMITERR -> use `Phaser.Math.Clamp(value, min, max)` which forces a number to stay between the min/max. Without it, you can hold down S for million of years and then release a blackhole amount of energy.
    - `Phaser.Math.FromPercent(power, weakest, strongest)` gives the 0 to 1 power system and two limits, and it returns the matching speed. Cool right?
    - Hitting ball equals setting the ball's velocity like this `ball.body.setVelocity(x,-y)`. Remember going up means the value of y has to be negative (doesn't apply for x).

**TINKERING TIME!!!**

``` js
// game settings below should be outside a function
const CONFIG = {
    maxCharge: 1000, //holding S this long (milliseconds) counts as 100% power
    minUp: 350, //weakest upward speed
    maxUp: 800, //strongest upward speed
    overNetPower: 0.6, //you need at least 60% power to send it over the net; this means it will add a sideways velocity instead of always going upwards for the ball
    sideSpeed: 450, //sideways speed when going over the net; only if it is 60% power or more
    reach: 80 //how close the ball must be to be hit
};

//in create()

// HITTING Action (WORKS)
if (Phaser.Input.Keyboard.JustUp(this.p1.S)) { // Run when S is released
    const held = this.p1.S.duration;
    const dist = Phaser.Math.Distance.Between(player.x, player.y, ball.x, ball.y);

    // Check if the ball is within reach
    if (dist < CONFIG.reach) {
        const power = Phaser.Math.Clamp(Phaser.Math.Percent(held, 0, CONFIG.maxCharge), 0, 1);
        const up = Phaser.Math.FromPercent(power, CONFIG.minUp, CONFIG.maxUp);

        // Add sideways speed only if the hit is strong enough
        let side = 0;
        if (power >= CONFIG.overNetPower) {
            side = CONFIG.sideSpeed;
        }

        // Launch the ball (negative Y means up)
        ball.body.setVelocity(side, -up);
        console.log("HIT! power", power.toFixed(2), "up", Math.round(up), "side", side);
    } else {
        console.log("miss");
    }
}

//REMINDER: THE BALL ONLY HAS A SET DIRECTION OF MOTION MEANING IT CAN ONLY GO UP AND TO THE RIGHT FOR NOW.
```

**RESULT:**

https://github.com/user-attachments/assets/ad712088-9227-457c-8b2a-79e9bd28e056

---

### 12/7/26

- To start a volleyball rally, you need one side to serve the ball. That's what I am going to do today: SERVICE!!!

- Source
    - [reset](https://docs.phaser.io/api-documentation/class/physics-arcade-body#reset) | [setAllowGravity](https://docs.phaser.io/api-documentation/class/physics-arcade-body#setallowgravity) | [delayedCall](https://docs.phaser.io/phaser/concepts/time)

- 3 Ideas
    - When a side scores a point, the ball is most likely flying around or maybe it's not but our priority is to stop the ball and set up the next serve. Thus we will use `reset(x,y)` or specifically, `ball.body.reset(x,y)`. The code will put the ball at a set location and also stops the ball's motion.
    - After the reset, the following will happen:
        - The ball is placed right above the server's head
        - The ball will hover with no gravity in the air so that both players will have time to prepare (`setAllowGravity(false)`)
        - Then when both players are in position, gravity will be turned back (`setAllowGravity(true)`) so that the server can launch it over to start the rally.
    - Create a variable that only ever holds the numbers 1 and 2. This is because we are going to keep track of who is going to serve. Whoever wins is going to serve for the next round (`this.server`)

**TINKERING TIME!!!**

``` js
// this is its own function
serve() {
    let x;
    if (this.server === 1) {
        x = 200; //Player 1 serves from the left
    } else {
        x = 800; //Player 2 serves from the right
    }

    this.ball.body.reset(x, 250); //put the ball there and stop all movement
    this.ball.body.setAllowGravity(false); //let it hover while we wait

    this.time.delayedCall(1000, function() { //after 1 second...
        this.ball.body.setAllowGravity(true); //gravity back on

        let dir;
        if (this.server === 1) {
            dir = 1; //1 = toward the right
        } else {
            dir = -1; //-1 = toward the left
        }

        this.ball.body.setVelocity(dir * 250, -500); //a gentle toss toward the other side
    }, [], this);
}

// in create()
this.server = 1;
this.serve();

// in the the pointFor(player) function
this.server = player; //the player who just won the point serves next
this.time.delayedCall(1500, function() {
    this.waiting = false; //unfreezes scoring after 1.5 seconds pause
    this.serve(); //short pause, then serve <--- add this
}, [], this);

//NOTE: UNFORNATELY, FOR NOW, THERE ISN'T PLAYER CONTACT SERVING, IT'S AUTOMATIC SERVING
```

**RESULT:**

https://github.com/user-attachments/assets/3fdada44-4863-4842-b82f-994dd4ec2133

---

### 

<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
