# Run Lounge with PM2 & CentOS 7

With PM2 Lounge will run continuously.

Install PM2 with
```
npm install pm2@latest -g
```
start Lounge with PM2
```
sudo pm2 start /usr/local/bin/lounge -- start
```

If you want to start even with the host restart then do this.

```
sudo pm2 startup systemd
```

Thats it!