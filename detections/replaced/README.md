# Retired detections

These were the lab's first alerts. They were replaced by the HL detections in `detections/`, which cover the same behavior with shorter time windows and throttling:

| Retired | Replaced by |
|---|---|
| 01_wrong_ssh_passwords | HL01 SSH Brute Force on Pi |
| 02_new_user_created | HL03 New User or Account Change |
| 03_new_root_access | HL03 (group changes) and HL10 (sudoers changes) |
| 04_new_launchagent_mac | HL07 New Mac Startup Item |
