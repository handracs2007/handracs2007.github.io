## Handra

### [Home](/) | [Blog](/blog) | [Disclaimer](/disclaimer) | [Terms and conditions](/tnc)

[<<go back](..)

### Preparing for 47-Day TLS Certificates
In this post, we are going to look at the CA/Browser Forum's schedule for shrinking the lifetime of public TLS certificates, what it means for the people who keep those certificates running, and how to get ready before the limit reaches 47 days. If you still renew certificates by hand from a calendar reminder, this one is for you.

---
#### Background
In April 2025, the CA/Browser Forum passed [Ballot SC-081v3](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/). It amends the [TLS Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/requirements/), the rules every publicly-trusted CA has to follow. The ballot passed without a single "no" vote: 25 certificate issuers voted yes, and so did all four certificate consumers (Apple, Google, Microsoft and Mozilla).

The ballot does two things:
 - It cuts the maximum validity of a TLS server certificate from 398 days down to 47 days, in steps.
 - It cuts how long a CA may reuse a previous domain validation, from 398 days down to 10 days.

---
#### The schedule
These are the limits in the current Baseline Requirements, by the date a certificate is issued:

| Issued on or after | Maximum validity | Domain validation reuse |
|---|---|---|
| (before 15 March 2026) | 398 days | 398 days |
| 15 March 2026 | 200 days | 200 days |
| 15 March 2027 | 100 days | 100 days |
| 15 March 2029 | 47 days | 10 days |

Separately, the reuse period for subject identity information also dropped from 825 to 398 days on 15 March 2026. This is not a certificate lifetime: it is how long a CA may rely on the organisation details it already verified for OV and EV certificates (name, address and so on) before it has to check them again.

As of today, we are already in the 200-day phase. Any public certificate issued since 15 March 2026 lasts at most 200 days, and the 100-day step is less than three months away.

Note that these rules apply to publicly-trusted TLS server certificates. Certificates from your own private CA, for example an internal EJBCA instance, are not bound by them, although your browsers and policies may still push you in the same direction.

---
#### What changes for operations
The first change is simply frequency. A certificate that used to be renewed once a year now needs:
 - 2 renewals a year at 200 days.
 - 4 renewals a year at 100 days.
 - 8 renewals a year at 47 days, and closer to 12 if we renew with a sensible safety margin, say every 30 days.

Multiply that by the number of certificates we own. 100 certificates at one renewal each is 100 renewals a year, which a person with a spreadsheet can just about handle. The same 100 certificates at 47 days is over 1,000 renewals a year, or several every working day.

The second change is less obvious. With a 10-day domain validation reuse period, almost every renewal also needs a fresh domain validation. We cannot validate once a year and then issue freely; proving control of the domain becomes part of every renewal.

The third change is the blast radius of a mistake. With a 398-day certificate, a forgotten renewal was a once-a-year event. With a 47-day certificate, a broken renewal job will catch us within weeks, and it will do so on every server that job looks after.

---
#### Getting ready
The work splits into four parts.

*Know what you have.* We cannot renew a certificate we do not know about. Build an inventory of every certificate: where it is installed, who owns it, which CA issued it and when it expires. Scanning the network finds the ones nobody wrote down.

*Automate issuance.* For public certificates, the standard answer is ACME ([RFC 8555](https://www.rfc-editor.org/info/rfc8555/)), which handles domain validation and issuance without a human. The newer ACME Renewal Information extension ([RFC 9773](https://www.rfc-editor.org/info/rfc9773/)) lets the CA tell the client when to renew, which helps when a CA needs to replace certificates early.

*Automate deployment.* Getting a new certificate is only half the job. It still has to reach the keystore or PEM file on the server, and the service usually needs a restart or reload. This is the step that tends to stay manual, especially for Java application servers with keystores.

*Alert on what slips through.* Automation fails silently. Keep expiry alerts as a safety net, and tune their thresholds for shorter lifetimes. A 30-day warning on a 47-day certificate fires 17 days after issuance, before a typical automated renewal would even run, so every certificate would trigger it.

---
#### How Cert-Cycle helps
[Cert-Cycle](https://cloud.cert-cycle.com/doc/index.html) covers the inventory, deployment and alerting parts of that list:
 - *Inventory:* we can upload certificates as single PEM files or as a zip, or point it at an HTTPS URL and let it fetch the certificate from the server. A bridge (an on-premise component that connects our data centre to the Cert-Cycle cloud) can also run a *Network Scanner* across an IPv4 range and a list of ports to find any TLS certificate served there.
 - *Dashboard:* the dashboard flags certificates *Expiring in 14 Days or Less* and certificates with a *Validity Period More Than 200 days*. The second one is handy right now, as it shows which certificates were issued under the old rules.
 - *Expiry alerts:* the expiry alert threshold is set company-wide, from 1 to 180 days, with 30 days as the default. As certificate lifetimes shrink, this is the setting to revisit.
 - *Domain health checks:* domains are picked up from the CN of the certificates we upload, and we can run a health check on a domain on demand.
 - *Deployment:* bridges can push a certificate to JBoss/WildFly, Apache, Nginx and Tomcat, update the keystore and, optionally, the truststore, then restart the service. This takes care of the "copy the new keystore and restart" step on each server.
 - *Renewal:* the *Renew* link on a certificate opens a new certificate request, and Cert-Cycle can also run a private CA for internal certificates.

---
#### Conclusion
The 47-day limit is still a little over two years away, but the 100-day step arrives on 15 March 2027, and that is where manual renewal starts to hurt. The practical plan is the same either way: build the inventory first, automate issuance and deployment, then keep alerts as the safety net. If we start with the inventory now, the later steps become much easier.

Cheers

---
> Copyright &copy; 2020-2026 Handra. All Rights Reserved.
