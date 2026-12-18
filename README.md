# OOBE for CachyOS

> [!WARNING]
> **fully personal system script — "Not For Public Use"**
>
> **do not run on your machine.** *All Rights Reserved*. this script is tailored specifically for my own hardware and CachyOS setup.

## about the script
this is a personal Out-Of-Box-Experience (OOBE) sorta' thing coded by both Devin Desktop *(~%10)* and Antigravity *(~%90)* specifically for my own CachyOS laptop and desktop setups. yes it **is** *vibe coded*.
### what it uses
it uses Gum `(gum)` for that modern TUI look while having Bash under the hood. won't work without Gum.
### some features
- **interactive questions**: each question defaults to `Yes` and includes a questions menu so you can jump between questions and see which ones are already `Applied` or `Skipped`:
![first question](assets/Screenshot_20261218_210614.png)
![questions list](assets/Screenshot_20261218_210705.png)

- **safe countdowns**: applying a change triggers a 5-second countdown where pressing `Q` lets you change your mind on the question, `Enter` skips the timer and `Ctrl + C` stops the script:
![safe countdowns](assets/Screenshot_20261218_210731.png)
