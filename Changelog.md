# Changelog
# 1.0.9
- Fixed null user objects when jtv is the user errors
- Fixed adding new commands and triggers, duplicating commands and triggers
- Channel points trigger no uses custom image if available

# 1.0.4
- Removed the WS based channel points listener, and switched back to original implementation

# 1.0.3
- Fixed command mappings. Was using referencing the command string instead of the UUID when finding matches in MIU list of commands
- channelPoints - known issue, the token expires sooner than expected, and doesn't use the refreshed token. Fix coming soon. Until then, in config area, resubmit Step 2 and 3, then close and open the bot to force a refresh of the token.

# 1.0.2
- Shoutouts were not case insensitive. Now they are.
- Updated wiki to reflect order of precedence.
- Chat triggers were not case insensitive, how rude of them.

## 1.0.1

- Fixed new event types not updating the stored dataset