# no-quotes-2

The second task has only a few changes:

```
andrey@quake7:~/Downloads$ diff no-quotes/src/app.py no-quotes-2/src/app.py
52,53d51
<
<
77c75
<         "SELECT id, username FROM users "
---
>         "SELECT username, password FROM users "
103,104c101,107
<
<     session["user"] = row[1]
---
>     if not username == row[0] or not password == row[1]:
>         return render_template(
>             "login.html",
>             error="Invalid credentials.",
>             username=username,
>         )
>     session["user"] = row[0]
```

But it totally reshapes the exploit we are going to use: the returned username and password now need to exactly match the ones passed!

And here comes a very funny thing.

## Quine

To do something interesting, of course, we need to perform an SQL injection again. But, e.g., if we use `\` at the end of the username and password as an `UNION` payload, we also need to return the provided username (in the payload, stored in `password`), and... this whole payload is again part of the payload!
This may seem impossible, but let's try to solve a simpler problem first: could we construct a query that returns itself as a string?

The answer is `yes`: modern SQL is even (Turing-complete)[https://en.wikipedia.org/wiki/Turing_completeness], so it is not hard to show that it must contain a quine (a direct consequence of (Kleene's recursion theorem)[https://en.wikipedia.org/wiki/Kleene%27s_recursion_theorem])!
That was the moment I was really glad I had studied this theory at MIPT, even though the task could have been solved without it.

Formally, (quine)[https://en.wikipedia.org/wiki/Quine_(computing)] is a program that prints its own text as a result of running. The simplest quine in SQL that I know is here:

```sql
SELECT REPLACE(0x53454C454354205245504C4143452830783F2C43484152283633292C4845582830783F2929,CHAR(63),HEX(0x53454C454354205245504C4143452830783F2C43484152283633292C4845582830783F2929))
```

Here 0x534... is a result of `SELECT HEX('SELECT REPLACE(0x?,CHAR(63),HEX(0x?))')`. Just meditate a bit on this example -- in my opinion, it is quite impressive.

Having a quine, it is easy to add an arbitrary prefix or suffix to the output: we just need to HEX-encode a string with the needed prefix and suffix (not the usual ones), effectively adding our prefix and suffix to the result of the query execution.

The final exploit may be found here: [here](CTF/UofTCTF_quals_2026/sources/no-quotes-2/exploit.py). The quine-building process is simplified here as much as possible -- no random hex constants. :)

As a result, we have a flag: `uoftctf{d1d_y0u_wR173_4_pr0P3r_qU1n3_0r_u53_INFORMATION_SCHEMA???}`. Unfortunately, I don't know how to solve this via information_schema — so I leave it as an exercise for now.
