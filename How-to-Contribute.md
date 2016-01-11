* [Getting the source code](#getting-the-source-code)
 * [How to work with Wok submodules](https://github.com/kimchi-project/wok/wiki/How-to-Work-with-Wok-Submodules)
* [Submitting changes](#submitting-changes)
 * [git-sendemail configuration](#git-sendemail-configuration)
 * [Commit changes locally](#commit-changes-locally)
 * [Create the patch files](#create-the-patch-files)
 * [Send patch to the mailing list](#send-patch-to-the-mailing-list)
* [Getting your contribution accepted](#getting-your-contribution-accepted)

# Getting the source code

Wok Project uses Git for source versioning/controlling/management, and its remote and official repository is hosted  GitHub. To clone the source code into your local repository, you only need to execute this command:

`    $ git clone https://github.com/kimchi-project/wok.git`

To get the latest updates you only need to execute:
 	
`    $ git pull`

Need documentation about how to use Git? See this [documentation](http://git-scm.com/documentation).

# Submitting changes

All patches are sent through our development mailing list hosted at [oVirt Project](http://www.ovirt.org/). More information can be found at:

[http://lists.ovirt.org/mailman/listinfo/kimchi-devel](http://lists.ovirt.org/mailman/listinfo/kimchi-devel)

**Make sure to subscribe to mailing list prior to send patches.** Otherwise, your patches will not be delivered.

Patches should be sent using **git-send-email** (use your Linux distribution package manager to get it). A good point of start is described in the steps bellow:

#### git-sendemail configuration
Add into .git/config file the following content (modify the content between \<greater-than and less-than signs\> with your personal information):

```
[alias]
    makepatch = format-patch --subject-prefix=\"PATCH] [Wok\" --cover-letter
    askreview = send-email --no-signed-off-cc --smtp-server <your SMTP server> --from \"<your email address>\" --thread --annotate 
[sendemail]
    to = Kimchi Devel <kimchi-devel@ovirt.org>
    cc = Aline Manera <alinefm@linux.vnet.ibm.com>
    suppresscc = all
    assume8bitEncoding = UTF-8
```

This content is setting up two new Git aliases into your local repository configuration: makepatch and askreview.
The first alias should be used to create patch files to be sent to community review (details how to use in subsection 3). The second alias should be used to send the patch to development mailing list (details how to use in subsection 4). In addition, the section [sendemail] sets up the addresses and arguments to be used by the askreview alias.

#### Commit changes

`    $ git commit -s <files_modified>`

While writing the commit message, add the issue number in the first line if you are fixing some [issue](https://github.com/kimchi-project/wok/issues) as described below: 

```
Issue #<number>: <issue_label>

<message describing the bug fix>
```

#### Create the patch files

`    $ git makepatch origin/master`

The origin/master branch can be changed to any other branch you want to use as base to create your patch.

#### Send patch to the mailing list

`    $ git askreview *.patch`

The *.patch can be changed to a specific patch file, or a list of patches, like:

`    $ git askreview 0001-Configure-to-ignore-changes-in-Wok-submodules.patch`

# Getting your contribution accepted