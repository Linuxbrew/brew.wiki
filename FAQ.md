**Problem**: `curl: (60) SSL certificate problem: unable to get local issuer certificate` or `curl: (77) error setting certificate verify locations`

**Solution**: This error message indicates that `curl` is not able to establish a secure connection. To use an insecure connection for both `curl` and `git`, run:

```sh
echo insecure >> ~/.curlrc
git config --global http.sslVerify false
```
To undo these changes and use a secure connection again, run:

```sh
sed -i 's/\<insecure\>//g' ~/.curlrc
git config --global http.sslVerify true
```