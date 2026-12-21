<!DOCTYPE html>  
<html lang="uz">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
  <title>UzDonatShop — Free Fire Almaz</title>  
  <script src="https://telegram.org"></script>  
  <style>  
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }  
    body { background-color: #0b0e14; color: #ffffff; padding: 16px; padding-bottom: 100px; }  
    .id-box { background: #141923; border: 1px solid #222a38; border-radius: 14px; padding: 14px; margin-bottom: 16px; }  
    .id-label { font-size: 13px; color: #8a94a6; margin-bottom: 8px; display: block; }  
    .id-input { width: 100%; background: #0b0e14; border: 1px solid #2a3447; border-radius: 10px; padding: 12px; color: #fff; font-size: 16px; outline: none; }  
    .id-input:focus { border-color: #38bdf8; }  
    .tabs { display: flex; gap: 10px; margin-bottom: 18px; }  
    .tab-btn { flex: 1; background: #141923; border: 1px solid #222a38; color: #94a3b8; padding: 12px; border-radius: 25px; font-size: 15px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 6px; transition: 0.2s; }  
    .tab-btn.active { background: #38bdf8; color: #0b0e14; border-color: #38bdf8; }  
    .section-title { font-size: 18px; font-weight: 700; margin-bottom: 14px; }  
    .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }  
    .card { background: #141923; border: 1px solid #222a38; border-radius: 16px; padding: 14px; position: relative; display: flex; flex-direction: column; justify-content: space-between; }  
    .badge { position: absolute; top: 10px; left: 10px; background: #ef4444; color: #fff; font-size: 11px; font-weight: 700; padding: 3px 7px; border-radius: 6px; }  
    .icon-wrap { height: 70px; display: flex; align-items: center; justify-content: center; font-size: 40px; margin-top: 12px; margin-bottom: 8px; }  
    .pkg-name { font-size: 14px; font-weight: 600; color: #f1f5f9; margin-bottom: 6px; }  
    .pkg-price { font-size: 15px; font-weight: 700; color: #38bdf8; margin-bottom: 12px; }  
    .old-price { font-size: 12px; color: #64748b; text-decoration: line-through; margin-left: 4px; font-weight: 400; }  
    .add-btn { width: 100%; background: #1e2636; border: none; color: #fff; padding: 10px; border-radius: 10px; font-size: 18px; font-weight: 600; cursor: pointer; }  
    .qty-controls { display: flex; align-items: center; justify-content: space-between; background: #1e2636; border-radius: 10px; padding: 4px 10px; }  
    .qty-btn { background: none; border: none; color: #38bdf8; font-size: 20px; font-weight: 700; padding: 4px 8px; cursor: pointer; }  
    .qty-val { font-size: 15px; font-weight: 700; }  
    .cart-bar { position: fixed; bottom: 0; left: 0; right: 0; background: #141923; border-top: 1px solid #222a38; padding: 14px 16px; display: flex; align-items: center; justify-content: space-between; z-index: 100; }  
    .total-text { font-size: 12px; color: #94a3b8; }  
    .total-sum { font-size: 18px; font-weight: 700; color: #fff; }  
    .buy-btn { background: #38bdf8; color: #0b0e14; border: none; padding: 12px 22px; border-radius: 12px; font-size: 15px; font-weight: 700; cursor: pointer; }  
    .modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.8); z-index: 200; align-items: center; justify-content: center; padding: 16px; }  
    .modal-content { background: #141923; border: 1px solid #2a3447; border-radius: 18px; padding: 20px; width: 100%; max-width: 400px; }  
    .modal-title { font-size: 18px; font-weight: 700; margin-bottom: 12px; color: #38bdf8; }  
    .card-box { background: #0b0e14; border: 1px dashed #38bdf8; border-radius: 12px; padding: 12px; margin: 12px 0; text-align: center; }  
    .card-num { font-size: 17px; font-weight: 700; letter-spacing: 1px; color: #fff; margin-bottom: 4px; user-select: all; }  
    .card-owner { font-size: 12px; color: #94a3b8; }  
    .copy-btn { background: #1e2636; color: #38bdf8; border: none; padding: 8px 14px; border-radius: 8px; font-size: 13px; font-weight: 600; margin-top: 8px; cursor: pointer; }  
    .order-summary { font-size: 13px; color: #cbd5e1; line-height: 1.5; margin-bottom: 14px; background: #0b0e14; padding: 10px; border-radius: 10px; }  
    .close-btn { width: 100%; background: #38bdf8; color: #0b0e14; border: none; padding: 12px; border-radius: 12px; font-size: 15px; font-weight: 700; cursor: pointer; margin-top: 6px; }  
    .cancel-btn { width: 100%; background: transparent; color: #94a3b8; border: none; padding: 10px; font-size: 14px; cursor: pointer; }  
  </style>  
</head>  
<body>  
  
  <div class="id-box">  
    <label class="id-label">Free Fire ID raqamingiz</label>  
    <input type="number" id="playerId" class="id-input" placeholder="Masalan: 1234567890">  
  </div>  
  
  <div class="tabs">  
    <button class="tab-btn active" onclick="switchTab('diamonds', this)">💎 Olmoslar</button>  
    <button class="tab-btn" onclick="switchTab('vouchers', this)">🎫 Vaucherlar</button>  
  </div>  
  
  <div class="section-title">Paketni tanlang</div>  
  <div class="grid" id="productsGrid"></div>  
  
  <div class="cart-bar" id="cartBar" style="display: none;">  
    <div>  
      <div class="total-text">Jami to'lov:</div>  
      <div class="total-sum" id="totalSum">0 so'm</div>  
    </div>  
    <button class="buy-btn" onclick="openCheckout()">Sotib olish</button>  
  </div>  
  
  <div class="modal" id="checkoutModal">  
    <div class="modal-content">  
      <div class="modal-title">💳 To'lovni amalga oshiring</div>  
      <div class="order-summary" id="orderDetails"></div>  
      <div class="card-box">  
        <div class="card-num" id="visaNum">4466136952247881</div>  
        <div class="card-owner">VISA • NAZOKATKHON ABDURAIMOVA</div>  
        <button class="copy-btn" onclick="copyCard()">📋 Kartani nusxalash</button>  
      </div>  
      <p style="font-size: 12px; color: #94a3b8; margin-bottom: 12px; line-height: 1.4;">  
        1. Yuqoridagi Visa kartaga ko'rsatilgan summani o'tkazing.<br>  
        2. To'lov chekini skrinshot qiling.<br>  
        3. Pastdagi tugmani bosib, botdagi <b>«Chek yuborish»</b> bo'limiga chekni yuboring.  
      </p>  
      <button class="close-btn" onclick="finishOrder()">✅ To'lov qildim (Botga qaytish)</button>  
      <button class="cancel-btn" onclick="closeModal()">Bekor qilish</button>  
    </div>  
  </div>  
  
<script>  
  const tg = window.Telegram.WebApp;  
  tg.expand();  
  
  const products = {  
    diamonds: [  
      { id: 'd110', name: '110 Diamonds', price: 11000, old: '13 000', discount: '-15%', icon: '💎' },  
      { id: 'd341', name: '341 Diamonds', price: 33100, old: '38 000', discount: '-13%', icon: '💎' },  
      { id: 'd572', name: '572 Diamonds', price: 53600, old: '60 000', discount: '-11%', icon: '🧰' },  
      { id: 'd1166', name: '1166 Diamonds', price: 107500, old: '120 000', discount: '-10%', icon: '📦' },  
      { id: 'd2398', name: '2398 Diamonds', price: 214900, old: '240 000', discount: '-10%', icon: '🎁' },  
      { id: 'd6160', name: '6160 Diamonds', price: 535200, old: '550 000', discount: '-3%', icon: '👑' }  
    ],  
    vouchers: [  
      { id: 'vlite', name: 'Weekly Lite', price: 5200, old: '10 000', discount: '-48%', icon: '🎟️' },  
      { id: 'vweek', name: 'Weekly Membership', price: 21700, old: '27 000', discount: '-20%', icon: '🎫' },  
      { id: 'vmonth', name: 'Monthly Membership', price: 77500, old: '109 000', discount: '-29%', icon: '🏆' }  
    ]  
  };  
  
  let currentTab = 'diamonds';  
  let cart = {};  
  
  function formatPrice(num) {  
    return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, " ") + " so'm";  
  }  
  
  function switchTab(tab, btn) {  
    currentTab = tab;  
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));  
    btn.classList.add('active');  
    renderProducts();  
  }  
  
  function renderProducts() {  
    const grid = document.getElementById('productsGrid');  
    grid.innerHTML = '';  
    products[currentTab].forEach(p => {  
      const qty = cart[p.id] || 0;  
      const card = document.createElement('div');  
      card.className = 'card';  
      card.innerHTML = `  
        <span class="badge">${p.discount}</span>  
        <div class="icon-wrap">${p.icon}</div>  
        <div>  
          <div class="pkg-name">${p.name}</div>  
          <div class="pkg-price">${formatPrice(p.price)} <span class="old-price">${p.old}</span></div>  
          ${qty === 0   
            ? `<button class="add-btn" onclick="updateQty('${p.id}', 1)">+</button>`  
            : `<div class="qty-controls">  
                 <button class="qty-btn" onclick="updateQty('${p.id}', -1)">−</button>  
                 <span class="qty-val">${qty}</span>  
                 <button class="qty-btn" onclick="updateQty('${p.id}', 1)">+</button>  
               </div>`  
          }  
        </div>  
      `;  
      grid.appendChild(card);  
    });  
  }  
  
  function updateQty(id, delta) {  
    cart[id] = (cart[id] || 0) + delta;  
    if (cart[id] <= 0) delete cart[id];  
    renderProducts();  
    updateCartBar();  
  }  
  
  function updateCartBar() {  
    let total = 0;  
    const all = [...products.diamonds, ...products.vouchers];  
    for (let id in cart) {  
      const item = all.find(p => p.id === id);  
      if (item) total += item.price * cart[id];  
    }  
    const bar = document.getElementById('cartBar');  
    if (total > 0) {  
      bar.style.display = 'flex';  
      document.getElementById('totalSum').innerText = formatPrice(total);  
    } else {  
      bar.style.display = 'none';  
    }  
  }  
  
  function openCheckout() {  
    const pid = document.getElementById('playerId').value.trim();  
    if (!pid) {  
      alert("Iltimos, avval Free Fire ID raqamingizni kiriting!");  
      document.getElementById('playerId').focus();  
      return;  
    }  
  
    let total = 0;  
    let itemsList = [];  
    const all = [...products.diamonds, ...products.vouchers];  
    for (let id in cart) {  
      const item = all.find(p => p.id === id);  
