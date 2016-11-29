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

2.3.1 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones

This table is copied from 2.3. Please, make sure that old issues are solved. 

| Item                          | RHEL 7.2 | Fedora 25 | Ubuntu 16.04 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:-----------:|
|         **Build/Install**         |
| autogen                       |  OK  |  OK  | OK | OK | OK |
| make                          |  OK  |  OK  | OK | OK | OK |
| make check                    | [Issue #160](https://github.com/kimchi-project/wok/issues/160) | [Issue #160](https://github.com/kimchi-project/wok/issues/160) | OK | [Issue #166](https://github.com/kimchi-project/wok/issues/166) | [#183](https://github.com/kimchi-project/wok/issues/183) |
| make rpm / make deb           | [Issue #167](https://github.com/kimchi-project/wok/issues/167) |  [Issue #182](https://github.com/kimchi-project/wok/issues/182)  | OK | OK | [Issue #185](https://github.com/kimchi-project/wok/issues/185) |
| rpm / deb install             | OK |  Depends on [Issue #182](https://github.com/kimchi-project/wok/issues/182) | OK | OK | OK |
| rpm / deb uninstall           | OK |  Depends on [Issue #182](https://github.com/kimchi-project/wok/issues/182) | OK | OK | OK |
| autogen from dist tarball     | OK |  OK  | OK | OK | OK |
| make from dist tarball        | OK |  OK  | OK | OK | OK |
| make check from dist tarball  | [Issue #168](https://github.com/kimchi-project/wok/issues/168) |  [Issue #160](https://github.com/kimchi-project/wok/issues/160) | OK | [Issue #166](https://github.com/kimchi-project/wok/issues/166) | [Issue #186](https://github.com/kimchi-project/wok/issues/186) |
| make rpm from dist tarball    | [Issue #167](https://github.com/kimchi-project/wok/issues/167) |  [Issue #184](https://github.com/kimchi-project/wok/issues/184) | OK | OK         | OK |
| service wokd start            | OK   |  Depends on [Issue #184](https://github.com/kimchi-project/wok/issues/184) | OK | OK | OK |
|       **Authentication**      |
| PAM authentication as admin                 | OK | OK | OK | OK | OK |
| PAM authentication as user                  | OK | OK | OK | OK | [Issue #187](https://github.com/kimchi-project/wok/issues/187) |
| PAM authentication with invalid credentials | OK | OK | OK | OK | OK |
| LDAP authentication as admin                | OK | OK | OK | OK | OK |
| LDAP authentication as user                 | OK | OK | OK | OK | [Issue #187](https://github.com/kimchi-project/wok/issues/187) |
| LDAP authentication with invalid credentials | OK | OK | OK | OK | OK |
| Change language/locale at login             | OK | OK [^1]   | OK. [^1] | OK. [^1] | [#164](https://github.com/kimchi-project/wok/issues/164) |
| Logout                                      | OK | OK | OK | OK | OK |
|       **Wok Tab**      |
| View User Log activity        | [Issue #169](https://github.com/kimchi-project/wok/issues/169) | OK | OK | OK | OK |
| Filter User Log activity      | [Issue #144](https://github.com/kimchi-project/wok/issues/144) | [Issue #144](https://github.com/kimchi-project/wok/issues/144#issuecomment-245750061) | [Issue #144](https://github.com/kimchi-project/wok/issues/144#issuecomment-245750061) | OK | OK |
| Do advanced search (all fields) |    |    |   |   |  OK |
| Download User Log activity from advanced search | OK |  |  |  |    |
| Download User Log activity from default search | OK | OK | OK | OK | OK |
| View help page | OK | OK [^2] | OK | OK | OK |
|       **Other features**      |
| View About dialog | OK | OK | OK | OK | OK |


[^1]: Worked but has lot of words not translated.

[^2]: Not available in PT-BR (probably in other languages too), working in English. 