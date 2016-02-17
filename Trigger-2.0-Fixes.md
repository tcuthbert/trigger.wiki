# Trigger 2.0 fixes

Things that will need to be fixed, or documented. We will cut issues for all of these eventually once we decide what stays and what goes. 

# Bugs

- In `trigger.contrib.commando.plugins.config_device`: `NameError: global name 'tftp_ip' is not defined` ... Should be `self.tftp_ip`.

# Documentation

- Documentation is all out of order on the main page. It should be ordered in a way that flows more naturally and highlights the "ready out of the box" ability of Trigger.
- None of the ACL stuff is documented. When spun out, it should also be documented.
- In `trigger.contrib.commando.plugins.config_device`: `settings.TFTP_HOST` is not documented.
- XMLRPC service at `trigger.contrib.xmlrpc.server` is not documented at all
- XMLRPC Commando plugins at `trigger.contrib.commando.plugins` are not usefully documented. (There is this http://trigger.readthedocs.org/en/latest/usage/plugins.html but it lacks context or examples)
- Notifications at `trigger.utils.notifications` are not documented.
- CM ticket hook is not documented.
- On-call lookup hook is not documented.