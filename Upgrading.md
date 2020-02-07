To upgrade valet+ do the following:

1. Run `composer global require weprovide/valet-plus` to update to the latest version.
2. Check the upgrade guidelines of the version you want to upgrade to (see list below). 
3. Run `valet fix`
> :warning: Sometimes you need to restart all terminal windows for the link (new PHP binary) to take effect after fixing.
4. Run `valet install`

> :heavy_exclamation_mark: Please check the issue queue for [existing bugs](https://github.com/weprovide/valet-plus/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Abug+label%3A2.x) if Valet+ is not working correctly after upgrading. Valet+ uses many dependencies and can break as these dependencies develop.

## Upgrade guidelines
- [Upgrade guidelines](https://github.com/weprovide/valet-plus/blob/master/UPGRADE-2.0.md) for `1.0.x` to `2.0.x`