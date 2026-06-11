<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AHMED STORE | البراند الفخم</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #0d0d0d; margin: 0; padding: 15px; direction: rtl; text-align: right; color: #f5f5f5; }
        header { background: #000; padding: 40px 20px; text-align: center; border-bottom: 2px solid #ff7675; border-radius: 0 0 20px 20px; margin-bottom: 30px; }
        header h1 { margin: 0; font-size: 32px; font-weight: 900; letter-spacing: 2px; color: #fff; text-transform: uppercase; }
        header p { margin: 10px 0 0 0; font-size: 14px; color: #ff7675; font-weight: bold; }
        .container { max-width: 1000px; margin: auto; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 25px; margin-bottom: 40px; }
        .product-card { background: #16161a; border-radius: 16px; padding: 20px; text-align: center; box-shadow: 0 10px 20px rgba(0,0,0,0.5); border: 1px solid #242429; transition: all 0.4s ease; position: relative; overflow: hidden; }
        .product-card:hover { transform: translateY(-8px); border-color: #ff7675; box-shadow: 0 15px 30px rgba(255, 118, 117, 0.2); }
        .product-image { width: 100%; height: 240px; object-fit: cover; border-radius: 12px; background-color: #242429; display: flex; align-items: center; justify-content: center; font-size: 60px; margin-bottom: 20px; border: 1px solid #2d2d35; }
        .product-card h3 { margin: 0 0 10px 0; font-size: 20px; color: #fff; font-weight: 600; }
        .price { color: #ff7675; font-weight: 800; font-size: 22px; margin-bottom: 15px; }
        .options-row { display: flex; gap: 10px; margin-bottom: 15px; }
        .size-select, .qty-input { flex: 1; padding: 12px; border-radius: 8px; background: #242429; color: white; border: 1px solid #2d2d35; font-size: 14px; text-align: center; font-weight: bold; }
        .qty-input { max-width: 70px; }
        .btn-add { background: linear-gradient(135deg, #ff7675, #e17055); color: white; border: none; padding: 14px; border-radius: 8px; font-weight: bold; cursor: pointer; width: 100%; font-size: 16px; text-transform: uppercase; transition: 0.3s; }
        .btn-add:hover { background: #ff7675; letter-spacing: 1px; }
        .cart-section { background: #16161a; padding: 25px; border-radius: 16px; border: 1px solid #242429; box-shadow: 0 10px 25px rgba(0,0,0,0.5); margin-top: 40px; }
        .cart-section h2 { margin-top: 0; color: #fff; font-size: 22px; border-bottom: 2px solid #242429; padding-bottom: 15px; }
        .cart-item { display: flex; justify-content: space-between; align-items: center; background: #202024; padding: 15px; margin: 10px 0; border-radius: 8px; border-right: 4px solid #ff7675; }
        .user-form { margin-top: 25px; display: grid; grid-template-columns: 1fr 1fr; gap: 15px; border-top: 2px dashed #242429; padding-top: 25px; }
        .user-form input { grid-column: span 1; padding: 14px; border-radius: 8px; background: #242429; color: white; border: 1px solid #2d2d35; font-size: 15px; }
        .user-form input.full-width { grid-column: span 2; }
        .total-price { font-size: 24px; font-weight: 800; color: #2ecc71; text-align: left; margin-top: 25px; }
        .btn-checkout { background: linear-gradient(135deg, #2ecc71, #27ae60); color: white; border: none; padding: 16px; width: 100%; border-radius: 8px; font-size: 18px; font-weight: bold; margin-top: 20px; cursor: pointer; box-shadow: 0 5px 15px rgba(46,204,113,0.3); transition: 0.3s; }
        .btn-checkout:hover { background: #2ecc71; }
    </style>
</head>
<body>

    <header>
        <h1>AHMED STORE</h1>
        <p>PREMIUM CASUAL WEAR — المجموعة الحصرية</p>
    </header>

    <div class="container">
        <div class="grid">
            <div class="product-card">
                <div class="product-image">👕</div>
                <h3>تيشرت أوفر سايز أسود VIP</h3>
                <div class="price">250 جنيه</div>
                <div class="options-row">
                    <select id="size_1" class="size-select">
                        <option value="M">M</option><option value="L">L</option>
                        <option value="XL">XL</option><option value="XXL">XXL</option>
                    </select>
                    <input type="number" id="qty_1" class="qty-input" value="1" min="1">
                </div>
                <button class="btn-add" onclick="addToCart('تيشرت أوفر سايز أسود VIP', 250, 'size_1', 'qty_1')">إضافة للحقيبة 🛍️</button>
            </div>

            <div class="product-card">
                <div class="product-image">👖</div>
                <h3>بنطلون باجي كارجو زيتوني</h3>
                <div class="price">400 جنيه</div>
                <div class="options-row">
                    <select id="size_2" class="size-select">
                        <option value="30">30</option><option value="32">32</option>
                        <option value="34">34</option><option value="36">36</option>
                    </select>
                    <input type="number" id="qty_2" class="qty-input" value="1" min="1">
                </div>
                <button class="btn-add" onclick="addToCart('بنطلون باجي كارجو زيتوني', 400, 'size_2', 'qty_2')">إضافة للحقيبة 🛍️</button>
            </div>

            <div class="product-card">
                <div class="product-image">🧥</div>
                <h3>جاكيت جينز زيتي هودي</h3>
                <div class="price">550 جنيه</div>
                <div class="options-row">
                    <select id="size_3" class="size-select">
                        <option value="L">L</option><option value="XL">XL</option>
                        <option value="XXL">XXL</option>
                    </select>
                    <input type="number" id="qty_3" class="qty-input" value="1" min="1">
                </div>
                <button class="btn-add" onclick="addToCart('جاكيت جينز زيتي هودي', 550, 'size_3', 'qty_3')">إضافة للحقيبة 🛍️</button>
            </div>
        </div>

        <div class="cart-section">
            <h2>🛒 ملخص حقيبة التسوق:</h2>
            <div id="cart-items-container">
                <p style="color: #7f8c8d; text-align: center; margin: 20px 0;">الحقيبة فارغة تماماً الآن.</p>
            </div>

            <div class="user-form">
                <input type="text" id="user_name" placeholder="اسم المستلم بالكامل">
                <input type="tel" id="user_phone" placeholder="رقم الموبايل">
                <input type="text" id="user_address" class="full-width" placeholder="عنوان الشحن بالتفصيل (المحافظة / المركز / الشارع)">
            </div>

            <div class="total-price">الحساب الإجمالي: <span id="cart-total">0</span> جنيه</div>
            <button class="btn-checkout" onclick="sendToWhatsapp()">🚀 تأكيد الشحن وإرسال عبر الواتساب</button>
        </div>
    </div>

    <script>
        let cart = [];
        let total = 0;

        function addToCart(name, price, sizeId, qtyId) {
            let size = document.getElementById(sizeId).value;
            let qty = parseInt(document.getElementById(qtyId).value);
            if (isNaN(qty) || qty < 1) qty = 1;
            let itemCost = price * qty;
            cart.push({ name: name, price: price, size: size, qty: qty, totalCost: itemCost });
            total += itemCost;
            updateCartUI();
        }

        function updateCartUI() {
            let container = document.getElementById('cart-items-container');
            let totalSpan = document.getElementById('cart-total');
            container.innerHTML = "";
            cart.forEach((item) => {
                container.innerHTML += `
                    <div class="cart-item">
                        <span>🔥 <b>${item.name}</b> (مقاس: ${item.size}) × ${item.qty} حتة</span>
                        <span style="font-weight:bold; color:#ff7675;">${item.totalCost} جنيه</span>
                    </div>
                `;
            });
            totalSpan.innerText = total;
        }

        function sendToWhatsapp() {
            let name = document.getElementById('user_name').value.trim();
            let phone = document.getElementById('user_phone').value.trim();
            let address = document.getElementById('user_address').value.trim();

            if (cart.length === 0) {
                alert("الحقيبة فارغة! نقي هدومك الأول."); return;
            }
            if (!name || !phone || !address) {
                alert("يا بطل، لازم تملى بيانات الشحن الأول!"); return;
            }

            let message = `📦 *أوردر جديد من براند AHMED STORE* 📦\n\n`;
            message += `👤 *بيانات العميل:*\n`;
            message += `- الاسم: ${name}\n`;
            message += `- التليفون: ${phone}\n`;
            message += `- العنوان: ${address}\n\n`;
            message += `👕 *المنتجات المطلوبة:*\n`;
            
            cart.forEach((item, index) => {
                message += `${index + 1}. ${item.name} [مقاس: ${item.size}] [الكمية: ${item.qty}] -> بسعر: ${item.totalCost} ج\n`;
            });
            
            message += `\n💰 *الحساب الإجمالي للمشتريات:* ${total} جنيه\n`;
            message += `_شكراً لتسوقكم من متجرنا!_`;

            let encodedMessage = encodeURIComponent(message);
            // تم تعديل السطر بالأسفل برقمك الجديد بنجاح!
            window.open(`https://wa.me/201034896211?text=${encodedMessage}`);
        }
    </script>

</body>
</html>
