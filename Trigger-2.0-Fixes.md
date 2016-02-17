# Trigger 2.0 fixes

Things that will need to be fixed, or documented. We will cut issues for all of these eventually once we decide what stays and what goes. 

# Bugs

- In `trigger.contrib.commando.plugins.config_device`: `NameError: global name 'tftp_ip' is not defined` ... Should be `self.tftp_ip`.

# Documentation

- None of the ACL stuff is documented. When spun out, it should also be documented.
- In `trigger.contrib.commando.plugins.config_device`: `settings.TFTP_HOST` is not documented.