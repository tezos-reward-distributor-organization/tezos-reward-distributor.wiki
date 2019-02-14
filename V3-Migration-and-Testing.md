V3 of the application is ready under v3stage branch. Before merging it to master branch i will run more tests to ensure quality.

For those who are interested in testing may follow commands to get the branch. I would suggest cloning to a new directory.

```
git clone https://github.com/habanoz/tezos-reward-distributor tezos-reward-distributor-v3
cd tezos-reward-distributor-v3
git checkout v3stage
```

Once new repository is ready copy old business files to new repo.
```
cp ../tezos-reward-distributor/src/BusinessConfiguration.py ./src/
cp ../tezos-reward-distributor/src/BusinessConfigurationX.py ./src/
```
Run migration script to copy reports from old directory and create a yaml config file.
```
python3 src/migrate.py ---legacy_reports_dir ../tezos-reward-distributor/reports --reports_dir ~/pymnt/reports --config_dir ~/pymnt/cfg mypaymentaddress
```

From now on, BusinessConfig.py and BusinessConfigX.py files are useless. They can be deleted. All configuration is read from yaml configuration file which is created in ~/pymnt/cfg/ directory. All reports are copied to ~/pymnt/cfg and new reports will go there. 

Command line interface has changed also. No need to provide paymentaddress. Run the payment application for cycle 70:
```
python3 src/main.py -D -M 3 -C 70
```


Nothing is special with migrate.py. It is there to ease users life and minimize errors. One may do the migration himself.

Feel free to report issues. 