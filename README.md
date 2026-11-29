# TGH ED Staffing Hours

Password protected hours site for USF Emergency Medicine and the TGH Emergency Services Institute.

- index.html is the whole app. There is no build step.
- data.enc holds every site, physician, contract, shift, rate and candidate figure, encrypted with AES-256-GCM. The key comes from the site password (PBKDF2, 600,000 iterations). Names and hours cannot be read in this repository without the password.
- To publish edits made in the site, open Data and sources, choose Download updated data file, then replace data.enc here.
- v1 holds the October 2026 planner and its data file. It opens with the earlier password.
