# SendMe
SendMe - Chat and Task Marketplace App
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SendMe Dashboard</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101b32;color:white;
 font-family:Arial,sans-serif;padding:20px;
}
header{display:flex;align-items:center;gap:12px}
.logo{
 background:white;color:#101b32;padding:12px;
 border-radius:14px;font-size:23px;font-weight:bold
}
h1{margin:0;font-size:25px}
p{color:#aab8cc}
.card{
 background:#202d43;border-radius:18px;
 padding:20px;margin-top:20px
}
.balance{font-size:32px;font-weight:bold;margin:12px 0}
.green{color:#b8f34a}
.actions{display:flex;gap:10px;margin-top:18px}
button{
 border:0;border-radius:12px;padding:13px;
 background:#b8f34a;color:#101b32;
 font-weight:bold;cursor:pointer
}
.actions button{flex:1}
.section{margin-top:28px}
.task{
 background:#202d43;padding:17px;
 border-radius:14px;margin-top:12px
}
nav{
 position:fixed;bottom:0;left:0;width:100%;
 display:flex;justify-content:space-around;
 background:#202d43;padding:15px 5px;
 border-top:1px solid #39465b
}
nav button{background:transparent;color:white;padding:8px 4px}
nav button.active{color:#b8f34a}
main{padding-bottom:90px}
</style>
</head>
<body>
<header>
 <div class="logo">➤</div>
 <div>
  <h1>SendMe</h1>
  <p>You Send It. We Get It Done.</p>
 </div>
</header>

<main>
 <div class="card">
  <p>MY WALLET BALANCE</p>
  <div class="balance">$0.00</div>
  <p>Available balance</p>
  <div class="actions">
   <button onclick="alert('Send feature coming soon')">Send</button>
   <button onclick="alert('Receive feature coming soon')">Receive</button>
  </div>
 </div>

 <div class="section">
  <h2>What would you like to do?</h2>
  <div class="actions">
   <button onclick="showSection('tasks')">Find Tasks</button>
   <button onclick="showSection('post')">Post a Task</button>
  </div>
 </div>

 <div class="section" id="tasks">
  <h2>Explore Tasks</h2>
  <div class="task">
   <h3>Property Inspection</h3>
   <p>Inspect a property and submit a report.</p>
   <span class="green">View Task →</span>
  </div>
  <div class="task">
   <h3>Document Collection</h3>
   <p>Collect and deliver important documents.</p>
   <span class="green">View Task →</span>
  </div>
  <div class="task">
   <h3>Shopping Assistance</h3>
   <p>Purchase and deliver requested items.</p>
   <span class="green">View Task →</span>
  </div>
 </div>

 <div class="section" id="post">
  <h2>Post a Task</h2>
  <div class="task">
   <p>Create a task and set your budget.</p>
   <button onclick="alert('Task creation coming soon')">
    Create Task
   </button>
  </div>
 </div>
</main>

<nav>
 <button class="active" onclick="showSection('home')">⌂<br>Home</button>
 <button onclick="showSection('tasks')">▤<br>Tasks</button>
 <button onclick="alert('Chat coming soon')">☏<br>Chat</button>
 <button onclick="openWallet()">◈<br>Wallet</button>
 <button onclick="alert('Profile coming soon')">●<br>Profile</button>
</nav>
function openWallet() {
  document.querySelectorAll('main section').forEach(section => {
    section.style.display = 'none';
  });

  document.querySelectorAll('.wallet-screen').forEach(screen => {
    screen.style.display = 'block';
  });

  document.getElementById('walletScreen').scrollIntoView({
    behavior: 'smooth'
  });
}
<script>
function showSection(id){
 const section=document.getElementById(id);
 if(section) section.scrollIntoView({behavior:'smooth'});
}
</script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<script>
const SUPABASE_URL = (https://yupaqvuanuejqfoehjjl.supabase.co);
const SUPABASE_KEY = sb_publishable_iDCWScxC0ugbd-6slariVg_8TPV5Sz9;

const supabaseClient = window.supabase.createClient(
  SUPABASE_URL,
  SUPABASE_KEY
);

console.log("SendMe Supabase connection ready");
</script>
<style>
.wallet-screen {
  display: none;
  padding: 20px;
  color: white;
}
.wallet-screen h2 {
  font-size: 26px;
}
.wallet-balance {
  background: #172b49;
  padding: 22px;
  border-radius: 18px;
  margin: 18px 0;
}
.wallet-balance h1 {
  font-size: 32px;
  margin: 8px 0;
}
.wallet-assets {
  display: grid;
  gap: 12px;
}
.wallet-asset {
  background: #17212f;
  padding: 16px;
  border-radius: 14px;
  display: flex;
  justify-content: space-between;
}
.wallet-actions {
  display: flex;
  gap: 10px;
  margin: 18px 0;
}
.wallet-actions button {
  flex: 1;
  padding: 13px;
  border: 0;
  border-radius: 12px;
  background: #b5f34d;
  color: #101820;
  font-weight: bold;
}
</style>

<section class="wallet-screen" id="walletScreen">
  <h2>My Wallet</h2>

  <div class="wallet-balance">
    <p>Total balance</p>
    <h1>$0.00</h1>
    <small>Demo balance · No real funds</small>
  </div>

  <div class="wallet-actions">
    <button onclick="walletDemo('Send')">Send</button>
    <button onclick="walletDemo('Receive')">Receive</button>
    <button onclick="walletDemo('Withdraw')">Withdraw</button>
  </div>

  <h3>Your assets</h3>

  <div class="wallet-assets">
    <div class="wallet-asset"><span>₿ Bitcoin (BTC)</span><b>0 BTC</b></div>
    <div class="wallet-asset"><span>◆ Ethereum (ETH)</span><b>0 ETH</b></div>
    <div class="wallet-asset"><span>₮ Tether (USDT)</span><b>0 USDT</b></div>
    <div class="wallet-asset"><span>◎ USD Coin (USDC)</span><b>0 USDC</b></div>
  </div>
</section>

<script>
function walletDemo(action) {
  alert(action + " is a demo feature. Real wallet transactions are not enabled yet.");
}
</script>
</body>
</html>
