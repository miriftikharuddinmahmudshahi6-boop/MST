[index1.html](https://github.com/user-attachments/files/27319474/index1.html)

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MST</title>

    <!-- FIXED CSS LINK -->
    <link rel="stylesheet" href="utl.css">

    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }

        body {
            background: #f1f2f7;
        }

        header {
            position: sticky;
            top: 0;
            z-index: 999;
        }

        /* TOPBAR */
        .topbar {
            height: 60px;
            background: #fff;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
            border-bottom: 1px solid #e5e7eb;
        }

        .topbar img {
            width: 40px;
        }

        .right {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 14px;
        }

        .avatar {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background: linear-gradient(135deg, #badbcc, #0f5132);
        }

        /* NAVBAR */
        .navbar {
            height: 50px;
            background: #0f5132;
            color: #fff;
            display: flex;
            align-items: center;
            padding: 0 20px;
            gap: 15px;
        }

        /* MENU ICON */
        .menu-icon {
            width: 28px;
            cursor: pointer;
        }

        .bar {
            height: 3px;
            background: #fff;
            margin: 5px 0;
            transition: 0.3s;
        }

        .menu-icon.active .bar1 {
            transform: rotate(-45deg) translate(-5px, 6px);
        }

        .menu-icon.active .bar2 {
            opacity: 0;
        }

        .menu-icon.active .bar3 {
            transform: rotate(45deg) translate(-5px, -6px);
        }

        .main-wrapper {
            display: flex;
        }

        /* SIDEBAR FIXED */
        .sidebar {
            position: fixed;
            top: 110px;
            left: 0;
            width: 260px;
            height: calc(100vh - 110px);
            background: #fff;
            border-right: 1px solid #e5e7eb;
            padding: 10px 0;
            transition: 0.3s;
            overflow-y: auto;
        }

        .sidebar.closed {
            left: -260px;
        }

        .search {
            padding: 10px 15px;
        }

        .search input {
            width: 100%;
            padding: 10px;
            border-radius: 20px;
            border: 1px solid #badbcc;
            background: #f1f2f7;
            outline: none;
        }

        .menu-item {
            padding: 12px 18px;
            display: flex;
            justify-content: space-between;
            cursor: pointer;
            font-size: 14px;
        }

        .menu-item:hover {
            background: #e9f5ee;
            color: #0f5132;
        }

        .submenu {
            max-height: 0;
            overflow: hidden;
            transition: 0.3s;
            border-left: 2px solid #0f5132;
            margin-left: 15px;
        }

        .submenu.open {
            max-height: 300px;
        }

        .submenu-item {
            padding: 10px 20px;
            cursor: pointer;
        }

        .submenu-item:hover {
            color: #0f5132;
        }

        .submenu-item.active {
            background: #d1e7dd;
            font-weight: 600;
        }

        /* CONTENT FIX */
        .content {
            margin-left: 260px;
            width: calc(100% - 260px);
            padding: 10px;
            transition: 0.3s;
            overflow-x: hidden;
        }

        .content.shift {
            margin-left: 0;
            width: 100%;
        }

        /* GRID FIX */
        .container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 10px;
        }

        .card {
            height: 120px;
            background: #d1e7dd;
            color: #0f5132;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 6px;
            border: 1px solid #badbcc;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-6px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
        }
    </style>
</head>

