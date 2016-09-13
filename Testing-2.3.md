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
| autogen                       |  OK  |  OK  | OK | OK | OK |
| make                          |  OK  |  OK  | OK | OK | OK |
| make check                    | [Issue #160](https://github.com/kimchi-project/wok/issues/160) | [Issue #160](https://github.com/kimchi-project/wok/issues/160) | OK | [Issue #166](https://github.com/kimchi-project/wok/issues/166) | [#163](https://github.com/kimchi-project/wok/issues/163) |
| make rpm / make deb           | [Issue #167](https://github.com/kimchi-project/wok/issues/167) |  OK  | OK | OK | OK |
| rpm / deb install             |      |  OK  | OK | OK | OK |
| rpm / deb uninstall           |      |  OK  | OK | OK | OK |
| autogen from dist tarball     | OK |  OK  | OK | OK | OK |
| make from dist tarball        | OK |  OK  | OK | OK | OK |
| make check from dist tarball  | [Issue #168](https://github.com/kimchi-project/wok/issues/168) |  [Issue #160](https://github.com/kimchi-project/wok/issues/160) | OK | [Issue #166](https://github.com/kimchi-project/wok/issues/166) | OK |
| make rpm from dist tarball    | [Issue #167](https://github.com/kimchi-project/wok/issues/167) |  [Issue #162](https://github.com/kimchi-project/wok/issues/162) | OK | OK         | OK |
| service wokd start            | OK   |  OK | OK | OK | OK |
|       **Authentication**      |
| PAM authentication as admin                 | OK | OK | OK | OK | OK |
| PAM authentication as user                  | OK | OK | OK | OK | OK |
| PAM authentication with invalid credentials | OK | OK | OK | OK | OK |
| LDAP authentication as admin                | OK | OK |    | OK | OK |
| LDAP authentication as user                 | OK | OK |    | OK | OK |
| LDAP authentication with invalid credentials | OK | OK |    | OK | OK |
| Change language/locale at login             | OK | OK [^1]   | OK. [^1] | OK. [^1] | [#164](https://github.com/kimchi-project/wok/issues/164) |
| Logout                                      | OK | OK | OK | OK | OK |
|       **Wok Tab**      |
| View User Log activity        | [Issue #169](https://github.com/kimchi-project/wok/issues/169) | OK | OK | OK | OK |
| Filter User Log activity      | [Issue #144](https://github.com/kimchi-project/wok/issues/144) | [Issue #144](https://github.com/kimchi-project/wok/issues/144#issuecomment-245750061) | [Issue #144](https://github.com/kimchi-project/wok/issues/144#issuecomment-245750061) | OK | OK |
| Do advanced search (all fields) | [Issue #159] (https://github.com/kimchi-project/wok/issues/159) | [Issue #159] (https://github.com/kimchi-project/wok/issues/159) | [Issue #159] (https://github.com/kimchi-project/wok/issues/159) | [Issue #159] (https://github.com/kimchi-project/wok/issues/159) | [#159] (https://github.com/kimchi-project/wok/issues/159) |
| Download User Log activity from advanced search | OK | Depends on [Issue #159] (https://github.com/kimchi-project/wok/issues/159) | Depends on [Issue #159] (https://github.com/kimchi-project/wok/issues/159) | [Issue #159] (https://github.com/kimchi-project/wok/issues/159) |    |
| Download User Log activity from default search | OK | OK | OK | OK | OK |
| View help page | OK | OK [^2] | OK | OK | OK |
|       **Other features**      |
| View About dialog | OK | OK | OK | OK | OK |


[^1]: Worked but has lot of words not translated.

[^2]: Not available in PT-BR (probably in other languages too), working in English. 