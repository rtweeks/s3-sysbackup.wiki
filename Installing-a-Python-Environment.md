The _s3-sysbackup_ package requires a Python 3.6 or higher environment, and the standard installation uses the `pip` Python module. 

## Ubuntu

**Supported versions**: 18.04, 20.04 (*see note*), 20.10, 21.04

```console
(
  set -e
  if [[ $(id -u) == 0 ]]; then sudo() { "$@"; }; fi
  sudo apt-get update
  sudo apt-get install -y python3 python3-pip python3-venv
  INSTDIR=/opt/s3-sysbackup
  sudo python3 -m venv --prompt s3-sysbackup $INSTDIR
  sudo $INSTDIR/bin/python -m pip install -U pip
  sudo $INSTDIR/bin/python -m pip install s3-sysbackup
  sudo ln -s $INSTDIR/bin/s3-sysbackup /usr/local/bin/s3-sysbackup
)
```

**Ubuntu 20.04**: This version *did not work* in Rootless Docker.  It's `apt-get update` may have some dependency on root access to the host system.