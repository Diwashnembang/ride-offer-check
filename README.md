# Take or skip

A phone-friendly page for food delivery riders. It shows the least an offer should pay before one arrives, then logs each order with one tap and a quick pay and minutes entry.

## What it does

- Keeps your minimum pay on screen, before and during an order, so you can judge stacked orders too
- One big "I accepted an order" button, then type the pay and minutes
- Times the wait between orders and the wait at each restaurant
- Shows the least to accept for 5, 10, 15 and 20 minute offers before one arrives, plus how much to add for extra waiting or ride back, since offers only stay up for seconds
- Lists your slow restaurants next to the minimum pay, with how much extra to ask for
- Fits the whole offer check on one phone screen, with no scrolling, and in split screen next to the delivery app
- Search or add restaurants, one for each order, with the most-used shown first and their average wait
- Adds 5 minutes to offers from a restaurant that has been slow on two or more visits
- Tracks earnings per hour, idle time and past shifts
- Handles stacked orders, with a timer for each restaurant
- Shows possible earnings if you finish your quests, with the trips and time needed
- Runs a queue of quests: when one is done, the next one starts
- Plans your shifts and estimates trips and pay for them
- Keeps separate trips per hour for busy, normal and quiet times, learned from your own orders
- Supports waiting at home, where only time away from home counts towards hourly pay
- Checks if your planned shifts leave time to finish each quest, and only counts the bonus if you can
- Copies all orders as CSV
- Removes one past shift or clears all history, with undo

## The rule

| When | Wants per 10 minutes |
|---|---|
| Friday to Sunday dinner, 5:30 to 9pm | $7 |
| Lunch and weeknight dinner | $6 |
| Any other time | $5 |

These are the prices at a goal of $31 an hour. They scale with your goal. After a 10-minute wait the price drops one level, but never below the lowest one.

## Run it

Open `index.html` in a browser. There is no build step and nothing to install.

## Where data is saved

Opened from this repo, the page saves to the browser's `localStorage`, so data stays on that device. When hosted as a Claude artifact, it also saves to the signed-in user's account through `claude.use("db")`.
