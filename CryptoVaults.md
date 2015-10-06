## Implementations

* https://github.com/hashicorp/vault / https://vaultproject.io/
  * golang, free, open source, single binary distribution
  * multiple backends (SQL, Consul, Cassandra, …)
  * persisted data is encrypted
  * access control policies
  * leases for time-limited granting of permissions
  * (replicated) audit logs
  * CLI + HTTP API
  * can be used as an encryption service for app data
  * use  [Vault vs. Other Software](https://vaultproject.io/intro/vs/index.html) to get an idea where Vault fits in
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
