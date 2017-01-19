Language: [[en|en Documentation]], [[de|de Dokumentation]]

#not finished

The range of functions of the Antispam plugin for WordPress is manageable and is mainly focused on the defense of spam entries via comments and pings. Most functions of the application can be controlled via the panel with settings to determine the desired result of the protection. Each individual option of the tool is presented below.
Since version 2.4.5, the option page consists of three main columns with choices. The columns are flexible and lined up side by side depending on the width of the window. In the following, the individual columns are presented as separate areas with plugin settings.

### Table of Contents:
* [[ANTISPAM FILTER|en Documentation#antispam filter]]
* [[ADVANCED|en Documentation#advanced]]
* [[MORE|en Documentation#more]]
* [[Suspicion of spam detection|en Documentation#suspicion of spam detection]]
* [[Log file for Fail2Ban|en Documentation#log file for fail2ban]]
* [[Tipps & Tricks|en Documentation#tipps--tricks]]

## ANTISPAM FILTER
![Filters in the Antispam Bee settings](https://raw.githubusercontent.com/pluginkollektiv/assets/master/antispam-bee/images/antispam-bee-filter.png)

The order of the listed filters corresponds exactly to the test order in the plugin core. The rank order was not determined randomly, the focus is to reduce the load on your own database.

#### Trust approved commenters
Authors with previously released comments will always be trusted with the choice of this option. Comments from these users are not checked or questioned at any time. E-mail address serves as an identifier.
<br />_Implementation: Antispam Bee 1.4_

#### Trust commenters with a Gravatar
Antispam Bee checks for the existence of a valid [gravatar](https://en.gravatar.com/). Commentators with a Gravatar are familiar, further Antispam examinations of the comment will not be done.
<br />_**Data protection:**_
<br />_Implementation: Antispam Bee 2.6.5_

#### Consider the comment time
Consideration of comment time. [Details on Google+](https://plus.google.com/wm/4/+SergejM%C3%BCller/posts/73EbP6F1BgC) (only in german).
<br />_Implementation: Antispam Bee 2.6.4_

#### BBCode is spam
