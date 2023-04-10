# For DIM Developers who want to figure out why DIM doesn't load in Steam browser

1. Load the app from the Steam overlay (open overlay, click browser, go to DIM).
2. On Mac, look in `less ~/Library/Application\ Support/Steam/logs/webhelper.txt` (on Windows I think they're in `C:\Program Files (x86)\Steam\logs`
3. At the end of the log it should say what's up.