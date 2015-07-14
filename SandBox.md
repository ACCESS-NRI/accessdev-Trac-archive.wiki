# The Sandbox

This is just a page to practice and learn [WikiFormatting](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/WikiFormatting). 

Go ahead, edit it freely.

== Release <#123>

=== Describe your model

 Name::
```
...
```

 Description::
```
...
```

=== Where is the release configuration?

* UM Version: **`X.Y`**

* UMUI Release:
    * **Job ID**: `vxxxx`

* Rose Release:
    * **Job ID**: `u-xxNNN`
    * **Revision**: ` 1234 `

=== Checks

* Is your job based on a previous release? **` Y / N `**
 * Release `...`

* Does your job rely on new code branches? **` Y / N `**
 * Make sure branches use a specific revision, not `HEAD`
 * List new branches & purpose
    ```
    ...
    ```

* Does your job rely on new hand edits? **` Y / N `**
 * Make sure hand edits are moved to `accessdev:~access` and version controlled
 * List new hand edits & purpose
    ```
    ...
    ```

* Does your job rely on new ancillary files? **` Y / N `**
 * Make sure ancillary files are moved to `raijin:~access/data`
 * List new ancillaries & purpose
    ```
    ...
    ```

=== Resources

* How many CPUs does your job use?
    ```
    X
    ```
* How much memory does your job use (check PBS output)?
    ```
    X GB
    ```
* How long does the model take to run?
    ```
    X model years / hour
    ```# Attachments

- [foo.txt](https://accessdev.nci.org.au/trac/attachment/SandBox/foo.txt)
