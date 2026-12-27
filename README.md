# dashboard.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SBY EXCHANGE | Dashboard</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d18;color:#fff;font-family:Arial,sans-serif}
header{height:65px;background:#111a2b;border-bottom:1px solid #26334b;display:flex;align-items:center;justify-content:space-between;padding:0 18px;position:sticky;top:0}
.brand{font-size:20px;font-weight:bold;letter-spacing:1px;color:#f4b942}
.profile{background:#26334b;padding:10px 13px;border-radius:9px;font-size:13px}
main{padding:20px;max-width:1100px;margin:auto}
h2{font-size:23px;margin:10px 0}
.muted{color:#8997ad;font-size:13px}
.balance{background:linear-gradient(120deg,#182b46,#111a2b);border:1px solid #34445d;padding:23px;border-radius:15px;margin:20px 0}
.balance h1{font-size:32px;margin:12px 0;color:#f4b942}
.actions{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:20px 0}
.action{background:#18243a;border:1px solid #34445d;border-radius:12px;padding:17px 5px;text-align:center;color:#fff;font-size:13px}
.action span{display:block;font-size:23px;margin-bottom:9px}
.section{background:#111a2b;border:1px solid #26334b;border-radius:13px;padding:17px;margin:18px 0}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{text-align:left;padding:14px 7px;border-bottom:1px solid #26334b}
th{color:#8997ad}
.green{color:#20c997}
.red{color:#ff6b75}
button{cursor:pointer}
.bottom{position:fixed;bottom:0;left:0;width:100%;background:#111a2b;border-top:1px solid #26334b;display:flex;justify-content:space-around;padding:12px 3px}
.bottom a{color:#aab5c8;text-decoration:none;font-size:11px;text-align:center}
.bottom span{display:block;font-size:19px;margin-bottom:5px}
.notice{font-size:12px;color:#8997ad;line-height:1.6}
@media(min-width:700px){main{padding:35px}.bottom{position:static;margin-top:20px}.actions{grid-template-columns:repeat(4,1fr)}}
</style>
</head>
<body>
<header>
<div class="brand">◆ SBY EXCHANGE</div>
<div class="profile">👤 My Account</div>
</header>
<main>
<h2>Dashboard</h2>
<p class="muted">Welcome to your exchange account.</p>

<div class="balance">
<p class="muted">Estimated Account Balance</p>
<h1>$0.00</h1>
<p class="muted">Demo display • Not a real wallet balance</p>
</div>

<div class="actions">
<div class="action" onclick="alert('Deposit service is not connected yet')"><span>↓</span>Deposit</div>
<div class="action" onclick="alert('Withdrawal service is not connected yet')"><span>↑</span>Withdraw</div>
<div class="action" onclick="alert('Trading service is not connected yet')"><span>↗</span>Trade</div>
<div class="action" onclick="alert('P2P service is not connected yet')"><span>⇄</span>P2P</div>
</div>

<div class="section">
<h3>Market Overview</h3>
<p class="notice">Sample display prices only. Live market data will be connected later.</p>
<table>
<tr><th>Asset</th><th>Price</th><th>24h</th></tr>
<tr><td>BTC / USDT</td><td>$87,000</td><td class="green">+2.4%</td></tr>
<tr><td>ETH / USDT</td><td>$2,900</td><td class="green">+1.8%</td></tr>
<tr><td>BNB / USDT</td><td>$850</td><td class="red">-0.5%</td></tr>
<tr><td>SOL / USDT</td><td>$125</td><td class="green">+3.1%</td></tr>
</table>
</div>

<div class="section">
<h3>My Wallet</h3>
<p class="muted">Your assets and transaction history will appear here.</p>
<p class="notice">Wallet connection and secure transaction infrastructure are not yet enabled.</p>
</div>

<div class="section">
<h3>Account Security</h3>
<p class="muted">Protect your SBY EXCHANGE account.</p>
<p>🔐 Account verification: Pending</p>
<p>🛡️ Two-factor authentication: Not configured</p>
</div>
</main>

<nav class="bottom">
<a href="dashboard.html"><span>⌂</span>Home</a>
<a href="#markets"><span>▥</span>Markets</a>
<a href="#trade"><span>↗</span>Trade</a>
<a href="#wallet"><span>▣</span>Wallet</a>
<a href="index.html"><span>⇥</span>Logout</a>
</nav>
</body>
</html>
