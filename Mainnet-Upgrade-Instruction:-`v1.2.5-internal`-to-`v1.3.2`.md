- [Intro](#intro)
- [Phase 1: `v1.2.5-internal` -> `v1.2.7-internal`](#phase-1-v125-internal---v127-internal)
  * [Purpose](#purpose)
  * [Steps](#steps)
  * [Rollback Plan](#rollback-plan)
- [Phase 2: `v1.2.7-internal` -> `v1.3.2`](#phase-2-v127-internal---v132)
  * [Purpose](#purpose-1)
  * [Steps](#steps-1)
  * [Rollback Plan](#rollback-plan-1)
- [Notes for Service Providers](#notes-for-service-providers)
- [Reference](#reference)


# Intro

- The upgrade height: **29,072,983** (To be decided soon).
- The upgrade procedure should be performed on `December 15, 2020 at or around 02:00 AM UTC`. (To be decided soon)
    - Note that there are some API breaking changes which should be followed up by service providers, such as trading companies. All service providers should prepare related changes on their side before the Mainnet upgrade. For details, please see the [Notes for Service Providers](#notes-for-service-providers).
- Target versions
  - `v1.2.7-internal`: https://github.com/medibloc/panacea-core/releases/tag/v1.2.7-internal
  - `v1.3.2`: https://github.com/medibloc/panacea-core/releases/tag/v1.3.2

# Phase 1: `v1.2.5-internal` -> `v1.2.7-internal`

## Purpose

For using the new `--halt-height` flag which was released as `v1.2.7-internal`.

Because `v1.3.2` has the new cosmos module `did`, all nodes should be stopped at the same height, so that the genesis can be exported safely. To do that, the `--halt-height` is needed.

The upgrade `v1.2.5-internal` -> `v1.2.7-internal` can be done without exporting the genesis.

## Steps

0. If you are running validator nodes, please backup `~/.panacead/data/` to AWS S3 from one of nodes
```bash
sudo systemctl stop panacealcd
sudo systemctl stop panacead

cd ~/.panacead

# This example uses our internal AWS S3. Please change this to your environment.
tar czvf - data | aws s3 cp - s3://panacea-snapshot/mainnet-data-2020xxxx-v1.2.5.tar.gz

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

2. Stop `panacealcd` and `panacead` service
```bash
# If they were already terminated at the step 0, don't need to do anything.
sudo systemctl stop panacealcd
sudo systemctl stop panacead
```

3. Prepare the new panacea binaries
```bash
git checkout v1.2.7-internal && make install
sudo cp ~/go/bin/panacea* /usr/local/bin/
panaceacli version --long
panacead version --long
```

4. Start `panacead` with `--halt-height`
Don't use `systemctl` because we need to use the `--halt-height` option and the process shouldn't be restarted automatically.
Note that the halt height should be `29072983`.
```bash
panacead start --home=/home/centos/.panacead --halt-height=29072983
```

5. Start the `panacealcd` service (REST API server).
```bash
sudo systemctl start panacealcd
```

## Rollback Plan

Because `v1.2.7-internal` doesn't change any configs and data format, we can just rollback the binaries.

```bash
sudo cp ~/v1.2.5_bak/panacea* /usr/local/bin/

sudo systemctl start panacead
sudo systemctl start panacealcd
```


# Phase 2: `v1.2.7-internal` -> `v1.3.2`

## Purpose

For DID operations + New `medibloc/cosmos-sdk` v0.37.15

## Steps

0. We don't need to backup data/configs. Let's use the backup made at the Phase 1 to reduce the downtime.

1. Wait until the `panacead` process is stopped at the halt-height.
```bash
watch 'ps -ef | grep panacead'
```

2. Stop the `panacealcd` service (REST API server).
```bash
sudo systemctl stop panacealcd
```

3. Export existing state
Note that the halt height is `29072983`.
```bash
panacead export --for-zero-height --height=29072983 ~/v1.2.7_genesis_export.json
```

4. Prepare the new panacea binaries.
```bash
git checkout v1.3.2 && make install
sudo cp ~/go/bin/panacea* /usr/local/bin/
panaceacli version --long
panacead version --long
```

5. Migrate exported state from the current cosmos v0.35.x to the new v0.36+ version.
Note that the chain ID must be updated to the `panacea-2` to prevent the double-signing.
```bash
panacead migrate v0.36 ~/v1.2.7_genesis_export.json --chain-id=panacea-2 --genesis-time=<genesis-time> > ~/v1.2.7_genesis_export_migrated.json
```

The `<genesis-time>` should be computed relative to the blocktime of `<halt-height>`. It shall be the blocktime of `<halt-height>` + `60 mins` with the sub-seconds truncated.

6. Reset state.
```bash
panacead unsafe-reset-all
```

7. Move the new genesis file to the config directory.
```bash
cp ~/v1.2.7_genesis_export_migrated.json ~/.panacead/config/genesis.json
```

8. Add the new `disallow-validator-creation` option to the `app.toml`.

IMPORTANT: Previously, this option has been hard-coded in the Cosmos SDK forked by MediBloc. From Panacea `v1.3.2`, we have made this option configurable.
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

chain-id = "panacea-2"

# or,

sudo vim /etc/systemd/system/panacealcd.service

ExecStart=/usr/local/bin/panaceacli .... --chain-id panacea-2
```

12. Start the `panacealcd` (REST API server).

```bash
sudo systemctl start panacealcd
```

## Rollback Plan

Because `v1.3.2` will change some configs and data format, we should rollback with the data backed up at the Phase 1.
```bash
cd ~/.panacead
s3 cp s3://panacea-snapshot/mainnet-data-2020xxxx-v1.2.5.tar.gz - | tar -xzv

rm -rf ~/.panaceacli
cp -R ~/v1.2.5_bak/.panaceacli ~

rm -rf ~/.panacead/config
cp -R ~/v1.2.5_bak/.panacead/config ~/.panacead/

sudo cp ~/v1.2.5_bak/panacea* /usr/local/bin/
```


# Notes for Service Providers

## API breaking changes

There are an unusual amount of API breakage between Cosmos SDK `v0.35` and `v0.37.14`.
Because Panacea is based on Cosmos SDK, the service providers should update their source code according to the new Cosmos SDK REST API.

HTTP request formats have not  been changed. Only HTTP response formats have been changed.

In short, there are two big changes:
1. Anyone running signing infrastructure(wallets and exchanges) should be conscious that the type: field on StdTx will have changed from `"type":"auth/StdTx","value":...` to `"type":"cosmos-sdk/StdTx","value":...`.
2. As mentioned in the Cosmos SDK [CHANGELOG](https://github.com/cosmos/cosmos-sdk/blob/master/CHANGELOG.md), many queries are wrapped with `height` fields now.

For details, please see the following sections. If you are using other APIs which are not listed in the following sections, please contact us.

### GET `/node_info`

Before:
```json
{
    "id": "...",
    "listen_addr": "...",
    ...
}
```
After:
```json
{
    "node_info": {
        "id": "...",
        "listen_addr": "...",
        ...
    },
    "application_version": {
        "name": "panacea-core",
        "version": "x.x.x",
        ...
    }
}
```

### GET `/txs/{tx_hash}`

Before:
```json
{
    "height": "1",
    "txHash": "....", 
    "tx": {
        "type": "auth/StdTx",
        ...
    },
    ...
}
```
After:
```json
{
    "height": "1",
    "txHash": "....", 
    "tx": {
        "type": "cosmos-sdk/StdTx",
        ...
    },
    ...
}
```

### GET `/txs?tx_height={height}`

Before:
```json
[
    {
        "height": 1,
        "txHash": "....", 
        ...
    }
]
```
After:
```json
{
    "txs": [
        {
            "height": 1,
            "txHash": "....",
            ...
        }
    ]
}
```

### GET `/auth/accounts/{address}`

Before:
```json
{
    "type": "auth/Account",
    "value": {
        "address": "...",
        "account_number": "10",
        ...
    }
}
```
After:
```json
{
    "height": "12345",
    "result": {
        "type": "cosmos-sdk/Account",
        "value": {
            "address": "...",
            "account_number": "10",
            ...
        }
    }
}
```

# Reference
https://github.com/cosmos/gaia/blob/master/docs/migration/cosmoshub-2.md
