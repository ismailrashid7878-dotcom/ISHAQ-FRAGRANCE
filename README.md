# ISHAQ-FRAGRANCE
BUY A LONG LASTING FRAGRANCE THAT YOUR FEEL CONFIDENCE
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>KHELARI Perfume Complete System</title>
<style>
  :root{--accent:#0b74de;--muted:#666; --error:#b00020;}
  body{font-family:Inter, system-ui; margin:0; padding:20px; background:#f6f8fb; color:#111}
  .container{max-width:900px;margin:0 auto;background:#fff;padding:20px;border-radius:10px;box-shadow:0 6px 18px rgba(16,24,40,0.08)}
  h1{margin:0 0 8px;font-size:24px;color:var(--accent)}
  /* General Styles for all pages */
  .page-content{padding: 20px;}
  label{display:block;font-size:13px;margin-top:12px}
  input, textarea{width:100%; padding:10px;border:1px solid #e3e7ee;border-radius:8px;box-sizing:border-box;margin-top:6px;font-size:14px;}
  .row{display:flex;gap:12px}
  .col{flex:1}
  .btn{padding:12px 16px;border-radius:8px;border:0;background:var(--accent);color:white;cursor:pointer;font-weight:600;margin-top:12px;font-size:16px; width: 100%;}
  .btn.secondary{background:#eef3fb;color:var(--accent);border:1px solid #d9e9ff; width: auto;}
  .btn-logout{background-color: var(--error); color: white; border: none; padding: 8px 15px; border-radius: 6px; cursor: pointer; float: right; font-weight: 500; margin-bottom: 20px;}

  /* Order Page Styles */
  .prod-img{width:100%;max-width: 250px;border-radius:12px;margin-bottom:16px;}
  .price-box{padding:12px;background:#f0f4ff;border-radius:10px;margin:10px 0;border:1px solid #d8e3ff}
  .account-card{background:#fbfbff;padding:12px;border-radius:8px;border:1px dashed #dfe7ff;margin-top:12px}
  .account{font-weight:700;font-size:16px}
  .muted{color:var(--muted)}

  /* Dashboard Styles */
  .order-table{width:100%; border-collapse: collapse; margin-top: 20px;}
  .order-table th, .order-table td{border: 1px solid #e3e7ee; padding: 10px; text-align: left; font-size: 14px;}
  .order-table th{background-color: #f0f4ff; font-weight: 600; color: #333;}
  .order-table tr:nth-child(even) {background-color: #f9f9f9;}
  .status-paid{color: green; font-weight: 700;}
  .status-pending{color: var(--error); font-weight: 700;}
  
  /* Hide pages by default */
  #adminLoginPage, #adminDashboardPage { display: none; }
</style>
</head>
<body>
<div class="container">

  <div id="orderPage" class="page-content">
    <img src="product.jpg" class="prod-img" alt="KHELARI Perfume Product">

    <h1>KHELARI Perfume — Scent of Victory</h1>
    <p class="lead">Premium long-lasting fragrance by IshaQ Fragrance.</p>

    <div class="price-box">
      <strong>Perfume Price:</strong> Rs 2500 <br>
      <strong>Delivery Charges:</strong> Rs 199 <br>
      <strong>Total:</strong> <span id="totalPrice">Rs 2699</span>
    </div>

    <button id="buyNow" class="btn secondary" style="width: auto;">Buy Now</button>

    <form id="orderForm" style="margin-top:20px" novalidate>
      <label>Full Name *</label>
      <input id="name" required>

      <label>Phone *</label>
      <input id="phone" required>

      <label>Delivery Address *</label>
      <textarea id="address" required></textarea>

      <label>Referral Code (optional — gives 10% OFF perfume price)</label>
      <input id="referral">

      <div class="row">
        <div class="col">
          <label>Amount to Pay (auto-calculated)</label>
          <input id="amount" readonly value="2699">
        </div>
        <div class="col">
          <label>JazzCash TXN ID *</label>
          <input id="txn" required>
        </div>
      </div>

      <label>Upload Payment Screenshot *</label>
      <input id="screenshot" type="file" accept="image/*" required>
      <div id="fileError" class="error" style="display:none"></div>
      <img id="preview" class="preview" style="display:none">

      <div class="account-card">
        <div class="account">AC.NO. 03232223378</div>
        <div class="muted">Name: MUHAMMAD ISHAQ</div>
      </div>

      <button type="button" id="applyCode" class="btn secondary">Apply Referral Code</button>
      <button type="button" id="sendBtn" class="btn">Send via WhatsApp</button>
      <button type="button" id="adminLoginButton" class="btn secondary" style="margin-top: 10px;">Admin Login</button>
    </form>
  </div>

  <div id="adminLoginPage" class="page-content">
    <button class="btn-logout" onclick="showPage('orderPage')">Back to Order Page</button>
    <div style="max-width:400px; margin: 0 auto; padding-top: 50px;">
        <h1>🔒 Admin Login</h1>
        <form id="adminForm">
            <label for="username">User ID</label>
            <input id="username" required>
            <label for="password">Password</label>
            <input id="password" type="password" required>
            <button type="submit" class="btn">Login</button>
        </form>
    </div>
  </div>

  <div id="adminDashboardPage" class="page-content">
    <button class="btn-logout" onclick="logout()">Logout</button>
    <h1>📈 KHELARI Perfume Order Details</h1>
    <p>Here you can view all incoming orders.</p>

    <table class="order-table" id="orderTable">
      <thead>
        <tr>
          <th>ID</th>
          <th>Name</th>
          <th>Phone</th>
          <th>Amount Paid</th>
          <th>Referral Code</th>
          <th>Txn ID</th>
          <th>Status</th>
        </tr>
      </thead>
      <tbody>
        </tbody>
    </table>
  </div>
</div>

<script>
// --- Page Control Functions ---
function showPage(pageId) {
    document.getElementById('orderPage').style.display = 'none';
    document.getElementById('adminLoginPage').style.display = 'none';
    document.getElementById('adminDashboardPage').style.display = 'none';
    document.getElementById(pageId).style.display = 'block';
}

function logout() {
    alert("Logging out...");
    document.getElementById('username').value = '';
    document.getElementById('password').value = '';
    showPage('orderPage');
}

// --- Order Page Logic ---
const basePerfume = 2500;
const delivery = 199;
let total = basePerfume + delivery;

document.getElementById("buyNow").onclick = () => {
    document.getElementById("orderForm").scrollIntoView({behavior: "smooth"});
};

document.getElementById("applyCode").onclick = () => {
    // ... (rest of applyCode logic remains the same)
    let code = document.getElementById("referral").value.trim();

    if(code.toLowerCase() === "ad1232"){
      let discountPerfume = basePerfume * 0.90; 
      total = discountPerfume + delivery;
      document.getElementById("amount").value = total;
      document.getElementById("totalPrice").textContent = "Rs " + total;
      alert("Referral code applied successfully! 10% Discount Given.");
    } 
    else if (code.length > 0) {
      alert("Invalid referral code.");
    }
    else {
      total = basePerfume + delivery;
      document.getElementById("amount").value = total;
      document.getElementById("totalPrice").textContent = "Rs " + total;
    }
};

document.getElementById("adminLoginButton").onclick = () => {
  showPage('adminLoginPage');
};

// --- Admin Login Logic ---
document.getElementById("adminForm").addEventListener("submit", function(e) {
  e.preventDefault();
  const user = document.getElementById("username").value;
  const pass = document.getElementById("password").value;

  const validOwner = (user === "owner123" && pass === "securepass");
  const validViewer = (user === "viewer456" && pass === "viewonly");

  if(validOwner || validViewer){
    alert("Login Successful! Showing dashboard.");
    loadDashboardData();
    showPage('adminDashboardPage');
  } else {
    alert("Invalid User ID or Password.");
  }
});

// --- Dashboard Logic ---
const dummyOrders = [
    { id: 101, name: "Ali Hassan", phone: "0323XXXXX01", amount: "2699", referral: "AD1232", txn: "JAZZ0123456", status: "Paid" },
    { id: 102, name: "Fahad Khan", phone: "0300XXXXX02", amount: "2699", referral: "None", txn: "JAZZ0789012", status: "Paid" },
    { id: 103, name: "Sara Malik", phone: "0333XXXXX03", amount: "2450", referral: "AD1232", txn: "JAZZ0345678", status: "Paid" },
    { id: 104, name: "Ayesha Bibi", phone: "0345XXXXX04", amount: "2699", referral: "None", txn: "N/A", status: "Pending" }
];

function loadDashboardData() {
  const tableBody = document.getElementById('orderTable').getElementsByTagName('tbody')[0];
  tableBody.innerHTML = ''; // Clear previous data

  dummyOrders.forEach(order => {
    let row = tableBody.insertRow();
    row.insertCell(0).textContent = order.id;
    row.insertCell(1).textContent = order.name;
    row.insertCell(2).textContent = order.phone;
    
    let finalAmount = order.amount;
    if(order.referral.toLowerCase() === 'ad1232' && finalAmount === "2450"){
        finalAmount = "2450 (10% OFF)";
    } else if(finalAmount === "2699"){
         finalAmount = "2699 (Full Price)";
    }

    row.insertCell(3).textContent = "Rs " + finalAmount;
    row.insertCell(4).textContent = order.referral;
    row.insertCell(5).textContent = order.txn;

    let statusCell = row.insertCell(6);
    statusCell.textContent = order.status;

    if (order.status === "Paid") {
      statusCell.className = "status-paid";
    } else {
      statusCell.className = "status-pending";
    }
  });
}
// Initialization: Show the main order page when loaded
document.addEventListener('DOMContentLoaded', () => {
    showPage('orderPage');
});
</script>
</body>
</html>
