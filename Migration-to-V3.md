Get the latest code from the repository.

```
git pull
```

Run migration script to copy reports from old directory and create a yaml config file.
```
python3 src/migrate.py --legacy_reports_dir ./reports --reports_dir ~/pymnt/reports --config_dir ~/pymnt/cfg mypaymentaddress
```

From now on, BusinessConfig.py and BusinessConfigX.py files are useless. They can be deleted. All configuration is read from yaml configuration file which is created in ~/pymnt/cfg/ directory. All reports are copied to ~/pymnt/cfg and new reports will go there. 

Nothing is special with migrate.py. It is there to ease users life and minimize errors. One may do the migration himself.

Command line interface has changed also. No need to provide paymentaddress. For example, you can run the payment application for cycle 70:
```
python3 src/main.py -D -M 3 -C 70
```

Feel free to report issues. 