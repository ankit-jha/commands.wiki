![Tmux Design](https://danielmiessler.com/images/tmuxnesting.png)

## tmux.conf

set is the alias of set-option

set -g is used to set global options and -ga appends values to existing settings.

set -g mouse on # Mouse scrolling for tmux windows/panes

set -g history-limit 5000 # Set history limit

setw is the alias of set-window-option

## tmux commands

**tmux new**   # Create a new session

**tmux new-session -s dev OR tmux new -s dev**   # Create a new session with name dev

**tmux ls** #List all sessions

**tmux list-keys** # List all key bindings

**tmux -t dev select-window -t 1** 

**tmux attach-session -t dev OR tmux a -t dev** #Attached to an already existing tmux session named dev

**tmux display-message -p '#S'** #Show last visited session

**tmux kill-session -t dev** #Kill tmux dev session

**tmux kill-server** #Kill tmux server, along with all sessions

**ctrl+b %**  # Split panes vertically

**ctrl+b "**  #Split panes horizontally 

**ctrl+b x**  # Kill current pane

**ctrl+b [arrow key]** # Move to another pane

**ctrl+b ;** #Cycle just between previous and current pane

**ctrl+b o** #Cycle through panes

**ctrl+b :resize-pane -D 2** #Resize panes down by 2 cells

**ctrl+b :resize-pane -U 2** #Resize panes up by 2 cells

**ctrl+b :resize-pane -L 2** #Resize panes left by 2 cells

**ctrl+b :resize-pane -R 2** #Resize panes right by 2 cells

**ctrl+b :resize-pane -Z OR ctrl+b z** #Toggles between zoomed (maximized window) and unzoomed (restored layout window)

**ctrl+b :join-pane -s 2 -t 1** #This will move the 2nd window as a pane to the 1st window.
[Join Panes](https://superuser.com/questions/266567/tmux-how-can-i-link-a-window-as-split-window)

**ctrl+b+$** #Rename the current running session

**ctrl+b+[+[arrow-key]** # Copy Mode to scroll with arrow keys. Press q to quit scroll mode.

**ctrl+b d or ctrl+b :detach** #Detach from a session

**ctrl+a ctrl+d or ctrl+a :detach** #Detach from a screen

**ctrl+b (** #Go to previous session

**ctrl+b )** #Go to next session

**ctrl+b L** #Go to last session

## Windows

**ctrl+b :new-window** #Create a new window while being inside the session

**ctrl+b :new-window -n dev** #Create a new window named dev while being inside the session

**ctrl+b+l** #Switch to the last window

**ctrl+b+2** #Switch to window number 2

**ctrl+b+s** #Show all sessions

**ctrl+s** #In copy mode allows to search

**ctrl+b+w** #Show all windows for the current session

**ctrl+b+c** #Create a new window for the current session

**ctrl+b+,** #Rename the current window

**ctrl+b+&** #Kill the current window (and all the panes in it)

**ctrl+b+space** #Sets the default layout

## Panes

**ctrl+b+ctrl+o** #Moves the panes in the current window in clockwise direction. In case of 2 panes it switches them.

**ctrl+b+ctrl+{** #Swaps pane

## Help

**ctrl+b+?** #Show shortcuts

[Linux Copy Paste Setup](https://unix.stackexchange.com/q/67673/331866)

https://tmuxcheatsheet.com/
