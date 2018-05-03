> This is still work in progress!

# General improvements for the UI

* Remove the Expert Tab completely. _(Changes to userId will be done by `occ` commands)_
* Write changes to a visual change-set until manually saved.
* Move advanced elements that fit certain section (user, server, groups, …) to their respective tabs
* Replace "save on blur" with a "save" button.
* reflow editing and activation of configurations
* Replace tabs with vertically aligned sections accompanied by feedback blocks _(config status, errors e. g.)_
* Active configs are read-only

## Workflow

1. configurations can be edited and tested during config phase (status: revision)
2. config permanently locks when activated (status: locked & loaded)

***

## Further ideas

* Detect LDAP by product/product-id
* export/import UI state as JSON file