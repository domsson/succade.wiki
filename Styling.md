## Where can I get the siji UTF-8 icons that I can paste into the config file?

In the siji repository, do:

    ./view.sh

Select a character and note the character code at the top. For example, `0x00e010` for a dice with one eye. Remember the last four digits of that number, then do this:

    echo -e "\ue010"

Copy the character that was printed to your terminal, even if it doesn't show properly (shows up as Tofu / block). Paste this into the config.