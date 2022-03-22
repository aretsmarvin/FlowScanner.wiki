To use the script, the following command can be used:

```bash
$ sudo python3.10 MainWithObserver.py 
```

This command will run the file observer. It does nothing, until you put a flow file in the 'flow_file_folder' folder, specified in the `.env` file.
When a flow file is provided in the folder, the script generates an list of open IP+ports (TCP/UDP), and then scans those. When the scan is done, the results will be imported into [IVRE rocks](https://ivre.rocks/).