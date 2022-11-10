# Requirements
In order to run the client, you will need to get the `data.grf` and `rdata.grf` from the official kRO client. Place them both inside the `korangar` directory and start the client using the commands shown in the [[Installation|Installation]] section, swapping out `build` for `run`. For example:

```cargo run --release --features debug```

# Logging in
If everything starts correctly, you should see a window prompting you for a username and a password. You can create a new user by entering your desired username with the suffix `_m` or `_f` (for `male` and `female` respectively) and your desired password. _Hint_: remember to remove the `_*` suffix the next time you want to log in to your account.

### ⚠️  Important disclaimer
Please don't use any of your usual credentials as I will be able to see them in the database. They will also be saved in **plain text** in the client folder if you tick the boxes during login.

# Create a character
After logging in, you will be able to create a new character. If the character creation fails, it might be because you are using invalid characters in the name (e.g. `_`).

# Keybindings
Since there is no mention of this anywhere in the game currently, I will briefly mention that you can move and resize windows by holding down `Shift` and dragging with your mouse buttons.

# Troubleshooting
If the client keeps crashing or you have any other problems, please consult the wiki page on [[Troubleshooting|Troubleshooting]].

