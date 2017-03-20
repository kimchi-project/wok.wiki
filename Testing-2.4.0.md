2.4.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones

| Item                          | Fedora 25 | Ubuntu 1610 | openSUSE LEAP 42.2 | CentOS 7 |
|------------------------------|:---------:|:-----------:|:------------------:|:--------:|
|      **Build/Install**        |
| autogen                       | OK | OK |  OK  |  OK  |
| make                          | OK | OK |  OK  |  OK  |
| make check                    | OK | OK | [#209](https://github.com/kimchi-project/wok/issues/209) |  [#209](https://github.com/kimchi-project/wok/issues/209)  |
| make check without sudo       | OK | OK | [#210](https://github.com/kimchi-project/wok/issues/210) |  [#209](https://github.com/kimchi-project/wok/issues/209)  |
| make rpm / make deb           | OK | OK | OK |  OK  |
| rpm / deb install             | OK | OK | OK |  OK  |
| rpm / deb uninstall           | OK | OK | OK |  OK  |
| autogen from dist tarball     | OK | OK | OK |  OK  |
| make from dist tarball        | OK | OK | OK |  OK  |
| make check from dist tarball  | [#211](https://github.com/kimchi-project/wok/issues/211) | OK | OK |  [#204](https://github.com/kimchi-project/wok/issues/204)  |
| make rpm from dist tarball    | OK | OK | OK |  OK  |
| service wokd start            | OK | OK | OK |  OK  |
|       **Authentication**      |
| PAM authentication as admin                 | OK | OK | OK |  OK  |
| PAM authentication as user                  | OK | OK | OK |  [#206](https://github.com/kimchi-project/wok/issues/206)  |
| PAM authentication with invalid credentials | OK | OK | OK |  OK  |
| LDAP authentication as admin                | OK | [#207](https://github.com/kimchi-project/wok/issues/207) |   OK | [#207](https://github.com/kimchi-project/wok/issues/207) |
| LDAP authentication as user                 | OK | [#207](https://github.com/kimchi-project/wok/issues/207) |  OK  | [#207](https://github.com/kimchi-project/wok/issues/207) |
| LDAP authentication with invalid credentials | OK | OK | OK   | OK |
| Change language/locale at login             | [#212](https://github.com/kimchi-project/wok/issues/212) | OK | OK  | OK |
| Logout                                      | OK | OK | OK  | OK |
|       **User Log**      |
| View User Log activity        | OK | OK | OK | OK |
| Filter User Log activity      | OK | OK | OK | OK |
| Do advanced search  | OK | OK | OK | OK |
| Download User Log activity from advanced search | OK | [#189](https://github.com/kimchi-project/wok/issues/189) | #189    | OK |
| Download User Log activity from default search | OK | [#189](https://github.com/kimchi-project/wok/issues/189) | #189   | OK  |
| View help page | [#205](https://github.com/kimchi-project/wok/issues/205) |  | [#205](https://github.com/kimchi-project/wok/issues/205)   |  [#205](https://github.com/kimchi-project/wok/issues/205)  |
|       **Settings**      |
| Disable each plugin |    | OK |  OK  | [#213](https://github.com/kimchi-project/wok/issues/213)   |
| Enable each plugin  |    | OK | OK   |  [#213](https://github.com/kimchi-project/wok/issues/213)  |
| View help page      | [#205](https://github.com/kimchi-project/wok/issues/205) | [#205](https://github.com/kimchi-project/wok/issues/205) |  [#205](https://github.com/kimchi-project/wok/issues/205)  |  [#205](https://github.com/kimchi-project/wok/issues/205)  |
|       **Other features**      |
| View About dialog | OK | OK | OK  |  OK  |