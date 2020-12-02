- [Intro](#intro)
- [Phase 1: v1.2.5-internal -> v1.2.6-internal](#phase-1-v125-internal---v126-internal)
  * [Purpose](#purpose)
  * [Steps](#steps)
  * [Rollback Plan](#rollback-plan)
- [Phase 2: v1.2.6-internal -> v1.3.1](#phase-2-v126-internal---v131)
  * [Purpose](#purpose-1)
  * [Steps](#steps-1)
  * [Rollback Plan](#rollback-plan-1)
- [Reference](#reference)

# Intro

- v1.2.6-internal: https://github.com/medibloc/panacea-core/releases/tag/v1.2.6-internal
- v1.3.1: to be released (https://github.com/medibloc/panacea-core/commit/dfbaa62a90b931b8001a6fee2ae8ee2d7b1241d0) 

# Phase 1: v1.2.5-internal -> v1.2.6-internal

## Purpose

For using the new `--halt-height` flag which was released as v1.2.6-internal.

Because v1.3.1 has the new cosmos module `did`, all nodes should be stopped at the same height, so that the genesis can be exported safely. To do that, the `--halt-height` is needed.

The upgrade v1.2.5-internal -> v1.2.6-internal can be done without exporting the genesis.

## Steps

0. Backup `~/.panacead/data/` to AWS S3 from one of nodes
```bash
sudo systemctl stop panacealcd
sudo systemctl stop panacead

cd ~/.panacead

# This example uses our internal AWS S3. Please change this to your environment.
tar czvf - data | aws s3 cp - s3://panacea-snapshot/testnet-data-20201019-v1.2.5.tar.gz

sudo systemctl start panacead
sudo systemctl start panacealcd
```

1. Backup the old panacea binaries
```bash
mkdir ~/v1.2.5_bak
cp /usr/local/bin/panacea* ~/v1.2.5_bak/

cp -R ~/.panaceacli ~/v1.2.5_bak/

mkdir -p ~/v1.2.5_bak/.panacead/
cp -R ~/.panacead/config ~/v1.2.5_bak/.panacead/
```

2. Get the latest height from one of nodes
```bash
panaceacli status | jq .sync_info.latest_block_height
```

3. Stop `panacealcd` and `panacead` service
```bash
# If they were already terminated at the step 0, don't need to do anything.
sudo systemctl stop panacealcd
sudo systemctl stop panacead
```

4. Prepare the new panacea binaries
```bash
git checkout v1.2.6-internal && make install
sudo cp ~/go/bin/panacea* /usr/local/bin/
panaceacli version --long
panacead version --long
```

5. Start `panacead` with `--halt-height`
Don't use `systemctl` because we need `--halt-height`.
Let's say the halt-height is `latest+500`. 
```bash
panacead start --home=/home/centos/.panacead --halt-height=<halt-height>
```

6. Start the `panacealcd` service
```bash
sudo systemctl start panacealcd
```

## Rollback Plan

Because v1.2.6-internal doesn't change any configs and data format, we can just rollback the binaries.

```bash
sudo cp ~/v1.2.5_bak/panacea* /usr/local/bin/

sudo systemctl start panacead
sudo systemctl start panacealcd
```

# Phase 2: v1.2.6-internal -> v1.3.1

## Purpose

For DID operations + New `medibloc/cosmos-sdk` v0.37.15

## Steps

0. We don't need to backup data/configs. Let's use the backup made at the Phase 1 to reduce the downtime.

1. Wait until all `panacead`s are stopped at the halt-height.
```bash
watch 'ps -ef | grep panacead'
```

2. Stop the `panacealcd` service
```bash
sudo systemctl stop panacealcd
```

3. Export existing state
```bash
panacead export --for-zero-height --height=<halt-height> > ~/v1.2.6_genesis_export.json
```

4. Prepare the new panacea binaries.
```bash
git checkout v1.3.1 && make install
sudo cp ~/go/bin/panacea* /usr/local/bin/
panaceacli version --long
panacead version --long
```

5. Migrate exported state from the current cosmos v0.35.x to the new v0.36+ version.
Note that the chain ID must be updated to the `hygieia-2` to prevent the double-signing.
```bash
panacead migrate v0.36 ~/v1.2.6_genesis_export.json --chain-id=hygieia-2 --genesis-time=<genesis-time> > ~/v1.2.6_genesis_export_migrated.json
```

The `<genesis-time>` should be computed relative to the blocktime of `<halt-height>`. It shall be the blocktime of `<halt-height>` + `60 mins` with the sub-seconds truncated.

6. Reset state
```bash
panacead unsafe-reset-all
```

7. Move the new genesis file to the config directory
```bash
cp ~/v1.2.6_genesis_export_migrated.json ~/.panacead/config/genesis.json
```

8. Add the new `disallow-validator-creation` option to the `app.toml`.

IMPORTANT: From v1.3.1, we don't use the `medibloc/cosmos-sdk@vX.X.X-internal`. The `medibloc/cosmos-sdk` will be released without the `-internal` suffix because the `disallow-validator-creation` option has been introduced.
```bash
vi ~/.panacead/config/app.toml

# DisallowValidatorCreation is a flag for disallowing the validator creation.
disallow-validator-creation = true
```

9. Modify the `db_backend` from `leveldb` to `goleveldb`.
```bash
vi ~/.panacead/config/config.toml

# Database backend: goleveldb | memdb | cleveldb
db_backend = "goleveldb"
```

10. Start the `panacead`
Here, let's use the `systemctl` again, because we don't need the `--halt-height` anymore.
```bash
sudo systemctl start panacead
```

11. Modify the chain-id for `panacealcd`.
```bash
vi ~/.panaceacli/config/config.toml

chain-id = "hygieia-2"

# or,

sudo vim /etc/systemd/system/panacealcd.service

ExecStart=/usr/local/bin/panaceacli .... --chain-id hygieia-2
```

12. Start the `panacealcd` only at the Duplex and Sentry

```bash
sudo systemctl start panacealcd
```

## Rollback Plan

Because v1.3.1 will change some configs and data format, we should rollback with the data backed up at the Phase 1.
```bash
cd ~/.panacead
s3 cp s3://panacea-snapshot/testnet-data-20201019-v1.2.5.tar.gz - | tar -xzv

rm -rf ~/.panaceacli
cp -R ~/v1.2.5_bak/.panaceacli ~

rm -rf ~/.panacead/config
cp -R ~/v1.2.5_bak/.panacead/config ~/.panacead/

sudo cp ~/v1.2.5_bak/panacea* /usr/local/bin/
```

# Reference
https://github.com/cosmos/gaia/blob/master/docs/migration/cosmoshub-2.md