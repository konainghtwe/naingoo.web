# Welcome from Naing Htwe Oo
# Full-Stack Tech Spec Quick-Start Guide (Linux, macOS & Windows)

This reference provides standardized installation commands, official download links, step-by-step sample project code, and execution instructions across **Linux (Ubuntu/Debian)**, **macOS (Homebrew)**, and **Windows (winget / PowerShell)**, followed by production-ready **Docker Compose** full-stack templates, a **POS REST API Starter**, and a **Self-Hosted n8n Agent** setup.

## Table of Contents
1. [Java (JDK 21 LTS)](#1-java-jdk-21-lts)
2. [Spring Boot](#2-spring-boot)
3. [Node.js (LTS)](#3-nodejs-lts)
4. [Ionic Framework](#4-ionic-framework)
5. [Angular](#5-angular)
6. [React (via Vite)](#6-react-via-vite)
7. [PHP (8.3+)](#7-php-83)
8. [Laravel 13](#8-laravel-13)
9. [MySQL Database](#9-mysql-database)
10. [Microsoft SQL Server (MSSQL)](#10-microsoft-sql-server-mssql)
11. [Docker](#11-docker)
12. [Apache Tomcat (10.1 LTS)](#12-apache-tomcat-101-lts)
13. [Ubuntu VM (Multipass & VirtualBox)](#13-ubuntu-vm-multipass--virtualbox)
14. [Full-Stack Docker Compose Templates](#14-full-stack-docker-compose-templates)
15. [POS REST API Starter (Spring Boot)](#15-pos-rest-api-starter-spring-boot)
16. [Self-Hosted n8n Agent (Docker: Facebook Page Messenger to Telegram)](#16-self-hosted-n8n-agent-docker-facebook-page-messenger-to-telegram)

---

## 1. Java (JDK 21 LTS)

### Installation
* **Linux (Ubuntu/Debian):** `sudo apt update && sudo apt install -y openjdk-21-jdk`
* **macOS (Homebrew):** `brew install openjdk@21 && sudo ln -sfn $(brew --prefix)/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk`
* **Windows (PowerShell):** `winget install EclipseAdoptium.Temurin.21.JDK`
* **Official Downloads:** [Eclipse Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21) | [Oracle JDK 21](https://www.oracle.com/java/technologies/downloads/#java21)

### Step-by-Step Sample Project (Task Tracker CLI)
1. **Create project directory:**
   ```bash
   mkdir java-task-cli && cd java-task-cli
   ```
2. **Create `TaskApp.java`:**
   ```java
   import java.util.ArrayList;
   import java.util.List;

   public class TaskApp {
       record Task(int id, String title, boolean done) {}

       public static void main(String[] args) {
           List<Task> tasks = new ArrayList<>();
           tasks.add(new Task(1, "Configure JDK 21", true));
           tasks.add(new Task(2, "Build REST API", false));

           System.out.println("=== Java 21 Task List ===");
           tasks.forEach(t -> System.out.printf("[%s] #%d: %s%n", t.done() ? "x" : " ", t.id(), t.title()));
       }
   }
   ```
3. **Compile and run:**
   ```bash
   javac TaskApp.java
   java TaskApp
   ```

---

## 2. Spring Boot

### Installation
* **Linux & macOS (SDKMAN):** `curl -s "https://get.sdkman.io" | bash && source "$HOME/.sdkman/bin/sdkman-init.sh" && sdk install springboot`
* **Windows (Scoop):** `scoop bucket add extras && scoop install springboot`
* **Official Links:** [Spring Initializr Web UI](https://start.spring.io/) | [Spring Boot CLI Official Docs & Downloads](https://docs.spring.io/spring-boot/installing.html)

### Step-by-Step Sample Project (REST API Endpoint)
1. **Generate project via Spring Initializr:**
   * **Linux/macOS:**
     ```bash
     curl https://start.spring.io/starter.zip -d dependencies=web -d javaVersion=21 -d name=demo-api -d packageName=com.example.demo -o demo-api.zip
     unzip demo-api.zip -d demo-api && cd demo-api
     ```
   * **Windows (PowerShell):**
     ```powershell
     Invoke-WebRequest -Uri "https://start.spring.io/starter.zip?dependencies=web&javaVersion=21&name=demo-api&packageName=com.example.demo" -OutFile demo-api.zip
     Expand-Archive demo-api.zip -DestinationPath demo-api
     cd demo-api
     ```
2. **Create `src/main/java/com/example/demo/HelloController.java`:**
   ```java
   package com.example.demo;

   import org.springframework.web.bind.annotation.GetMapping;
   import org.springframework.web.bind.annotation.RequestMapping;
   import org.springframework.web.bind.annotation.RequestParam;
   import org.springframework.web.bind.annotation.RestController;
   import java.util.Map;

   @RestController
   @RequestMapping("/api")
   public class HelloController {

       @GetMapping("/health")
       public Map<String, String> health(@RequestParam(defaultValue = "Developer") String name) {
           return Map.of("status", "UP", "message", "Hello, " + name + " from Spring Boot!");
       }
   }
   ```
3. **Run and test:**
   ```bash
   ./mvnw spring-boot:run   # Windows: .\mvnw.cmd spring-boot:run
   # Test in another terminal: curl "http://localhost:8080/api/health?name=Naing"
   ```

---

## 3. Node.js (LTS)

### Installation
* **Linux & macOS (NVM):** `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash && source ~/.bashrc && nvm install --lts`
* **Windows (PowerShell):** `winget install OpenJS.NodeJS.LTS`
* **Official Downloads:** [Node.js Official Downloads](https://nodejs.org/en/download) | [NVM Releases](https://github.com/nvm-sh/nvm/releases)

### Step-by-Step Sample Project (Built-in HTTP JSON Server)
1. **Initialize project:**
   ```bash
   mkdir node-sample && cd node-sample
   npm init -y
   npm pkg set type="module"
   ```
2. **Create `server.js`:**
   ```javascript
   import http from 'node:http';

   const PORT = 3000;
   const server = http.createServer((req, res) => {
     res.writeHead(200, { 'Content-Type': 'application/json' });
     res.end(JSON.stringify({
       service: 'node-sample',
       method: req.method,
       url: req.url,
       timestamp: new Date().toISOString()
     }));
   });

   server.listen(PORT, () => console.log(`Server running at http://localhost:${PORT}`));
   ```
3. **Run and test:**
   ```bash
   node server.js
   # Open http://localhost:3000 in your browser
   ```

---

## 4. Ionic Framework

### Installation (All OS - requires Node.js)
* **Official Links:** [Ionic Framework CLI Docs](https://ionicframework.com/docs/cli) | [Ionic Studio / Appflow](https://ionicframework.com/)
* **CLI Installation:**
  ```bash
  npm install -g @ionic/cli
  ```

### Step-by-Step Sample Project (Interactive Counter Page)
1. **Create blank Angular-based Ionic app:**
   ```bash
   ionic start ionic-sample blank --type=angular --no-git
   cd ionic-sample
   ```
2. **Update `src/app/home/home.page.ts`:**
   ```typescript
   import { Component } from '@angular/core';
   import { IonHeader, IonToolbar, IonTitle, IonContent, IonButton, IonCard, IonCardContent } from '@ionic/angular/standalone';

   @Component({
     selector: 'app-home',
     template: `
       <ion-header><ion-toolbar><ion-title>Ionic Counter</ion-title></ion-toolbar></ion-header>
       <ion-content class="ion-padding">
         <ion-card>
           <ion-card-content>
             <h2>Count: {{ count }}</h2>
             <ion-button (click)="count = count + 1">Increment</ion-button>
             <ion-button color="medium" (click)="count = 0">Reset</ion-button>
           </ion-card-content>
         </ion-card>
       </ion-content>
     `,
     standalone: true,
     imports: [IonHeader, IonToolbar, IonTitle, IonContent, IonButton, IonCard, IonCardContent],
   })
   export class HomePage {
     count = 0;
   }
   ```
3. **Start dev server:**
   ```bash
   ionic serve
   ```

---

## 5. Angular

### Installation (All OS - requires Node.js)
* **Official Links:** [Angular Official Documentation & Setup](https://angular.dev/installation) | [Angular CLI npm Package](https://www.npmjs.com/package/@angular/cli)
* **CLI Installation:**
  ```bash
  npm install -g @angular/cli
  ```

### Step-by-Step Sample Project (Signal-Based Todo List)
1. **Create workspace:**
   ```bash
   ng new angular-sample --routing --style=scss --defaults
   cd angular-sample
   ```
2. **Replace `src/app/app.component.ts`:**
   ```typescript
   import { Component, signal } from '@angular/core';
   import { FormsModule } from '@angular/forms';

   @Component({
     selector: 'app-root',
     standalone: true,
     imports: [FormsModule],
     template: `
       <main style="font-family: sans-serif; max-width: 480px; margin: 2rem auto;">
         <h1>Angular Signals Todo</h1>
         <input [(ngModel)]="newItem" placeholder="Add task..." />
         <button (click)="addItem()">Add</button>
         <ul>
           @for (item of items(); track $index) {
             <li>{{ item }}</li>
           }
         </ul>
       </main>
     `
   })
   export class AppComponent {
     newItem = '';
     items = signal<string[]>(['Install Angular CLI', 'Create first component']);

     addItem() {
       if (this.newItem.trim()) {
         this.items.update(list => [...list, this.newItem.trim()]);
         this.newItem = '';
       }
     }
   }
   ```
3. **Serve application:**
   ```bash
   ng serve --open
   ```

---

## 6. React (via Vite)

### Installation & New Project (All OS - requires Node.js)
* **Official Links:** [React Official Setup](https://react.dev/learn/start-a-new-react-project) | [Vite Official Guide](https://vite.dev/guide/)
* **Scaffold Command:**
  ```bash
  npm create vite@latest react-sample -- --template react-ts
  cd react-sample
  npm install
  ```

### Step-by-Step Sample Project (Live Search Filter)
1. **Replace `src/App.tsx`:**
   ```tsx
   import { useState } from 'react';

   const TECH_STACK = ['Java', 'Spring Boot', 'Node.js', 'Ionic', 'Angular', 'React', 'PHP', 'Laravel', 'MySQL', 'MSSQL', 'Docker'];

   export default function App() {
     const [query, setQuery] = useState('');
     const filtered = TECH_STACK.filter(item => item.toLowerCase().includes(query.toLowerCase()));

     return (
       <div style={{ fontFamily: 'sans-serif', maxWidth: 480, margin: '2rem auto' }}>
         <h1>React Tech Filter</h1>
         <input
           value={query}
           onChange={e => setQuery(e.target.value)}
           placeholder="Search stack..."
           style={{ padding: 8, width: '100%', marginBottom: 12 }}
         />
         <ul>
           {filtered.map(tech => <li key={tech}>{tech}</li>)}
         </ul>
       </div>
     );
   }
   ```
2. **Run dev server:**
   ```bash
   npm run dev
   ```

---

## 7. PHP (8.3+)

### Installation
* **Linux (Ubuntu/Debian):** `sudo apt update && sudo apt install -y php php-cli php-common php-mysql php-xml php-mbstring php-curl php-zip unzip`
* **macOS (Homebrew):** `brew install php`
* **Windows (PowerShell):** `winget install PHP.PHP.8.3`
* **Official Downloads:** [PHP Official Downloads](https://www.php.net/downloads.php) | [PHP for Windows Binaries](https://windows.php.net/download/)

### Step-by-Step Sample Project (JSON API Endpoint)
1. **Create directory and `index.php`:**
   ```bash
   mkdir php-sample && cd php-sample
   ```
   ```php
   <?php
   declare(strict_types=1);

   header('Content-Type: application/json');

   $name = htmlspecialchars($_GET['name'] ?? 'Guest', ENT_QUOTES, 'UTF-8');
   $response = [
       'status' => 'ok',
       'php_version' => PHP_VERSION,
       'greeting' => "Welcome, {$name}!"
   ];

   echo json_encode($response, JSON_PRETTY_PRINT);
   ```
2. **Start built-in web server and test:**
   ```bash
   php -S localhost:8000
   # Visit http://localhost:8000/?name=Developer
   ```

---

## 8. Laravel 13

### Installation
* **Linux & macOS:**
  ```bash
  php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
  sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
  rm composer-setup.php
  composer global require laravel/installer
  ```
* **Windows (PowerShell):**
  ```powershell
  winget install Composer.Composer
  composer global require laravel/installer
  ```
* **Official Links & Installers:** [Laravel Official Installation Docs](https://laravel.com/docs/installation) | [Composer Official Download](https://getcomposer.org/download/) | [Laravel Herd (macOS & Windows GUI Installer)](https://herd.laravel.com/)

### Step-by-Step Sample Project (API Route & Controller)
1. **Create new Laravel project:**
   ```bash
   laravel new laravel-sample
   cd laravel-sample
   ```
2. **Generate controller:**
   ```bash
   php artisan make:controller StatusController
   ```
3. **Update `app/Http/Controllers/StatusController.php`:**
   ```php
   <?php

   namespace App\Http\Controllers;

   use Illuminate\Http\JsonResponse;

   class StatusController extends Controller
   {
       public function index(): JsonResponse
       {
           return response()->json([
               'app' => config('app.name'),
               'laravel' => app()->version(),
               'status' => 'running',
           ]);
       }
   }
   ```
4. **Register route in `routes/web.php`:**
   ```php
   use App\Http\Controllers\StatusController;
   use Illuminate\Support\Facades\Route;

   Route::get('/status', [StatusController::class, 'index']);
   ```
5. **Run development server:**
   ```bash
   php artisan serve
   # Visit http://127.0.0.1:8000/status
   ```

---

## 9. MySQL Database

### Installation
* **Linux (Ubuntu/Debian):** `sudo apt update && sudo apt install -y mysql-server && sudo systemctl enable --now mysql`
* **macOS (Homebrew):** `brew install mysql && brew services start mysql`
* **Windows (PowerShell):** `winget install Oracle.MySQL`
* **Official Downloads:** [MySQL Community Server Downloads](https://dev.mysql.com/downloads/mysql/) | [MySQL Workbench GUI](https://dev.mysql.com/downloads/workbench/)

### Step-by-Step Sample Schema & Seed Data
1. **Connect to MySQL (`mysql -u root -p` or `sudo mysql` on Ubuntu) and run `init.sql`:**
   ```sql
   CREATE DATABASE IF NOT EXISTS app_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER IF NOT EXISTS 'app_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
   GRANT ALL PRIVILEGES ON app_db.* TO 'app_user'@'localhost';
   FLUSH PRIVILEGES;

   USE app_db;

   CREATE TABLE projects (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(120) NOT NULL,
       stack VARCHAR(120) NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );

   INSERT INTO projects (name, stack) VALUES
       ('Inventory Portal', 'Spring Boot + Angular'),
       ('Booking Engine', 'Laravel 13 + React');

   SELECT * FROM projects;
   ```

---

## 10. Microsoft SQL Server (MSSQL)

### Installation
* **Linux (Ubuntu 22.04/24.04):**
  ```bash
  curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
  curl -fsSL https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list | sudo tee /etc/apt/sources.list.d/mssql-server-2022.list
  sudo apt update && sudo apt install -y mssql-server mssql-tools18 unixodbc-dev
  sudo /opt/mssql/bin/mssql-conf setup
  ```
* **macOS (via Docker):**
  ```bash
  docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" -p 1433:1433 --name mssql-dev -d mcr.microsoft.com/mssql/server:2022-latest
  ```
* **Windows (PowerShell):**
  ```powershell
  winget install Microsoft.SQLServer.2022.Developer
  winget install Microsoft.Sqlcmd
  ```
* **Official Downloads:** [Microsoft SQL Server Downloads](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) | [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)

### Step-by-Step Sample T-SQL Database & Table
1. **Create `setup.sql`:**
   ```sql
   CREATE DATABASE AppDB;
   GO
   USE AppDB;
   GO
   CREATE TABLE Employees (
       EmployeeID INT IDENTITY(1,1) PRIMARY KEY,
       FullName NVARCHAR(100) NOT NULL,
       Department NVARCHAR(50) NOT NULL,
       HiredAt DATETIME2 DEFAULT SYSDATETIME()
   );
   GO
   INSERT INTO Employees (FullName, Department) VALUES
       (N'Aung Kyaw', N'Backend Engineering'),
       (N'Sara Virtanen', N'Cloud Architecture');
   GO
   SELECT * FROM Employees;
   GO
   ```
2. **Execute via `sqlcmd`:**
   ```bash
   sqlcmd -S localhost -U sa -P "YourStrong!Passw0rd" -C -i setup.sql
   ```

---

## 11. Docker

### Installation
* **Linux (Ubuntu/Debian):** `curl -fsSL https://get.docker.com | sudo sh && sudo usermod -aG docker $USER && newgrp docker`
* **macOS (Homebrew):** `brew install --cask docker && open -a Docker`
* **Windows (PowerShell):** `winget install Docker.DockerDesktop`
* **Official Downloads:** [Docker Desktop (Windows, macOS & Linux)](https://www.docker.com/products/docker-desktop/) | [Docker Engine Linux Binaries](https://docs.docker.com/engine/install/)

### Step-by-Step Sample Containerized App
1. **Create `Dockerfile` and `index.html` inside `docker-sample/`:**
   ```dockerfile
   FROM nginx:alpine
   COPY index.html /usr/share/nginx/html/index.html
   EXPOSE 80
   ```
   ```html
   <!DOCTYPE html>
   <html>
   <body><h1>Containerized App Running on Nginx!</h1></body>
   </html>
   ```
2. **Build and run:**
   ```bash
   docker build -t my-web-sample .
   docker run -d -p 8085:80 --name web-sample my-web-sample
   # Visit http://localhost:8085
   ```

---

## 12. Apache Tomcat (10.1 LTS)

### Installation
* **Linux (Ubuntu/Debian):**
  ```bash
  # Tomcat 10.1 on port 8081 as a systemd service (Java 21 already installed)
  # Check tomcat.apache.org for a newer 10.1.x release before running
  sudo apt update && sudo apt install -y curl
  sudo useradd -r -m -U -d /opt/tomcat -s /usr/sbin/nologin tomcat
  VER=10.1.61
  cd /tmp
  curl -fLO https://archive.apache.org/dist/tomcat/tomcat-10/v$VER/bin/apache-tomcat-$VER.tar.gz
  curl -fLO https://archive.apache.org/dist/tomcat/tomcat-10/v$VER/bin/apache-tomcat-$VER.tar.gz.sha512
  # Extract only if the checksum matches
  sha512sum -c apache-tomcat-$VER.tar.gz.sha512 && sudo tar -xzf apache-tomcat-$VER.tar.gz -C /opt/tomcat --strip-components=1
  sudo sed -i 's/Connector port="8080"/Connector port="8081"/' /opt/tomcat/conf/server.xml
  sudo chown -R tomcat:tomcat /opt/tomcat
  JAVA_DIR=$(dirname $(dirname $(readlink -f $(which java))))
  sudo tee /etc/systemd/system/tomcat.service > /dev/null <<EOF
  [Unit]
  Description=Apache Tomcat
  After=network.target

  [Service]
  User=tomcat
  Group=tomcat
  Environment=JAVA_HOME=$JAVA_DIR
  Environment=CATALINA_HOME=/opt/tomcat
  ExecStart=/opt/tomcat/bin/catalina.sh run
  SuccessExitStatus=143
  Restart=on-failure

  [Install]
  WantedBy=multi-user.target
  EOF
  sudo systemctl daemon-reload && sudo systemctl enable --now tomcat
  curl -I http://localhost:8081
  ```
* **macOS (Homebrew):** `brew install tomcat && brew services start tomcat`
* **Windows (PowerShell):** `winget install Apache.Tomcat.10`
* **Official Download:** [Apache Tomcat 10 Official Downloads](https://tomcat.apache.org/download-10.cgi)

### Step-by-Step Sample WAR Web Application
1. **Create directory structure:**
   ```bash
   mkdir -p sample-war/WEB-INF
   ```
2. **Create `sample-war/index.jsp`:**
   ```jsp
   <%@ page contentType="text/html;charset=UTF-8" language="java" %>
   <html>
   <body>
     <h2>Apache Tomcat Sample App</h2>
     <p>Server Time: <%= new java.util.Date() %></p>
   </body>
   </html>
   ```
3. **Create `sample-war/WEB-INF/web.xml`:**
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
            version="6.0">
       <display-name>SampleWarApp</display-name>
   </web-app>
   ```
4. **Package into `.war` and deploy to Tomcat `webapps/`:**
   ```bash
   cd sample-war
   jar -cvf sample-app.war *
   sudo cp sample-app.war /opt/tomcat/webapps/   # On macOS Homebrew: /opt/homebrew/opt/tomcat/libexec/webapps/
   # Visit http://localhost:8081/sample-app/ (Linux setup above; macOS and Windows default to 8080)
   ```

### Tomcat Manager: Accounts and WAR Deployment
Manager accounts are defined in `/opt/tomcat/conf/tomcat-users.xml` (not `server.xml`). Edit it with: `sudo nano /opt/tomcat/conf/tomcat-users.xml`

Add these lines just before `</tomcat-users>`, using your own strong passwords (`admin`: browser; `deployer`: command line):
```xml
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<user username="admin" password="CHANGE_ME_1" roles="manager-gui"/>
<user username="deployer" password="CHANGE_ME_2" roles="manager-script"/>
```

Restart Tomcat:
```bash
sudo systemctl restart tomcat
```

By default the manager accepts connections only from the server itself. From your PC, open an SSH tunnel and keep it open:
```bash
ssh -L 8081:localhost:8081 youruser@your-server-ip
```

* **Browser:** go to `http://localhost:8081/manager/html`, then use "WAR file to deploy". Port 8081 does not need to be open in UFW.
* **Command line:** run from the folder containing the WAR (PowerShell: use `curl.exe`). Success starts with `OK`.
  ```bash
  curl -u deployer -T myapp.war "http://localhost:8081/manager/text/deploy?path=/myapp&update=true"
  ```

Uploads over 50 MB are rejected by default. Raise `max-file-size` and `max-request-size` in `/opt/tomcat/webapps/manager/WEB-INF/web.xml`, then restart.

### Troubleshooting: Manager "Not Authorized" Page
This usually means you opened the Manager through the server's public IP. By default it only accepts connections from the server itself.

* **Fix 1 (recommended):** run the SSH tunnel on your PC and browse to `http://localhost:8081/manager/html`, not the server IP. If local port 8081 is busy, use the command below and browse to port 9081:
  ```bash
  ssh -L 9081:localhost:8081 youruser@your-server-ip
  ```
* **Fix 2:** allow only your own IP. On the server, `echo $SSH_CLIENT` shows it as the first value. Edit `/opt/tomcat/webapps/manager/META-INF/context.xml`, replace the existing `RemoteAddrValve` or `RemoteCIDRValve` element with the one below, then restart Tomcat:
  ```xml
  <Valve className="org.apache.catalina.valves.RemoteCIDRValve"
         allow="127.0.0.0/8,::1/128,YOUR_IP/32" />
  ```

Never allow every address. Fix 2 sends the password over unencrypted HTTP; if you have already typed it at the server IP, change it. With the tunnel, port 8081 can stay closed: `sudo ufw delete allow 8081/tcp`

---

## 13. Ubuntu VM (Multipass & VirtualBox)

### Installation
* **Multipass:** Linux (`sudo snap install multipass`), macOS (`brew install --cask multipass`), Windows (`winget install Canonical.Multipass`)
* **VirtualBox:** Linux (`sudo apt install -y virtualbox`), macOS (`brew install --cask virtualbox`), Windows (`winget install Oracle.VirtualBox`)
* **Official Downloads:** [Canonical Multipass Downloads](https://canonical.com/multipass/install) | [Oracle VirtualBox Downloads](https://www.virtualbox.org/wiki/Downloads) | [Ubuntu Server ISO Downloads](https://ubuntu.com/download/server)

### Step-by-Step Sample VM Provisioning (Cloud-Init)
1. **Create `cloud-init.yaml` to auto-install Docker, Git, and Curl on first boot:**
   ```yaml
   #cloud-config
   package_update: true
   packages:
     - git
     - curl
     - docker.io
     - docker-compose-v2
   runcmd:
     - systemctl enable --now docker
     - usermod -aG docker ubuntu
   ```
2. **Launch VM with cloud-init and SSH in:**
   ```bash
   multipass launch lts --name dev-vm --cpus 2 --memory 4G --disk 20G --cloud-init cloud-init.yaml
   multipass shell dev-vm
   docker --version
   ```

---

## 14. Full-Stack Docker Compose Templates

Save any template below as `docker-compose.yml` inside your project root and run `docker compose up -d --build`.

### Template A: Spring Boot + MySQL + Angular/React Frontend
```yaml
services:
  db:
    image: mysql:8.4
    container_name: fullstack-mysql
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: app_db
      MYSQL_USER: app_user
      MYSQL_PASSWORD: StrongPassword123!
      MYSQL_ROOT_PASSWORD: RootPassword123!
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: springboot-api
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/app_db?useSSL=false&allowPublicKeyRetrieval=true
      SPRING_DATASOURCE_USERNAME: app_user
      SPRING_DATASOURCE_PASSWORD: StrongPassword123!
    ports:
      - "8080:8080"

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: spa-frontend
    restart: unless-stopped
    depends_on:
      - backend
    ports:
      - "4200:80"

volumes:
  mysql_data:
```

### Template B: Laravel 13 (PHP-FPM + Nginx) + MySQL
```yaml
services:
  app:
    image: php:8.3-fpm-alpine
    container_name: laravel-app
    working_dir: /var/www/html
    volumes:
      - ./:/var/www/html
    depends_on:
      - db

  nginx:
    image: nginx:alpine
    container_name: laravel-nginx
    ports:
      - "8000:80"
    volumes:
      - ./:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app

  db:
    image: mysql:8.4
    container_name: laravel-mysql
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: laravel_db
      MYSQL_USER: laravel_user
      MYSQL_PASSWORD: StrongPassword123!
      MYSQL_ROOT_PASSWORD: RootPassword123!
    ports:
      - "3306:3306"
    volumes:
      - laravel_db_data:/var/lib/mysql

volumes:
  laravel_db_data:
```

### Template C: Spring Boot / Node.js + Microsoft SQL Server (MSSQL 2022)
```yaml
services:
  mssql:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: fullstack-mssql
    restart: unless-stopped
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "YourStrong!Passw0rd"
      MSSQL_PID: "Developer"
    ports:
      - "1433:1433"
    volumes:
      - mssql_data:/var/opt/mssql

  api:
    build:
      context: ./api
    container_name: backend-api
    depends_on:
      - mssql
    environment:
      DB_HOST: mssql
      DB_PORT: 1433
      DB_USER: sa
      DB_PASSWORD: "YourStrong!Passw0rd"
    ports:
      - "8080:8080"

volumes:
  mssql_data:
```

---

## 15. POS REST API Starter (Spring Boot)

### Overview
* **Stack:** Spring Boot 3.5.8, Java 21, Maven, JDBC, MySQL or SQL Server (source: `pos-starter.zip`, package `com.mbc.pos`).
* **Architecture:** MVVM layers (`model`, `repository`, `viewmodel`, `service`, `controller`); JSON responses act as the View.
* **OOP design:** `Sale` encapsulates items and total; `CashPayment` and `CardPayment` extend `Payment`; services and repositories sit behind interfaces.
* **Security:** HTTP Basic, BCrypt hashes, database users, `ADMIN` and `CASHIER` roles. Only the first admin is created automatically. Use HTTPS in production.

### API Endpoints
```text
GET  /api/health      public
GET  /api/products    any logged-in user
POST /api/products    ADMIN
POST /api/sales       ADMIN or CASHIER
GET  /api/sales/{id}  any logged-in user
```

Checkout reads prices from the database and rolls back the whole sale if stock is short. Card payment is a placeholder that charges nothing.

### Database Setup (MySQL)
```sql
CREATE DATABASE pos;
CREATE USER 'pos'@'localhost' IDENTIFIED BY 'change-me';
GRANT ALL ON pos.* TO 'pos'@'localhost';
```

### Build and Run (Linux)
In `pom.xml`, set `<java.version>21</java.version>`, then:
```bash
mvn clean package
export DB_PASSWORD='change-me'
export APP_ADMIN_PASSWORD='pick-a-strong-one'
java -jar target/pos.jar
curl http://localhost:8080/api/health
```

Sample checkout body for `POST /api/sales`:
```json
{"items":[{"productId":1,"quantity":2}],"paymentType":"CASH","tendered":10}
```

`pos.jar` runs with embedded Tomcat on port 8080 (change with `SERVER_PORT`). It does not need the standalone Tomcat in section 12.

### Firewall (UFW) on the Server
Allow SSH first so that enabling the firewall does not lock you out. Adjust if SSH uses a custom port.
```bash
sudo ufw allow OpenSSH
sudo ufw allow 8080/tcp
sudo ufw enable
sudo ufw status
```

`pos.jar` listens only on `127.0.0.1` by default. For direct access on port 8080, start it with:
```bash
SERVER_ADDRESS=0.0.0.0 java -jar target/pos.jar
```

Direct HTTP access sends passwords unencrypted, so use it for testing only. In production, put nginx with HTTPS in front, leave `SERVER_ADDRESS` unset and run: `sudo ufw delete allow 8080/tcp`

---

## 16. Self-Hosted n8n Agent (Docker: Facebook Page Messenger to Telegram)

### Architecture Overview
* **Hosting:** Docker on an Ubuntu VPS (n8n container with a persistent bind mount at `/root/n8n_data`).
* **HTTPS exposure:** A Cloudflare Quick Tunnel (`cloudflared` container) forwards public HTTPS traffic to `http://localhost:5678`. This meets Meta's HTTPS webhook requirement without a custom domain.
* **Automation flow:**
  * **Verification handshake (GET):** responds to Meta's `hub.challenge` request.
  * **Message forwarding (POST):** receives Page Messenger events, filters out empty messages and echoes, and sends alerts to Telegram.

### Installation on the VPS (Step by Step)
1. **Connect to the server:**
   ```bash
   ssh root@your-server-ip
   ```
2. **Install Docker (skip if Docker is already installed):**
   ```bash
   apt update
   apt install -y docker.io
   systemctl enable --now docker
   docker --version
   ```
3. **Create the data folder (n8n runs as user ID 1000):**
   ```bash
   mkdir -p /root/n8n_data
   chown -R 1000:1000 /root/n8n_data
   ```
4. **Start the Cloudflare tunnel:**
   ```bash
   docker run -d --name cloudflared --restart unless-stopped --network host \
     cloudflare/cloudflared:latest tunnel --no-autoupdate --url http://localhost:5678
   ```
5. **Get the HTTPS URL (wait a few seconds before running):**
   ```bash
   docker logs cloudflared 2>&1 | grep -o 'https://[a-z0-9-]*\.trycloudflare\.com'
   ```
6. **Start n8n (replace `<your-tunnel-id>` with the subdomain from Step 5; binding to `127.0.0.1` keeps port 5678 off the public IP):**
   ```bash
   docker run -d --name n8n --restart unless-stopped \
     -p 127.0.0.1:5678:5678 \
     -e WEBHOOK_URL="https://<your-tunnel-id>.trycloudflare.com/" \
     -e N8N_PROXY_HOPS=1 \
     -v /root/n8n_data:/home/node/.n8n \
     docker.n8n.io/n8nio/n8n
   ```
7. **Check that it is running:**
   ```bash
   docker ps
   docker logs --tail 30 n8n
   curl -I http://localhost:5678
   ```
8. **Create the owner account:** Open `https://<your-tunnel-id>.trycloudflare.com` immediately in your browser, set a strong password, and turn on two-factor authentication.

### Meta Developer App and Telegram Prerequisites
* **Meta app ([developers.facebook.com](https://developers.facebook.com)):** Create a Meta Business App, add the Messenger product, connect the Facebook Page under **Messenger > Messenger API Settings > Access Tokens**, and generate a Page Access Token.
* **Telegram bot:** Create a bot with `@BotFather`, save the Bot API token, and get the destination Chat ID for alerts.

### n8n Workflow Configuration
Both branches are on the same workflow canvas and share the webhook path `fb-messenger`:
`https://<your-tunnel-id>.trycloudflare.com/webhook/fb-messenger`

#### Branch 1: Webhook verification (GET)
* **Webhook node:** HTTP Method: `GET` | Path: `fb-messenger` | Authentication: None | Respond: Using "Respond to Webhook" node
* **Respond to Webhook node:** Respond With: JSON | Response Body (expression): `{{ Number($json.query['hub.challenge']) }}`

#### Branch 2: Filtering and Telegram delivery (POST)
* **Webhook node:** HTTP Method: `POST` | Path: `fb-messenger` | Authentication: None | Respond: Immediately
* **IF node (combine with AND):**
  * `{{ $json.body.entry[0].messaging[0].message.text }}`: String, is not empty
  * `{{ $json.body.entry[0].messaging[0].message.is_echo }}`: Boolean, is not equal to `true`
* **Telegram node (on the true branch):** Resource: Message | Operation: Send Message | Chat ID: `<Target_Telegram_Chat_ID>` | Text (expression):
  ```text
  📩 New Facebook Message
  Sender ID: {{ $json.body.entry[0].messaging[0].sender.id }}
  Message: {{ $json.body.entry[0].messaging[0].message.text }}
  ```

### Meta Webhook Activation and Verification
1. Activate (publish) the n8n workflow.
2. In the Meta app, go to **Messenger > Messenger API Settings > Webhooks** and click **Add Callback URL**.
3. Enter the callback URL `https://<your-tunnel-id>.trycloudflare.com/webhook/fb-messenger` and your verify token.
4. Click **Verify and Save**.
5. In the connected Page's Webhooks row, click **Add Subscriptions**, enable `messages`, and save.

### Operations and Maintenance
* **Temporary URL:** restarting `cloudflared` (including a server reboot) creates a new subdomain. Repeat Step 5, recreate n8n with the new `WEBHOOK_URL` (`docker rm -f n8n`, then Step 6), and update the callback URL in Meta. For production, use a named tunnel with your own domain.
* **Live mode:** keep the Meta app in Live mode with a valid Privacy Policy URL so messages from public users trigger the webhook.
* **Data:** workflows and credentials stay in `/root/n8n_data`. Back up this folder.
* **Update n8n:** run `docker pull docker.n8n.io/n8nio/n8n`, then `docker rm -f n8n`, then Step 6.
* **Security:** this workflow does not check the verify token or Meta's `X-Hub-Signature-256` header, so anyone who knows the URL can send it fake events. Add both checks before production use.
