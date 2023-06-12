## Docker

### Permission Errors

If running `docker` commands gives permission errors, [add user name to `docker` user group](https://docs.docker.com/engine/install/linux-postinstall/), e.g.: 
```
sudo usermod -aG docker $USER
```