#### Update Production

*Update `mbc-transactional-email`*

1. Once a change has been made to the master branch of a repo that needs to be deployed to production.
2. Pause the queue that attached to the consumer that’s to be updated.

> 2a. ssh to `mbc-php`

> 2b. Use the alias `mb` to change users and directories

> 2c. `sudo stop mbc-transactional-email-01`

> 2d. Note, there’s often more than once daemon  running. Check with `ps axkjf` to see listing of all daemon processes on server.

> 2e. `sudo stop mbc-transactional-email-02`

> 2f. `sudo stop mbc-transactional-email-03`

3. Pull the updated files by changing directory to `mbc-transactional-email`, `git pull`
4. Rebuild with updated packages: `composer update` or to be safe:

4a. `rm -fr vendor`
4b. `rm composer.lock`
4c. `composer install`

5. Watch process at command line to ensure no obvious bugs have been introduced: `php mbc-transactional-email.php`
6. If application appears to be performing as expected: 
`sudo start mbc-transactional-email-01`
`sudo start mbc-transactional-email-02`
`sudo start mbc-transactional-email-03`