<!--
This comment is used to simplify checking local copies of the file. Bump this
number every time a significant change is made to this file.

AdGuard-Project-Version: 1
-->

# Security Policy

## <a href="#scope" id="scope" name="scope">Scope</a>

Userscripts is a collection of optional AdGuard utilities, experiments, and
filter-development and debugging tools. Compatibility varies by script, product,
and browser, and untrusted pages carry risks.

We assume the user controls the browser, userscript manager, and
permissions they grant. Scripts installed from this repository are trusted; downloaded
dependencies and external content are not.

The attacker we design against controls page content, stylesheets, URLs, and
browser storage, or supplies untrusted CSS to the Userstyle Converter.

The user is responsible for scripts and settings they choose. Those settings are
trusted; external content, including downloaded filter data, is not.

The closer a report matches the threat model above, the faster we act on it. See
[How we triage reports](#triage).

## <a href="#report" id="report" name="report">Reporting vulnerabilities</a>

Please report vulnerabilities through [GitHub Security Advisories][advisories].

> [!IMPORTANT]
> Please don’t open public issues for security vulnerabilities.

Please attach a minimal reproduction: a short JavaScript snippet, a minimal HTML
page, or exact steps using the affected script and userscript manager. Tell us
what the attacker controls and what they need.

### <a href="#report-email" id="report-email" name="report-email">Email</a>

You can also send a copy of your report by email to <security@adguard.com>. To
make sure that your report reaches us, please:

1. Include the words “AdGuard Userscripts” and “vulnerability” in the subject
   line as well as a short description of the vulnerability. For example:

   > AdGuard Userscripts vulnerability: possible XSS attack

1. Make sure that the message body contains a clear description of the
   vulnerability.

1. Keep the report short: describe the problem and how to reproduce it.

If we have not replied within 7 days, send a follow-up to <security@adguard.com>
with the word “vulnerability” in the subject line.

> [!TIP]
> See also AdGuard’s [Responsible Disclosure Program (PDF)][rdp].

[advisories]: https://github.com/AdguardTeam/Userscripts/security/advisories/new
[rdp]:        https://agrd.io/rdp

## <a href="#triage" id="triage" name="triage">How we triage reports</a>

We read every report and reply to each one that describes a concrete,
reproducible problem. If the report matches the threat model above, we aim for a
fix in a regular release and credit you in the advisory.

If a similar report has already been submitted, we will inform you about that.

Some reports only make sense with an attacker who already controls the browser,
the userscript manager, or the device, or who relies on the user installing an
untrusted script or granting broad permissions. For such reports, we may not
publish an advisory. If you are not sure where your report falls, write to
<security@adguard.com> and describe the issue.
