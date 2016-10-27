**Goal**: Make it as easy as possible to set up K-9 Mail initially and add new accounts later.

**Features we want to support**:
* Auto configuration (user only supplies email address and password)
  * [RFC 6186](https://tools.ietf.org/html/rfc6186) - "Use of SRV Records for Locating Email Submission/Access Services"
  * [Mozilla Autoconfiguration](https://developer.mozilla.org/en-US/docs/Mozilla/Thunderbird/Autoconfiguration)
* Client certificates
* SOCKS proxy
* OAuth2 for supported providers
* Integrate crypto provider configuration into setup flow
* Settings import
* User friendly display of errors ([like that seen when misconfiguring TLS vs STARTSSL](https://github.com/k9mail/k-9/issues/1757))  and bad certificates with appropriate warning behaviour
* …


See also: [An user friendly account set-up wizard with automatic settings detection](https://github.com/k9mail/k-9/wiki/An-user-friendly-account-set-up-wizard-with-automatic-settings-detection-mechanisms.)