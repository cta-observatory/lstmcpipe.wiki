# From a Pull Request

## 1. Review the PR
- tests must pass
- check in particular in the lstmcpipe config:
    - the lstchain version / environment 
    - the paths (do the starting dir exist?)

## 2. Accept and merge the PR

## 3. On the cluster, connected with lst-ana account:
- go to lstmcpipe workspace (`/fefs/aswg/workspace/lstmcpipe/`)
- update the repo (`git pull`)
- run the production (`lstmcpipe -c lstmcpipe_config.yml -conf_lst lstchain_config.json`)

## 4. Comment on the PR 

# Check a prod

Logs are stored in `/fefs/aswg/workspace/lstmcpipe/PROD_LOGS`.    
Use python scripts there to check or debug the jobs status.