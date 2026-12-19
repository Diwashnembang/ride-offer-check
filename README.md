# Take or skip

A phone-friendly page for food delivery riders. Type an offer's pay and minutes, and it tells you to take it or skip it.

## What it does

- Works out whether an offer pays enough, counting the ride back, slow restaurants and any quest bonus
- Times the wait between orders and the wait at each restaurant
- Remembers slow restaurants and adds 5 minutes to their offers
- Tracks earnings per hour, idle time and past shifts
- Copies all orders as CSV

## The rule

| When | Wants per 10 minutes |
|---|---|
| Friday to Sunday dinner, 5:30 to 9pm | $7 |
| Lunch and weeknight dinner | $6 |
| Any other time | $5 |

The price drops by $1 after a 10-minute wait, but never below $5.

## Run it

Open `index.html` in a browser. There is no build step and nothing to install.

## Where data is saved

Opened from this repo, the page saves to the browser's `localStorage`, so data stays on that device. When hosted as a Claude artifact, it also saves to the signed-in user's account through `claude.use("db")`.
