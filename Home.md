avt-deploy@BC35DTBWTFQJ3:~/smartline-avt$ ./avtdeploy dev -b "$(pwd)/deployment"
Command to be run:
    poetry run ansible-playbook deployment/deploy.yml -i inventories/non_prod --limit config_ --skip-tags='avt_meteor_bundle' -e 'avt_meteor_bundle_dir=/home/avt-deploy/smartline-avt/deployment'

Are you sure you want to deploy to CONFIG-DEV? [Y/n]: y

Initiating deploy to CONFIG-DEV.
[WARNING]: packaging Python module unavailable; unable to validate collection Ansible
version requirements

PLAY [Provision app server] *****************************************************************

TASK [Gathering Facts] **********************************************************************
fatal: [config_dev]: UNREACHABLE! => {
    "changed": false,
    "unreachable": true
}

MSG:

@10.23.114.228: Permission denied (publickey).

PLAY RECAP **********************************************************************************
config_dev                 : ok=0    changed=0    unreachable=1    failed=0    skipped=0    rescued=0    ignored=0   

avt-deploy@BC35DTBWTFQJ3:~/smartline-avt$ 