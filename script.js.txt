// ===== НАЛАШТУВАННЯ TELEGRAM БОТА =====
// ВСТАВЬ СВОЄ ЗНАЧЕННЯ СЮДИ:
const TELEGRAM_BOT_TOKEN = '7158887428:AAH7j-uUFJKV2xqGci6hUaMm3ycznVQ6Q1I'; // Замініш на свій токен (наприклад: 123456789:ABCdefGHIjklMNOpqrsTUVwxyz)
const TELEGRAM_CHAT_ID = '6338092457'; // Замініш на свій ID (наприклад: 987654321)

// Товари в каталозі
const products = [
    { id: 1, name: 'Товар 1', description: 'Якісний товар', price: 500, oldPrice: 750, discount: 33, emoji: '📱' },
    { id: 2, name: 'Товар 2', description: 'Популярний вибір', price: 300, oldPrice: 400, discount: 25, emoji: '💻' },
    { id: 3, name: 'Товар 3', description: 'Бестселер', price: 800, oldPrice: 1000, discount: 20, emoji: '🎧' },
    { id: 4, name: 'Пукікакі', description: 'Новинка!', price: 12345, oldPrice: null, discount: null, emoji: '🍰' }
];

let cart = [];

// Ініціалізація
document.addEventListener('DOMContentLoaded', () => {
    renderProducts();
    loadCart();
});

// Рендер товарів
function renderProducts() {
    const grid = document.getElementById('products-grid');
    grid.innerHTML = '';
    
    products.forEach((product, index) => {
        const card = document.createElement('div');
        card.className = 'product-card';
        card.style.animationDelay = `${index * 0.1}s`;
        
        let discountHTML = '';
        if (product.discount) {
            discountHTML = `<span class="discount-badge">-${product.discount}%</span>`;
        }
        
        let priceHTML = `<span class="price">${product.price} грн</span>`;
        if (product.oldPrice) {
            priceHTML = `<span class="price old">${product.oldPrice} грн</span>` + priceHTML;
        }
        
        card.innerHTML = `
            <div class="product-image">${product.emoji}</div>
            <div class="product-info">
                <div class="product-name">${product.name}</div>
                <div class="product-description">${product.description}</div>
                <div class="price-section">
                    <div>${priceHTML}</div>
                    ${discountHTML}
                </div>
                <button class="btn-add-cart" onclick="addToCart(${product.id})">Додати в кошик</button>
            </div>
        `;
        
        grid.appendChild(card);
    });
}

// Додати в кошик
function addToCart(productId) {
    const product = products.find(p => p.id === productId);
    const existingItem = cart.find(item => item.id === productId);
    
    if (existingItem) {
        existingItem.quantity++;
    } else {
        cart.push({ ...product, quantity: 1 });
    }
    
    updateCart();
    
    // Анімація
    const btn = event.target;
    btn.textContent = '✓ Додано!';
    setTimeout(() => {
        btn.textContent = 'Додати в кошик';
    }, 1500);
}

// Оновити кошик
function updateCart() {
    saveCart();
    document.getElementById('cart-count').textContent = cart.length;
    renderCartItems();
}

// Рендер товарів у кошику
function renderCartItems() {
    const cartItems = document.getElementById('cart-items');
    let total = 0;
    
    if (cart.length === 0) {
        cartItems.innerHTML = '<p style="text-align: center; color: #999;">Ваш кошик порожній</p>';
    } else {
        cartItems.innerHTML = cart.map(item => {
            const itemTotal = item.price * item.quantity;
            total += itemTotal;
            return `
                <div class="cart-item">
                    <div class="cart-item-info">
                        <div class="cart-item-name">${item.name}</div>
                        <div class="cart-item-price">${item.price} грн × ${item.quantity}</div>
                    </div>
                    <button class="remove-item" onclick="removeFromCart(${item.id})">×</button>
                </div>
            `;
        }).join('');
    }
    
    document.getElementById('total-price').textContent = total + ' грн';
}

