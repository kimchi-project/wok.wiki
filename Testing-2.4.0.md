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

2.4.0 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones

This table is copied from 2.3.1 Please, make sure that old issues are solved. 

| Item                          | RHEL 7.2 | Fedora 25 | Ubuntu 16.10 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:-----------:|
|         **Build/Install**         |
| autogen                       |  OK  |  OK  | OK | OK | OK |
| make                          |  OK  |  OK  | OK | OK | OK |
| make check                    | [Issue #160](https://github.com/kimchi-project/wok/issues/160) | [Issue #160](https://github.com/kimchi-project/wok/issues/160) | OK | OK | OK |
| make check without sudo       |   |   | OK |   |   |
| make rpm / make deb           | [Issue #167](https://github.com/kimchi-project/wok/issues/167) |  OK | OK | OK | OK |
| rpm / deb install             | OK |  OK | OK | OK | OK |
| rpm / deb uninstall           | OK |  OK | OK | OK | OK |
| autogen from dist tarball     | OK |  OK  | OK | OK | OK |
| make from dist tarball        | OK |  OK  | OK | OK | OK |
| make check from dist tarball  | [Issue #168](https://github.com/kimchi-project/wok/issues/168) |  [Issue #160](https://github.com/kimchi-project/wok/issues/160) | OK | OK | [Issue #204](https://github.com/kimchi-project/wok/issues/204) |
| make rpm from dist tarball    | [Issue #167](https://github.com/kimchi-project/wok/issues/167) | OK | OK | OK         | OK |
| service wokd start            | OK   | OK | OK | OK | OK |
|       **Authentication**      |
| PAM authentication as admin                 | OK | OK | OK | OK | OK |
| PAM authentication as user                  | OK | [Issue #187](https://github.com/kimchi-project/wok/issues/187) | OK | OK | [Issue #206](https://github.com/kimchi-project/wok/issues/206) |
| PAM authentication with invalid credentials | OK | OK | OK | OK | OK |
| LDAP authentication as admin                | OK | OK | [#207](https://github.com/kimchi-project/wok/issues/207) | OK | [Issue #207](https://github.com/kimchi-project/wok/issues/207) |
| LDAP authentication as user                 | OK | [Issue #187](https://github.com/kimchi-project/wok/issues/187) | [#207](https://github.com/kimchi-project/wok/issues/207) | OK | [Issue #207](https://github.com/kimchi-project/wok/issues/207) |
| LDAP authentication with invalid credentials | OK | OK | OK | OK | OK |
| Change language/locale at login             | OK | OK [^1] | OK. [^1] | OK. [^1] | OK |
| Logout                                      | OK | OK | OK | OK | OK |
|       **User Log**      |
| View User Log activity        | [Issue #169](https://github.com/kimchi-project/wok/issues/169) | OK | OK | OK | OK |
| Filter User Log activity      | [Issue #144](https://github.com/kimchi-project/wok/issues/144) | [Issue #144](https://github.com/kimchi-project/wok/issues/144#issuecomment-245750061) | OK | OK | OK |
| Do advanced search (all fields) |    | OK | OK | OK  |  OK |
| Download User Log activity from advanced search | OK | OK | [#189](https://github.com/kimchi-project/wok/issues/189) | OK | OK |
| Download User Log activity from default search | OK | OK | [#189](https://github.com/kimchi-project/wok/issues/189) | OK | OK |
| View help page | OK | OK [^2] | [#205](https://github.com/kimchi-project/wok/issues/205) | OK | OK |
|       **Settings**      |
| Disable each plugin |   |   | OK |   |   |
| Enable each plugin  |   |   | OK |   |   |
| View help page      |   |   | [#205](https://github.com/kimchi-project/wok/issues/205) |   |[#205](https://github.com/kimchi-project/wok/issues/205)|
|       **Other features**      |
| View About dialog | OK | OK | OK | OK | OK |


[^1]: Worked but has lot of words not translated.

[^2]: Not available in PT-BR (probably in other languages too), working in English. 