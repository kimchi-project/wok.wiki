2.4.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones

| Item                          | Fedora 25 | Ubuntu 1610 | openSUSE LEAP 42.2 | CentOS 7 |
|------------------------------|:---------:|:-----------:|:------------------:|:--------:|
|      **Build/Install**        |
| autogen                       |    |    |  ok  |    |
| make                          |    |    |  ok  |    |
| make check                    |    |    |  https://github.com/kimchi-project/wok/issues/209 |    |
| make check without sudo       |    |    | https://github.com/kimchi-project/wok/issues/210 |    |
| make rpm / make deb           |    |    |    |    |
| rpm / deb install             |    |    |    |    |
| rpm / deb uninstall           |    |    |    |    |
| autogen from dist tarball     |    |    |    |    |
| make from dist tarball        |    |    |    |    |
| make check from dist tarball  |    |    |    |    |
| make rpm from dist tarball    |    |    |    |    |
| service wokd start            |    |    |    |    |
|       **Authentication**      |
| PAM authentication as admin                 |    |    |    |    |
| PAM authentication as user                  |    |    |    |    |
| PAM authentication with invalid credentials |    |    |    |    |
| LDAP authentication as admin                |    | [#207](https://github.com/kimchi-project/wok/issues/207) |    |    |
| LDAP authentication as user                 |    | [#207](https://github.com/kimchi-project/wok/issues/207) |    |    |
| LDAP authentication with invalid credentials |    |    |    |    |
| Change language/locale at login             |    |    |    |    |
| Logout                                      |    |    |    |    |
|       **User Log**      |
| View User Log activity        |    |    |    |    |
| Filter User Log activity      |    |    |    |    |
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
