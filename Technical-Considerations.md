# Technical Considerations

There are two sites to be aware of
- Sydney Dance Company (SDC) - www.sydneydancecompany.com
- Mind Body Online (MBO) - www.mindbodyonline.com

MBO provides user management and cart functionality for SDC. The typical booking flow is
1. User finds class on SDC
2. User presses book
3. User is shown iFrame from MBO
4. User logs into MBO
5. User has item in cart that they booked
6. User checks out via MBO

There are a few possible states that a class can be in on the SDC website.
- Directly bookable (class has spots)
- Waitlist (class is full)
- Not bookable (either waitlist is full or class hasn't been open for booking yet)

The ID of a waitlisted class is different to the ID of a booked class so we can't rely on the ID in the HTML of the MBO page to determine whether we have a certain class booked or not. We assume that a class is already booked if the start time of a class in the schedule is the same as a start time of a class in the available class list.

Some other considerations
- Submitting a form requires a CSRF token from the form.
- MBO provides 302 redirects for every successful request (argh). STTP returns non 200 in a `Left`.
- A cookie is given to the user immediately on page load rather than on sign-in. The sign-in session is just associated to that cookie.
- The schedule page can timeout meaning we THINK we aren't already booked into a class but we actually are, which could put us back on the end of the waitlist if we checkout? Undetermined.
- We'd like to ensure that we have enough vouchers to book with to avoid going through checkout and failing. This can be found via the "passes" page.
- The only way to detect a failed sign-in is via the body of the 200 OK response which based on the existing cookie used to sign-in, will show a message such as "The email and password you entered don't match" (url encoded).

## General Logic
If no cookies
- Load signin page
- Extract auth token and cookies
- Sign-in with auth token and cookies
  
If we've saved cookies
- Load classes for ballet / beginner / all time (so can see following Tuesday if at end of month because they only support week / month)
- Load schedule
- If not booked in for Tuesday or Friday, attempt to book, otherwise ignore

## Error Cases
- HTML changes from what we expect
- No more vouchers 
- Site is down
- Sign-in fails
- Schedule loading times out

## TODO
- [ ] Handle no more vouchers case. Bot will currently add to cart but fail to checkout every time. The failure to checkout isn't obvious either as we always get a 302 redirect in every case. The differentiating factor is that our 302 in the failure case goes to https://cart.mindbodyonline.com/sites/3173/cart/select_service where it provides a list of vouchers to buy which is probably the most reliable indicator. If we get redirected to this we can assume it has failed. Naively could notify once that vouchers are all out and hold state until vouchers are refilled, at which point it can clear state and try again.