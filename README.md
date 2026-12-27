# NoMoreLocked🛡️

A simple tool to extract saved passwords from Chromium-based browsers and send them to a Discord channel. Built for **security research** and **educational purposes only**, not for shady stuff.
This is the first release of a bigger project 👾
You can grab it and integrate it into your own projects.

![finalThumbnail](https://github.com/user-attachments/assets/ca9cdd0d-720a-43ad-999a-168b8473a122)


## Demo👀

https://youtu.be/nDtdnOtFfp4

## Why Discord❓

Honestly? Because it’s kinda cool. Plus, Discord is rarely blocked in corporate environments... not that you should use it there! (Seriously, **don’t do anything dumb.**)

## How does it work?⚙️

- Extracts encrypted passwords from the browser’s SQLite database.

- Sends them to Discord using a webhook.

- Decrypts them using a Python module.


## Updates🤖

- The code has been updated, now the functions are more modular and defined so it's easier to read and reuse the parts you need.

- The tool now uploads to Discord a JSON file containing URLs, usernames and encrypted passwords, which keeps the output cleaner.

- I've written a Python module to decrypt the passwords in that file.

## Disclaimer🚨

This tool is provided strictly for educational and research purposes. I am not responsible for any misuse. Unauthorized access to systems and data is illegal. Use this responsibly and only in environments where you have explicit permission.

👾 **Enjoy hacking (ethically)!** If you find bugs or have suggestions, feel free to contribute!

💬 **Join the community!** Have questions or want to chat? Join my Discord server: [Join here](https://discord.com/invite/ZRf5PJYGMk)

