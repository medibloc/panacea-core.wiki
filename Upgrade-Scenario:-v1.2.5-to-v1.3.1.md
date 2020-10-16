# Phase 1: v1.2.5 -> v1.2.6

## Purpose

For using the new `--halt-height` flag which was released as v1.2.6.

Because v1.3.1 has the new cosmos module `did`, all nodes should be stopped at the same height, so that the genesis can be exported safely. To do that, the `--halt-height` is needed.

The upgrade v1.2.5 -> v1.2.6 can be done without exporting the genesis.

## Steps

0. Backup `~/.panacead/data/` to AWS S3 from one of nodes
```bash
cd ~/.panacead
vi snapshot.sh   # modify the backup file name
nohup ./snapshot.sh &>snapshot.log &
```

1. Backup the old panacea binaries
```bash
mkdir ~/v1.2.5_bak
cp /usr/local/bin/panacea* ~/v1.2.5_bak/
```

2. Get the latest height from one of nodes
```bash
panaceacli status | jq .sync_info.latest_block_height
```

3. Stop `panacead` and `panacealcd` service
```bash
sudo systemctl stop panacead
sudo systemctl stop panacealcd
```

4. Prepare the new panacea binaries
```bash
git checkout v1.2.6 && make install
sudo cp $GOPATH/bin/panacea* /usr/local/bin/
panaceacli version --long
panacead version --long
```

5. Start `panacead` with `--halt-height`
Don't use `systemctl` because we need `--halt-height`.
Let's say the halt-height is `latest+600`. 
```bash
panacead start --home=/home/centos/.panacead --halt-height=<halt-height>
```

6. Start the `panacealcd` service
```bash
sudo systemctl start panacealcd
```

## Rollback Plan

```bash
sudo cp ~/
```

# Phase 2: v1.2.6 -> v1.3.1

## Purpose

For DID operations + New `medibloc/cosmos-sdk` v0.37.15

## Steps

1. Backup everything except `~/.panacead/data/`
```bash
mkdir ~/v1.2.6_bak

cp /usr/local/bin/panacea* ~/v1.2.6_bak/

cp -R ~/.panaceacli ~/v1.2.6_bak/

mkdir -p ~/v1.2.6_bak/.panacead/
cp -R ~/.panacead/config 
```

2. Wait until all `panacead`s are stopped at the halt-height.
```bash
watch 'ps -ef | grep panacead'
```

3. Stop the `panacealcd` service
```bash
sudo systemctl stop panacealcd
```

4. Export existing state
```bash
panacead export --for-zero-height --height=<halt-height> > ~/v1.2.6_genesis_export.json
```

5. Prepare the new panacea binaries.
```bash
git checkout v1.3.1 && make install
sudo cp $GOPATH/bin/panacea* /usr/local/bin/
panaceacli version --long
panacead version --long
```

6. Reset state
```bash
panacead unsafe-reset-all
```

7. Move the new genesis file to the config directory
```bash
cp ~/v1.2.6_genesis_export.json ~/.panacead/config/genesis.json
```

8. Start the `panacead`
Here, let's use the `systemctl` again, because we don't need the `--halt-height` anymore.
```bash
sudo systemctl start panacead
```

9. Start the `panacealcd` only at the Duplex and Sentry
```bash
sudo systemctl start panacealcd
```