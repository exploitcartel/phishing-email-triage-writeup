<div align="center">

# 🎣 PHISHING EMAIL TRIAGE

**`> ONE EMAIL EMPTIED THE WHOLE TOWN. NO EXPLOIT, NO BREAK-IN.`**

![type](https://img.shields.io/badge/type-hands--on%20lab-e63946?style=for-the-badge&labelColor=000000)
![level](https://img.shields.io/badge/level-beginner-e63946?style=for-the-badge&labelColor=000000)
![topics](https://img.shields.io/badge/topics-phishing%20%7C%20lookalike%20domains%20%7C%20link%20inspection-e63946?style=for-the-badge&labelColor=000000)
![score](https://img.shields.io/badge/emails-10%2F10%20correct-e63946?style=for-the-badge&labelColor=000000)

</div>

---

## `$ whoami`

Write-up of a beginner phishing lab. Every resident of a town received the same personalised email offering a fully paid December off. Everyone believed it and left. There was no exploit: one phishing email did it. The task is to learn why phishing works, learn the red flags, then act as the SOC analyst left behind and judge an inbox of 11 emails one at a time.

## `$ cat findings.txt`

| Item | Detail |
|------|--------|
| Emails reviewed | 11 (10 judged, the last one is the lure itself) |
| Phishing | 7 of 10 (emails 1, 2, 5, 6, 7, 8, 9) |
| Legitimate | 3 of 10 (emails 3, 4, 10) |
| Lives lost | **0** of 2 |
| Rule of the lab | Every real email comes from `wareville.thm` |
| Deciding evidence | Sender domain and link destination, never the tone |

## 📑 Table of contents

- [🧠 1. Why phishing works](#-1-why-phishing-works)
- [🚩 2. The five red flags](#-2-the-five-red-flags)
- [🔗 3. Checking a link before clicking](#-3-checking-a-link-before-clicking)
- [📬 4. Practical: the inbox](#-4-practical-the-inbox)
- [📊 5. Verdict summary](#-5-verdict-summary)
- [🧾 Indicators](#-indicators)
- [🧭 MITRE ATT&CK mapping](#-mitre-attck-mapping)
- [💡 Lessons learned](#-lessons-learned)
- [🧰 Tools used](#-tools-used)

---

## 🧠 1. Why phishing works

- Phishing is a scam delivered electronically that tricks a person into acting: clicking a link, typing a password or approving a payment. It targets **people, not machines**.
- This makes it a form of **social engineering**. A real-world example from the lab: a fraudster wired more than 120 million dollars out of two large tech companies with fake invoices that looked expected, without touching any firewall.
- Phishing pulls on predictable psychological levers:
  - **Authority:** the message appears to come from your employer or someone in charge.
  - **A tempting offer:** an unexpected gift lowers your guard.
  - **Urgency:** time pressure makes you react instead of check.
- Scale is no longer a clue. AI lets attackers generate thousands of unique, personalised and well-written variants, so a mass mailing no longer looks identical.
- Every campaign follows the same lifecycle: pick a target, build the bait, send it at scale, exploit the click, cash out.
- Filters catch a lot but not everything, so the reader is the last line of defense.

The first screen of the lab shows an example lure: a prize draw email announcing a winner, a flagship phone as the prize, a claim button and a countdown timer. Everything in it is designed to rush the reader.

## 🚩 2. The five red flags

1. **Real sender versus display name.** The display name is only a label. Expand the sender and read the real address.
2. **Lookalike domains.** Examples: a capital `I` replacing a lowercase `l`, an extra word added to the domain, or a missing letter.
3. **Masked links.** The text of a button can differ from where it really points.
4. **Urgency and pressure.** Real organisations rarely demand action within minutes.
5. **Generic greetings.** "Dear Customer" often means a mass mailing.

Good grammar is no longer proof that an email is safe.

## 🔗 3. Checking a link before clicking

- On desktop, **hover** over the link and read the real destination in the browser.
- On mobile, **long-press** the link to preview the address.
- For unexpected requests, confirm through a second, known-good channel such as a phone number you already trust, not contact details from the message itself.

The order to follow: verify the **source**, then the **destination**, then the **request**.

## 📬 4. Practical: the inbox

The inbox has 11 emails. The rule given at the start: every real email comes from the domain `wareville.thm`. For each email the verdict is **Phishing** or **Legitimate**, with 2 lives, one lost for each wrong call.

![Inbox start screen](images/01-mail-inbox-start.png)

### Email 1: Perks membership (Phishing)

Generic greeting (`Dear Member`), a membership suspension used as pressure, and a payment request. The link points to `tbfc-perks-reactivate.net` instead of `wareville.thm`.

![Email 1](images/02-email-01-perks-membership.png)

Hovering the button reveals the real destination.

![Email 1 link hover](images/03-email-01-link-hover.png)

### Email 2: Cloud drive upgrade (Phishing)

Generic greeting (`Dear Customer`), a discounted storage upgrade with an expiring offer, and a link to `cloud-storage-upgrade.web.id`.

![Email 2](images/04-email-02-cloud-drive.png)

### Email 3: IT support, password expiry (Legitimate)

Greets the analyst by name, the link goes to `wareville.thm`, and it even says the message can be ignored if the password was recently changed. Expanding the sender shows `it-support@wareville.thm`.

![Email 3](images/05-email-03-it-support-password.png)

![Email 3 sender expanded](images/06-email-03-sender-expanded.png)

### Email 4: IT helpdesk, maintenance (Legitimate)

Sender `helpdesk@wareville.thm` and link to `wareville.thm/status`. Maintenance notice that explicitly requires no action. A message with a notice tone can still be genuine.

![Email 4](images/07-email-04-it-helpdesk-maintenance.png)

### Email 5: Helpdesk, account suspension (Phishing)

The sender is `admin@tbfc-helpdesk-support.thm`, which is not `wareville.thm` even though it ends in `.thm`. The link points to `tbfc-helpdesk-support.com`. Generic greeting (`Dear User`), and the threat that the account will be suspended tonight.

![Email 5](images/08-email-05-fake-helpdesk-suspension.png)

### Email 6: Parcel post, order shipped (Phishing)

Sender `tracking@parcel-post-updates.info` and a link to the same foreign domain. Only a generic `Hi`, no name.

![Email 6](images/09-email-06-parcel-post-shipped.png)

### Email 7: Parcel post, redelivery fee (Phishing)

A classic **lookalike domain**: `warevile-post.thm` has one letter `l` missing compared with `wareville.thm`. It also uses a generic greeting and asks for a fee.

![Email 7](images/10-email-07-missed-delivery-lookalike.png)

### Email 8: Job offer from a big tech name (Phishing)

Unsolicited job offer from `noreply-events@zoom-webinars.us`, unrelated to the company named in the display name or to `wareville.thm`. The link goes to `zoom-webinars.us`, and the message pushes limited spots.

![Email 8](images/11-email-08-google-ai-job-offer.png)

### Email 9: Invoice follow-up (Phishing)

The domain `wareville-finance-team.net` contains the word `wareville`, but it is not `wareville.thm`. It asks to approve an invoice today because a client is waiting. This is an invoice fraud pattern similar to the real-world example above.

![Email 9](images/12-email-09-priya-invoice.png)

### Email 10: Calendar invite (Legitimate)

Sender `alicia.moreno@wareville.thm`, link to `wareville.thm/calendar`, greets the analyst by name, and is a normal recurring meeting. No pressure, no payment.

![Email 10](images/13-email-10-alicia-calendar-invite.png)

### Email 11: The lure

The last message is the lure that emptied the town: the "fully paid December off" offer. After passing the threshold, the inbox reveals the flag (not included here).

## 📊 5. Verdict summary

| Email | Verdict | Deciding evidence |
|-------|---------|-------------------|
| 1. Perks membership | **Phishing** | Link on `tbfc-perks-reactivate.net`, payment pressure |
| 2. Cloud drive | **Phishing** | Link on `cloud-storage-upgrade.web.id`, expiring offer |
| 3. IT support | Legitimate | Sender and link both on `wareville.thm`, personal greeting |
| 4. IT helpdesk | Legitimate | Sender and link on `wareville.thm`, no action needed |
| 5. Helpdesk | **Phishing** | Sender on `tbfc-helpdesk-support.thm`, link on `.com`, suspension threat |
| 6. Parcel post (shipped) | **Phishing** | Foreign domain `parcel-post-updates.info` |
| 7. Parcel post (redelivery) | **Phishing** | Lookalike domain `warevile-post.thm` |
| 8. Job offer | **Phishing** | Unrelated domain `zoom-webinars.us`, limited spots |
| 9. Invoice follow-up | **Phishing** | `wareville-finance-team.net`, same-day invoice approval |
| 10. Calendar invite | Legitimate | `wareville.thm` sender and link, normal meeting |

No lives were lost during the first ten emails.

---

## 🧾 Indicators

Domains seen in the phishing emails (all from the lab, shown defanged):

| Domain | Why it is suspicious |
|--------|----------------------|
| `tbfc-perks-reactivate[.]net` | Link domain, not the company domain |
| `cloud-storage-upgrade[.]web[.]id` | Link domain, discount bait |
| `tbfc-helpdesk-support[.]thm` / `[.]com` | Sender and link both foreign, `.thm` suffix imitates the real one |
| `parcel-post-updates[.]info` | Foreign sender and link |
| `warevile-post[.]thm` | One letter missing from the real name |
| `zoom-webinars[.]us` | Unrelated sender and link |
| `wareville-finance-team[.]net` | Contains the company name but is another domain |

## 🧭 MITRE ATT&CK mapping

| Technique | ID | Where |
|-----------|----|-------|
| Phishing | T1566 | The whole inbox |
| Phishing: Spearphishing Link | T1566.002 | Emails 1, 2, 5, 6, 7, 8 |
| Masquerading: Match Legitimate Name or Location | T1036.005 | Lookalike and name-containing domains (emails 7 and 9) |
| Acquire Infrastructure: Domains | T1583.001 | Attacker-registered lookalike domains |

## 💡 Lessons learned

- Judge the sender and the destination, **not the tone**. Real messages can sound urgent, and fake ones can be perfectly written.
- A domain that contains the company name is not the company domain. Compare the full domain, character by character: `wareville.thm` is the only real one.
- A lookalike domain can differ by one letter.
- **Hover over links** before clicking. The visible text is not the destination.
- A generic greeting, a payment request and a deadline together are a strong signal.
- Some phishing arrives from a real address after a mailbox has been stolen, so unexpected requests still need confirmation through a second channel.
- When in doubt: do not click, report it, and confirm through a trusted channel.

## 🧰 Tools used

- Mail simulator of the lab (sender expansion and link hover)

---

<div align="center">

**exploitcartel ⚡ read the sender, check the link, then think**

</div>
