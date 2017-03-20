# I get an error message: `curl: (77) error setting certificate verify locations`

`curl` is not able to establish a secure connection. To use an insecure connection for both `curl` and `git`, run:

```sh
echo insecure >> ~/.curlrc
git config --global http.sslVerify false
```