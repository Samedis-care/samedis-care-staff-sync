# samedis-care-staff-sync

See `README.md` for what the tool does and how to build, configure and run it.

## Where the risk is

This tool runs unattended, on a schedule, against live hospital tenants. Review these first:

- a wrong filter in a delete or deactivate path
- a mis-mapped ID
- a create that is not idempotent
- a changed config default