<body>

    <header>
        <div class="topbar">
            <img src="mst.png">
            <div class="right">
                <span>SHAHI TRADERS, PADUA</span>
                <div class="avatar"></div>
            </div>
        </div>

        <div class="navbar">
            <div class="menu-icon" id="menuBtn">
                <div class="bar bar1"></div>
                <div class="bar bar2"></div>
                <div class="bar bar3"></div>
            </div>
            <span>OBS.SR</span>
            <span>OBS.INVENTORY</span>
        </div>
    </header>

    <div class="main-wrapper">

        <!-- SIDEBAR -->
        <aside class="sidebar" id="sidebar">

            <div class="search">
                <input type="text" id="search" placeholder="Search..." onkeyup="searchProduct()">
            </div>

            <h2 style="padding:10px;font-size:13px;color:#999;">MENU</h2>

            <div><a href="claint.html"><h3>Claint</h3></a></div>

        </aside>

        <!-- CONTENT -->
        <div class="content" id="content">

            <div class="container">
                <div class="card">INVENTORY</div>
                <div class="card">SALES</div>
                <div class="card">CUSTOMER</div>
                <div class="card">REPORT</div>
            </div>

            <div id="pageContent"></div>

        </div>

    </div>
    <script>
        lucide.createIcons();

        const menuBtn = document.getElementById("menuBtn");
        const sidebar = document.getElementById("sidebar");
        const content = document.getElementById("content");

        /* TOGGLE SIDEBAR */
        menuBtn.onclick = () => {
            menuBtn.classList.toggle("active");
            sidebar.classList.toggle("closed");
            content.classList.toggle("shift");
        };

        /* DROPDOWN */
        document.querySelectorAll(".toggle").forEach(item => {
            item.onclick = () => {
                item.nextElementSibling.classList.toggle("open");
            };
        });

        /* ACTIVE MENU */
        document.querySelectorAll(".submenu-item").forEach(item => {
            item.onclick = () => {
                document.querySelectorAll(".submenu-item").forEach(i => i.classList.remove("active"));
                item.classList.add("active");
            };
        });

        /* ================= PAGE SYSTEM ================= */
        function loadPage(type) {
            let page = document.getElementById("pageContent");

            /* ===== CREATE PRODUCT ===== */
            if (type === "create") {
                page.innerHTML = `
            <h2 style="margin-bottom:10px;">Create Product</h2>

            <form id="productForm" style="display:grid;gap:10px;max-width:500px;">
                <input type="text" id="name" placeholder="Product Name" required>
                <input type="number" id="price" placeholder="Price" required>
                <input type="number" id="qty" placeholder="Quantity" required>
                <input type="text" id="category" placeholder="Category">

                <button type="submit" style="
                    padding:10px;
                    background:#0f5132;
                    color:#fff;
                    border:none;
                    border-radius:5px;
                    cursor:pointer;">
                    Save Product
                </button>
            </form>

            <p id="msg" style="color:green;margin-top:10px;"></p>
        `;

                /* ✅ FORM SUBMIT (CORRECT PLACE) */
                document.getElementById("productForm").onsubmit = function (e) {
                    e.preventDefault();

                    let nameVal = name.value.trim();
                    let priceVal = price.value;
                    let qtyVal = qty.value;

                    if (!nameVal || !priceVal || !qtyVal) {
                        alert("⚠️ Please fill all required fields!");
                        return;
                    }

                    let product = {
                        id: Date.now(),
                        name: nameVal,
                        price: priceVal,
                        qty: qtyVal,
                        category: category.value.trim()
                    };

                    let products = JSON.parse(localStorage.getItem("products")) || [];
                    products.push(product);
                    localStorage.setItem("products", JSON.stringify(products));

                    document.getElementById("msg").innerText = "✅ Product Saved!";
                    this.reset();

                    setTimeout(() => {
                        loadPage("index"); // ✅ FIXED
                    }, 600);
                };
            }

            /* ===== PRODUCT LIST ===== */
            if (type === "index") {
                let products = JSON.parse(localStorage.getItem("products")) || [];

                if (products.length === 0) {
                    page.innerHTML = "<h3>No products found 😢</h3>";
                    return;
                }

                let html = `
        <h2>Product List</h2>

        <button onclick="clearAll()" style="
            margin-bottom:10px;
            background:#dc3545;
            color:#fff;
            border:none;
            padding:8px 12px;
            border-radius:5px;
            cursor:pointer;">
            Clear All
        </button>

        <table style="width:100%;border-collapse:collapse;">
            <tr style="background:#0f5132;color:#fff;">
                <th>SL</th>
                <th>Name</th>
                <th>Price</th>
                <th>Qty</th>
                <th>Category</th>
                <th>Action</th>
            </tr>
        `;

                products.forEach((p, index) => {
                    html += `
            <tr style="border-bottom:1px solid #ddd;">
                <td>${index + 1}</td>
                <td>${p.name}</td>
                <td>${p.price}</td>
                <td>${p.qty}</td>
                <td>${p.category}</td>
                <td>
                    <button onclick="deleteProduct(${p.id})" style="
                        background:red;
                        color:#fff;
                        border:none;
                        padding:5px 8px;
                        border-radius:4px;
                        cursor:pointer;">
                        Delete
                    </button>
                </td>
            </tr>
            `;
                });

                html += `</table>`;
                page.innerHTML = html;
            }
        }

        /* ===== DELETE ===== */
        function deleteProduct(id) {
            let products = JSON.parse(localStorage.getItem("products")) || [];
            products = products.filter(p => p.id !== id);
            localStorage.setItem("products", JSON.stringify(products));
            loadPage("index");
        }

        /* ===== CLEAR ALL ===== */
        function clearAll() {
            if (confirm("Delete all products?")) {
                localStorage.removeItem("products");
                loadPage("index");
            }
        }

        /* ===== SEARCH MENU ===== */
        function searchProduct() {
            let filter = document.getElementById("search").value.toLowerCase();
            let items = document.querySelectorAll(".submenu-item");

            items.forEach(item => {
                item.style.display = item.textContent.toLowerCase().includes(filter) ? "" : "none";
            });
        }
    </script>
</body>

</html>

