> Please don't forget to upstream any non-Uyuni and non-SUMA specific changes!

## Maintained versions

Uyuni:

- https://build.opensuse.org/package/show/systemsmanagement:Uyuni:Master/cobbler

Release engineers promote changes from `Master` to:

- https://build.opensuse.org/package/show/systemsmanagement:Uyuni:Stable/cobbler

SUMA (requires SUSE VPN access):

- https://build.suse.de/package/show/Devel:Galaxy:Manager:Head/cobbler
- https://build.suse.de/package/show/Devel:Galaxy:Manager:5.0/cobbler (auto-forwarded from Head)
- https://build.suse.de/package/show/Devel:Galaxy:Manager:5.1/cobbler (auto-forwarded from Head)

LTS version:
- https://build.suse.de/package/show/Devel:Galaxy:Manager:4.3/cobbler

## Conventions

Branches:

- [`uyuni/master`](https://github.com/openSUSE/cobbler/tree/uyuni/master)
- [`mlm/head`](https://github.com/openSUSE/cobbler/tree/mlm/head) (for MLM Head)
- [`suma/head`](https://github.com/openSUSE/cobbler/tree/suma/head) (for SUMA 5.0 and MLM 5.1)
- [`suma/4.3`](https://github.com/openSUSE/cobbler/tree/suma/4.3) (LTS - only reactive support)

Open Build Service instances:

- OBS: <https://build.opensuse.org/>
  - `systemsmanagement:Uyuni:Master/cobbler` (Note: `systemsmanagement:Uyuni:Stable/cobbler` is for releng only, no need to submit SRs there)
- IBS: <https://build.suse.de/>
  - `Devel:Galaxy:Manager:4.3/cobbler` (see the note below about LTS and 4.3 submissions)
  - `Devel:Galaxy:Manager:Head/cobbler`

`D:G:M:Head/cobbler` then automatically forwards submissions to:
- `Devel:Galaxy:Manager:5.0/cobbler`
- `Devel:Galaxy:Manager:5.1/cobbler`


#### SUSE Manager 4.3 LTS
NOTE: Since SUSE Manager 4.3 enters LTS period in June 2025, we only introduce fixes for L3 cases reported for SUSE Manager 4.3. We do not backport new features nor bug fixes affecting different product versions.

If you need to modify cobbler 2.6.6 version (for RES7/SLE12, part of traditional stack maintenance in 4.3) also update `Devel:Galaxy:Manager:4.3:SLE12-SUSE-Manager-Tools/cobbler`.

## Workflow

> The changelog of the RPM package shall remain in the OBS and should be maintained there.

1. `git clone git@github.com:openSUSE/cobbler.git`
2. `cd cobbler`
3. `git checkout <version>`
4. `git checkout --track origin/backport/<name>`
5. Backport patch onto one of the branch names listed in [Conventions](#Conventions)
6. `git push`
7. Open PR on GitHub
8. Merge once the CI is green.
9. Switch on your local machine to your OBS/IBS environment
10. `osc bco <project>/cobbler`
11. `cd <osc working directory>`
12. `osc service disabledrun` to update the package
13. `osc vc cobbler.changes` to write a changelog entry
14. `osc ci`
15. `osc sr`
16. Clean up your environment as needed.

## Embargoed Security Workflow

Since the packages are not allowed to be pushed even to the IBS, the workflow only differs in a way that everything has to be ready on the day of the embargo lift. All other steps can follow the same procedure.
