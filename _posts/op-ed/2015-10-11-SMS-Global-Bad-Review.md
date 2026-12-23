---
layout: post
title: SMS Global · A bad review for a terrible business
description: How SMS Global let me down and cost me time and money
date: 2015-10-11 15:00:00 +0100
image: '/images/posts/typing-on-phone.jpg'
tags: [op-ed, apps, ux, review]
featured: false
---

#### Where I'm coming from

I work across several machines (laptops, desktops, servers), and my job requires staying connected most of the time. Because of that, I've been looking for a reliable way to sync messages, calls, and notifications across devices. Most of that is easy to cover with existing apps or services.

For SMS, I decided to try custom scripting on top of **SMS Global**. Here is how that went.

### In the beginning...

I created an account on [SMSGlobal](https://www.smsglobal.com) a few months ago because I needed a service to send SMS messages when I’m away from my phone, whether I’m traveling abroad or need a custom "From" header. SMS Global advertised all of that as a paid service.

I loaded credit onto the account, handing over my credit card and personal details in the process. When I tested the service across five mobile carriers, **it failed right away**. The custom "From" header worked on only one of the five networks. On the other four, instead of passing through my sender name, it substituted an unfamiliar foreign number that confused recipients.

Issue #1.

### More problems

I contacted support about the carrier failures. Their reply arrived two weeks later with a simple answer: there was nothing they could do. Issue #2. Given how broadly they advertised global delivery, it was hard to take seriously, so I dropped the ticket and set the account aside for a while.

{:refdef: style="text-align: center;"}
![The problem is me](/images/posts/reaction-my-problem.gif)
{: refdef}

A few weeks had passed (maybe even months?), and I needed to check in again and see if it’s still working to use in another project. So, I go to the login page from my phone, log in, and then see this page:

{:refdef: style="text-align: center;"}
![Broken layout](/images/posts/sms-global-console.png)
*Broken, non-responsive layout*
{: refdef}

A few immediate UX problems stand out:

  - There is no way to tell what the unlabeled red icons do
  - A generic apology without an explanation doesn't help; tell me what actually went wrong
  - The menu button does not respond at all (on the latest Chrome and Android)
  - A massive banner at the top warns about a threshold I never configured

Issue #3. With no actionable message at the top of the page, I scrolled down to see what was at the bottom.

{:refdef: style="text-align: center;"}
![Random errors](/images/posts/sms-global-error.png)
*Random coded error*
{: refdef}

Let’s unpack what this error screen is actually showing:

  - **Access denied**: The navigation bar displays my account name under the profile icon, so authentication succeeded, yet I lack permission to view my own home page.
  - **MVC**: Exposing framework internals directly to end users usually means an unhandled error surfaced straight from the application layer with no proper error handling or user-facing message.
  - **default.messaging.send-to-number**: Presumably an internal route or permission key, completely meaningless to a customer.

Next, I tried to reach support from a half-broken mobile layout. Finding the support link alone took about five minutes, and I build user interfaces for a living.

Issue #4: Once I reached the support portal, it took another three minutes to locate its login button, because the site had already signed me out again. I submitted a ticket explaining the lockout and noting that I still had a balance on the account. The amount itself wasn't life-changing, but locking out a paying customer with raw internal error codes and zero explanation is poor engineering and worse customer experience. It felt a lot like dealing with Google Play Console support.

### Final phases

Two more weeks later, a reply finally arrived.

Here it is:

{:refdef: style="text-align: center;"}
![Bad email response](/images/posts/sms-global-email.png)
*Support's first response*
{: refdef}

Issue #5: To learn why my account was locked, I was told to make an international phone call. For a software service with an active email thread already open, that is an unreasonable barrier. I replied and asked them to explain the issue over email instead.

Their second reply proved they could communicate over email after all, and the explanation was worse than the delay. Issue #6: My account had been silently suspended because I used an "unfamiliar" value in the "From" header. **Using a custom sender name was the entire reason I signed up.** When I text family, they recognize my number; when I message customers or send alerts from a server, the sender field needs to identify the project, company, or context. Silently blocking a paying account for using an advertised feature, with no notification email and no actionable message in the UI, is a glaring product failure.

#### Conclusions

The contradictions spoke for themselves. First, support claimed they needed a phone call to look into the block; once pushed, they immediately knew the exact cause over email. Having lost trust in how they handled both my account and my data, I asked them to close the account, delete my information, and refund the remaining balance for a service that had never worked as advertised.

Looking at their [public reviews](https://www.productreview.com.au/listings/smsglobal), my experience wasn't an outlier. You would expect a company with that reputation to treat customer recovery seriously. Instead, their final reply delivered Issue #7: after a month of tickets about being locked out of my dashboard, they instructed me to log in and delete the account from the home page. The exact page that had been throwing `Access denied` since day one.

{:refdef: style="text-align: center;"}
![Angry reaction](/images/posts/reacion-crazy.gif)
{: refdef}
