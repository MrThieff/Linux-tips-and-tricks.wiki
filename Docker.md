### Kill all docker:
`docker rm $(docker ps -a -q)`

`docker rmi -f $(docker images -q)`

### "Docker desktop stopping..." issue (in PowerShell admin):

1. Check all distributions and versions

    `> wsl -l -v`

2. Terminate docker-desktop

   `> wsl -t docker-desktop`

3. Shutdown WSL

   `> wsl --shutdown`

4. Unregister docker-desktop

   `> wsl --unregister docker-desktop`

5. Stop Docker Desktop Service

   `> Stop-Service -Name "com.docker.service"`

6. Restart Docker Desktop in tray icon

(helped last time: `.\wslconfig.exe /u docker-desktop`)