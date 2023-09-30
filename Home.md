Welcome to the esp32_cloud wiki!

# nginx

```
bbarsch@instance-1-api2:/etc/nginx/sites-available$ cat combined_sites 
server {
    listen 80;
    server_name 34.29.140.126;

    location /flask {
        proxy_pass http://127.0.0.1:5000;
        include proxy_params;
    }

    location /dj_email {
        proxy_pass http://127.0.0.1:8000;
        include proxy_params;
    }

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

![image](https://github.com/kode2go/esp32_cloud/assets/29664888/4fac22ca-0053-4868-a420-44543ee1e95e)
