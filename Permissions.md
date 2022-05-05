The following permissions grants the ability to:

* `nope.host.create`: 
  * Create a host
* `nope.host.destroy`: 
  * Delete a host
* `nope.host.edit`: 
  * Edit a host, including its name, zones, profiles, and targets on profiles
  * Use the interactive zone builder
  * Use the Nope Tools with `/nope tool`
* `nope.host.info`:
  * View information about a host
  * List all existing hosts
* `nope.profile.create`:
  * Create a profile
* `nope.profile.destroy`
  * Destroy a profile
* `nope.profile.edit`
  * Edit a profile, including its name, target, or settings (setting values and setting targets)
* `nope.profile.info`
  * View information about a profile
  * List all existing profiles
* `nope.debug`
  * Use the `/nope evaluate` command to evaluate `Setting Key`s at will
  * Use the `/nope verbose` command to watch for special Nope events
* `nope.reload`
  * Reload the plugin
* `nope.unrestricted`
  * Ignores any effects of [restrictive settings]()