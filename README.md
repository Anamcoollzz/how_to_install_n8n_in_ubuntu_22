# how_to_install_n8n_in_ubuntu_22

```
sudo apt update
sudo apt upgrade -y

# Ganti 'setup_lts.x' dengan versi LTS yang Anda inginkan (misalnya, setup_20.x), atau biarkan 'setup_lts.x' untuk versi LTS saat ini.
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y

node -v
npm -v

sudo npm install -g n8n

export N8N_SECURE_COOKIE=false

sudo ufw allow 5678

n8n
```

Tinggal akses url anda: http://ip-vps:5678

Subscribe my channel for more education: https://www.youtube.com/@anamtechno
