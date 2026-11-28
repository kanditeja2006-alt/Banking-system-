# Banking-system-
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>SecureBank - Internet Banking</title>
<style>
:root{--navy:#1e2a44;--blue:#2563eb;--bg:#f3f6fb;--card:#fff;--ink:#1d2433;--muted:#6b7385;--line:#e3e7ef;--green:#15803d;--red:#b91c1c}
*{box-sizing:border-box}body{margin:0;font-family:system-ui,-apple-system,"Segoe UI",Arial,sans-serif;background:var(--bg);color:var(--ink)}
header{background:var(--navy);color:#fff;padding:14px 20px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px}
header b{font-size:18px}header button{background:transparent;color:#fff;border:1px solid #fff5;border-radius:8px;padding:6px 12px;cursor:pointer}
main{max-width:980px;margin:0 auto;padding:20px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:18px;margin-bottom:16px}
h2{font-size:18px;margin:0 0 12px}h3{font-size:15px;margin:0 0 10px;color:var(--navy)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px}
.acc{border:1px solid var(--line);border-radius:10px;padding:14px}.acc .n{font-size:13px;color:var(--muted)}.acc .b{font-size:24px;font-weight:600;margin-top:6px}
.tag{font-size:11px;border:1px solid var(--line);border-radius:999px;padding:2px 8px;color:var(--muted);margin-left:6px}
form{display:grid;gap:10px}label{font-size:13px;color:var(--muted)}
input,select{width:100%;padding:10px;border:1px solid #cfd6e3;border-radius:8px;font-size:15px;background:#fff;color:var(--ink)}
button.p{background:var(--blue);color:#fff;border:0;border-radius:8px;padding:11px 14px;font-size:15px;cursor:pointer}
button.p:hover{filter:brightness(1.08)}
.msg{padding:10px 12px;border-radius:8px;font-size:14px;display:none}.ok{background:#dcfce7;color:var(--green);display:block}.err{background:#fee2e2;color:var(--red);display:block}
table{width:100%;border-collapse:collapse;font-size:14px}th,td{text-align:left;padding:9px 6px;border-bottom:1px solid var(--line)}th{color:var(--muted);font-weight:500}
td.r,th.r{text-align:right}.in{color:var(--green)}.out{color:var(--red)}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}.tabs button{background:#fff;border:1px solid var(--line);border-radius:8px;padding:8px 14px;cursor:pointer;font-size:14px}
.tabs button.on{background:var(--blue);color:#fff;border-color:var(--blue)}
.hidden{display:none}.hero{text-align:center;padding:40px 10px}.hero h1{font-size:30px;margin:0 0 8px;color:var(--navy)}.hero p{color:var(--muted);margin:0 0 20px}
.auth{max-width:380px;margin:0 auto}.hint{font-size:12px;color:var(--muted);margin-top:6px}
footer{text-align:center;color:var(--muted);font-size:12px;padding:20px}
</style></head><body>
<header><b>SecureBank</b><div id="who"></div><button id="logout" class="hidden" onclick="logout()">Log out</button></header>
<main>
<section id="home">
  <div class="hero"><h1>Bank securely, from anywhere</h1><p>Open accounts, move money and check your statements online.</p></div>
  <div class="grid">
    <div class="card auth"><h2>Log in</h2>
      <form id="loginForm" onsubmit="return doLogin(event)">
        <div><label>Email</label><input id="lEmail" type="email" required></div>
        <div><label>4-digit PIN</label><input id="lPin" inputmode="numeric" pattern="\d{4}" maxlength="4" required></div>
        <button class="p" type="submit">Log in</button>
        <div id="lMsg" class="msg"></div>
      </form>
      <div class="hint">Demo: user1@bank.example / PIN 1000</div>
    </div>
    <div class="card auth"><h2>Register</h2>
      <form id="regForm" onsubmit="return doRegister(event)">
        <div><label>Full name</label><input id="rName" required></div>
        <div><label>Email</label><input id="rEmail" type="email" required></div>
        <div><label>4-digit PIN</label><input id="rPin" inputmode="numeric" pattern="\d{4}" maxlength="4" required></div>
        <button class="p" type="submit">Create account</button>
        <div id="rMsg" class="msg"></div>
      </form>
    </div>
  </div>
</section>

<section id="app" class="hidden">
  <div class="tabs">
    <button data-t="overview" class="on" onclick="show('overview')">Overview</button>
    <button data-t="deposit" onclick="show('deposit')">Deposit</button>
    <button data-t="withdraw" onclick="show('withdraw')">Withdraw</button>
    <button data-t="transfer" onclick="show('transfer')">Transfer</button>
    <button data-t="statement" onclick="show('statement')">Statement</button>
  </div>
  <div id="overview" class="card"><h2>Your accounts</h2><div class="grid" id="accCards"></div></div>
  <div id="deposit" class="card hidden"><h2>Deposit</h2>
    <form onsubmit="return doDeposit(event)"><div><label>Account</label><select class="accSel"></select></div>
    <div><label>Amount (Rs)</label><input id="dAmt" type="number" min="1" step="0.01" required></div>
    <button class="p" type="submit">Deposit</button><div id="dMsg" class="msg"></div></form></div>
  <div id="withdraw" class="card hidden"><h2>Withdraw</h2>
    <form onsubmit="return doWithdraw(event)"><div><label>Account</label><select class="accSel"></select></div>
    <div><label>Amount (Rs)</label><input id="wAmt" type="number" min="1" step="0.01" required></div>
    <button class="p" type="submit">Withdraw</button><div id="wMsg" class="msg"></div></form></div>
  <div id="transfer" class="card hidden"><h2>Transfer</h2>
    <form onsubmit="return doTransfer(event)"><div><label>From account</label><select class="accSel" id="tFrom"></select></div>
    <div><label>To account number</label><input id="tTo" placeholder="e.g. AC00002" required></div>
    <div><label>Amount (Rs)</label><input id="tAmt" type="number" min="1" step="0.01" required></div>
    <button class="p" type="submit">Transfer</button><div id="tMsg" class="msg"></div></form></div>
  <div id="statement" class="card hidden"><h2>Statement</h2>
    <div><label>Account</label><select class="accSel" id="sAcc" onchange="renderStatement()"></select></div>
    <div style="overflow:auto;margin-top:10px"><table><thead><tr><th>Date</th><th>Type</th><th class="r">Amount</th><th class="r">Balance after</th><th>Counterparty</th></tr></thead><tbody id="stBody"></tbody></table></div></div>
</section>
</main>
<footer>SecureBank demo site for the Internet Banking System project. Data is sample data and resets on reload.</footer>

<script>
const DB = {"customers": [{"id": "C0001", "name": "Aarav Sharma", "email": "user1@bank.example", "pin": "1000"}, {"id": "C0002", "name": "Priya Nair", "email": "priya.nair@bank.example", "pin": "2468"}, {"id": "C0003", "name": "Rahul Verma", "email": "rahul.verma@bank.example", "pin": "1357"}, {"id": "C0004", "name": "Sneha Reddy", "email": "sneha.reddy@bank.example", "pin": "4821"}, {"id": "C0005", "name": "Vikram Rao", "email": "vikram.rao@bank.example", "pin": "7315"}, {"id": "C0006", "name": "Meera Iyer", "email": "meera.iyer@bank.example", "pin": "9042"}, {"id": "C0007", "name": "Arjun Das", "email": "arjun.das@bank.example", "pin": "5530"}, {"id": "C0008", "name": "Kavya Menon", "email": "kavya.menon@bank.example", "pin": "6128"}], "accounts": [{"acc": "AC00001", "cust": "C0001", "type": "SAVINGS", "balance": 4500.0}, {"acc": "AC00002", "cust": "C0001", "type": "CURRENT", "balance": 2250.0}, {"acc": "AC00003", "cust": "C0002", "type": "SAVINGS", "balance": 13500.0}, {"acc": "AC00004", "cust": "C0002", "type": "CURRENT", "balance": 17000.0}, {"acc": "AC00005", "cust": "C0003", "type": "SAVINGS", "balance": 5750.0}, {"acc": "AC00006", "cust": "C0004", "type": "SAVINGS", "balance": 11500.0}, {"acc": "AC00007", "cust": "C0004", "type": "CURRENT", "balance": 9750.0}, {"acc": "AC00008", "cust": "C0005", "type": "SAVINGS", "balance": 16750.0}, {"acc": "AC00009", "cust": "C0006", "type": "SAVINGS", "balance": 22500.0}, {"acc": "AC00010", "cust": "C0006", "type": "CURRENT", "balance": 9750.0}, {"acc": "AC00011", "cust": "C0007", "type": "SAVINGS", "balance": 8750.0}, {"acc": "AC00012", "cust": "C0007", "type": "CURRENT", "balance": 7750.0}, {"acc": "AC00013", "cust": "C0008", "type": "SAVINGS", "balance": 1750.0}], "txns": [{"id": "T00001", "acc": "AC00001", "type": "DEPOSIT", "amount": 5000.0, "after": 5000.0, "cp": "-", "ts": "2026-08-01 11:00:00"}, {"id": "T00002", "acc": "AC00002", "type": "DEPOSIT", "amount": 5000.0, "after": 5000.0, "cp": "-", "ts": "2026-08-01 13:00:00"}, {"id": "T00003", "acc": "AC00003", "type": "DEPOSIT", "amount": 15000.0, "after": 15000.0, "cp": "-", "ts": "2026-08-01 15:00:00"}, {"id": "T00004", "acc": "AC00004", "type": "DEPOSIT", "amount": 15000.0, "after": 15000.0, "cp": "-", "ts": "2026-08-01 17:00:00"}, {"id": "T00005", "acc": "AC00005", "type": "DEPOSIT", "amount": 5000.0, "after": 5000.0, "cp": "-", "ts": "2026-08-01 19:00:00"}, {"id": "T00006", "acc": "AC00006", "type": "DEPOSIT", "amount": 8000.0, "after": 8000.0, "cp": "-", "ts": "2026-08-01 21:00:00"}, {"id": "T00007", "acc": "AC00007", "type": "DEPOSIT", "amount": 5000.0, "after": 5000.0, "cp": "-", "ts": "2026-08-01 23:00:00"}, {"id": "T00008", "acc": "AC00008", "type": "DEPOSIT", "amount": 20000.0, "after": 20000.0, "cp": "-", "ts": "2026-08-02 01:00:00"}, {"id": "T00009", "acc": "AC00009", "type": "DEPOSIT", "amount": 15000.0, "after": 15000.0, "cp": "-", "ts": "2026-08-02 03:00:00"}, {"id": "T00010", "acc": "AC00010", "type": "DEPOSIT", "amount": 5000.0, "after": 5000.0, "cp": "-", "ts": "2026-08-02 05:00:00"}, {"id": "T00011", "acc": "AC00011", "type": "DEPOSIT", "amount": 20000.0, "after": 20000.0, "cp": "-", "ts": "2026-08-02 07:00:00"}, {"id": "T00012", "acc": "AC00012", "type": "DEPOSIT", "amount": 5000.0, "after": 5000.0, "cp": "-", "ts": "2026-08-02 09:00:00"}, {"id": "T00013", "acc": "AC00013", "type": "DEPOSIT", "amount": 8000.0, "after": 8000.0, "cp": "-", "ts": "2026-08-02 11:00:00"}, {"id": "T00014", "acc": "AC00001", "type": "TRANSFER_OUT", "amount": 250.0, "after": 4750.0, "cp": "AC00008", "ts": "2026-08-04 03:00:00"}, {"id": "T00015", "acc": "AC00008", "type": "TRANSFER_IN", "amount": 250.0, "after": 20250.0, "cp": "AC00001", "ts": "2026-08-04 03:00:00"}, {"id": "T00016", "acc": "AC00001", "type": "TRANSFER_OUT", "amount": 750.0, "after": 4000.0, "cp": "AC00004", "ts": "2026-08-04 20:00:00"}, {"id": "T00017", "acc": "AC00004", "type": "TRANSFER_IN", "amount": 750.0, "after": 15750.0, "cp": "AC00001", "ts": "2026-08-04 20:00:00"}, {"id": "T00018", "acc": "AC00003", "type": "TRANSFER_OUT", "amount": 750.0, "after": 14250.0, "cp": "AC00011", "ts": "2026-08-06 01:00:00"}, {"id": "T00019", "acc": "AC00011", "type": "TRANSFER_IN", "amount": 750.0, "after": 20750.0, "cp": "AC00003", "ts": "2026-08-06 01:00:00"}, {"id": "T00020", "acc": "AC00011", "type": "WITHDRAWAL", "amount": 2500.0, "after": 18250.0, "cp": "-", "ts": "2026-08-07 15:00:00"}, {"id": "T00021", "acc": "AC00011", "type": "WITHDRAWAL", "amount": 500.0, "after": 17750.0, "cp": "-", "ts": "2026-08-09 06:00:00"}, {"id": "T00022", "acc": "AC00012", "type": "WITHDRAWAL", "amount": 500.0, "after": 4500.0, "cp": "-", "ts": "2026-08-10 20:00:00"}, {"id": "T00023", "acc": "AC00008", "type": "TRANSFER_OUT", "amount": 750.0, "after": 19500.0, "cp": "AC00007", "ts": "2026-08-11 12:00:00"}, {"id": "T00024", "acc": "AC00007", "type": "TRANSFER_IN", "amount": 750.0, "after": 5750.0, "cp": "AC00008", "ts": "2026-08-11 12:00:00"}, {"id": "T00025", "acc": "AC00010", "type": "TRANSFER_OUT", "amount": 750.0, "after": 4250.0, "cp": "AC00006", "ts": "2026-08-12 20:00:00"}, {"id": "T00026", "acc": "AC00006", "type": "TRANSFER_IN", "amount": 750.0, "after": 8750.0, "cp": "AC00010", "ts": "2026-08-12 20:00:00"}, {"id": "T00027", "acc": "AC00013", "type": "WITHDRAWAL", "amount": 1000.0, "after": 7000.0, "cp": "-", "ts": "2026-08-13 14:00:00"}, {"id": "T00028", "acc": "AC00010", "type": "WITHDRAWAL", "amount": 2000.0, "after": 2250.0, "cp": "-", "ts": "2026-08-13 22:00:00"}, {"id": "T00029", "acc": "AC00012", "type": "DEPOSIT", "amount": 4000.0, "after": 8500.0, "cp": "-", "ts": "2026-08-14 22:00:00"}, {"id": "T00030", "acc": "AC00002", "type": "TRANSFER_OUT", "amount": 750.0, "after": 4250.0, "cp": "AC00004", "ts": "2026-08-15 05:00:00"}, {"id": "T00031", "acc": "AC00004", "type": "TRANSFER_IN", "amount": 750.0, "after": 16500.0, "cp": "AC00002", "ts": "2026-08-15 05:00:00"}, {"id": "T00032", "acc": "AC00008", "type": "DEPOSIT", "amount": 4000.0, "after": 23500.0, "cp": "-", "ts": "2026-08-15 17:00:00"}, {"id": "T00033", "acc": "AC00013", "type": "TRANSFER_OUT", "amount": 750.0, "after": 6250.0, "cp": "AC00006", "ts": "2026-08-16 00:00:00"}, {"id": "T00034", "acc": "AC00006", "type": "TRANSFER_IN", "amount": 750.0, "after": 9500.0, "cp": "AC00013", "ts": "2026-08-16 00:00:00"}, {"id": "T00035", "acc": "AC00010", "type": "DEPOSIT", "amount": 2000.0, "after": 4250.0, "cp": "-", "ts": "2026-08-17 01:00:00"}, {"id": "T00036", "acc": "AC00002", "type": "TRANSFER_OUT", "amount": 2000.0, "after": 2250.0, "cp": "AC00009", "ts": "2026-08-17 08:00:00"}, {"id": "T00037", "acc": "AC00009", "type": "TRANSFER_IN", "amount": 2000.0, "after": 17000.0, "cp": "AC00002", "ts": "2026-08-17 08:00:00"}, {"id": "T00038", "acc": "AC00001", "type": "TRANSFER_OUT", "amount": 2000.0, "after": 2000.0, "cp": "AC00006", "ts": "2026-08-17 15:00:00"}, {"id": "T00039", "acc": "AC00006", "type": "TRANSFER_IN", "amount": 2000.0, "after": 11500.0, "cp": "AC00001", "ts": "2026-08-17 15:00:00"}, {"id": "T00040", "acc": "AC00011", "type": "TRANSFER_OUT", "amount": 2000.0, "after": 15750.0, "cp": "AC00005", "ts": "2026-08-19 06:00:00"}, {"id": "T00041", "acc": "AC00005", "type": "TRANSFER_IN", "amount": 2000.0, "after": 7000.0, "cp": "AC00011", "ts": "2026-08-19 06:00:00"}, {"id": "T00042", "acc": "AC00011", "type": "WITHDRAWAL", "amount": 2000.0, "after": 13750.0, "cp": "-", "ts": "2026-08-20 09:00:00"}, {"id": "T00043", "acc": "AC00003", "type": "TRANSFER_OUT", "amount": 250.0, "after": 14000.0, "cp": "AC00009", "ts": "2026-08-21 10:00:00"}, {"id": "T00044", "acc": "AC00009", "type": "TRANSFER_IN", "amount": 250.0, "after": 17250.0, "cp": "AC00003", "ts": "2026-08-21 10:00:00"}, {"id": "T00045", "acc": "AC00013", "type": "WITHDRAWAL", "amount": 3000.0, "after": 3250.0, "cp": "-", "ts": "2026-08-22 02:00:00"}, {"id": "T00046", "acc": "AC00007", "type": "DEPOSIT", "amount": 2000.0, "after": 7750.0, "cp": "-", "ts": "2026-08-22 20:00:00"}, {"id": "T00047", "acc": "AC00003", "type": "DEPOSIT", "amount": 4000.0, "after": 18000.0, "cp": "-", "ts": "2026-08-23 04:00:00"}, {"id": "T00048", "acc": "AC00003", "type": "TRANSFER_OUT", "amount": 750.0, "after": 17250.0, "cp": "AC00010", "ts": "2026-08-24 00:00:00"}, {"id": "T00049", "acc": "AC00010", "type": "TRANSFER_IN", "amount": 750.0, "after": 5000.0, "cp": "AC00003", "ts": "2026-08-24 00:00:00"}, {"id": "T00050", "acc": "AC00006", "type": "TRANSFER_OUT", "amount": 500.0, "after": 11000.0, "cp": "AC00008", "ts": "2026-08-25 05:00:00"}, {"id": "T00051", "acc": "AC00008", "type": "TRANSFER_IN", "amount": 500.0, "after": 24000.0, "cp": "AC00006", "ts": "2026-08-25 05:00:00"}, {"id": "T00052", "acc": "AC00002", "type": "WITHDRAWAL", "amount": 1000.0, "after": 1250.0, "cp": "-", "ts": "2026-08-25 17:00:00"}, {"id": "T00053", "acc": "AC00001", "type": "DEPOSIT", "amount": 4000.0, "after": 6000.0, "cp": "-", "ts": "2026-08-26 10:00:00"}, {"id": "T00054", "acc": "AC00005", "type": "WITHDRAWAL", "amount": 1000.0, "after": 6000.0, "cp": "-", "ts": "2026-08-27 00:00:00"}, {"id": "T00055", "acc": "AC00009", "type": "DEPOSIT", "amount": 4000.0, "after": 21250.0, "cp": "-", "ts": "2026-08-28 05:00:00"}, {"id": "T00056", "acc": "AC00003", "type": "TRANSFER_OUT", "amount": 1500.0, "after": 15750.0, "cp": "AC00010", "ts": "2026-08-29 04:00:00"}, {"id": "T00057", "acc": "AC00010", "type": "TRANSFER_IN", "amount": 1500.0, "after": 6500.0, "cp": "AC00003", "ts": "2026-08-29 04:00:00"}, {"id": "T00058", "acc": "AC00008", "type": "TRANSFER_OUT", "amount": 1500.0, "after": 22500.0, "cp": "AC00012", "ts": "2026-08-29 10:00:00"}, {"id": "T00059", "acc": "AC00012", "type": "TRANSFER_IN", "amount": 1500.0, "after": 10000.0, "cp": "AC00008", "ts": "2026-08-29 10:00:00"}, {"id": "T00060", "acc": "AC00007", "type": "DEPOSIT", "amount": 1000.0, "after": 8750.0, "cp": "-", "ts": "2026-08-30 14:00:00"}, {"id": "T00061", "acc": "AC00011", "type": "DEPOSIT", "amount": 1000.0, "after": 14750.0, "cp": "-", "ts": "2026-08-31 23:00:00"}, {"id": "T00062", "acc": "AC00004", "type": "DEPOSIT", "amount": 1000.0, "after": 17500.0, "cp": "-", "ts": "2026-09-01 06:00:00"}, {"id": "T00063", "acc": "AC00010", "type": "WITHDRAWAL", "amount": 500.0, "after": 6000.0, "cp": "-", "ts": "2026-09-02 06:00:00"}, {"id": "T00064", "acc": "AC00003", "type": "TRANSFER_OUT", "amount": 1500.0, "after": 14250.0, "cp": "AC00007", "ts": "2026-09-03 21:00:00"}, {"id": "T00065", "acc": "AC00007", "type": "TRANSFER_IN", "amount": 1500.0, "after": 10250.0, "cp": "AC00003", "ts": "2026-09-03 21:00:00"}, {"id": "T00066", "acc": "AC00002", "type": "TRANSFER_OUT", "amount": 1000.0, "after": 250.0, "cp": "AC00011", "ts": "2026-09-04 01:00:00"}, {"id": "T00067", "acc": "AC00011", "type": "TRANSFER_IN", "amount": 1000.0, "after": 15750.0, "cp": "AC00002", "ts": "2026-09-04 01:00:00"}, {"id": "T00068", "acc": "AC00011", "type": "WITHDRAWAL", "amount": 1500.0, "after": 14250.0, "cp": "-", "ts": "2026-09-04 13:00:00"}, {"id": "T00069", "acc": "AC00008", "type": "WITHDRAWAL", "amount": 2000.0, "after": 20500.0, "cp": "-", "ts": "2026-09-05 15:00:00"}, {"id": "T00070", "acc": "AC00008", "type": "DEPOSIT", "amount": 1000.0, "after": 21500.0, "cp": "-", "ts": "2026-09-06 23:00:00"}, {"id": "T00071", "acc": "AC00012", "type": "WITHDRAWAL", "amount": 500.0, "after": 9500.0, "cp": "-", "ts": "2026-09-08 20:00:00"}, {"id": "T00072", "acc": "AC00009", "type": "DEPOSIT", "amount": 4000.0, "after": 25250.0, "cp": "-", "ts": "2026-09-09 12:00:00"}, {"id": "T00073", "acc": "AC00001", "type": "TRANSFER_OUT", "amount": 2000.0, "after": 4000.0, "cp": "AC00006", "ts": "2026-09-11 01:00:00"}, {"id": "T00074", "acc": "AC00006", "type": "TRANSFER_IN", "amount": 2000.0, "after": 13000.0, "cp": "AC00001", "ts": "2026-09-11 01:00:00"}, {"id": "T00075", "acc": "AC00012", "type": "TRANSFER_OUT", "amount": 750.0, "after": 8750.0, "cp": "AC00009", "ts": "2026-09-11 09:00:00"}, {"id": "T00076", "acc": "AC00009", "type": "TRANSFER_IN", "amount": 750.0, "after": 26000.0, "cp": "AC00012", "ts": "2026-09-11 09:00:00"}, {"id": "T00077", "acc": "AC00006", "type": "TRANSFER_OUT", "amount": 1500.0, "after": 11500.0, "cp": "AC00010", "ts": "2026-09-11 22:00:00"}, {"id": "T00078", "acc": "AC00010", "type": "TRANSFER_IN", "amount": 1500.0, "after": 7500.0, "cp": "AC00006", "ts": "2026-09-11 22:00:00"}, {"id": "T00079", "acc": "AC00006", "type": "TRANSFER_OUT", "amount": 500.0, "after": 11000.0, "cp": "AC00011", "ts": "2026-09-13 09:00:00"}, {"id": "T00080", "acc": "AC00011", "type": "TRANSFER_IN", "amount": 500.0, "after": 14750.0, "cp": "AC00006", "ts": "2026-09-13 09:00:00"}, {"id": "T00081", "acc": "AC00007", "type": "TRANSFER_OUT", "amount": 500.0, "after": 9750.0, "cp": "AC00004", "ts": "2026-09-14 03:00:00"}, {"id": "T00082", "acc": "AC00004", "type": "TRANSFER_IN", "amount": 500.0, "after": 18000.0, "cp": "AC00007", "ts": "2026-09-14 03:00:00"}, {"id": "T00083", "acc": "AC00008", "type": "DEPOSIT", "amount": 1000.0, "after": 22500.0, "cp": "-", "ts": "2026-09-15 15:00:00"}, {"id": "T00084", "acc": "AC00013", "type": "WITHDRAWAL", "amount": 1500.0, "after": 1750.0, "cp": "-", "ts": "2026-09-15 19:00:00"}, {"id": "T00085", "acc": "AC00012", "type": "TRANSFER_OUT", "amount": 1000.0, "after": 7750.0, "cp": "AC00006", "ts": "2026-09-16 10:00:00"}, {"id": "T00086", "acc": "AC00006", "type": "TRANSFER_IN", "amount": 1000.0, "after": 12000.0, "cp": "AC00012", "ts": "2026-09-16 10:00:00"}, {"id": "T00087", "acc": "AC00006", "type": "WITHDRAWAL", "amount": 500.0, "after": 11500.0, "cp": "-", "ts": "2026-09-17 11:00:00"}, {"id": "T00088", "acc": "AC00008", "type": "WITHDRAWAL", "amount": 1000.0, "after": 21500.0, "cp": "-", "ts": "2026-09-18 04:00:00"}, {"id": "T00089", "acc": "AC00010", "type": "TRANSFER_OUT", "amount": 250.0, "after": 7250.0, "cp": "AC00011", "ts": "2026-09-19 13:00:00"}, {"id": "T00090", "acc": "AC00011", "type": "TRANSFER_IN", "amount": 250.0, "after": 15000.0, "cp": "AC00010", "ts": "2026-09-19 13:00:00"}, {"id": "T00091", "acc": "AC00011", "type": "WITHDRAWAL", "amount": 3000.0, "after": 12000.0, "cp": "-", "ts": "2026-09-20 22:00:00"}, {"id": "T00092", "acc": "AC00011", "type": "WITHDRAWAL", "amount": 2000.0, "after": 10000.0, "cp": "-", "ts": "2026-09-21 06:00:00"}, {"id": "T00093", "acc": "AC00008", "type": "TRANSFER_OUT", "amount": 2000.0, "after": 19500.0, "cp": "AC00007", "ts": "2026-09-21 21:00:00"}, {"id": "T00094", "acc": "AC00007", "type": "TRANSFER_IN", "amount": 2000.0, "after": 11750.0, "cp": "AC00008", "ts": "2026-09-21 21:00:00"}, {"id": "T00095", "acc": "AC00007", "type": "TRANSFER_OUT", "amount": 2000.0, "after": 9750.0, "cp": "AC00002", "ts": "2026-09-24 05:00:00"}, {"id": "T00096", "acc": "AC00002", "type": "TRANSFER_IN", "amount": 2000.0, "after": 2250.0, "cp": "AC00007", "ts": "2026-09-24 05:00:00"}, {"id": "T00097", "acc": "AC00003", "type": "TRANSFER_OUT", "amount": 500.0, "after": 13750.0, "cp": "AC00001", "ts": "2026-09-24 18:00:00"}, {"id": "T00098", "acc": "AC00001", "type": "TRANSFER_IN", "amount": 500.0, "after": 4500.0, "cp": "AC00003", "ts": "2026-09-24 18:00:00"}, {"id": "T00099", "acc": "AC00008", "type": "TRANSFER_OUT", "amount": 1500.0, "after": 18000.0, "cp": "AC00003", "ts": "2026-09-26 10:00:00"}, {"id": "T00100", "acc": "AC00003", "type": "TRANSFER_IN", "amount": 1500.0, "after": 15250.0, "cp": "AC00008", "ts": "2026-09-26 10:00:00"}, {"id": "T00101", "acc": "AC00011", "type": "TRANSFER_OUT", "amount": 1500.0, "after": 8500.0, "cp": "AC00003", "ts": "2026-09-27 19:00:00"}, {"id": "T00102", "acc": "AC00003", "type": "TRANSFER_IN", "amount": 1500.0, "after": 16750.0, "cp": "AC00011", "ts": "2026-09-27 19:00:00"}, {"id": "T00103", "acc": "AC00003", "type": "WITHDRAWAL", "amount": 3000.0, "after": 13750.0, "cp": "-", "ts": "2026-09-29 09:00:00"}, {"id": "T00104", "acc": "AC00009", "type": "TRANSFER_OUT", "amount": 1000.0, "after": 25000.0, "cp": "AC00003", "ts": "2026-09-29 18:00:00"}, {"id": "T00105", "acc": "AC00003", "type": "TRANSFER_IN", "amount": 1000.0, "after": 14750.0, "cp": "AC00009", "ts": "2026-09-29 18:00:00"}, {"id": "T00106", "acc": "AC00004", "type": "WITHDRAWAL", "amount": 1000.0, "after": 17000.0, "cp": "-", "ts": "2026-09-30 09:00:00"}, {"id": "T00107", "acc": "AC00009", "type": "WITHDRAWAL", "amount": 2500.0, "after": 22500.0, "cp": "-", "ts": "2026-10-01 06:00:00"}, {"id": "T00108", "acc": "AC00005", "type": "TRANSFER_OUT", "amount": 250.0, "after": 5750.0, "cp": "AC00003", "ts": "2026-10-02 05:00:00"}, {"id": "T00109", "acc": "AC00003", "type": "TRANSFER_IN", "amount": 250.0, "after": 15000.0, "cp": "AC00005", "ts": "2026-10-02 05:00:00"}, {"id": "T00110", "acc": "AC00008", "type": "TRANSFER_OUT", "amount": 1000.0, "after": 17000.0, "cp": "AC00010", "ts": "2026-10-03 06:00:00"}, {"id": "T00111", "acc": "AC00010", "type": "TRANSFER_IN", "amount": 1000.0, "after": 8250.0, "cp": "AC00008", "ts": "2026-10-03 06:00:00"}, {"id": "T00112", "acc": "AC00003", "type": "TRANSFER_OUT", "amount": 1500.0, "after": 13500.0, "cp": "AC00010", "ts": "2026-10-04 17:00:00"}, {"id": "T00113", "acc": "AC00010", "type": "TRANSFER_IN", "amount": 1500.0, "after": 9750.0, "cp": "AC00003", "ts": "2026-10-04 17:00:00"}, {"id": "T00114", "acc": "AC00008", "type": "TRANSFER_OUT", "amount": 250.0, "after": 16750.0, "cp": "AC00011", "ts": "2026-10-04 21:00:00"}, {"id": "T00115", "acc": "AC00011", "type": "TRANSFER_IN", "amount": 250.0, "after": 8750.0, "cp": "AC00008", "ts": "2026-10-04 21:00:00"}]};
let me = null;
const fmt = n => "Rs " + Number(n).toLocaleString("en-IN",{minimumFractionDigits:2,maximumFractionDigits:2});
const $ = id => document.getElementById(id);
const now = () => new Date().toISOString().slice(0,19).replace("T"," ");

function msg(id, text, ok){ const el=$(id); el.textContent=text; el.className="msg "+(ok?"ok":"err"); }
function myAccounts(){ return DB.accounts.filter(a=>a.cust===me.id); }
function myTxns(acc){ return DB.txns.filter(t=>t.acc===acc); }

function doLogin(e){
  e.preventDefault();
  const email=$("lEmail").value.trim().toLowerCase(), pin=$("lPin").value.trim();
  const c = DB.customers.find(x=>x.email.toLowerCase()===email && x.pin===pin);
  if(!c){ msg("lMsg","Invalid email or PIN.",false); return false; }
  me=c; enterApp(); return false;
}
function doRegister(e){
  e.preventDefault();
  const name=$("rName").value.trim(), email=$("rEmail").value.trim().toLowerCase(), pin=$("rPin").value.trim();
  if(!/^\d{4}$/.test(pin)){ msg("rMsg","PIN must be exactly 4 digits.",false); return false; }
  if(DB.customers.some(x=>x.email.toLowerCase()===email)){ msg("rMsg","This email is already registered.",false); return false; }
  const cid="C"+String(DB.customers.length+1).padStart(4,"0");
  const acc="AC"+String(DB.accounts.length+1).padStart(5,"0");
  DB.customers.push({id:cid,name,email,pin});
  DB.accounts.push({acc,cust:cid,type:"SAVINGS",balance:0});
  msg("rMsg","Account created. Your customer ID is "+cid+". You can now log in.",true);
  e.target.reset(); return false;
}
function logout(){ me=null; $("app").classList.add("hidden"); $("home").classList.remove("hidden"); $("who").textContent=""; $("logout").classList.add("hidden"); $("loginForm").reset(); }
function enterApp(){
  $("home").classList.add("hidden"); $("app").classList.remove("hidden");
  $("who").textContent="Signed in as "+me.name; $("logout").classList.remove("hidden");
  refresh(); show("overview");
}
function refresh(){
  const accs=myAccounts();
  $("accCards").innerHTML = accs.map(a=>`<div class="acc"><div class="n">${a.acc}<span class="tag">${a.type}</span></div><div class="b">${fmt(a.balance)}</div></div>`).join("") || "<p>No accounts yet.</p>";
  document.querySelectorAll(".accSel").forEach(sel=>{
    const keep=sel.value;
    sel.innerHTML = accs.map(a=>`<option value="${a.acc}">${a.acc} (${a.type}) - ${fmt(a.balance)}</option>`).join("");
    if(keep && accs.some(a=>a.acc===keep)) sel.value=keep;
  });
  renderStatement();
}
function show(t){
  ["overview","deposit","withdraw","transfer","statement"].forEach(id=>$(id).classList.toggle("hidden", id!==t));
  document.querySelectorAll(".tabs button").forEach(b=>b.classList.toggle("on", b.dataset.t===t));
  refresh();
}
function find(acc){ return DB.accounts.find(a=>a.acc===acc); }
function record(acc, type, amount, cp){
  const a=find(acc); const ts=now();
  DB.txns.push({id:"T"+String(DB.txns.length+1).padStart(5,"0"),acc,type,amount,after:a.balance,cp,ts});
}
function amountOf(id){ const v=parseFloat($(id).value); if(!(v>0)) throw new Error("Amount must be greater than zero."); return Math.round(v*100)/100; }

function doDeposit(e){
  e.preventDefault();
  try{ const acc=e.target.querySelector(".accSel").value, amt=amountOf("dAmt");
    find(acc).balance+=amt; record(acc,"DEPOSIT",amt,"-");
    msg("dMsg","Deposited "+fmt(amt)+".",true); e.target.reset(); refresh();
  }catch(err){ msg("dMsg",err.message,false); }
  return false;
}
function doWithdraw(e){
  e.preventDefault();
  try{ const acc=e.target.querySelector(".accSel").value, amt=amountOf("wAmt"), a=find(acc);
    if(amt>a.balance) throw new Error("Insufficient funds.");
    a.balance-=amt; record(acc,"WITHDRAWAL",amt,"-");
    msg("wMsg","Withdrew "+fmt(amt)+".",true); e.target.reset(); refresh();
  }catch(err){ msg("wMsg",err.message,false); }
  return false;
}
function doTransfer(e){
  e.preventDefault();
  try{ const from=$("tFrom").value, to=$("tTo").value.trim().toUpperCase(), amt=amountOf("tAmt");
    const src=find(from), dst=find(to);
    if(!dst) throw new Error("Destination account not found.");
    if(dst.acc===src.acc) throw new Error("Cannot transfer to the same account.");
    if(amt>src.balance) throw new Error("Insufficient funds.");
    src.balance-=amt; dst.balance+=amt;
    record(src.acc,"TRANSFER_OUT",amt,dst.acc); record(dst.acc,"TRANSFER_IN",amt,src.acc);
    msg("tMsg","Transferred "+fmt(amt)+" to "+dst.acc+".",true); e.target.reset(); refresh();
  }catch(err){ msg("tMsg",err.message,false); }
  return false;
}
function renderStatement(){
  const sel=$("sAcc"); if(!sel) return;
  const accs=myAccounts();
  if(sel.options.length!==accs.length){ sel.innerHTML=accs.map(a=>`<option value="${a.acc}">${a.acc} (${a.type})</option>`).join(""); }
  const acc=sel.value||(accs[0]&&accs[0].acc);
  const rows=myTxns(acc).slice().reverse();
  $("stBody").innerHTML = rows.map(t=>{
    const cls=(t.type==="DEPOSIT"||t.type==="TRANSFER_IN")?"in":"out";
    const sign=cls==="in"?"+":"-";
    return `<tr><td>${t.ts}</td><td>${t.type}</td><td class="r ${cls}">${sign}${fmt(t.amount)}</td><td class="r">${fmt(t.after)}</td><td>${t.cp}</td></tr>`;
  }).join("") || `<tr><td colspan="5">No transactions yet.</td></tr>`;
}
</script>
</body></html>