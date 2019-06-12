When cloning from a public repository in Bitbucket to a CentOS 6.10 based container, you will be prompted for a password, when you press enter, it will proceed with the clone.  This does not happen on a Debian 9 based container.

`[root@e79a588c4372 it-project]# /usr/bin/git clone https://jsanjuansg@bitbucket.org/jsanjuansg/it-project.git`
`Initialized empty Git repository in /tmp/it-project/it-project/.git/`
`Password:`

To prevent this - just put an empty password on the URL, and the clone should proceed without prompting for the password:

`[root@e79a588c4372 tmp]# /usr/bin/git clone https://jsanjuansg:''@bitbucket.org/jsanjuansg/it-project.git`
`Initialized empty Git repository in /tmp/it-project/.git/`
`remote: Counting objects: 111, done.`
`remote: Compressing objects: 100% (107/107), done.`
`remote: Total 111 (delta 54), reused 0 (delta 0)`
`Receiving objects: 100% (111/111), 560.82 KiB | 318 KiB/s, done.`
`Resolving deltas: 100% (54/54), done.`


