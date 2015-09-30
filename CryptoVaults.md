## Implementations

* https://github.com/hashicorp/vault
* https://github.com/square/keywhiz
* SCM encryption:
  * https://github.com/StackExchange/blackbox
    * Works for git + hg.
    * GPG based with unique keys per person.
    * Simple bash scripts (added to your repo).
  * https://github.com/TomPoulton/hiera-eyaml
    * https://puppetlabs.com/blog/encrypt-your-data-using-hiera-eyaml
    * Puppet / Hiera only.
    * Pluggable backends, e.g. GPG.
