Over the years, the USAspending development team has created many tools to help us manage the project and support ETL processes.  Most of these are implemented as Django Management Commands that are executed using the Django `manage.py` entry point.

To get a list of all available management commands that can be run, execute the following shell command [after setting up your local dev environment](https://github.com/fedspendingtransparency/usaspending-api#creating-a-development-environment):

```bash
./manage.py --help
```

To get more details about any one management command, run:
```bash
./manage.py <command_name> --help
```

_**Commands with further wiki documentation:**_ 

- [`load_multiple_submissions`](/fedspendingtransparency/usaspending-api/wiki/load_multiple_submissions)
    - [`load_submission`](/fedspendingtransparency/usaspending-api/wiki/load_submission)
- [`rm_submission`](/fedspendingtransparency/usaspending-api/wiki/rm_submission)
