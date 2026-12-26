# ClassJoinBot

A small Python bot that logs in to my college portal, checks whether an online class is live, and joins it for me. I wrote it during online classes so I would not miss one.

![Example output in a terminal](docs/screenshots/terminal.png)

*Illustration of the output. The messages are the ones the script prints, but the class name is made up.*

## How it works

1. Opens Chrome and logs in to the portal.
2. Opens the live class page and reads the class status.
3. If a class is on, it clicks join, accepts the prompt, closes the browser and waits 40 minutes.
4. If not, it closes the browser and checks again after 45 seconds.

## Built with

Python, Selenium, `keyboard` and `pynput` (for the browser's "open app" prompt, which Selenium can't reach).

## Run it

You need Windows, Python 3, Google Chrome, and the [ChromeDriver](https://googlechromelabs.github.io/chrome-for-testing/) that matches your Chrome version. The `chromedriver.exe` in this repo is old, so replace it.

```bat
git clone https://github.com/ditikrimal/ClassJoinBot.git
cd ClassJoinBot
pip install "selenium<4.3" keyboard pynput apscheduler

set CLASS_BOT_USERNAME=your-username
set CLASS_BOT_PASSWORD=your-password
python bot.py
```

It needs Selenium older than 4.3, because it uses commands that were removed later. Press `Ctrl+C` to stop.

## Using it for another portal

The addresses and page elements are written for one college's portal. For a different one, change the two URLs and the selectors in `bot.py`.

## Good to know

- Keep the computer awake and don't type while it is joining: it presses real keys.
- It joins the class, but it can't attend it for you.
