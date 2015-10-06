## Implementations

* https://github.com/hashicorp/vault / https://vaultproject.io/
  * golang, free, open source, single binary distribution
  * support via IRC, Google groups, and GitHub issues
  * multiple persistence backends (SQL, Consul, etcd, ZooKeeper, Cassandra, …)
    * if using Consul, connect Vault to a local agent
  * persisted data is encrypted
  * access control policies
  * leases for time-limited granting of permissions
  * (replicated) audit logs
  * CLI + HTTP API
  * *dynamic credentials* via secrets backends for common services
  * can be used as an encryption service for app data
  * use  [Vault vs. Other Software](https://vaultproject.io/intro/vs/index.html) to get an idea where Vault fits in
  * Puppet integration: [jsok/puppet-vault](https://github.com/jsok/puppet-vault) and [jsok/hiera-vault](https://github.com/jsok/hiera-vault)
* https://github.com/square/keywhiz
  * REST and FUSE for client access
  * [Vault vs. KeyWhiz](https://vaultproject.io/intro/vs/keywhiz.html)
* SCM encryption:
  * https://github.com/StackExchange/blackbox
    * Works for git + hg.
    * GPG based with unique keys per person.
    * Simple bash scripts (added to your repo).
  * https://github.com/TomPoulton/hiera-eyaml
    * https://puppetlabs.com/blog/encrypt-your-data-using-hiera-eyaml
    * Puppet / Hiera only.
    * Pluggable backends, e.g. GPG.
