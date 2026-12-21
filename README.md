# Demo Football

A small football game that runs in the browser. Pass the ball around, get it to your forwards, and score.

**Play it here:** https://kishorekannan25.github.io/demo-football/

## Why I built it

I'm a football enthusiast, and I wanted to build something different from my usual work in website development. I came up with the ideas myself: the squad, the skill moves, the celebrations, the replays and the commentary. I then built the game entirely with [Claude](https://claude.ai), Anthropic's AI assistant, which wrote the code based on my ideas and feedback.

## How to play

- **Gerrard starts with the ball.** Click a teammate in white to pass to him.
- **Only the forwards can shoot**: Neymar, Messi and Ronaldo. The midfielders have to pass to them.
- **To shoot**, click a spot in the goal.
- **Neymar and Messi** beat their defender with a skill move (a rainbow flick or a flip flap) before they shoot.
- **Watch a move** plays a goal by itself. **Sound off/on** turns on the crowd and the commentary.
- After a goal, the scorer celebrates and a **replay** plays from new camera angles. Click to skip it.

Best played on a computer, or on a phone held sideways.

## How it's made

One HTML file, with plain JavaScript and no libraries:

- **Canvas 2D** draws the stadium, players and ball in 3D perspective.
- **Web Audio** creates the crowd noise and kick sounds.
- **Web Speech** speaks the commentary.

To run it locally, just open `index.html` in a browser.

## What's next (in progress)

I'm planning a better version of the game and am currently researching how to build it.

## Note

This is a fan-made demo, made for fun. It isn't affiliated with or endorsed by any player, club or league.
