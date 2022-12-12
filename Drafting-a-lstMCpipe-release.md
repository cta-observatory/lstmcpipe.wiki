1. Draft a release in GitHub and generate the release notes
    - this should help you determine if there are API breaks, thus requiring a major bump in the version number
1. If this is a major release update, you should probably run the mini test prod on the cluster:
    ```
    python lstmcpipe/scripts/generate_test_lapalma.py allsky --working_dir /fefs/aswg/workspace/thomas.vuillaume/data/mc/
    lstmcpipe -c test_AllSky_yyyy-mm-dd.yaml -conf_lst  lstchain_config.json
    ``` 
1. Update CodeMeta for the version number through a pull-request
    - this will also update `CITATION.cff` if need
    - merge the PR
1. Make the release
1. Check if the new version in Zenodo is fine
1. Manually upload to PyPi
```
python setup.py sdist
twine upload dist/lstmcpipe-ver.tar.gz
```