// Видалити з кошика
function removeFromCart(productId) {
    cart = cart.filter(item => item.id !== productId);
    updateCart();
}

// Сохранити кошик
function saveCart() {
    // Дані зберігаються в пам'яті
}

// Завантажити кошик
function loadCart() {
    cart = [];
    updateCart();
}

// Відкрити/закрити кошик
function toggleCart() {
    const sidebar = document.getElementById('cart-sidebar');
    sidebar.classList.toggle('active');
}

// Перейти до оплати
function checkout() {
    if (cart.length === 0) {
        alert('Кошик порожній!');
        return;
    }
    
    openModal('auth-modal');
    toggleCart();
}

// Відправити замовлення
function submitOrder() {
    const fullName = document.getElementById('full-name').value;
    const phone = document.getElementById('phone').value;
    const email = document.getElementById('email').value;
    const address = document.getElementById('address').value;
    const paymentMethod = document.getElementById('payment-method').value;
    
    if (!fullName || !phone || !email || !address || !paymentMethod) {
        alert('Заповніть усі поля!');
        return;
    }
    
    // Формування замовлення
    let orderText = `📦 <b>НОВЕ ЗАМОВЛЕННЯ</b>\n\n`;
    orderText += `👤 <b>ПІБ:</b> ${fullName}\n`;
    orderText += `📱 <b>Телефон:</b> ${phone}\n`;
    orderText += `📧 <b>Email:</b> ${email}\n`;
    orderText += `📍 <b>Адреса:</b> ${address}\n`;
    orderText += `💳 <b>Спосіб оплати:</b> ${paymentMethod === 'nova_poshta' ? 'При отриманні на новій пошті' : 'Наперед на карту'}\n\n`;
    orderText += `<b>Товари:</b>\n`;
    
    let total = 0;
    cart.forEach(item => {
        const itemTotal = item.price * item.quantity;
        total += itemTotal;
        orderText += `• ${item.name} - ${item.price} грн × ${item.quantity} = ${itemTotal} грн\n`;
    });
    
    orderText += `\n💰 <b>Сума замовлення:</b> ${total} грн`;
    
    // Відправити в Telegram
    sendToTelegram(orderText);
    
    // Очистити форму
    document.getElementById('auth-form').reset();
    closeModal('auth-modal');
    cart = [];
    updateCart();
    alert('✅ Замовлення успішно оформлено! Дякуємо за покупку!');
}

// Відправити повідомлення в Telegram
function sendToTelegram(message) {
    if (!TELEGRAM_BOT_TOKEN || TELEGRAM_BOT_TOKEN === 'YOUR_BOT_TOKEN_HERE') {
        console.warn('⚠️ Telegram API не налаштований. Вставте TELEGRAM_BOT_TOKEN та TELEGRAM_CHAT_ID');
        console.log('Текст замовлення:\n' + message);
        return;
    }
    
    const apiUrl = `https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage`;
    
    fetch(apiUrl, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            chat_id: TELEGRAM_CHAT_ID,
            text: message,
            parse_mode: 'HTML'
        })
    })
    .then(response => response.json())
    .then(data => {
        if (data.ok) {
            console.log('✅ Замовлення відправлено в Telegram');
        } else {
            console.error('❌ Помилка Telegram:', data.description);
        }
    })
    .catch(error => console.error('❌ Помилка:', error));
}

// Модальні вікна
function openModal(modalId) {
    const modal = document.getElementById(modalId);
    modal.classList.add('active');
}

function closeModal(modalId) {
    const modal = document.getElementById(modalId);
    modal.classList.remove('active');
}

// Закрити модаль при клацанні поза ней
window.onclick = (event) => {
    const modal = document.getElementById('auth-modal');
    if (event.target === modal) {
        closeModal('auth-modal');
    }
};