# MIT Beta Theta Pi Email Templates

HTML email templates used by the MIT chapter of Beta Theta Pi (Beta Upsilon) for recruitment events and the Men of Principle scholarship.

## Templates

Each template is an HTML email body with inline styles and a `{first_name}` placeholder for personalization.

Recruitment and events:

- `kickoff.html`: Rush kickoff invitation after IAP
- `i3.html`: i3 video introducing the chapter's living group
- `anectode.html`: Personal recruitment story from a brother
- `carnival.html`: Great Beta Carnival promotion
- `charity_poker_general.html`: Charity Poker event invitation
- `banquet.html`: Formal banquet invitation at the end of recruitment

Men of Principle scholarship:

- `mop.html`, `mop2021.html`, `mop_general.html`: Scholarship outreach
- `last_day_mop.html`: Application deadline reminder
- `mopinterview2021pt1.html`: Interview scheduling
- `mop_winners_announced.html`: Winners announcement

Other files:

- `hor.png`: Beta Theta Pi header image shown at the top of the emails
- `test_email.csv`: Sample recipient list (Last Name, First Name, Email, Year) for testing sends

## Previewing Locally

No build step. Open a template in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then open http://localhost:8000/mop.html
```
