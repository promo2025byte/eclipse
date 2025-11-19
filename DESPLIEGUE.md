# 🚀 Guía de Despliegue - Eclipse Cafetería

## Opciones de despliegue

Tu sitio web puede desplegarse de varias formas. Elige la que mejor se adapte a tus necesidades.

---

## 1️⃣ Despliegue Local (Desarrollo)

### Opción A: Python
```bash
# En la carpeta del proyecto
python -m http.server 8000

# Abre en el navegador
http://localhost:8000
```

### Opción B: Node.js
```bash
# Instalar servidor simple
npm install -g http-server

# Ejecutar
http-server

# Abre en el navegador
http://localhost:8080
```

### Opción C: PHP
```bash
# En la carpeta del proyecto
php -S localhost:8000

# Abre en el navegador
http://localhost:8000
```

---

## 2️⃣ Despliegue en Hosting Gratuito

### Opción A: Netlify (Recomendado)

**Paso 1: Preparar archivos**
```
eclipse/
├── index.html
├── menu.html
├── services.html
├── about.html
├── contact.html
└── images/
    ├── bg_1.jpg
    ├── bg_2.jpg
    └── ... (todas las imágenes)
```

**Paso 2: Subir a Netlify**
1. Ve a https://netlify.com
2. Haz clic en "Drop files here to deploy"
3. Arrastra la carpeta `eclipse`
4. ¡Listo! Tu sitio está en línea

**Resultado**: Tu sitio tendrá una URL como `https://nombre-aleatorio.netlify.app`

### Opción B: GitHub Pages

**Paso 1: Crear repositorio**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/tu-usuario/eclipse-cafe.git
git push -u origin main
```

**Paso 2: Activar GitHub Pages**
1. Ve a Settings del repositorio
2. Busca "GitHub Pages"
3. Selecciona "main branch"
4. ¡Listo! Tu sitio está en `https://tu-usuario.github.io/eclipse-cafe`

### Opción C: Vercel

1. Ve a https://vercel.com
2. Conecta tu repositorio GitHub
3. Haz clic en "Deploy"
4. ¡Listo! Tu sitio está en línea

---

## 3️⃣ Despliegue en Hosting Pagado

### Opción A: Hosting compartido (cPanel)

**Paso 1: Conectar por FTP**
```
Host: ftp.tudominio.com
Usuario: tu-usuario
Contraseña: tu-contraseña
```

**Paso 2: Subir archivos**
- Conecta con FileZilla o similar
- Sube todos los archivos a la carpeta `public_html`
- Asegúrate de mantener la estructura de carpetas

**Paso 3: Verificar**
- Abre `https://tudominio.com`
- Verifica que todo funcione

### Opción B: VPS o Servidor dedicado

**Paso 1: Conectar por SSH**
```bash
ssh usuario@tu-servidor.com
```

**Paso 2: Crear carpeta del proyecto**
```bash
mkdir -p /var/www/eclipse-cafe
cd /var/www/eclipse-cafe
```

**Paso 3: Subir archivos**
```bash
# Desde tu computadora
scp -r eclipse/* usuario@tu-servidor.com:/var/www/eclipse-cafe/
```

**Paso 4: Configurar servidor web**

Para Nginx:
```nginx
server {
    listen 80;
    server_name tudominio.com;
    
    root /var/www/eclipse-cafe;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

Para Apache:
```apache
<VirtualHost *:80>
    ServerName tudominio.com
    DocumentRoot /var/www/eclipse-cafe
    
    <Directory /var/www/eclipse-cafe>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

---

## 4️⃣ Despliegue con Docker

