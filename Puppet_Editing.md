# Editing Puppet

Everything we do to configure Accessdev is version-controlled using Git. There is a central puppet repository at NCI that is used to configure the system, as well as people's individual repositories that are used for testing.

You can create your own copy of the repository by running
```
$ git clone abc123@repos.nci.org.au:/p/access.dev/puppet
```
(replace `abc123` with your NCI username)

Plenty of Git tutorials exist for how to edit repositories, the basics are

 * Add a new file to the repo with `git add FILE`
 * Commit any changes with `git commit -a`
 * Revert any uncommitted changes with `git checkout -- .`

# Testing

You can check the syntax of a Puppet module by running `puppet-lint` on your files. The [Puppet Blog](http://puppetlabs.com/blog/verifying-puppet-checking-syntax-and-writing-automated-tests) has some information on how to set this up.
