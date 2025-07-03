> This guide walks you through deploying **Exzly** on a **VPS** or **cloud server** for production use.
> Exzly is designed to be easily deployed with tools like **PM2**, **Nginx**, and **SSL certificates**.

---

- [🧰 Requirements](#-requirements)
- [📦 Step 1: Clone \& Install](#-step-1-clone--install)
- [Step 2: Setup Environment Variables](#step-2-setup-environment-variables)
- [🧬 Step 3: Set Up the Database](#-step-3-set-up-the-database)
- [🔐 Step 4: Security Settings](#-step-4-security-settings)
- [🛠️ Step 5: Run with PM2](#️-step-5-run-with-pm2)
- [🌐 Step 6: Configure Nginx](#-step-6-configure-nginx)
- [🧪 Step 7: Verify the Deployment](#-step-7-verify-the-deployment)
- [🔁 Optional: Monitor \& Auto-Restart](#-optional-monitor--auto-restart)
- [✅ Deployment Complete!](#-deployment-complete)

## 🧰 Requirements

Make sure the following are installed on your server:

- **Node.js** v20 or higher
- **npm** v10 or higher
- **MySQL** or **MariaDB**
- **Git**
- **PM2** (for Node.js process management)
- **Nginx** (as a reverse proxy)
- **SSL certificate** (e.g., via Let's Encrypt or a custom provider)

## 📦 Step 1: Clone & Install

Clone the repository:

```bash
git clone https://github.com/agoenks29D/exzly.git
```

Enter project directory and install dependencies:

```bash
npm install
```

## Step 2: Setup Environment Variables

Copy and customize the environment configuration:

```bash
cp .env.example .env
```

See the reference at [**project environment**](https://github.com/agoenks29D/exzly/wiki#️-project-environment)

## 🧬 Step 3: Set Up the Database

Create a new database (e.g., `exzly_production`) via your DB client or CLI.

```sql
CREATE DATABASE exzly_production CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

Then run the following command to migrate and seed demo data:

```bash
npm run db:demo
```

Or, for production:

```bash
npm run db:start
```

> You can also use `sequelize-cli` to run specific migrations or seeders manually. See the [Migration and Seeder](https://github.com/agoenks29D/exzly?tab=readme-ov-file#-migration-and-seeder) section for more details.

## 🔐 Step 4: Security Settings

Modify the security configurations in the [`/src/config/security.js`](/src/config/security.js) file.

To enable HTTPS, set the following in your `.env` file:

```env
ENABLE_HTTPS=true
SSL_KEY_FILE=./certs/private.key
SSL_CERT_FILE=./certs/certificate.crt
```

Make sure the `.key` and `.crt` files are correctly placed in the specified directory.

## 🛠️ Step 5: Run with PM2

Use **PM2** to run Exzly in production mode:

```bash
# Start the app with PM2
pm2 start ecosystem.config.js --env production
pm2 save
pm2 startup
```

This ensures the app will restart automatically after server reboots.

## 🌐 Step 6: Configure Nginx

Edit your Nginx config file:

```nginx
server {
  listen 80;
  server_name yourdomain.com;

  location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```

Restart Nginx to apply the configuration:

```bash
sudo systemctl restart nginx
```

> ✅ If you're using HTTPS, make sure to configure port 443 and SSL in your Nginx config.

## 🧪 Step 7: Verify the Deployment

Open your browser and navigate to:

```
http://yourdomain.com
```

If everything is configured properly, you should see the Exzly home page.

## 🔁 Optional: Monitor & Auto-Restart

PM2 automatically restarts the app on failure:

```bash
pm2 logs      # View real-time logs
pm2 restart exzly
```

## ✅ Deployment Complete!

Your Exzly instance is now live and running in production! 🎉
Need help or have issues? 👉 [Open an issue](https://github.com/agoenks29D/exzly/issues)
