# Changelog

## [v3.8] - 2026-12-22
## Fix 
- Breaking CHANGE for scalelite 1.9.0.1 compatibility, new state_change to servers rake api on scalelite

## [v3.7] - 2026-01-09
## Add
- Certificate validity date check
- Default log email handlers
- Panic call to scalelite before terminate a server
## Fix
- Incoherent behaviour with inexistent servers put in maintenance

## [v3.6] - 2025-03-20
## Add
- BBB version retrieved in BBB polling.
- Scalelite tag retrieved in Scalelite polling.
- Compatibility with Scalelite 1.6.3. Loses compatibility with Scalelite 1.5.X.

## [v3.5] - 2025-02
### Remove
- Config parameter deprecated: 'clone_enable_routed_ip'

## [v3.4] - 2023-10-31
## Add
- Automatic recycling of bare metal servers

## [v3.3] - 2023-09-26
## Add
- Automatic recycling of servers whose uptime is above limit

## [v3.2] - 2021-12-13
## Add
- Check transfered recording sizes

## [v1.0.1] - 2020-08-21
### Add
- This changelog file
- SCW library as a Class
