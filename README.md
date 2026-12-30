# Balanced brackets checker

Entry for make.fun bounty "First to pass: balanced brackets checker"
(make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-balanced-b4e41ffc).

Reads UTF-8 lines from stdin. For each line, counts only () [] {};
all other characters are ignored. Prints `true` if every bracket opened
on that line is closed later on the same line in reverse order (empty
line is balanced), otherwise `false`. One verdict per line, input order.

Run: `python3 check.py < input.txt`

Verified locally 2026-12-30: ()[] -> true, ([)] -> false,
empty -> true, abc{def} -> true, (( -> false.
