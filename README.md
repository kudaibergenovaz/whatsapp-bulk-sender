# Клонируйте репозиторий
git clone https://github.com/kudaibergenovaz/whatsapp-bulk-sender
cd whatsapp-bulk-sender

# Инициализируйте Node.js проект
npm init -y

# Установите Vite и зависимости
npm install vite @vitejs/plugin-react react react-dom qrcode.react lucide-react

# Установите dev зависимости
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Создайте структуру проекта
mkdir -p src/components public
