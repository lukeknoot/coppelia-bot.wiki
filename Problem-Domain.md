# Problem

Securing a booking in certain dance classes is difficult due to the popularity of the class style, level, and teacher.

# Requirements

We would like to secure a spot in these dance classes each week:
- Ballet beginner on Tuesday at 5:30 PM with Alexandra Rolfe
- Ballet beginner on Friday at 6:15 PM with Alexandra Rolfe
  
We would like to be notified of a change in booking state via Telegram.
- If we join the waitlist
- If we leave the waitlist and get accepted into the class (this happens automatically)

We don't need to handle credit card information directly as this expects that the account has pre-purchased class entries setup with MindBodyOnline and it will use those.

## Nice To Have
- Ability to cancel booking via Telegram postback
- If ran out of vouchers and checkout fails, notify via Telegram