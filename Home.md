This wiki contains context about the history of Chompy, and the business rules of the import types it supports (or did support).

* [Why we built Chompy](https://github.com/DoSomething/chompy/wiki/Background)

## Current imports

* [Rock The Vote](https://github.com/DoSomething/chompy/wiki/Rock-The-Vote) (CSV)
    * Gets or creates Northstar user by email or mobile number, and updates their `voter_registration_status`, `sms_status`, `email_subscription_status` (and `email_subscription_topics`, if `email_subscription_status` is true)
    * Gets or creates a corresponding `voter-reg` Rogue post

* Call Power (API)
    * Gets or creates Northstar user by mobile number
    * Creates a corresponding `phone-call` Rogue post

* Email subscriptions (CSV)
    * Gets or creates Northstar user by email, and adds the `email_subscription_topics` selected by admin from upload form

## Retired imports

* [TurboVote](https://github.com/DoSomething/chompy/wiki/TurboVote)
* [Facebook Shares](https://github.com/DoSomething/chompy/wiki/Facebook-Shares)



