Some random observations about the MLB API.

If a game gets rescheduled, there is a resume_date field that gets filled in.
If status == Final and that value gets filled in, then expect the game on that date.
Only thing I'm unsure of is how quickly that date is updated; the MLB might take a day to reschedule those games.