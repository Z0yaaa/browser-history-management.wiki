Installation

1. Clone the repository:
git clone https://github.com/Z0yaaa/browser-history-management.git

2. Navigate to the project folder:
cd browser-history-management

3. Compile the code:
g++ main.cpp -o history

4. Run the program:
./history

Commands Available

visit <url> | Visit a new webpage

back        | Go to previous page

forward     | Move forward in history

history     | Show complete visited list

help        | Show menu

quit        | Exit program

How It Works Internally

-Uses a doubly linked list to store browsing history.

-current pointer tracks the page where the user is.

-Visiting a new page deletes all forward history (like real browsers).