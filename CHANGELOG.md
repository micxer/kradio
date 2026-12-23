# CHANGELOG

<!-- version list -->

## v1.3.0 (2026-12-23)

### Chores

- **deps**: Bump certifi from 2026.6.17 to 2026.10.19
  ([#58](https://github.com/micxer/kradio/pull/58),
  [`413c7af`](https://github.com/micxer/kradio/commit/413c7af47821a76a2bf48e372a9bfe44f53f3b23))

- **deps**: Bump gitpython from 3.1.59 to 3.1.62 ([#53](https://github.com/micxer/kradio/pull/53),
  [`698bf1c`](https://github.com/micxer/kradio/commit/698bf1cb7be8c170690082512f5caeed15e0e5cd))

- **deps**: Bump gitpython from 3.1.62 to 3.2.1 ([#57](https://github.com/micxer/kradio/pull/57),
  [`15c8dab`](https://github.com/micxer/kradio/commit/15c8dab0a59c7c71e52c180509f5710005d5f435))

- **deps**: Bump urllib3 from 2.7.0 to 2.8.0 ([#54](https://github.com/micxer/kradio/pull/54),
  [`612004f`](https://github.com/micxer/kradio/commit/612004ff1f11d8dfaf7e2b41201fcebd3c8a7bd9))

- **deps**: Update actions/attest-build-provenance action to v4.2.2
  ([#51](https://github.com/micxer/kradio/pull/51),
  [`5031093`](https://github.com/micxer/kradio/commit/50310930dbe441429802e94c4898ac0677b0d78d))

- **deps**: Update actions/create-github-app-token action to v3.3.0
  ([#55](https://github.com/micxer/kradio/pull/55),
  [`2a7b686`](https://github.com/micxer/kradio/commit/2a7b68611ddef5628f0effb192ef113973c97fa7))

- **deps**: Update actions/create-github-app-token action to v3.4.0
  ([#61](https://github.com/micxer/kradio/pull/61),
  [`e8df281`](https://github.com/micxer/kradio/commit/e8df2812bf76010760b0584e587271a88ed5f7a9))

- **deps**: Update actions/create-github-app-token action to v3.5.0
  ([#64](https://github.com/micxer/kradio/pull/64),
  [`4c22695`](https://github.com/micxer/kradio/commit/4c2269520d8478be3e985ad03d9041150c03f055))

- **deps**: Update astral-sh/setup-uv action to v10
  ([#52](https://github.com/micxer/kradio/pull/52),
  [`53f90a4`](https://github.com/micxer/kradio/commit/53f90a4c891c5daff07c46839e96e75c73764c3a))

- **deps**: Update astral-sh/setup-uv action to v10.3.3
  ([#56](https://github.com/micxer/kradio/pull/56),
  [`72442da`](https://github.com/micxer/kradio/commit/72442da283f9a45c0f73b83fc5e50a2a473da135))

- **deps**: Update astral-sh/setup-uv action to v10.4.0
  ([#62](https://github.com/micxer/kradio/pull/62),
  [`299c8be`](https://github.com/micxer/kradio/commit/299c8be134f521a4a4a6e906e422f67029457bd9))

- **deps**: Update astral-sh/setup-uv action to v10.4.2
  ([#63](https://github.com/micxer/kradio/pull/63),
  [`2c61ebb`](https://github.com/micxer/kradio/commit/2c61ebb83d2bdb78c2d39f95c8091b6f5b057c2d))

- **deps**: Update dependency pylint to v4.0.9 [security]
  ([#60](https://github.com/micxer/kradio/pull/60),
  [`a752455`](https://github.com/micxer/kradio/commit/a75245526ba665f70ba46c3190c39452b24a58a5))

### Features

- Pause scrolling end of line ([#65](https://github.com/micxer/kradio/pull/65),
  [`4ba5cb8`](https://github.com/micxer/kradio/commit/4ba5cb8e146a326303c38cc3ad831b9972170efa))


## v1.2.2 (2026-09-22)

### Bug Fixes

- Restore startup gain and full volume range
  ([`edd3e30`](https://github.com/micxer/kradio/commit/edd3e30ea9f55ae3b0906d28a5aba4e473900b48))


## v1.2.1 (2026-09-22)

### Bug Fixes

- Use software mixer for stable MPD volume
  ([`2d26bec`](https://github.com/micxer/kradio/commit/2d26becc2c75f8b40233405de95ce3708d95009b))

### Chores

- **deps**: Bump gitpython from 3.1.54 to 3.1.59
  ([`31341b0`](https://github.com/micxer/kradio/commit/31341b005b97edb7f03ea3988601a3c9ab36e960))


## v1.2.0 (2026-08-02)

### Bug Fixes

- Correct password@host argument order for mpc subprocess calls
  ([`8f818f6`](https://github.com/micxer/kradio/commit/8f818f64893af5d62fa3be5df7bbaa9a8981a834))

### Features

- Bind MPD to all interfaces for remote control access
  ([`797493e`](https://github.com/micxer/kradio/commit/797493e10282bd95721264a69927ce397488c5e4))


## v1.1.5 (2026-08-02)

### Bug Fixes

- Set ALSA master volume before playing startup sound
  ([`d18a354`](https://github.com/micxer/kradio/commit/d18a35496ec5ff89d8c8a5d00c8b0511c773eb00))


## v1.1.4 (2026-08-02)

### Bug Fixes

- Build_line3 returns stream title correctly
  ([`a13b33c`](https://github.com/micxer/kradio/commit/a13b33cd58494b404f9781b04accc9d6fcb4ebbd))

### Documentation

- Install deb from /tmp to avoid apt permission denied
  ([`ab6dd03`](https://github.com/micxer/kradio/commit/ab6dd03eff1b23d4f8f2a80dc7b1384ea8578973))

### Testing

- Update TestBuildLine3 for subprocess.run and new return logic
  ([`00b062c`](https://github.com/micxer/kradio/commit/00b062c0970257632afc878f8204c80736379a50))


## v1.1.3 (2026-08-02)

### Bug Fixes

- Connect mpc to localhost instead of hostname
  ([`d5e52c9`](https://github.com/micxer/kradio/commit/d5e52c940bc1e30fcdf95a833db733de8e9a52a6))

- Wait for MPD before startup and restart MPD after config update
  ([`dd0b9ba`](https://github.com/micxer/kradio/commit/dd0b9bac8fa73a7567a56de36e23d7d2d986587f))

### Chores

- **deps**: Bump gitpython from 3.1.52 to 3.1.54
  ([`17547a7`](https://github.com/micxer/kradio/commit/17547a707cad44f3a99fbb3a2c6cda6204d7aa4c))


## v1.1.2 (2026-08-02)

### Bug Fixes

- Declare mode as global in main() to avoid UnboundLocalError
  ([`6861803`](https://github.com/micxer/kradio/commit/6861803102e09d59f824b24005328a397ab91c4b))


## v1.1.1 (2026-08-02)

### Bug Fixes

- Resolve conf/ and music/ paths relative to KRADIO_HOME
  ([`77946cd`](https://github.com/micxer/kradio/commit/77946cd3d32b982dea919271d133f558c965c5fa))

- Update mpd paths and add service ordering dependency
  ([`0731484`](https://github.com/micxer/kradio/commit/073148466c59271923be90d462b9ca42af31355d))


## v1.1.0 (2026-08-02)

### Features

- **packaging**: Add kradio-configure-boot script for automated boot config
  ([`2d349df`](https://github.com/micxer/kradio/commit/2d349df2d7e86a150250b6b2965109c3b8c64e9e))


## v1.0.4 (2026-08-02)

### Bug Fixes

- **packaging**: Load i2c-dev module in postinst and clarify boot config steps
  ([`106931b`](https://github.com/micxer/kradio/commit/106931ba39b06fc316a97795a75b74cb64010a30))


## v1.0.3 (2026-08-02)

### Bug Fixes

- Require Python 3.13+ matching Raspbian Trixie default
  ([`6a00f0c`](https://github.com/micxer/kradio/commit/6a00f0ca02fba4ee6d0c762f7ea2e9125df76191))


## v1.0.2 (2026-07-24)

### Bug Fixes

- **packaging**: Move build deps to deb depends to prevent dpkg lock deadlock in postinst
  ([`a8f8037`](https://github.com/micxer/kradio/commit/a8f803755540502a8289a56d21c6c308ca5d4d73))


## v1.0.1 (2026-07-24)

### Bug Fixes

- **packaging**: Resolve python3-venv at install time instead of as deb dependency
  ([`47e6b3d`](https://github.com/micxer/kradio/commit/47e6b3dba94fb172aa7fba42818adbada38ddb57))


## v1.0.0 (2026-07-23)

### Bug Fixes

- Add explicit permissions to code_quality workflow
  ([`595ea93`](https://github.com/micxer/kradio/commit/595ea9303f246bb303a0765c5d9c45639eeabf14))

- Add gpiod as explicit pip dependency
  ([`64ae479`](https://github.com/micxer/kradio/commit/64ae47979115eeddd644819ad3e17cf359743d0b))

- Add i2c group to SupplementaryGroups in system unit
  ([`b36e7e0`](https://github.com/micxer/kradio/commit/b36e7e03fea0cdd069c14a31369dd590822f8635))

- Add type annotation for _last_event_time to satisfy mypy
  ([`01321d8`](https://github.com/micxer/kradio/commit/01321d878194a201ebf12a028aeab113d08d3bad))

- Backup mpd.conf before overwrite and document boot config manual step
  ([`cf2f3d6`](https://github.com/micxer/kradio/commit/cf2f3d6cc22eacb53a980267648572e273f3778b))

- Correct umlaut mapping for Python 3 Unicode strings
  ([`f7c3a06`](https://github.com/micxer/kradio/commit/f7c3a0635e7ac3cc9bd1a98e927a2d7760686c7d))

- Decouple scroll speed from loop cadence
  ([`ef85a72`](https://github.com/micxer/kradio/commit/ef85a7289925ac403ee0ec36bb3a1a473501157e))

- Disable WLAN adapter shutdown to improve performance
  ([`bfa7339`](https://github.com/micxer/kradio/commit/bfa733993ea9b64c048820f0dd88d8c55271592f))

- Guard get_stations() against malformed #EXTINF lines; tighten tests
  ([`353ba6a`](https://github.com/micxer/kradio/commit/353ba6a90eb5ed671c80b023afcc4b21f32c6e29))

- Install gpiod system packages for RPi.GPIO2
  ([`6a24130`](https://github.com/micxer/kradio/commit/6a241306b89e0d0f754461269588e0715b3c4937))

- Install zizmor on CI runner before running audit
  ([`1d07382`](https://github.com/micxer/kradio/commit/1d073826f15b8237a0657fe6b4f509e41df633c8))

- Make gpiod Linux-only dep, suppress mypy import errors on macOS
  ([`67e7cd8`](https://github.com/micxer/kradio/commit/67e7cd8151b3f09ca8a6a9f81bdb4e45dbf18d9f))

- Migrate playlist to EXTM3U format for MPD compatibility
  ([`33bddaa`](https://github.com/micxer/kradio/commit/33bddaa83b6445e9f5be2f093a7bf488ab4870d9))

- Pin gpiod to v1.x for rpi-gpio2 compatibility
  ([`7cf9fe9`](https://github.com/micxer/kradio/commit/7cf9fe9a9fb4e459d7a0f9e25c36c47b1535321b))

- Pin Python to 3.11 in renovate, target system constraint
  ([`f9b4624`](https://github.com/micxer/kradio/commit/f9b462408b980e959dbba221d3e3dc0e09007007))

- Quicker shutdown
  ([`b7cdc60`](https://github.com/micxer/kradio/commit/b7cdc60d389ef534df14299aa8bb7e2582a4fa8d))

- Remove dash overwrite before standby backlight off
  ([`9297c7e`](https://github.com/micxer/kradio/commit/9297c7e1939d6cc2a4de42d7826e877d48fa23b5))

- Remove kernel debounce delay, use software debounce instead
  ([`454ae43`](https://github.com/micxer/kradio/commit/454ae431130f46dcfdc8f239812627df4517089d))

- Replace rpi-gpio2 with direct gpiod v2 API
  ([`f4b7761`](https://github.com/micxer/kradio/commit/f4b77617c0d366b617f2de2e42a42b166ddb1c5e))

- Replace x.com URLs with stream.example.com in test fixtures
  ([`35a0fe0`](https://github.com/micxer/kradio/commit/35a0fe020e443beff32d6423284406f65237bfde))

- Resolve wheel glob before passing to fpm
  ([`fd9733e`](https://github.com/micxer/kradio/commit/fd9733e0f4de8c9e951657c030228e1cf775ae5f))

- Scope app token to contents write and suppress artipacked false positive
  ([`6d103d2`](https://github.com/micxer/kradio/commit/6d103d2e6e303ba7cc7fa100b95623a6d6b206a9))

- Shorten startup, show version for longer time
  ([`1b91249`](https://github.com/micxer/kradio/commit/1b912491f95f9e19cd9a655557b701664cb62e6d))

- Standby display and timeout
  ([`70c8c02`](https://github.com/micxer/kradio/commit/70c8c0229f2f777aca76cfcb1b1894a9c11c50bc))

- Use GitHub App token for semantic-release push
  ([`7292ec2`](https://github.com/micxer/kradio/commit/7292ec26c5159b5f60ca19cb2a2bb7ae7d261e90))

- Use monotonic() baseline for scroll timer instead of 0.0
  ([`675554e`](https://github.com/micxer/kradio/commit/675554ea17f684f5a0589752ae20f1f43b9daa24))

- Use sudo for gem install fpm on ubuntu-latest runner
  ([`4c11204`](https://github.com/micxer/kradio/commit/4c11204710278fc08934668ef4024fcb79654bdb))

- Use venv Python in systemd service
  ([`8226fbf`](https://github.com/micxer/kradio/commit/8226fbf728ef8df41c2b135d67f68e886ef233e0))

### Chores

- **deps**: Bump gitpython from 3.1.51 to 3.1.52
  ([`f34f819`](https://github.com/micxer/kradio/commit/f34f8194f282d4f944956621095cb680c964e90d))

- **deps**: Update dependency smbus2 to ~=0.6.1
  ([`e86fd33`](https://github.com/micxer/kradio/commit/e86fd33b7244d78e97e5aa6d342e3024451c7900))

### Documentation

- Add build provenance verification instructions to README
  ([`8ee1d97`](https://github.com/micxer/kradio/commit/8ee1d975d61039c9ce7c67d1e127af69b93ceb31))

### Features

- Add semantic-release workflow and dynamic version from package metadata
  ([`556b6b6`](https://github.com/micxer/kradio/commit/556b6b6d018bd67a7aeba3c227974744b2d93cda))

- Add SLSA build provenance attestation for release artifacts
  ([`fef305f`](https://github.com/micxer/kradio/commit/fef305fe4f5f10f910197a02065267d2fcd4abd0))

- Build and ship .deb package via fpm
  ([`b4188b5`](https://github.com/micxer/kradio/commit/b4188b5dc8a022699784b6a981076d7a4e1a8b2d))

- Move scrolling into DisplayManager
  ([`912ba08`](https://github.com/micxer/kradio/commit/912ba08caa00c4b3fd577914f31b3ac5a8516120))

- Pause at scroll start position for 3x interval
  ([`aacd466`](https://github.com/micxer/kradio/commit/aacd466335111c434c3745acd1c7c3a869b48c8b))

- Restructure as installable package with full test coverage
  ([`400f482`](https://github.com/micxer/kradio/commit/400f482d7dddc8650b36aff7b25d00ca634771ba))

- Show post-install notice for manual /boot/config.txt step
  ([`a3256e5`](https://github.com/micxer/kradio/commit/a3256e5f0a7dce168de5c19e542b5a9d726a91bb))

### Refactoring

- Add DisplayManager with background thread, rename to English
  ([`7096558`](https://github.com/micxer/kradio/commit/7096558d0e2c0c0d495f0da7dbb18d7641d639cf))

- Remove display.py, move scroll tests to DisplayManager
  ([`c3bcc9b`](https://github.com/micxer/kradio/commit/c3bcc9b85ddedb9a418b2b076af999fb0b6080f7))

- Replace magic mode numbers with named constants
  ([`b68a12c`](https://github.com/micxer/kradio/commit/b68a12c3c5895293d55658d1eeea10831662632d))

- Replace sys_config/ tree with flat packaging/ directory
  ([`745bf19`](https://github.com/micxer/kradio/commit/745bf19e0c186a58b75f4e64901a57e8ae717623))


## v0.1.0 (2024-07-28)

- Initial Release
