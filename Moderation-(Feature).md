Moderation commands dictate features that help mods do their job or just protect the server automatically.

## Config values (Remove if empty)
* `mod_role`: What role(s) dictate that a user is a "moderator", users who pass this test are able to give any user any role with /role and delete/edit qotd questions that violate rules.
* `remove_invites`: If invites should be removed from the server automatically.
* `remove_invites_exempt_channels`: The channel(s) that are exempt from remove invites, any user will be able to post them in the channel.
* `remove_invites_exempt_roles`: The roles(s) that dictate if a user is exempt from remove invites, users who pass this can post invites anywhere, having a mod_role does not auto exempt the users, you must dictate that separately in here.