2.4.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones

| Item                          | Fedora 25 | Ubuntu 1610 | openSUSE LEAP 42.2 | CentOS 7 |
|------------------------------|:---------:|:-----------:|:------------------:|:--------:|
|      **Build/Install**        |
| autogen                       |    | OK |  OK  |    |
| make                          |    | OK |  OK  |    |
| make check                    |    | OK | [#209](https://github.com/kimchi-project/wok/issues/209) |    |
| make check without sudo       |    | OK | [#210](https://github.com/kimchi-project/wok/issues/210) |    |
| make rpm / make deb           |    | OK |    |    |
| rpm / deb install             |    | OK |    |    |
| rpm / deb uninstall           |    | OK |    |    |
| autogen from dist tarball     |    | OK |    |    |
| make from dist tarball        |    | OK |    |    |
| make check from dist tarball  |    | OK |    |    |
| make rpm from dist tarball    |    | OK |    |    |
| service wokd start            |    | OK |    |    |
|       **Authentication**      |
| PAM authentication as admin                 |    | OK |    |    |
| PAM authentication as user                  |    | OK |    |    |
| PAM authentication with invalid credentials |    | OK |    |    |
| LDAP authentication as admin                |    | [#207](https://github.com/kimchi-project/wok/issues/207) |    |    |
| LDAP authentication as user                 |    | [#207](https://github.com/kimchi-project/wok/issues/207) |    |    |
| LDAP authentication with invalid credentials |    | OK |    |    |
| Change language/locale at login             |    | OK |    |    |
| Logout                                      |    | OK |    |    |
|       **User Log**      |
| View User Log activity        |    | OK |    |    |
| Filter User Log activity      |    | OK |    |    |
| Do advanced search  |    | OK |    |    |
| Download User Log activity from advanced search |    | [#189](https://github.com/kimchi-project/wok/issues/189) |    |    |
| Download User Log activity from default search |    | [#189](https://github.com/kimchi-project/wok/issues/189) |    |    |
| View help page |    | [#205](https://github.com/kimchi-project/wok/issues/205) |    |    |
|       **Settings**      |
| Disable each plugin |    | OK |    |    |
| Enable each plugin  |    | OK |    |    |
| View help page      |    | [#205](https://github.com/kimchi-project/wok/issues/205) |    |    |
|       **Other features**      |
| View About dialog |    | OK |    |    |
