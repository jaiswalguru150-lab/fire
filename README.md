<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guru Kirana Billing App</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
        }
    </script>
    <style>
        /* PDF rendering container kept off-screen instead of display:none to prevent blank pages */
        #pdf-container {
            position: absolute;
            left: -9999px;
            top: 0;
            width: 650px; /* Standard invoice width */
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-900 dark:bg-gray-900 dark:text-white transition-colors duration-200 min-h-screen pb-10">

    <header class="bg-blue-600 dark:bg-blue-800 text-white p-4 shadow-md flex justify-between items-center">
        <div>
            <h1 class="text-2xl font-bold flex items-center gap-2">
                🏪 <span id="shop-name-display">गुरु किराना स्टोर</span>
            </h1>
            <p class="text-xs" id="shop-contact-display">📞 9876543210 | 📍 मेन बाज़ार</p>
        </div>
        <button onclick="toggleDarkMode()" class="bg-gray-800 dark:bg-gray-200 text-white dark:text-black px-3 py-1.5 rounded-lg text-sm font-semibold shadow">
            🌓 मोड बदलें
        </button>
    </header>

    <main class="max-w-4xl mx-auto p-4 grid grid-cols-1 md:grid-cols-2 gap-6">
        
        <section class="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-md">
            <h2 class="text-xl font-bold mb-4 text-blue-600 dark:text-blue-400 border-b pb-2 flex justify-between items-center">
                🧾 बिलिंग काउंटर
                <button onclick="clearBill()" class="text-xs bg-red-500 text-white px-2 py-1 rounded hover:bg-red-600">🔄 New Bill</button>
            </h2>

            <div class="mb-3 text-xs flex justify-between font-bold text-gray-500 dark:text-gray-400">
                <span>बिल नंबर: #<span id="bill-no-display">1001</span></span>
                <span>पेमेंट: 
                    <select id="bill-payment-status" class="bg-transparent border border-gray-300 dark:border-gray-600 rounded px-1 py-0.5">
                        <option value="Paid" class="text-black">Paid</option>
                        <option value="Pending" class="text-black">Pending</option>
                    </select>
                </span>
            </div>

            <div class="grid grid-cols-2 gap-2 mb-4">
                <div>
                    <label class="block text-xs font-bold mb-1">ग्राहक का नाम</label>
                    <input type="text" id="cust-name" placeholder="नाम लिखें" class="w-full p-2 border rounded dark:bg-gray-700 dark:border-gray-600">
                </div>
                <div>
                    <label class="block text-xs font-bold mb-1">मोबाइल नंबर</label>
                    <input type="text" id="cust-phone" placeholder="नंबर दर्ज करें" class="w-full p-2 border rounded dark:bg-gray-700 dark:border-gray-600">
                </div>
            </div>

            <div class="mb-4 bg-gray-50 dark:bg-gray-700 p-3 rounded relative">
                <div class="mb-2 relative">
                    <label class="block text-xs font-bold mb-1 text-blue-600 dark:text-blue-400">🔍 बिल के लिए प्रोडक्ट खोजें (कीबोर्ड सपोर्ट उपलब्ध)</label>
                    <input type="text" id="bill-search-input" oninput="filterBillSearch()" onkeydown="handleSearchKeydown(event)" placeholder="टाइप करें (उदा. पारले)..." class="w-full p-2 border rounded dark:bg-gray-800 dark:border-gray-600 text-sm">
                    
                    <div id="bill-search-results" class="hidden absolute left-0 right-0 mt-1 bg-white dark:bg-gray-800 border dark:border-gray-600 rounded shadow-xl max-h-48 overflow-y-auto z-50 text-sm">
                    </div>
                </div>

                <label class="block text-xs font-bold mb-1">प्रोडक्ट चुनें</label>
                <select id="bill-product-select" class="w-full p-2 border rounded mb-2 dark:bg-gray-800 dark:border-gray-600 text-sm">
                </select>
                <div class="flex gap-2">
                    <input type="number" id="bill-qty" value="1" min="1" class="w-20 p-2 border rounded dark:bg-gray-800 dark:border-gray-600 text-center">
                    <button onclick="addToBill()" class="flex-1 bg-green-600 text-white font-bold rounded hover:bg-green-700 text-sm">➕ बिल में जोड़ें</button>
                </div>
            </div>

            <div class="overflow-x-auto">
                <table class="w-full text-left text-sm">
                    <thead>
                        <tr class="border-b dark:border-gray-700">
                            <th class="py-2">आइटम</th>
                            <th class="py-2 text-center">मात्रा</th>
                            <th class="py-2 text-right">कुल कीमत</th>
                        </tr>
                    </thead>
                    <tbody id="bill-items-body">
                    </tbody>
                </table>
            </div>

            <div class="mt-4 pt-4 border-t dark:border-gray-700 flex justify-between items-center font-bold text-lg text-green-600 dark:text-green-400">
                <span>Grand Total:</span>
                <span>₹<span id="grand-total">0.00</span></span>
            </div>

            <div class="mt-4 grid grid-cols-2 gap-2">
                <button onclick="printBill()" class="bg-blue-600 text-white p-3 rounded-lg font-bold text-center hover:bg-blue-700">🖨️ Print Bill</button>
                <button onclick="shareWhatsApp()" class="bg-green-500 text-white p-3 rounded-lg font-bold text-center hover:bg-green-600">💬 WhatsApp</button>
            </div>
        </section>

        <div class="space-y-6">
            
            <section class="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-md">
                <h2 class="text-xl font-bold mb-4 text-amber-600 dark:text-amber-400 border-b pb-2">📦 स्टॉक और सर्च</h2>
                <input type="text" id="search-input" onkeyup="renderProducts()" placeholder="🔍 प्रोडक्ट का नाम खोजें..." class="w-full p-2 border rounded mb-4 dark:bg-gray-700 dark:border-gray-600">
                
                <div id="stock-list" class="space-y-2 max-h-64 overflow-y-auto pr-1">
                </div>
            </section>

            <section class="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-md border-2 border-red-200 dark:border-red-900">
                <h2 class="text-xl font-bold mb-3 text-red-600 dark:text-red-400 flex justify-between items-center">
                    <span class="flex items-center gap-1">🔐 एडमिन पैनल <span class="text-xs font-normal text-gray-500">(मैनेजमेंट)</span></span>
                    <button id="cancel-edit-btn" onclick="resetAdminForm()" class="hidden text-xs bg-gray-500 text-white px-2 py-1 rounded hover:bg-gray-600">Cancel Edit</button>
                </h2>
                
                <div class="space-y-2 text-xs">
                    <input type="hidden" id="admin-pid">
                    
                    <div class="grid grid-cols-3 gap-2 items-end">
                        <div class="col-span-2">
                            <label class="block mb-1 font-semibold">प्रोडक्ट का नाम</label>
                            <input type="text" id="admin-pname" class="w-full p-2 border rounded dark:bg-gray-700 dark:border-gray-600">
                        </div>
                        <div>
                            <label class="block mb-1 font-semibold">कैटेगरी</label>
                            <input type="text" id="admin-pcat" placeholder="मसाले/बिस्किट" class="w-full p-2 border rounded dark:bg-gray-700 dark:border-gray-600">
                        </div>
                    </div>

                    <div class="grid grid-cols-2 gap-2">
                        <div>
                            <label class="block mb-1 font-semibold">रेट (₹)</label>
                            <input type="number" id="admin-prate" class="w-full p-2 border rounded dark:bg-gray-700 dark:border-gray-600">
                        </div>
                        <div>
                            <label class="block mb-1 font-semibold">स्टॉक (Qty)</label>
                            <input type="number" id="admin-pstock" class="w-full p-2 border rounded dark:bg-gray-700 dark:border-gray-600">
                        </div>
                    </div>

                    <div>
                        <label class="block mb-1 font-semibold">प्रोडक्ट फोटो (Upload Image)</label>
                        <div class="flex items-center gap-2">
                            <input type="file" id="admin-pimage" accept="image/*" onchange="previewImage(event)" class="w-full p-1 border rounded dark:bg-gray-700 dark:border-gray-600 text-xs">
                            <img id="image-preview" src="https://placehold.co/50x50?text=No+Img" class="w-10 h-10 object-cover rounded border" alt="Preview">
                        </div>
                    </div>

                    <button id="admin-submit-btn" onclick="saveProduct()" class="w-full mt-2 bg-red-600 text-white p-2.5 rounded font-bold text-sm hover:bg-red-700">💾 प्रोडक्ट जोड़ें</button>
                </div>
            </section>

        </div>
    </main>

    <section class="max-w-4xl mx-auto px-4 mt-6">
        <div class="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-md">
            <h2 class="text-xl font-bold mb-4 text-purple-600 dark:text-purple-400 border-b pb-2 flex justify-between items-center">
                <span>📜 बिल इतिहास (Bill History)</span>
            </h2>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-4">
                <input type="text" id="history-search" onkeyup="renderBillHistory()" placeholder="🔍 नाम, मोबाइल या बिल नंबर से खोजें..." class="p-2 border rounded dark:bg-gray-700 dark:border-gray-600 text-sm">
                <input type="date" id="history-date-search" onchange="renderBillHistory()" class="p-2 border rounded dark:bg-gray-700 dark:border-gray-600 text-sm">
            </div>

            <div class="overflow-x-auto max-h-96">
                <table class="w-full text-left text-xs sm:text-sm">
                    <thead>
                        <tr class="border-b dark:border-gray-700 bg-gray-50 dark:bg-gray-900">
                            <th class="p-2">बिल #</th>
                            <th class="p-2">दिनांक & समय</th>
                            <th class="p-2">ग्राहक</th>
                            <th class="p-2 text-right">टोटल</th>
                            <th class="p-2 text-center">स्टेटस</th>
                            <th class="p-2 text-center">एक्शन</th>
                        </tr>
                    </thead>
                    <tbody id="history-items-body">
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <div id="bill-view-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center hidden">
        <div class="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-xl max-w-lg w-full m-4 max-h-[85vh] overflow-y-auto">
            <div class="flex justify-between items-center border-b pb-2 mb-4">
                <h3 class="text-lg font-bold text-blue-600 dark:text-blue-400">🧾 बिल का विवरण</h3>
                <button onclick="closeBillModal()" class="text-gray-500 hover:text-gray-700 font-bold text-xl">&times;</button>
            </div>
            <div id="modal-bill-details" class="text-sm space-y-4">
                </div>
            <div class="mt-6 flex justify-end gap-2 border-t pt-4">
                <button onclick="closeBillModal()" class="bg-gray-500 text-white px-4 py-2 rounded font-semibold text-xs hover:bg-gray-600">बंद करें</button>
            </div>
        </div>
    </div>

    <div id="pdf-container"></div>

    <div id="toast" class="fixed bottom-5 right-5 hidden bg-gray-800 text-white px-4 py-3 rounded-lg shadow-lg text-sm items-center gap-2 transition-all z-50"></div>

    <script>
        const defaultImg = "https://placehold.co/50x50?text=Item";

        let products = JSON.parse(localStorage.getItem('kirana_products')) || [
            { id: 1, name: "पारले-जी बिस्कुट", rate: 10, stock: 24, category: "बिस्किट", image: defaultImg },
            { id: 2, name: "एवरेस्ट गरम मसाला", rate: 55, stock: 4, category: "मसाले", image: defaultImg },
            { id: 3, name: "कोका कोला 500ml", rate: 40, stock: 0, category: "ड्रिंक", image: defaultImg }
        ];

        let currentBill = [];
        let uploadedImageBase64 = defaultImg;
        let currentBillNumber = localStorage.getItem('kirana_last_bill_no') ? parseInt(localStorage.getItem('kirana_last_bill_no')) + 1 : 1001;
        
        let billHistory = JSON.parse(localStorage.getItem('kirana_bill_history')) || [];
        let activeSearchIndex = -1;

        function saveToStorage() {
            localStorage.setItem('kirana_products', JSON.stringify(products));
        }

        function saveHistoryToStorage() {
            localStorage.setItem('kirana_bill_history', JSON.stringify(billHistory));
        }

        function showAlert(message, isError = false) {
            const toast = document.getElementById('toast');
            toast.innerText = message;
            toast.className = `fixed bottom-5 right-5 flex p-4 rounded-lg shadow-lg text-sm text-white font-bold ${isError ? 'bg-red-600' : 'bg-green-600'} z-50`;
            setTimeout(() => toast.classList.add('hidden'), 3000);
        }

        function previewImage(event) {
            const reader = new FileReader();
            reader.onload = function() {
                uploadedImageBase64 = reader.result;
                document.getElementById('image-preview').src = reader.result;
            }
            if (event.target.files[0]) {
                reader.readAsDataURL(event.target.files[0]);
            }
        }

        function renderProducts() {
            const searchVal = document.getElementById('search-input').value.toLowerCase();
            const stockList = document.getElementById('stock-list');
            const selectDropdown = document.getElementById('bill-product-select');
            
            stockList.innerHTML = '';
            const currentSelectedValue = selectDropdown.value;
            selectDropdown.innerHTML = '<option value="">--प्रोडक्ट चुनें--</option>';

            products.forEach(p => {
                if(p.name.toLowerCase().includes(searchVal)) {
                    let stockBadge = "";
                    if(p.stock === 0) {
                        stockBadge = `<span class="bg-red-100 text-red-800 text-xs font-semibold px-2 py-0.5 rounded dark:bg-red-950 dark:text-green-300">Out of Stock</span>`;
                    } else if(p.stock >= 1 && p.stock <= 5) {
                        stockBadge = `<span class="bg-amber-100 text-amber-800 text-xs font-semibold px-2 py-0.5 rounded dark:bg-amber-950 dark:text-amber-300">Low Stock Alert</span>`;
                    } else {
                        stockBadge = `<span class="bg-green-100 text-green-800 text-xs font-semibold px-2 py-0.5 rounded dark:bg-green-950 dark:text-green-300">स्टॉक: ${p.stock}</span>`;
                    }

                    stockList.innerHTML += `
                        <div class="flex justify-between items-center p-2 bg-gray-50 dark:bg-gray-700 rounded border border-gray-200 dark:border-gray-600 text-sm">
                            <div class="flex items-center gap-2">
                                <img src="${p.image || defaultImg}" class="w-8 h-8 object-cover rounded shadow-sm border">
                                <div><strong>${p.name}</strong> <span class="text-xs text-gray-500">(${p.category})</span></div>
                            </div>
                            <div class="flex items-center gap-3">
                                <div class="text-right flex flex-col items-end">
                                    <span>₹${p.rate}</span> 
                                    ${stockBadge}
                                </div>
                                <div class="flex gap-1">
                                    <button onclick="editProduct(${p.id})" class="bg-blue-500 text-white p-1 rounded hover:bg-blue-600 text-xs">✏️</button>
                                    <button onclick="deleteProduct(${p.id})" class="bg-red-500 text-white p-1 rounded hover:bg-red-600 text-xs">🗑️</button>
                                </div>
                            </div>
                        </div>
                    `;
                }

                let disableAttr = p.stock === 0 ? "disabled class='text-gray-400'" : "";
                selectDropdown.innerHTML += `<option value="${p.id}" ${disableAttr}>${p.name} - ₹${p.rate} (बचे: ${p.stock})</option>`;
            });
            
            selectDropdown.value = currentSelectedValue;
        }

        function filterBillSearch() {
            const query = document.getElementById('bill-search-input').value.trim().toLowerCase();
            const container = document.getElementById('bill-search-results');
            
            if (!query) {
                container.classList.add('hidden');
                container.innerHTML = '';
                activeSearchIndex = -1;
                return;
            }

            const matched = products.filter(p => p.name.toLowerCase().includes(query));
            activeSearchIndex = -1; 

            if (matched.length === 0) {
                container.innerHTML = `<div class="p-3 text-gray-500 dark:text-gray-400 text-center italic">कोई प्रोडक्ट नहीं मिला</div>`;
                container.classList.remove('hidden');
                return;
            }

            container.innerHTML = '';
            matched.forEach((p, index) => {
                const outOfStock = p.stock === 0;
                container.innerHTML += `
                    <div id="search-item-${index}" onclick="${outOfStock ? '' : `selectProductFromSearch(${p.id})`}" 
                         class="p-2.5 cursor-pointer flex justify-between items-center border-b last:border-0 dark:border-gray-700 ${outOfStock ? 'opacity-50 cursor-not-allowed bg-gray-100 dark:bg-gray-900' : 'hover:bg-blue-50 dark:hover:bg-gray-700'}">
                        <div class="font-semibold">${p.name} <span class="text-xs font-normal text-gray-400">(${p.category})</span></div>
                        <div class="text-xs">${outOfStock ? '<span class="text-red-500">Out of Stock</span>' : `₹${p.rate} (बचे: ${p.stock})`}</div>
                    </div>
                `;
            });
            container.classList.remove('hidden');
        }

        function selectProductFromSearch(id) {
            const dropdown = document.getElementById('bill-product-select');
            dropdown.value = id;
            
            const targetProd = products.find(p => p.id === id);
            if (targetProd) {
                document.getElementById('bill-search-input').value = targetProd.name;
            }
            
            document.getElementById('bill-search-results').classList.add('hidden');
            activeSearchIndex = -1;
            showAlert("प्रोडक्ट सफलतापूर्वक चुना गया!");
        }

        function handleSearchKeydown(e) {
            const container = document.getElementById('bill-search-results');
            const items = container.querySelectorAll('[id^="search-item-"]');
            
            if (container.classList.contains('hidden') || items.length === 0) return;

            if (e.key === "ArrowDown") {
                e.preventDefault();
                if (activeSearchIndex < items.length - 1) {
                    activeSearchIndex++;
                    highlightSearchItem(items);
                }
            } else if (e.key === "ArrowUp") {
                e.preventDefault();
                if (activeSearchIndex > 0) {
                    activeSearchIndex--;
                    highlightSearchItem(items);
                }
            } else if (e.key === "Enter") {
                e.preventDefault();
                if (activeSearchIndex > -1 && items[activeSearchIndex]) {
                    items[activeSearchIndex].click();
                }
            }
        }

        function highlightSearchItem(items) {
            items.forEach((item, index) => {
                if (index === activeSearchIndex) {
                    item.classList.add('bg-blue-100', 'dark:bg-gray-600');
                    item.scrollIntoView({ block: 'nearest' });
                } else {
                    item.classList.remove('bg-blue-100', 'dark:bg-gray-600');
                }
            });
        }

        document.addEventListener('click', function(e) {
            const container = document.getElementById('bill-search-results');
            const searchInput = document.getElementById('bill-search-input');
            if (container && e.target !== container && e.target !== searchInput) {
                container.classList.add('hidden');
            }
        });

        function addToBill() {
            const pid = parseInt(document.getElementById('bill-product-select').value);
            const qty = parseInt(document.getElementById('bill-qty').value);
            
            if(!pid || qty <= 0) {
                showAlert("कृपया सही प्रोडक्ट और मात्रा चुनें!", true);
                return;
            }

            const product = products.find(p => p.id === pid);
            
            if(qty > product.stock) {
                showAlert(`पर्याप्त स्टॉक नहीं है! केवल ${product.stock} पीस बचे हैं।`, true);
                return;
            }

            product.stock -= qty;
            saveToStorage();

            const existingItem = currentBill.find(item => item.id === pid);
            if(existingItem) {
                existingItem.qty += qty;
                existingItem.total = existingItem.qty * product.rate;
            } else {
                currentBill.push({
                    id: product.id,
                    name: product.name,
                    rate: product.rate,
                    qty: qty,
                    total: qty * product.rate
                });
            }

            showAlert("प्रोडक्ट बिल में जोड़ा गया और स्टॉक घटाया गया!");
            document.getElementById('bill-search-input').value = '';
            
            updateBillUI();
            renderProducts();
        }

        function updateBillUI() {
            const body = document.getElementById('bill-items-body');
            body.innerHTML = '';
            let grandTotal = 0;

            currentBill.forEach(item => {
                grandTotal += item.total;
                body.innerHTML += `
                    <tr class="border-b dark:border-gray-700">
                        <td class="py-2">${item.name} <br> <span class="text-xs text-gray-400">₹${item.rate} x ${item.qty}</span></td>
                        <td class="py-2 text-center font-semibold">${item.qty}</td>
                        <td class="py-2 text-right font-semibold">₹${item.total}</td>
                    </tr>
                `;
            });

            document.getElementById('grand-total').innerText = grandTotal.toFixed(2);
            document.getElementById('bill-no-display').innerText = currentBillNumber;
        }

        function editProduct(id) {
            const p = products.find(prod => prod.id === id);
            if(!p) return;

            document.getElementById('admin-pid').value = p.id;
            document.getElementById('admin-pname').value = p.name;
            document.getElementById('admin-prate').value = p.rate;
            document.getElementById('admin-pstock').value = p.stock;
            document.getElementById('admin-pcat').value = p.category;
            
            uploadedImageBase64 = p.image || defaultImg;
            document.getElementById('image-preview').src = uploadedImageBase64;

            document.getElementById('admin-submit-btn').innerText = "🔄 प्रोडक्ट अपडेट करें";
            document.getElementById('admin-submit-btn').className = "w-full mt-2 bg-amber-600 text-white p-2.5 rounded font-bold text-sm hover:bg-amber-700";
            document.getElementById('cancel-edit-btn').classList.remove('hidden');
            
            showAlert("प्रोडक्ट डेटा फ़ॉर्म में लोड कर दिया गया है!");
        }

        function saveProduct() {
            const idVal = document.getElementById('admin-pid').value;
            const name = document.getElementById('admin-pname').value;
            const rate = parseFloat(document.getElementById('admin-prate').value);
            const stock = parseInt(document.getElementById('admin-pstock').value);
            const cat = document.getElementById('admin-pcat').value || "सामान्य";

            if(!name || isNaN(rate) || isNaN(stock)) {
                showAlert("कृपया सभी फ़ील्ड सही से भरें!", true);
                return;
            }

            if(idVal) {
                const targetIndex = products.findIndex(p => p.id === parseInt(idVal));
                if(targetIndex !== -1) {
                    products[targetIndex].name = name;
                    products[targetIndex].rate = rate;
                    products[targetIndex].stock = stock;
                    products[targetIndex].category = cat;
                    products[targetIndex].image = uploadedImageBase64;
                    showAlert("प्रोडक्ट सफलतापूर्वक अपडेट कर दिया गया!");
                }
            } else {
                const newProd = {
                    id: Date.now(),
                    name: name,
                    rate: rate,
                    stock: stock,
                    category: cat,
                    image: uploadedImageBase64
                };
                products.push(newProd);
                showAlert("नया प्रोडक्ट सफलतापूर्वक जोड़ दिया गया!");
            }

            saveToStorage();
            resetAdminForm();
            renderProducts();
        }

        function deleteProduct(id) {
            if(confirm("क्या आप वाकई इस प्रोडक्ट को स्टॉक से डिलीट करना चाहते हैं?")) {
                products = products.filter(p => p.id !== id);
                saveToStorage();
                showAlert("प्रोडक्ट डिलीट कर दिया गया!", true);
                renderProducts();
            }
        }

        function resetAdminForm() {
            document.getElementById('admin-pid').value = '';
            document.getElementById('admin-pname').value = '';
            document.getElementById('admin-prate').value = '';
            document.getElementById('admin-pstock').value = '';
            document.getElementById('admin-pcat').value = '';
            document.getElementById('admin-pimage').value = '';
            uploadedImageBase64 = defaultImg;
            document.getElementById('image-preview').src = defaultImg;

            document.getElementById('admin-submit-btn').innerText = "💾 प्रोडक्ट जोड़ें";
            document.getElementById('admin-submit-btn').className = "w-full mt-2 bg-red-600 text-white p-2.5 rounded font-bold text-sm hover:bg-red-700";
            document.getElementById('cancel-edit-btn').classList.add('hidden');
        }

        function clearBill() {
            currentBill = [];
            document.getElementById('cust-name').value = '';
            document.getElementById('cust-phone').value = '';
            document.getElementById('bill-search-input').value = '';
            document.getElementById('bill-product-select').value = '';
            currentBillNumber = localStorage.getItem('kirana_last_bill_no') ? parseInt(localStorage.getItem('kirana_last_bill_no')) + 1 : 1001;
            updateBillUI();
            showAlert("नया बिल स्क्रीन साफ़ कर दिया गया है।");
        }

        function saveBillToHistory() {
            if (currentBill.length === 0) return;

            const index = billHistory.findIndex(b => b.billNo === currentBillNumber);
            
            const name = document.getElementById('cust-name').value.trim() || "ग्राहक";
            const phone = document.getElementById('cust-phone').value.trim() || "N/A";
            const payStatus = document.getElementById('bill-payment-status').value;
            const now = new Date();
            const dateStr = now.toLocaleDateString('hi-IN') + " " + now.toLocaleTimeString('hi-IN', {hour: '2-digit', minute:'2-digit'});

            const billData = {
                billNo: currentBillNumber,
                date: dateStr,
                dateObj: now.toISOString().split('T')[0],
                customerName: name,
                customerPhone: phone,
                items: JSON.parse(JSON.stringify(currentBill)),
                grandTotal: parseFloat(document.getElementById('grand-total').innerText).toFixed(2),
                status: payStatus
            };

            if (index !== -1) {
                billHistory[index] = billData;
            } else {
                billHistory.unshift(billData);
                localStorage.setItem('kirana_last_bill_no', currentBillNumber);
            }
            
            saveHistoryToStorage();
            renderBillHistory();
        }

        function printBill() {
            if(currentBill.length === 0) return showAlert("बिल खाली है!", true);
            saveBillToHistory();
            window.print();
        }

        function shareWhatsApp() {
            if(currentBill.length === 0) {
                showAlert("साझा करने के लिए बिल खाली है!", true);
                return;
            }

            let rawPhone = document.getElementById('cust-phone').value.trim();
            
            if(!rawPhone) {
                showAlert("पहले ग्राहक का मोबाइल नंबर दर्ज करें", true);
                return;
            }

            let cleanPhone = rawPhone.replace(/\D/g, '');

            if(cleanPhone.length === 10) {
                cleanPhone = "91" + cleanPhone;
            } else if (cleanPhone.length === 12 && cleanPhone.startsWith("91")) {
                // Done
            } else {
                showAlert("कृपया सही मोबाइल नंबर दर्ज करें", true);
                return;
            }

            saveBillToHistory();
            
            const name = document.getElementById('cust-name').value.trim() || "ग्राहक";
            const now = new Date();
            const dateStr = now.toLocaleDateString('hi-IN') + " " + now.toLocaleTimeString('hi-IN', {hour: '2-digit', minute:'2-digit'});

            const msg = generateWhatsAppMessage({
                billNo: currentBillNumber,
                date: dateStr,
                customerName: name,
                items: currentBill,
                grandTotal: parseFloat(document.getElementById('grand-total').innerText).toFixed(2)
            });

            window.open(`https://api.whatsapp.com/send?phone=${cleanPhone}&text=${encodeURIComponent(msg)}`, '_blank');
        }

        function generateWhatsAppMessage(bill) {
            let msg = `🏪 *गुरु किराना स्टोर*\n`;
            msg += `-----------------------------------\n`;
            msg += `🧾 *बिल नंबर:* #${bill.billNo}\n`;
            msg += `📅 *दिनांक:* ${bill.date}\n`;
            msg += `👨‍💼 *ग्राहक का नाम:* ${bill.customerName}\n`;
            msg += `-----------------------------------\n\n`;
            
            bill.items.forEach((item, index) => {
                msg += `${index + 1}. *${item.name}*\n`;
                msg += `   मात्रा: ${item.qty} पीस | दर: ₹${item.rate}\n`;
                msg += `   कुल: ₹${item.total.toFixed(2)}\n\n`;
            });
            
            msg += `-----------------------------------\n`;
            msg += `💰 *Grand Total: ₹${bill.grandTotal}*\n`;
            msg += `-----------------------------------\n`;
            msg += `🙏 *धन्यवाद, फिर आइए!*`;
            return msg;
        }

        // --- FIXED AND BUG-FREE RENDERING OF HISTORY ---
        function renderBillHistory() {
            const searchQuery = document.getElementById('history-search').value.toLowerCase().trim();
            const dateQuery = document.getElementById('history-date-search').value;
            const historyBody = document.getElementById('history-items-body');
            
            historyBody.innerHTML = '';

            const filteredHistory = billHistory.filter(bill => {
                const matchesText = bill.customerName.toLowerCase().includes(searchQuery) || 
                                    bill.customerPhone.includes(searchQuery) || 
                                    bill.billNo.toString().includes(searchQuery);
                const matchesDate = !dateQuery || bill.dateObj === dateQuery;
                return matchesText && matchesDate;
            });

            filteredHistory.forEach(bill => {
                const badgeColor = bill.status === 'Paid' ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800';
                historyBody.innerHTML += `
                    <tr class="border-b dark:border-gray-700">
                        <td class="p-2 font-bold">#${bill.billNo}</td>
                        <td class="p-2 text-gray-500 text-xs">${bill.date}</td>
                        <td class="p-2">
                            <span class="font-semibold block">${bill.customerName}</span>
                            <span class="text-xs text-gray-400">${bill.customerPhone}</span>
                        </td>
                        <td class="p-2 text-right font-bold">₹${bill.grandTotal}</td>
                        <td class="p-2 text-center">
                            <span class="px-2 py-0.5 rounded text-xs font-bold ${badgeColor}">${bill.status}</span>
                        </td>
                        <td class="p-2 text-center">
                            <button onclick="viewHistoryBill(${bill.billNo})" class="bg-purple-600 text-white px-2 py-1 rounded text-xs hover:bg-purple-700 transition">View</button>
                        </td>
                    </tr>
                `;
            });
        }

        // --- MEMORY EFFICIENT VIEW FUNCTION (Modal Pop-up, No Flashing or Freezing) ---
        function viewHistoryBill(billNo) {
            const bill = billHistory.find(b => b.billNo === billNo);
            if (!bill) return showAlert("बिल नहीं मिला!", true);

            const modalDetails = document.getElementById('modal-bill-details');
            
            let itemsHtml = '';
            bill.items.forEach(item => {
                itemsHtml += `
                    <div class="flex justify-between border-b pb-1 text-xs dark:border-gray-700">
                        <span>${item.name} (${item.qty} Qty)</span>
                        <span class="font-bold">₹${item.total.toFixed(2)}</span>
                    </div>
                `;
            });

            modalDetails.innerHTML = `
                <div class="bg-gray-50 dark:bg-gray-700 p-3 rounded-lg space-y-1">
                    <p><strong>बिल नंबर:</strong> #${bill.billNo}</p>
                    <p><strong>दिनांक:</strong> ${bill.date}</p>
                    <p><strong>ग्राहक:</strong> ${bill.customerName} (${bill.customerPhone})</p>
                    <p><strong>स्टेटस:</strong> <span class="font-semibold ${bill.status === 'Paid' ? 'text-green-600' : 'text-red-500'}">${bill.status}</span></p>
                </div>
                <div class="space-y-2">
                    <h4 class="font-bold border-b pb-1 text-blue-500">सामान सूची:</h4>
                    ${itemsHtml}
                </div>
                <div class="flex justify-between font-bold text-lg text-green-600 dark:text-green-400 border-t pt-2">
                    <span>Grand Total:</span>
                    <span>₹${bill.grandTotal}</span>
                </div>
            `;

            document.getElementById('bill-view-modal').classList.remove('hidden');
        }

        function closeBillModal() {
            document.getElementById('bill-view-modal').classList.add('hidden');
        }

        function toggleDarkMode() {
            document.documentElement.classList.toggle('dark');
        }

        // Initialize App
        window.onload = function() {
            renderProducts();
            renderBillHistory();
            updateBillUI();
        };
    </script>
</body>
</html>