**Crear Dockerfile**
```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**Construir imagen**
```bash
docker build -t eclipse-cafe .
```

**Ejecutar contenedor**
```bash
docker run -p 80:80 eclipse-cafe
```

**Abre en el navegador**
```
http://localhost
```

---

## 5️⃣ Dominio personalizado

### Registrar dominio
1. Ve a un registrador (GoDaddy, Namecheap, etc.)
2. Busca tu dominio favorito
3. Compra el dominio

### Configurar DNS

**Para Netlify:**
1. En Netlify, ve a Domain settings
2. Copia los nameservers
3. En tu registrador, cambia los nameservers

**Para GitHub Pages:**
1. En tu repositorio, ve a Settings
2. Busca "Custom domain"
3. Ingresa tu dominio
4. En tu registrador, crea un CNAME apuntando a `tu-usuario.github.io`

**Para hosting compartido:**
1. En tu hosting, ve a Zone DNS
2. Crea un registro A apuntando a la IP del servidor
3. Espera 24-48 horas para que se propague

---

## 📋 Checklist pre-despliegue

Antes de publicar, verifica:

- [ ] Todos los archivos HTML están presentes
- [ ] La carpeta `images/` contiene todas las imágenes
- [ ] Los enlaces internos funcionan
- [ ] Los formularios tienen un destino (backend)
- [ ] Las fuentes Google se cargan correctamente
- [ ] Bootstrap se carga desde CDN
- [ ] Font Awesome se carga desde CDN
- [ ] El sitio es responsivo en móvil
- [ ] No hay errores en la consola (F12)
- [ ] Las imágenes tienen alt text

---

## 🔒 Seguridad

### HTTPS (SSL/TLS)

**Para Netlify**: Automático ✅
**Para GitHub Pages**: Automático ✅
**Para Vercel**: Automático ✅

**Para hosting compartido:**
1. Ve a tu panel de control
2. Busca "SSL/TLS"
3. Instala certificado Let's Encrypt (gratuito)

**Para VPS:**
```bash
# Instalar Certbot
sudo apt-get install certbot python3-certbot-nginx

# Obtener certificado
sudo certbot certonly --nginx -d tudominio.com

# Renovación automática
sudo systemctl enable certbot.timer
```

---

## 📊 Monitoreo

### Google Analytics
```html
<!-- Agregar antes de </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

### Google Search Console
1. Ve a https://search.google.com/search-console
2. Agrega tu sitio
3. Verifica la propiedad
4. Monitorea el rendimiento

---

## 🚀 Optimizaciones post-despliegue

### 1. Caché del navegador
```html
<!-- Agregar en .htaccess (Apache) -->
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/gif "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
</IfModule>
```

### 2. Compresión GZIP
```nginx
# En nginx.conf
gzip on;
gzip_types text/plain text/css text/javascript;
```

### 3. Minificación
- Los archivos HTML ya están optimizados
- Bootstrap desde CDN ya está minificado
- Font Awesome desde CDN ya está minificado

---

## 🆘 Solución de problemas

### Sitio no carga
- Verifica que todos los archivos estén en el servidor
- Comprueba los permisos de carpetas (755)
- Revisa los logs del servidor

### Imágenes no se ven
- Verifica la ruta de las imágenes
- Comprueba que la carpeta `images/` esté en el servidor
- Revisa los permisos de archivos (644)

### Estilos no se aplican
- Verifica conexión a internet (CDN)
- Limpia caché del navegador
- Comprueba la consola para errores CORS

### Formularios no funcionan
- Los formularios son solo HTML
- Necesitas conectarlos a un backend
- Usa servicios como Formspree, Basin, etc.

---

## 📞 Soporte de proveedores

| Proveedor | Soporte | Documentación |
|-----------|---------|---------------|
| Netlify | 24/7 | https://docs.netlify.com |
| GitHub Pages | Comunidad | https://pages.github.com |
| Vercel | 24/7 | https://vercel.com/docs |
| Namecheap | 24/7 | https://www.namecheap.com/support |

---

## 🎉 ¡Listo para publicar!

Tu sitio está completamente preparado para despliegue. Elige la opción que mejor se adapte a tus necesidades y ¡publica tu sitio!

**Recomendación**: Para comenzar, usa **Netlify** (gratuito, fácil y rápido).

---

**Última actualización**: 2024
**Framework**: Bootstrap 5.3.0
**Estado**: ✅ Listo para despliegue
