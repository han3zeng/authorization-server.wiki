* prevent CSRF
  * github auth state
  * [CSRF token](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
  * SameSite = strict in cookie 

* prevent xss
  * store token in cookie with httpOnly flag on