Targeted Features 
++++++++++++++

Targeted to be feature-equivalent to pass [ZX2C4’s pass command line application](https://www.passwordstore.org/)

``pass init``
---------------

- [ ] ``pass init`` -  creates a folder and a .gpg-id file
- [ ] Support ``--path`` option
- [ ] re-encryption functionality
- [ ] Should output: ``Password store initialized for [gpg-id].``
- [ ] ``--clone <url>`` allows to init from an existing repo

``pass insert``
-----------------

- [ ] ``pass insert test.com`` prompts for a password and creates a test.com.gpg file
- [ ] multi-line support
- [ ] create a git commit
- [ ] When inserting in a folder with a .gpg-id file, insert should use the .gpg-id file's key

``pass show``
---------------

- [ ] ``pass show test.com`` will display the content of test.com.gpg
- [ ] ``--clip, -c`` copies the first line to the clipboard
- [ ] ``--password``, and ``--username`` options.
    Accepted format:
    ::
        <the_password>
        login: <the_login>
        url: <the_url>



``pass ls``
-------------

- [ ] ``pass ls`` shows the content of the password store with ``tree``
- [ ] ``pass`` invokes ``pass ls`` by default
- [ ] ``pass ls subfolder`` calls tree on the subfolder only
- [ ] Hide .gpg at the end of each entry
- [ ] Accept subfolder argument
- [ ] First output line should be ``Password Store``

``pass rm``
-------------

- [ ] ``pass rm test.com`` removes the test.com.gpg file
- [ ] ``pass remove`` and ``pass delete`` aliases
- [ ] ``pass rm -r folder`` (or ``--recursive``)  will remove a folder and all of it's content (not interactive!)
- [ ] Ask for confirmation

``pass find``
---------------

- [ ] ``pass find python.org pass`` will show a tree with password entries that match python.org or pass
- [ ] Accepts one or many search terms

``pass cp``
-------------

- [ ] ``pass cp old-path new-pah`` copies a password to a new path
- [ ] Dont overwrite

``pass mv``
-------------

- [ ] ``pass mv old-path new-path`` moves a password to a new path
- [ ] Dont overwrite

``pass git``
--------------

- [ ] Pass commands to git
- [ ] ``pass git init`` should behave differently with an existing password store
- [ ] Add tests

``pass edit``
---------------

- [ ] ``pass edit test.com`` will open a text editor and let you edit the password

``pass grep``
---------------

- [ ] ``pass grep searchstring`` will search for the given string inside all of the encrypted passwords

``pass generate``
-------------------
- [ ] ``pass generate [pass-name] [pass-length]`` Genrates a new password using of length pass-length and inserts it into pass-name.
- [ ] ``pass-length`` argument is optional, defaults to 25, can be set with envvar ``PASSWORD_STORE_GENERATED_LENGTH``
- [ ] ``--no-symbols, -n``
- [ ] ``--clip, -c``
- [ ] ``--in-place, -i`` modify only the first line, fails if ``pass-name`` doesn't exist
- [ ] ``--force, -f``