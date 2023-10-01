Welcome to the esp32_cloud wiki!

# Setup of ESP32 with IDE

https://github.com/kode2go/esp32_home_power_management/wiki

# Setup of VM

Setup simple flask api that reads in csv file setup with nginx on ubuntu vm

Prerequisites:

An Ubuntu Virtual Machine (VM) with SSH access.
Basic knowledge of the Linux command line.
Step 1: Update and Upgrade
SSH into your Ubuntu VM and make sure it's up-to-date:

```
sudo apt update
sudo apt upgrade -y
sudo apt install git
```

!!! If process trigger `mandb` is taking too long, then do `top`, get `pid` and just kill it with `sudo kill 1234`.

 

Step 2: Install Python and Flask
Install Python and Flask if they are not already installed:

```
sudo apt install python3 python3-pip
pip3 install Flask
```

Step 3: Create Your Flask Application
Create a directory for your Flask app and navigate to it:

```
mkdir flask
cd flask
```

Inside the directory, get repo:

```
git clone https://github.com/kode2go/esp32_cloud.git
```

Step 4: Install and Configure Nginx

(Advanced setup: https://github.com/kode2go/nginx_webserver)

Install Nginx:

```
sudo apt install nginx
```

Create a new Nginx configuration file for your Flask app:

```
sudo nano /etc/nginx/sites-available/flask_app
```

Add the following configuration, replacing <your-domain-or-ip> with your server's IP address or domain name:

```
server {
    listen 80;
    server_name <your-domain-or-ip>;

    location /flask {
        include proxy_params;
        proxy_pass http://127.0.0.1:5000;
    }
}
```

Create a symbolic link to enable the configuration:

```
sudo ln -s /etc/nginx/sites-available/flask_app /etc/nginx/sites-enabled/
```

Test the Nginx configuration and restart Nginx:

```
sudo nginx -t
sudo systemctl restart nginx
```

Step 5: Test sending data:

You should now be able to access your Flask API through Nginx at http://<your-domain-or-ip>/flask.

Or run test app on local machine:

```
import requests
import random
import time

# Define the URL where you want to send the POST request
url = 'http://x.x.x.x/flask/rec'



# Iterate 10,000 times
for _ in range(10000):
    # Generate a new random number
    random_number = random.randint(1, 100)
    
    # Define the data to send in the POST request
    data_to_send = {'data': str(random_number)}
    
    try:
        # Send the POST request
        response = requests.post(url, data=data_to_send)

        # Check the response
        if response.status_code == 200:
            print(f'POST request with data {random_number} was successful!')
            print('Response content:')
            print(response.text)
        else:
            print(f'POST request with data {random_number} failed with status code:', response.status_code)

    except Exception as e:
        print('An error occurred:', str(e))
    
    # Wait for 1 second before the next iteration
    time.sleep(1)

```

# Esp32 layout

![image](https://github.com/kode2go/esp32_cloud/assets/29664888/4fac22ca-0053-4868-a420-44543ee1e95e)
