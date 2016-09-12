<style>
    blocker {
    background-color: rgb    ;
}
    minor {
    background-color: rgb    ;
}
    pass {
    background-color: rgb    ;
}
</style>

2.3 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | RHEL 7.2 | Fedora 24 | Ubuntu 16.04 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:-----------:|
|         **Build/Install**         |
| autogen                       |      |  OK  | OK |           | OK |
| make                          |      |  OK  | OK |           | OK |
| make check                    |      | [Issue #160](https://github.com/kimchi-project/wok/issues/160) | OK |         | [#163](https://github.com/kimchi-project/wok/issues/163) |
| make rpm / make deb           |      |  OK  | OK |           |    |
| rpm / deb install             |      |  OK  | OK |           |    |
| rpm / deb uninstall           |      |  OK  | OK |           |    |
| autogen from dist tarball     |      |  OK  | OK |           |    |
| make from dist tarball        |      |  OK  | OK |           |    |
| make check from dist tarball  |      |  [Issue #160](https://github.com/kimchi-project/wok/issues/160)   | OK |           |    |
| make rpm from dist tarball    |      |  [Issue #162](https://github.com/kimchi-project/wok/issues/162)    | OK |           |    |
| service wokd start            |      |  OK | OK |           |    |
|       **Authentication**      |
| PAM authentication as admin         |  OK  |      | OK |               ||
| PAM authentication as user          |  OK  |      | OK |           |    |
| PAM authentication with invalid credentials | OK     |      | OK |             |  |
| LDAP authentication as admin        |      |      |              |           |    |
| LDAP authentication as user         |      |      |              |           |    |
| LDAP authentication with invalid credentials |      |      |              |            |   |
| Change language/locale at login      |      |      | OK. [^1] |           |    |
| Logout                               |      |      | OK |           |    |
|       **Wok Tab**      |
| View User Log activity        |      |      | OK |           |    |
| Filter User Log activity      |      |      | [Issue #144](https://github.com/kimchi-project/wok/issues/144#issuecomment-245750061) |           |    |
| Do advanced search (all fields) |      |      | [Issue #159] (https://github.com/kimchi-project/wok/issues/159) |           |    |
| Download User Log activity from advanced search |      |      | Depends on [Issue #159] (https://github.com/kimchi-project/wok/issues/159) |           |    |
| Download User Log activity from default search |      |      | OK |           |    |
| View help page |      |      | OK |           |    |
|       **Other features**      |
| View About dialog |      |      | OK |           |    |


[^1]: Worked but has lot of words not translated.