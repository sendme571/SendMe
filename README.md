<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WapGram</title>
<style>
.message-row {
  display: flex;
  margin: 10px 0;
}

.message-row.mine {
  justify-content: flex-end;
}

.message-row.theirs {
  justify-content: flex-start;
}
.message-bubble {
  max-width: 75%;
  padding: 10px 14px;
  border-radius: 14px;
  background: #172d49;
  color: white;
  overflow-wrap: anywhere;
  touch-action: pan-y;
  user-select: none;
  -webkit-user-select: none;
} 
.message-delete-menu button {
  font-size: 13px;
  padding: 8px 12px;
} 
.message-row.mine .message-bubble {
  background: #b8f34a;
  color: #071426;
}
.message-time {
  display: block;
  font-size: 11px;
  text-align: right;
  margin-top: 5px;
  opacity: 0.7;
}

:root {
  --navy:#071426;
  --panel:#10223a;
  --panel2:#172d49;
  --green:#b8f34a;
  --white:#ffffff;
  --muted:#9aabc0;
}
* {box-sizing:border-box}
body {
  margin:0;
  background:var(--navy);
  color:var(--white);
  font-family:Arial,sans-serif;
}
header {
  padding:22px 18px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-bottom:1px solid #20334b;
}
.logo {font-size:24px;font-weight:bold}
.logo span {color:var(--green)}
.header-label {color:var(--muted);font-size:12px}
main {max-width:650px;margin:auto;padding:18px 16px 100px}
.screen {display:none}
.screen.active {display:block}
h2 {font-size:23px;margin:12px 0}
p {color:var(--muted);line-height:1.5}
.card {
  background:var(--panel);
  padding:20px;
  border-radius:18px;
  margin:16px 0;
}
.balance-card {
  background:linear-gradient(135deg,#173b5a,#10223a);
  border:1px solid #29445f;
}
.balance-label {color:#c3d0df;font-size:14px}
.balance {font-size:34px;font-weight:bold;margin:12px 0}
.small {font-size:12px;color:var(--muted)}
.actions {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:12px;
  margin-top:20px;
}
button {
  border:0;
  border-radius:12px;
  padding:14px;
  font-weight:bold;
  font-size:14px;
  cursor:pointer;
}
.primary {background:var(--green);color:#102018}
.secondary {background:var(--panel2);color:white}
.full {width:100%;margin-top:12px}
.asset {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:15px 0;
  border-bottom:1px solid #263a52;
}
.asset:last-child {border-bottom:0}
.asset-name {font-weight:bold}
.asset-symbol {font-size:12px;color:var(--muted);margin-top:4px}
.asset-value {text-align:right}
.task {
  background:var(--panel);
  padding:16px;
  border-radius:14px;
  margin:12px 0;
}
.task h3 {margin:0 0 8px;font-size:16px}
.task p {font-size:13px;margin:6px 0}
input,textarea,select {
  width:100%;
  padding:14px;
  margin:8px 0 14px;
  border:1px solid #314761;
  border-radius:10px;
  background:#0b1b30;
  color:white;
  font-size:15px;
}
label {font-size:13px;color:#c4d1df}
.notice {
  background:#1c344b;
  border-radius:12px;
  padding:13px;
  color:#c7d5e5;
  font-size:13px;
  line-height:1.5;
  margin:12px 0;
}
.back {
  color:var(--green);
  background:none;
  padding:8px 0;
  margin-bottom:10px;
}
nav {
  position:fixed;
  bottom:0;
  left:0;
  right:0;
  background:#0b1b30;
  border-top:1px solid #263a52;
  display:flex;
  justify-content:space-around;
  padding:12px 4px calc(12px + env(safe-area-inset-bottom));
  z-index:10;
}
nav button {
  background:none;
  color:#aab9ca;
  padding:8px 5px;
  font-size:11px;
}
nav button.active {color:var(--green)}
nav span {display:block;font-size:18px;margin-bottom:4px}
.empty {text-align:center;padding:25px 10px}
#activeCallScreen {
  background: #071426;
  min-height: 100vh;
  color: white;
  padding: 20px;
}

.call-container {
  position: relative;
  text-align: center;
  max-width: 700px;
  margin: auto;
}

.remote-video-container {
  width: 100%;
  height: 65vh;
  background: #111827;
  border-radius: 18px;
  overflow: hidden;
}

#remoteCallVideo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.local-video-container {
  position: absolute;
  top: 85px;
  right: 15px;
  width: 110px;
  height: 150px;
  background: #1f2937;
  border: 2px solid #a3e635;
  border-radius: 12px;
  overflow: hidden;
}

#localCallVideo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.call-controls {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 25px;
  flex-wrap: wrap;
}

.call-controls button {
  padding: 13px 18px;
  border: none;
  border-radius: 12px;
  background: #263449;
  color: white;
  font-weight: bold;
}

#callScreenEndButton {
  background: #dc2626;
} 
.incoming-call-screen {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100vh;
  min-height: 100vh;
  z-index: 99999;
  background: linear-gradient(160deg, #071b36, #020914);
  color: white;
  display: none;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.incoming-call-screen.active {
  display: flex;
}

.incoming-call-content {
  width: 100%;
  padding: 30px 20px;
}

.incoming-call-label {
  color: #a8b8ca;
  font-size: 14px;
  margin-bottom: 55px;
}

.caller-avatar {
  width: 120px;
  height: 120px;
  margin: 0 auto 25px;
  border-radius: 50%;
  background: #263e5c;
  border: 3px solid #91a8c4;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 48px;
  color: white;
}

.incoming-call-content h2 {
  color: white;
  font-size: 27px;
  margin: 15px 0;
}

.incoming-call-content p {
  color: #a8b8ca;
}

.incoming-call-controls {
  display: flex;
  justify-content: center;
  gap: 65px;
  margin-top: 100px;
}

.incoming-call-controls button {
  width: 75px;
  height: 75px;
  border: none;
  border-radius: 50%;
  color: white;
  font-size: 25px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
}

.incoming-call-controls button span {
  font-size: 11px;
}

.decline-call {
  background: #e53945;
}

.accept-call {
  background: #20b85a;
}
</style>
</head>

<body>

<header>
  <div class="logo">Wap<span>Gram</span></div>
  <div class="header-label">Connect. Chat. Get Things Done.</div>
</header>
<section id="depositScreen" class="screen">
  <div class="card">
    <h2>Deposit Crypto</h2>
    <p>Select the cryptocurrency you want to deposit.</p>

    <label>Choose asset</label>
    <select id="depositAsset">
      <option value="BTC">Bitcoin (BTC)</option>
      <option value="ETH">Ethereum (ETH)</option>
      <option value="USDT">Tether (USDT)</option>
      <option value="USDC">USD Coin (USDC)</option>
    </select>

    <div class="notice">
      Your deposit address will appear here after secure wallet provider integration.
      Do not send funds to an unverified address.
    </div>

    <button class="primary full" onclick="showDepositInstructions()">
      Continue
    </button>

    <button class="secondary full" onclick="showScreen('walletScreen')">
      Back to Wallet
    </button>

    <div id="depositMessage" class="notice" style="display:none"></div>
  </div>
</section>
<!-- TASK DETAILS -->
<section id="taskDetailsScreen" class="screen">
  <button class="back" onclick="showScreen('tasksScreen')">
    ← Back to Tasks
  </button>

  <h2 id="detailTaskTitle">Task Details</h2>

  <div class="task">
    <p id="detailTaskCategory"></p>
    <p id="detailTaskDescription"></p>
    <p id="detailTaskLocation"></p>
    <p id="detailTaskBudget"></p>
    <p id="detailTaskStatus"></p>
  </div>

  <button class="primary full" id="acceptTaskButton">
    Accept Task
  </button>
<button class="secondary full" id="startTaskButton" style="display:none">
  Start Task
</button>
<button class="primary full" id="submitTaskButton" style="display:none">
  Submit Completed Task
</button>
  <div id="taskDetailsMessage" class="notice"></div>
  <button
  id="approveTaskButton"
  class="primary full"
  style="display:none;"
  onclick="approveSelectedTask()">
  Approve Work
</button>
<button
  id="disputeTaskButton"
  class="secondary full"
  style="display:none;"
  onclick="showDisputeForm()">
  Raise Dispute
</button>

<div id="disputeTaskFields" style="display:none;">
  <textarea
    id="disputeReason"
    placeholder="Explain why you are disputing this work..."
  ></textarea>

  <button
    class="primary full"
    onclick="submitTaskDispute()">
    Submit Dispute
  </button>
</div>
  <div id="submitTaskFields" style="display:none">
  <h3>Submit Completed Work</h3>

  <label>Completion report</label>
  <textarea id="completionReport" rows="4"
    placeholder="Describe the work you completed..." required></textarea>

  <label>Evidence (photo URL)</label>
  <input id="evidenceUrl" type="url"
    placeholder="Paste a link to your evidence (optional)">

  <button class="primary full" id="sendSubmissionButton">
    Send Submission
  </button>
</div>
</section>
<section id="adminScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">
    ← Back
  </button>

 <h2>WapGram Admin Dashboard</h2>
  <p>Manage and review customer disputes.</p>

  <div id="adminMessage" class="notice">
    Loading admin dashboard...
  </div>

  <div id="adminDisputeList"></div>

  <button class="secondary full" onclick="loadAdminDisputes()">
    Refresh Disputes
  </button>
</section>
<section id="notificationsScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">
    ← Back
  </button>

  <h2>Notifications</h2>
  <p>Stay updated on your tasks and disputes.</p>

  <div id="notificationMessage" class="notice">
    Loading notifications...
  </div>

  <div id="notificationList"></div>

  <button class="secondary full" onclick="loadNotifications()">
    Refresh Notifications
  </button>
</section>
<section id="profileScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">
    ← Back
  </button>

  <h2>My Profile</h2>
<div class="card">
  <h3>Profile Picture</h3>

  <img id="avatarPreview"
       src=""
       alt="Profile picture"
       style="width:100px;height:100px;border-radius:50%;object-fit:cover;display:none;">

  <input type="file"
         id="avatarFile"
         accept="image/*">

  <button type="button"
          class="primary full"
          onclick="uploadAvatar()">
    Upload Picture
  </button>

  <p id="avatarMessage" class="small"></p>
</div>
  <div class="card">
    <div id="profileMessage" class="notice">
      Your WapGram profile
    </div>

    <form id="profileForm">
      <label>Full Name</label>
      <input id="profileName" type="text" required>

      <label>Country</label>
      <input id="profileCountry" type="text">

      <label>City</label>
      <input id="profileCity" type="text">

      <label>About Me</label>
      <textarea id="profileBio"
        placeholder="Tell people a little about yourself..."></textarea>

      <button type="submit" class="primary full">
        Save Profile
      </button>
    </form>
  </div>
</section>
<main>
  
<section id="authScreen" class="screen active">
  <div class="card">
   <h2 id="authHeading">Welcome to WapGram</h2>
    <p id="authDescription">Sign in to continue.</p>

    <form id="authForm">
      <div id="nameField" style="display:none">
        <label>Full name</label>
        <input id="authName" placeholder="Your full name">
      </div>

      <label>Email address</label>
      <input id="authEmail" type="email" required placeholder="Enter your email">

      <label>Password</label>
      <input id="authPassword" type="password" required minlength="6" placeholder="Enter your password">

      <button class="primary full" type="submit" id="authButton">Log In</button>
    </form>

    <button class="secondary full" onclick="toggleAuthMode()" id="authToggle">
      Create a new account
    </button>

    <button class="back" onclick="resetPassword()">Forgot password?</button>

    <div id="authMessage" class="notice" style="display:none"></div>
  </div>
</section>
<!-- HOME -->
<section id="homeScreen" class="screen">
  <h2>Welcome to WapGram</h2>
  <p>Your tasks, conversations and payments in one place.</p>
<button
  class="secondary full"
  onclick="showScreen('notificationsScreen'); loadNotifications();">
  🔔 Notifications
  <span id="unreadNotificationCount">0</span>
</button>
  <div class="card balance-card">
    <div class="balance-label">Wallet balance</div>
    <div class="balance">$0.00</div>
    <div class="small">Demo balance · No real funds</div>
    <div class="actions">
      <button class="primary" onclick="openTransfer('send')">Send</button>
      <button class="secondary" onclick="openTransfer('receive')">Receive</button>
    </div>
    <button class="primary full" onclick="showScreen('depositScreen')">
  Deposit
</button>
    <button class="primary full" onclick="showScreen('withdrawScreen')">
  Withdraw
</button>
  </div>

  <h2>Quick actions</h2>
  <div class="actions">
    <button class="secondary" onclick="showScreen('tasksScreen')">Browse Tasks</button>
    <button class="secondary" onclick="showScreen('postScreen')">Post a Task</button>
    <button class="secondary" onclick="showScreen('walletScreen')">My Wallet</button>
    <button class="secondary" onclick="showPlaceholder('Chat')">Chat</button>
  </div>
  <button class="secondary full"
  onclick="showScreen('profileScreen'); loadUserProfile();">
  My Profile
</button>
  <button class="secondary" onclick="showScreen('notificationsScreen'); loadNotifications();">
  Notifications
</button>
<button
  class="secondary full"
  onclick="showScreen('adminScreen'); loadAdminDisputes();">
  Admin Dashboard
</button>

  <h2>Recent activity</h2>
  <div class="card">
    <p class="empty">No transactions yet.</p>
  </div>
</section>

<!-- TASKS -->
<section id="tasksScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">← Back</button>
  <h2>Browse Tasks</h2>
<p>Find tasks posted by people around the world.</p>

<div id="taskListMessage" class="notice">
  Loading available tasks...
</div>

<div id="taskList"></div>

<button class="secondary full" onclick="loadTasks()">
  Refresh Tasks
</button>
</section>

<!-- POST TASK -->
<section id="postScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">← Back</button>
  <h2>Post a Task</h2>
  <p>Describe what you need someone to do.</p>

  <form onsubmit="submitTask(event)">
    <label>Task title</label>
    <input id="taskTitle" required placeholder="What do you need done?">

    <label>Category</label>
    <select id="taskCategory">
      <option>Property inspection</option>
      <option>Shopping</option>
      <option>Delivery</option>
      <option>Document collection</option>
      <option>Other</option>
    </select>

    <label>Task description</label>
    <textarea id="taskDescription" rows="4" required placeholder="Describe the task..."></textarea>

    <label>Country</label>
<input id="taskCountry" required placeholder="Enter country">

<label>City or region</label>
<input id="taskLocation" required placeholder="Enter city or region">

<label>Task currency</label>
<select id="taskCurrency">
  <option value="USD">USD - US Dollar</option>
  <option value="NGN">NGN - Nigerian Naira</option>
  <option value="GBP">GBP - British Pound</option>
  <option value="EUR">EUR - Euro</option>
  <option value="CAD">CAD - Canadian Dollar</option>
  <option value="AUD">AUD - Australian Dollar</option>
</select>

    <label>Budget</label>
    <input id="taskBudget" type="number" min="1" required placeholder="Enter your budget">

    <button class="primary full" type="submit">Preview Task</button>
  </form>
  <div id="taskMessage" class="notice" style="display:none"></div>
</section>

<!-- WALLET -->
<section id="walletScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">← Back</button>
  <h2>My Wallet</h2>

  <div class="card balance-card">
    <div class="balance-label">Total wallet balance</div>
    <div class="balance">$0.00</div>
    <div class="small">Demo balance · No real funds</div>
  </div>

  <div class="actions">
    <button class="primary" onclick="openTransfer('send')">Send</button>
    <button class="secondary" onclick="openTransfer('receive')">Receive</button>
    <button class="secondary" onclick="showScreen('withdrawScreen')">Withdraw</button>
    <button class="secondary" onclick="showPlaceholder('Swap')">Swap</button>
  </div>

  <h2>Your assets</h2>
  <div class="card">
    <div class="asset">
      <div><div class="asset-name">Bitcoin</div><div class="asset-symbol">BTC</div></div>
      <div class="asset-value">$0.00</div>
    </div>
    <div id="walletDatabaseStatus" class="notice">
  Loading your wallet accounts...
</div>
 <h2>Transaction History</h2>

<div id="transactionHistory" class="card">
  <p>Loading transactions...</p>
</div>   
    <div class="asset">
      <div><div class="asset-name">Ethereum</div><div class="asset-symbol">ETH</div></div>
      <div class="asset-value">$0.00</div>
    </div>
    <div class="asset">
      <div><div class="asset-name">Tether</div><div class="asset-symbol">USDT</div></div>
      <div class="asset-value">$0.00</div>
    </div>
    <div class="asset">
      <div><div class="asset-name">USD Coin</div><div class="asset-symbol">USDC</div></div>
      <div class="asset-value">$0.00</div>
    </div>
  </div>
</section>

<!-- SEND / RECEIVE -->
<section id="transferScreen" class="screen">
  <button class="back" onclick="showScreen('walletScreen')">← Back to Wallet</button>
  <h2 id="transferHeading">Send</h2>

  <div id="sendFields">
    <form onsubmit="submitTransfer(event)">
      <label>Cryptocurrency</label>
      <select id="sendCoin">
        <option>BTC</option>
        <option>ETH</option>
        <option>USDT</option>
        <option>USDC</option>
      </select>
<label>Blockchain network</label>
<select id="sendNetwork">
  <option value="BITCOIN">Bitcoin Network</option>
  <option value="ERC20">Ethereum (ERC20)</option>
  <option value="TRC20">Tron (TRC20)</option>
  <option value="POLYGON">Polygon</option>
</select>
      <label>Recipient wallet address</label>
      <input id="sendAddress" placeholder="Enter wallet address" required>

      <label>Amount</label>
      <input id="sendAmount" type="number" min="0.000001" step="any" placeholder="0.00" required>

      <button class="primary full" type="submit">Continue</button>
    </form>
  </div>

  <div id="receiveFields" style="display:none">
    <div class="notice">
      Your receiving wallet address will appear here after a secure wallet provider is connected.
    </div>
    <p>Selected asset</p>
    <select id="receiveCoin">
      <option>BTC</option>
      <option>ETH</option>
      <option>USDT</option>
      <option>USDC</option>
    </select>
    <label>Blockchain network</label>
<select id="receiveNetwork">
  <option value="BITCOIN">Bitcoin Network</option>
  <option value="ERC20">Ethereum (ERC20)</option>
  <option value="TRC20">Tron (TRC20)</option>
  <option value="POLYGON">Polygon</option>
</select>
    <button class="secondary full" onclick="showReceiveInstructions()">
  View Receiving Instructions
</button>
  </div>

  <div id="transferMessage" class="notice" style="display:none"></div>
</section>

<!-- WITHDRAW -->
<section id="withdrawScreen" class="screen">
  <button class="back" onclick="showScreen('walletScreen')">← Back to Wallet</button>
  <h2>Withdraw to Bank</h2>
  <p>Convert eligible wallet funds and withdraw to a supported bank account.</p>

  <form onsubmit="submitWithdrawal(event)">
    <label>Asset to convert</label>
    <select id="withdrawCoin">
      <option>USDT</option>
      <option>USDC</option>
      <option>BTC</option>
      <option>ETH</option>
    </select>
<label>Network</label>
<select id="withdrawNetwork">
  <option value="ERC20">Ethereum (ERC20)</option>
  <option value="TRC20">Tron (TRC20)</option>
  <option value="POLYGON">Polygon</option>
  <option value="BITCOIN">Bitcoin Network</option>
</select>
    <label>Amount</label>
    <input id="withdrawAmount" type="number" min="0.000001" step="any" required placeholder="Enter amount">

    <label>Bank name</label>
    <input id="bankName" required placeholder="Enter bank name">

    <label>Account number</label>
    <input id="accountNumber" inputmode="numeric" required placeholder="Enter account number">

    <label>Account name</label>
    <input id="accountName" required placeholder="Enter account name">

    <button class="primary full" type="submit">Preview Withdrawal</button>
  </form>

  <div id="withdrawMessage" class="notice" style="display:none"></div>
  <div class="notice">Demo only. Do not enter real banking details. No withdrawal will be processed or stored.</div>
</section>

<!-- PLACEHOLDER -->
<section id="placeholderScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">← Back Home</button>
  <h2 id="placeholderHeading">Coming soon</h2>
  <div class="card">
   <p>This feature is being prepared for WapGram.</p>
  </div>
</section>
<section id="chatScreen" class="screen">
  <button class="back" onclick="showScreen('homeScreen')">
    ← Back
  </button>

  <h2>Messages</h2>
  <p>Your conversations in one place.</p>

  <div class="card">
    <input
  type="text"
  id="chatSearch"
  placeholder="Search WapGram users..."
>

<div id="chatSearchResults"></div>
    <div id="chatList">
      <p class="small">Your conversations will appear here.</p>
    </div>
    <div id="messageScreen" style="display:none;">
  <button class="back" onclick="closeConversation()">
    ← Back to Chats
  </button>

<div style="
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin:10px 0 15px;
">
  <h3 style="margin:0;">Conversation</h3>

  <div style="display:flex; align-items:center; gap:18px;">

    <button type="button" id="voiceCallButton"
      title="Voice call"
      style="background:none;border:none;color:#a3e635;padding:8px;">
      <svg width="25" height="25" viewBox="0 0 24 24"
        fill="none" stroke="currentColor" stroke-width="2"
        stroke-linecap="round" stroke-linejoin="round">
        <path d="M22 16.92v3a2 2 0 0 1-2.18 2
        19.79 19.79 0 0 1-8.63-3.07
        19.5 19.5 0 0 1-6-6
        19.79 19.79 0 0 1-3.07-8.67
        A2 2 0 0 1 4.11 2h3
        a2 2 0 0 1 2 1.72
        c.12.96.36 1.9.7 2.79
        a2 2 0 0 1-.45 2.11L8.09 9.91
        a16 16 0 0 0 6 6l1.27-1.27
        a2 2 0 0 1 2.11-.45
        c.89.34 1.83.58 2.79.7
        A2 2 0 0 1 22 16.92z"/>
      </svg>
    </button>

    <button type="button" id="videoCallButton"
      title="Video call"
      style="background:none;border:none;color:#a3e635;padding:8px;">
      <svg width="25" height="25" viewBox="0 0 24 24"
        fill="none" stroke="currentColor" stroke-width="2"
        stroke-linecap="round" stroke-linejoin="round">
        <rect x="3" y="5" width="13" height="14" rx="2"/>
        <path d="m16 10 5-3v10l-5-3"/>
      </svg>
    </button>
<button type="button" id="endCallButton"
  title="End call"
  style="background:#dc2626;border:none;color:white;
  padding:8px 12px;border-radius:8px;">
  End Call
</button>
  </div>
</div>
<div id="userOnlineStatus" class="small">
  Offline
</div>

  <div id="messageList" class="card">
    <p class="small">Your messages will appear here.</p>
  </div>

  <form id="messageForm">

  <input
    type="file"
    id="chatFileInput"
    accept="image/*,video/*,.pdf,.doc,.docx,.txt"
    style="display:none;"
  >

  <div
    id="replyPreview"
    style="display:none; padding:10px; margin-bottom:8px; background:#252b38; border-left:3px solid #a3e635; border-radius:8px;"
  >
    <small>Replying to:</small>
    <div id="replyPreviewText"></div>
    <button type="button" onclick="cancelReply()">✕ Cancel</button>
  </div>

  <div id="typingIndicator" class="small" style="display:none;">
    Someone is typing...
  </div>

  <div style="display:flex; align-items:center; gap:8px; width:100%;">

    <label
      for="chatFileInput"
      style="cursor:pointer; font-size:22px; padding:8px;"
    >📎</label>

    <input
      type="text"
      id="messageInput"
      placeholder="Type a message..."
      style="flex:1; min-width:0; margin:0;"
    >

   <button
  type="button"
  id="recordVoiceButton"
  style="
    width:44px;
    height:44px;
    min-width:44px;
    border-radius:50%;
    border:none;
    background:#a3e635;
    color:#101827;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:0;
    cursor:pointer;
  "
>
 <svg width="23" height="23" viewBox="0 0 24 24"
     fill="none" stroke="currentColor"
     stroke-width="2" stroke-linecap="round"
     stroke-linejoin="round">
  <path d="M2 10v4"/>
  <path d="M6 6v12"/>
  <path d="M10 3v18"/>
  <path d="M14 7v10"/>
  <path d="M18 5v14"/>
  <path d="M22 10v4"/>
</svg>
</button>
    <button
      type="submit"
      class="primary"
      style="padding:10px 14px;"
    >➤</button>

  </div>
</form>
</div>
  </div>
</section>
<section id="incomingCallScreen" class="screen incoming-call-screen">
  <div class="incoming-call-content">

    <div class="incoming-call-label">WapGram Incoming Call</div>

    <div class="caller-avatar">
      <span id="incomingCallerInitial">W</span>
    </div>

    <h2 id="incomingCallerName">Someone is calling...</h2>

    <p id="incomingCallType">Incoming voice call</p>

    <div class="incoming-call-controls">
      <button id="declineIncomingCallButton" class="decline-call">
        ✕
        <span>Decline</span>
      </button>

      <button id="acceptIncomingCallButton" class="accept-call">
        ✓
        <span>Accept</span>
      </button>
    </div>
   </div> 
</section>
<section id="activeCallScreen" class="screen">
  <div class="call-container">

    <h2 id="callTitle">WapGram Call</h2>
    <p id="callStatus">Connecting...</p>

    <div class="remote-video-container">
      <video id="remoteCallVideo"
        autoplay
        playsinline>
      </video>
    </div>

    <div class="local-video-container">
      <video id="localCallVideo"
        autoplay
        muted
        playsinline>
      </video>
    </div>

    <div class="call-controls">
      <button id="muteCallButton">Mute</button>
      <button id="cameraCallButton">Camera Off</button>
     <button id="callScreenEndButton">End Call</button>
    </div>

  </div>
</section>
<section id="incomingCallScreen" class="screen incoming-call-screen">
  <div class="incoming-call-content">

    <div class="incoming-call-label">WapGram Incoming Call</div>

    <div class="caller-avatar">
      <span id="incomingCallerInitial">W</span>
    </div>

    <h2 id="incomingCallerName">Someone is calling...</h2>

    <p id="incomingCallType">Incoming voice call</p>

    <div class="incoming-call-controls">
      <button id="declineIncomingCallButton" class="decline-call">
        ✕
        <span>Decline</span>
      </button>

      <button id="acceptIncomingCallButton" class="accept-call">
        ✓
        <span>Accept</span>
      </button>
    </div>

  </div>
</section>
</main>

<nav>
  <button class="active" onclick="showScreen('homeScreen',this)"><span>⌂</span>Home</button>
  <button onclick="showScreen('tasksScreen',this)"><span>▤</span>Tasks</button>
 <button onclick="showScreen('chatScreen',this); loadChats();">
  <span>◌</span>Chat
  <span id="unreadChatBadge" style="display:none;">0</span>
</button>
  <button onclick="showScreen('walletScreen',this)"><span>◈</span>Wallet</button>
  <button onclick="showScreen('profileScreen',this); loadUserProfile();">
  <span>◎</span>Profile
</button>
</nav>

<!-- Supabase connection setup -->
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<script>
const SUPABASE_URL = "https://yupaqvuanuejqfoehjjl.supabase.co";
const SUPABASE_KEY = "sb_publishable_iDCWScxC0ugbd-6slariVg_8TPV5Sz9";

let supabaseClient = null;
let otherUserId = null;
try {
  if (window.supabase && SUPABASE_URL.startsWith("https://") && SUPABASE_KEY.startsWith("sb_publishable_")) {
    supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
    console.log("Supabase client initialized. Connection not yet verified.");
  }
} catch (error) {
  console.error("Supabase setup error:", error);
}
  
let replyToMessageId = null;
  function startReply(messageId, messageText) {
  replyToMessageId = messageId;

  document.getElementById("replyPreviewText").textContent =
    messageText || "Attachment";

  document.getElementById("replyPreview").style.display = "block";
}

function cancelReply() {
  replyToMessageId = null;
  document.getElementById("replyPreview").style.display = "none";
  document.getElementById("replyPreviewText").textContent = "";
}
function showScreen(id, button) {
  document.querySelectorAll(".screen").forEach(screen => {
    screen.classList.remove("active");
  });

  const target = document.getElementById(id);
  if (target) target.classList.add("active");
  console.log("SCREEN REQUESTED:", id);
console.log("SCREEN FOUND:", !!target);
console.log("SCREEN CLASSES:", target?.className);
  if (id === "walletScreen") {
  loadWalletAccounts();
  loadTransactionHistory();
}
  if (id === "homeScreen") {
  loadUnreadNotificationCount();
}
  if (id === "tasksScreen") {
  loadTasks();
}
  document.querySelectorAll("nav button").forEach(item => {
    item.classList.remove("active");
  });

  if (button) button.classList.add("active");

  window.scrollTo({top:0, behavior:"smooth"});
}

function showPlaceholder(name, button) {
  document.getElementById("placeholderHeading").textContent = name + " — Coming Soon";
  showScreen("placeholderScreen", button);
}

function openTransfer(mode) {
  showScreen("transferScreen");
  document.getElementById("transferMessage").style.display = "none";

  const isSend = mode === "send";
  document.getElementById("transferHeading").textContent = isSend ? "Send Cryptocurrency" : "Receive Cryptocurrency";
  document.getElementById("sendFields").style.display = isSend ? "block" : "none";
  document.getElementById("receiveFields").style.display = isSend ? "none" : "block";
}

function submitTransfer(event) {
  event.preventDefault();

  const amount = Number(document.getElementById("sendAmount").value);
  const address = document.getElementById("sendAddress").value.trim();
  const coin = document.getElementById("sendCoin").value;
  const network = document.getElementById("sendNetwork").value;

  if (!address || !Number.isFinite(amount) || amount <= 0) {
    alert("Please enter a valid wallet address and amount.");
    return;
  }

  const message = document.getElementById("transferMessage");

  message.textContent =
    "TRANSFER PREVIEW\n" +
    "Cryptocurrency: " + coin + "\n" +
    "Network: " + network + "\n" +
    "Amount: " + amount + " " + coin + "\n" +
    "Recipient: " + address + "\n\n" +
    "Demo only. No cryptocurrency has been sent or moved.";

  message.style.whiteSpace = "pre-line";
  message.style.display = "block";
}
function submitWithdrawal(event) {
  event.preventDefault();

  const asset = document.getElementById("withdrawCoin").value;
  const network = document.getElementById("withdrawNetwork").value;
  const amount = Number(document.getElementById("withdrawAmount").value);
  const bank = document.getElementById("bankName").value.trim();
  const account = document.getElementById("accountNumber").value.trim();
  const accountName = document.getElementById("accountName").value.trim();

  if (!Number.isFinite(amount) || amount <= 0) {
    alert("Please enter a valid amount.");
    return;
  }

  if (!bank || !account || !accountName) {
    alert("Please complete all bank details.");
    return;
  }

  const maskedAccount = "****" + account.slice(-4);
  const message = document.getElementById("withdrawMessage");

  message.textContent =
    "WITHDRAWAL PREVIEW\n" +
    "Asset: " + asset + "\n" +
    "Network: " + network + "\n" +
    "Amount: " + amount + " " + asset + "\n" +
    "Bank: " + bank + "\n" +
    "Account: " + maskedAccount + "\n" +
    "Account name: " + accountName + "\n\n" +
    "Demo only. No withdrawal has been processed or saved.";

  message.style.whiteSpace = "pre-line";
  message.style.display = "block";
}
async function submitTask(event) {
  event.preventDefault();

  if (!supabaseClient) {
    alert("Supabase is not connected.");
    return;
  }

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    alert("Please log in before posting a task.");
    return;
  }
  const country = document.getElementById("taskCountry").value.trim();
  const city = document.getElementById("taskLocation").value.trim();
  const budget = Number(document.getElementById("taskBudget").value);

  if (!country || !city || !Number.isFinite(budget) || budget <= 0) {
    alert("Please enter a valid country, city and budget.");
    return;
  }

  const task = {
    customer_id: user.id,
    title: document.getElementById("taskTitle").value.trim(),
    category: document.getElementById("taskCategory").value,
    description: document.getElementById("taskDescription").value.trim(),
    location_text: city + ", " + country,
    budget_amount: budget,
    currency_code: document.getElementById("taskCurrency").value,
    status: "open"
  };

  const message = document.getElementById("taskMessage");
  message.textContent = "Publishing task...";
  message.style.display = "block";

  const { error } = await supabaseClient
    .from("tasks")
    .insert(task);

  if (error) {
    message.textContent = "Could not publish task: " + error.message;
    return;
  }

  message.textContent = "Your worldwide task has been published successfully!";
  document.querySelector("#postScreen form").reset();
  
}
let isSignUpMode = false;

function toggleAuthMode() {
  isSignUpMode = !isSignUpMode;

  document.getElementById("authHeading").textContent =
    isSignUpMode ? "Create your WapGram account" : "Welcome to WapGram";

  document.getElementById("authDescription").textContent =
    isSignUpMode ? "Register to get started." : "Sign in to continue.";

  document.getElementById("authButton").textContent =
    isSignUpMode ? "Create Account" : "Log In";

  document.getElementById("authToggle").textContent =
    isSignUpMode ? "Already have an account? Log in" : "Create a new account";

  document.getElementById("nameField").style.display =
    isSignUpMode ? "block" : "none";

  document.getElementById("authMessage").style.display = "none";
}

async function resetPassword() {
  const email = document.getElementById("authEmail").value.trim();

  if (!email) {
    alert("Enter your email address first.");
    return;
  }

  const { error } = await supabaseClient.auth.resetPasswordForEmail(email);

  alert(error ? error.message : "Password reset instructions requested. Check your email.");
}

document.getElementById("authForm").addEventListener("submit", async (event) => {
  event.preventDefault();

  if (!supabaseClient) {
    alert("Supabase is not connected. Please check your configuration.");
    return;
  }

  const email = document.getElementById("authEmail").value.trim();
  const password = document.getElementById("authPassword").value;
  const fullName = document.getElementById("authName").value.trim();

  const button = document.getElementById("authButton");
  const message = document.getElementById("authMessage");

  button.disabled = true;
  button.textContent = "Please wait...";

  try {
    let result;

    if (isSignUpMode) {
      result = await supabaseClient.auth.signUp({
        email,
        password,
        options: {
          data: { full_name: fullName }
        }
      });
    } else {
      result = await supabaseClient.auth.signInWithPassword({
        email,
        password
      });
    }

    if (result.error) throw result.error;

    if (isSignUpMode && !result.data.session) {
      message.textContent = "Account created. Check your email to confirm your account before logging in.";
      message.style.display = "block";
   } else {
 message.textContent = "Welcome to WapGram!";
  message.style.display = "block";

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    throw new Error("Login succeeded, but your session could not be verified. Please try again.");
  }

  currentUserId = user.id;
  listenForIncomingCalls();    
  await updateUnreadChatBadge();
// Remove previous delivery listener
if (window.deliveryChannel) {
  await supabaseClient.removeChannel(window.deliveryChannel);
}

window.deliveryChannel = supabaseClient
  .channel("sendme-delivery-" + currentUserId)
  .on("postgres_changes", {
    event: "*",
    schema: "public",
    table: "messages"
}, async (payload) => {
  const incomingMessage = payload.new;

  if (!incomingMessage?.conversation_id) return;

  // Mark only newly received messages as delivered
  if (
    payload.eventType === "INSERT" &&
    incomingMessage.sender_id !== currentUserId
  ) {
    const { error } = await supabaseClient.rpc(
      "mark_conversation_delivered",
      {
        p_conversation_id: incomingMessage.conversation_id
      }
    );

    if (error) {
      console.error("Delivery receipt error:", error.message);
    }
  }

  // Refresh unread badge
  await updateUnreadChatBadge();

  // Refresh receipts in the open conversation
  if (
    activeConversationId === incomingMessage.conversation_id
  ) {
    await openConversation(activeConversationId);
  }
})
.subscribe((status) => {
  console.log("Delivery channel status:", status);
});
  showScreen("homeScreen");
}
  } catch (error) {
    message.textContent = error.message;
    message.style.display = "block";
  } finally {
    button.disabled = false;
    button.textContent = isSignUpMode ? "Create Account" : "Log In";
  }
});
  document.getElementById("profileForm").addEventListener(
  "submit",
  saveUserProfile
);
  document.getElementById("chatSearch").addEventListener(
  "input",
  searchSendMeUsers
);
  document.getElementById("messageForm").addEventListener(
  "submit",
  sendMessage
); 
async function loadWalletAccounts() {
  const status = document.getElementById("walletDatabaseStatus");

  if (!supabaseClient) {
    status.textContent = "Supabase is not connected.";
    return;
  }

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    status.textContent = "Please log in to view your wallet accounts.";
    return;
  }

  const { data, error } = await supabaseClient
    .from("wallets")
    .select("asset")
    .eq("user_id", user.id);

  if (error) {
    status.textContent = "Could not load wallet accounts: " + error.message;
    return;
  }

  const assets = data.map(wallet => wallet.asset);

  status.textContent = assets.length
    ? "Your Supabase wallet accounts are connected: " + assets.join(", ")
    : "No wallet accounts found for this user.";
} 
async function loadTransactionHistory() {
  const container = document.getElementById("transactionHistory");

  if (!container || !supabaseClient) return;

  container.textContent = "Loading transactions...";

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    container.textContent = "Please log in to view transactions.";
    return;
  }

  const { data, error } = await supabaseClient
    .from("wallet_transactions")
    .select("asset, amount, direction, status, description, created_at")
    .eq("user_id", user.id)
    .order("created_at", { ascending: false })
    .limit(30);

  if (error) {
    container.textContent = "Could not load transactions: " + error.message;
    return;
  }

  container.replaceChildren();

  if (!data || data.length === 0) {
    container.textContent = "No transactions yet.";
    return;
  }

  data.forEach(tx => {
    const item = document.createElement("div");
    item.className = "asset";

    const details = document.createElement("div");
    const name = document.createElement("div");
    name.className = "asset-name";
    name.textContent = tx.direction.toUpperCase() + " · " + tx.asset;

    const description = document.createElement("div");
    description.className = "asset-symbol";
    description.textContent = tx.description || "Wallet transaction";

    const date = document.createElement("div");
    date.className = "asset-symbol";
    date.textContent = new Date(tx.created_at).toLocaleString();

    details.append(name, description, date);

    const amount = document.createElement("div");
    amount.className = "asset-value";
    amount.textContent = tx.amount + " " + tx.asset;

    const status = document.createElement("div");
    status.className = "asset-symbol";
    status.textContent = tx.status;

    const right = document.createElement("div");
    right.append(amount, status);

    item.append(details, right);
    container.appendChild(item);
  });
}  
 function showDepositInstructions() {
  const asset = document.getElementById("depositAsset").value;
  const message = document.getElementById("depositMessage");

  message.textContent =
    "You selected " + asset +
    ". Your secure deposit address is not available yet. Please wait until WapGram connects an authorised wallet provider.";

  message.style.display = "block";
} 
function showReceiveInstructions() {
  const coin = document.getElementById("receiveCoin").value;
  const network = document.getElementById("receiveNetwork").value;
  const message = document.getElementById("transferMessage");

  message.textContent =
    "RECEIVE DETAILS\n" +
    "Cryptocurrency: " + coin + "\n" +
    "Network: " + network + "\n\n" +
    "Your personal receiving address will appear here after secure wallet provider integration.\n" +
    "Do not send funds to an unverified address.";

  message.style.whiteSpace = "pre-line";
  message.style.display = "block";
}
async function loadTasks() {
  const message = document.getElementById("taskListMessage");
  const list = document.getElementById("taskList");

  list.replaceChildren();
  message.textContent = "Connecting to Supabase...";

  try {
    if (!supabaseClient) {
      message.textContent = "Supabase is not connected.";
      return;
    }

    const { data: { user }, error: userError } =
  await supabaseClient.auth.getUser();

if (userError || !user) {
  message.textContent = "Please log in first.";
  return;
}
currentUserId = user.id;
const { data, error } = await supabaseClient
  .from("tasks")
  .select("id, customer_id, worker_id, title, category, description, location_text, budget_amount, currency_code, status, completion_report, evidence_url, created_at")
  .or("status.eq.open,worker_id.eq." + user.id + ",customer_id.eq." + user.id)
  .order("created_at", { ascending: false });

    if (error) throw error;

    if (!data || data.length === 0) {
      message.textContent = "No open tasks available yet.";
      return;
    }

    message.textContent = data.length + " task(s) available.";

    data.forEach(task => {
      const card = document.createElement("div");
      card.className = "task";

      const title = document.createElement("h3");
      title.textContent = task.title;

      const description = document.createElement("p");
      description.textContent = task.description;

      const location = document.createElement("p");
      location.textContent = "Location: " + task.location_text;

      const budget = document.createElement("p");
      budget.textContent = "Budget: " + task.budget_amount + " " + task.currency_code;

      card.append(title, description, location, budget);

const viewButton = document.createElement("button");
viewButton.className = "primary full";
viewButton.textContent = "View Task";
viewButton.addEventListener("click", () => showTaskDetails(task));

card.appendChild(viewButton);
list.appendChild(card);
    });

  } catch (error) {
    message.textContent = "Task loading error: " + error.message;
  }
}  
 let selectedTask = null;
let currentUserId = null;
function showTaskDetails(task) {
  selectedTask = task;

  document.getElementById("detailTaskTitle").textContent = task.title;
  document.getElementById("detailTaskCategory").textContent =
    "Category: " + (task.category || "Other");
  document.getElementById("detailTaskDescription").textContent =
    "Description: " + task.description;
  document.getElementById("detailTaskLocation").textContent =
    "Location: " + task.location_text;
  document.getElementById("detailTaskBudget").textContent =
    "Budget: " + task.budget_amount + " " + task.currency_code;
  document.getElementById("detailTaskStatus").textContent =
    "Status: " + task.status;

  const message = document.getElementById("taskDetailsMessage");
  const approveButton = document.getElementById("approveTaskButton");

approveButton.style.display = "none";

if (
  task.status === "submitted" &&
  task.customer_id === currentUserId
) {
  approveButton.style.display = "block";
  approveButton.onclick = approveSelectedTask;
}
console.log("Task customer:", task.customer_id);
console.log("Logged-in user:", currentUserId);
console.log("Task status:", task.status);
  const disputeButton = document.getElementById("disputeTaskButton");

disputeButton.style.display = "none";

document.getElementById("disputeTaskFields").style.display = "none";

if (
  task.status === "submitted" &&
  task.customer_id === currentUserId
) {
  disputeButton.style.display = "block";
}
  message.textContent = "";

  if (task.status === "submitted") {
    message.textContent =
      "Worker's completion report: " +
      (task.completion_report || "No report provided.");

    if (task.evidence_url) {
      const evidence = document.createElement("a");
      evidence.textContent = "View submitted evidence";
      evidence.href = task.evidence_url;
      evidence.target = "_blank";
      evidence.rel = "noopener noreferrer";

      message.appendChild(document.createElement("br"));
      message.appendChild(evidence);
    }
  }

  const startButton = document.getElementById("startTaskButton");
  startButton.style.display = "none";

  if (task.status === "assigned") {
    startButton.style.display = "block";
    startButton.onclick = startSelectedTask;
  }

  const submitButton = document.getElementById("submitTaskButton");
  const submitFields = document.getElementById("submitTaskFields");

  submitButton.style.display = "none";
  submitFields.style.display = "none";

  if (task.status === "in_progress") {
    submitButton.style.display = "block";
    submitFields.style.display = "block";
  }

  const acceptButton = document.getElementById("acceptTaskButton");
  acceptButton.style.display = "none";

  if (task.status === "open" && task.customer_id !== currentUserId) {
    acceptButton.style.display = "block";
    acceptButton.onclick = acceptSelectedTask;
  }

  showScreen("taskDetailsScreen");
}
function showDisputeForm() {
  document.getElementById("disputeTaskFields").style.display = "block";
  document.getElementById("disputeTaskButton").style.display = "none";
}  
async function approveSelectedTask() {
  if (!selectedTask) return;

  const { error } = await supabaseClient.rpc("approve_task", {
    p_task_id: selectedTask.id
  });

  if (error) {
    alert("Could not approve work: " + error.message);
    return;
  }

  alert("Work approved successfully!");

  showScreen("tasksScreen");
  loadTasks();
}
async function acceptSelectedTask() {
  const message = document.getElementById("taskDetailsMessage");
  const button = document.getElementById("acceptTaskButton");

  if (!selectedTask) {
    message.textContent = "Please select a task first.";
    return;
  }

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    message.textContent = "Please log in first.";
    return;
  }

  if (selectedTask.customer_id === user.id) {
    message.textContent = "You cannot accept your own task.";
    return;
  }

  button.disabled = true;
  message.textContent = "Accepting task...";

  const { error } = await supabaseClient.rpc("accept_task", {
    p_task_id: selectedTask.id
  });

  if (error) {
    message.textContent = "Could not accept task: " + error.message;
    button.disabled = false;
    return;
  }

  selectedTask.status = "assigned";

  document.getElementById("detailTaskStatus").textContent =
    "Status: assigned";

  message.textContent = "Task accepted successfully!";
} 
  async function loadUnreadNotificationCount() {
  const counter = document.getElementById("unreadNotificationCount");

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    counter.textContent = "0";
    return;
  }

  const { count, error } = await supabaseClient
    .from("notifications")
    .select("*", { count: "exact", head: true })
    .eq("user_id", user.id)
    .eq("is_read", false);

  if (error) {
    console.error("Notification count error:", error.message);
    return;
  }

  counter.textContent = count || 0;
}
  async function loadUserProfile() {
  const message = document.getElementById("profileMessage");

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    message.textContent = "Please log in first.";
    return;
  }

  const { data, error } = await supabaseClient
    .from("user_profiles")
    .select("full_name, country, city, bio, avatar_url")
    .eq("id", user.id)
    .maybeSingle();

  if (error) {
    message.textContent = "Could not load profile: " + error.message;
    return;
  }

  if (data) {
    document.getElementById("profileName").value = data.full_name || "";
    document.getElementById("profileCountry").value = data.country || "";
    document.getElementById("profileCity").value = data.city || "";
    document.getElementById("profileBio").value = data.bio || "";
    const preview = document.getElementById("avatarPreview");

if (data.avatar_url) {
  preview.src = data.avatar_url;
  preview.style.display = "block";
}
  }

  message.textContent = "Your profile is ready.";
}
  async function uploadAvatar() {
  const file = document.getElementById("avatarFile").files[0];
  const message = document.getElementById("avatarMessage");

  if (!file) {
    message.textContent = "Please select a picture first.";
    return;
  }

  if (!file.type.startsWith("image/")) {
    message.textContent = "Please select an image file.";
    return;
  }

  if (file.size > 5 * 1024 * 1024) {
    message.textContent = "Image must be smaller than 5 MB.";
    return;
  }

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    message.textContent = "Please log in first.";
    return;
  }

  message.textContent = "Uploading picture...";

  const filePath = user.id + "/" + Date.now() + "-" + file.name;

  const { error: uploadError } = await supabaseClient.storage
    .from("avatars")
    .upload(filePath, file, {
      upsert: false
    });

  if (uploadError) {
    message.textContent = "Upload failed: " + uploadError.message;
    return;
  }

  const { data: publicData } = supabaseClient.storage
    .from("avatars")
    .getPublicUrl(filePath);

  const avatarUrl = publicData.publicUrl;

  const { error: updateError } = await supabaseClient
    .from("user_profiles")
    .update({ avatar_url: avatarUrl })
    .eq("id", user.id);

  if (updateError) {
    message.textContent = "Picture uploaded, but profile update failed: " + updateError.message;
    return;
  }

  const preview = document.getElementById("avatarPreview");
  preview.src = avatarUrl;
  preview.style.display = "block";

  message.textContent = "Profile picture uploaded successfully!";
}
  async function saveUserProfile(event) {
  event.preventDefault();

  const message = document.getElementById("profileMessage");

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    message.textContent = "Please log in first.";
    return;
  }

  const profile = {
    id: user.id,
    full_name: document.getElementById("profileName").value.trim(),
    country: document.getElementById("profileCountry").value.trim(),
    city: document.getElementById("profileCity").value.trim(),
    bio: document.getElementById("profileBio").value.trim(),
    updated_at: new Date().toISOString()
  };

  const { error } = await supabaseClient
    .from("user_profiles")
    .upsert(profile, { onConflict: "id" });

  if (error) {
    message.textContent = "Could not save profile: " + error.message;
    return;
  }

  message.textContent = "Profile saved successfully!";
}
async function loadNotifications() {
  const message = document.getElementById("notificationMessage");
  const list = document.getElementById("notificationList");

  list.replaceChildren();
  message.textContent = "Loading notifications...";

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    message.textContent = "Please log in first.";
    return;
  }

  const { data, error } = await supabaseClient
    .from("notifications")
    .select("*")
    .eq("user_id", user.id)
    .order("created_at", { ascending: false });

  if (error) {
    message.textContent = "Could not load notifications: " + error.message;
    return;
  }

  if (!data || data.length === 0) {
    message.textContent = "No notifications yet.";
    return;
  }

  message.textContent = data.length + " notification(s) found.";

  data.forEach(notification => {
    const card = document.createElement("div");
    card.className = "task";

    const heading = document.createElement("h3");
    heading.textContent = notification.title;

    const details = document.createElement("p");
    details.textContent = notification.message;

    const status = document.createElement("p");
    status.textContent = notification.is_read ? "Read" : "Unread";

    card.append(heading, details, status);

if (!notification.is_read) {
  const readButton = document.createElement("button");
  readButton.className = "secondary full";
  readButton.textContent = "Mark as Read";

  readButton.addEventListener("click", async () => {
    const { error } = await supabaseClient
      .from("notifications")
      .update({ is_read: true })
      .eq("id", notification.id);

    if (error) {
      alert("Could not mark notification as read: " + error.message);
      return;
    }

    loadNotifications();
    loadUnreadNotificationCount();
  });

  card.appendChild(readButton);
}

list.appendChild(card);
    
  });
}
 async function updateUnreadChatBadge() {
  const badge = document.getElementById("unreadChatBadge");

  if (!badge || !currentUserId || !supabaseClient) return;

  const { count, error } = await supabaseClient
    .from("messages")
    .select("id", { count: "exact", head: true })
    .is("read_at", null)
    .neq("sender_id", currentUserId);

  if (error) {
    console.error("Unread message count error:", error.message);
    return;
  }

  const unreadCount = count || 0;

  badge.textContent = unreadCount > 99 ? "99+" : unreadCount;
  badge.style.display = unreadCount > 0 ? "inline-block" : "none";
}
async function loadChats() {
  const list = document.getElementById("chatList");
  list.innerHTML = `<p class="small">Loading conversations...</p>`;

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    list.innerHTML = `<p>Please log in first.</p>`;
    return;
  }

  const { data, error } = await supabaseClient
    .from("conversation_members")
    .select(`
      conversation_id,
      conversations (
        id,
        created_at,
        conversation_members (
          user_id,
          user_profiles (
            full_name,
            avatar_url
          )
        )
      )
    `)
    .eq("user_id", user.id);

  if (error) {
    list.innerHTML = `<p>Could not load chats: ${error.message}</p>`;
    return;
  }

  if (!data || data.length === 0) {
    list.innerHTML = `<p class="small">No conversations yet.</p>`;
    return;
  }

  list.innerHTML = "";

  for (const item of data) {
    const conversation = item.conversations;

    if (!conversation) continue;

    const members = conversation.conversation_members || [];

    const otherMember = members.find(
      member => member.user_id !== user.id
    );

    if (!otherMember) continue;

    const otherProfile = otherMember.user_profiles;
    const otherName = otherProfile?.full_name || "WapGram User";
    const avatarUrl = otherProfile?.avatar_url;

    const { data: latestMessages, error: messageError } =
      await supabaseClient
        .from("messages")
        .select("body, created_at")
        .eq("conversation_id", item.conversation_id)
        .order("created_at", { ascending: false })
        .limit(1);

    if (messageError) {
      console.error("Could not load latest message:", messageError.message);
    }

    const chat = document.createElement("div");
    chat.className = "card";
    chat.style.cursor = "pointer";

    const avatar = document.createElement("img");
    avatar.src = avatarUrl || "";
    avatar.alt = "";
    avatar.style.width = "48px";
    avatar.style.height = "48px";
    avatar.style.borderRadius = "50%";
    avatar.style.objectFit = "cover";
    avatar.style.background = "#24364d";

    if (!avatarUrl) {
      avatar.style.display = "none";
    }

    const details = document.createElement("div");

    const name = document.createElement("p");
    name.textContent = otherName;

    const preview = document.createElement("small");
    preview.textContent = latestMessages?.length
      ? latestMessages[0].body
      : "No messages yet";

    const date = document.createElement("small");
    date.textContent = latestMessages?.length
      ? new Date(latestMessages[0].created_at).toLocaleString()
      : new Date(conversation.created_at).toLocaleString();

    details.appendChild(name);
    details.appendChild(preview);
    details.appendChild(date);

    const row = document.createElement("div");
    row.style.display = "flex";
    row.style.alignItems = "center";
    row.style.gap = "12px";

    row.appendChild(avatar);
    row.appendChild(details);
    chat.appendChild(row);

    chat.onclick = () => {
      openConversation(item.conversation_id);
    };

    list.appendChild(chat);
  }
}
  async function searchSendMeUsers() {
  console.log("SendMe user search is running"); 
  const search = document.getElementById("chatSearch").value.trim();
  const results = document.getElementById("chatSearchResults");

  if (search.length < 2) {
    results.innerHTML = "";
    return;
  }

  const { data, error } = await supabaseClient
    .from("user_profiles")
    .select("id, full_name")
    .ilike("full_name", `%${search}%`)
    .limit(10);

  if (error) {
  results.textContent = "Search error: " + error.message;
  return;
}
  results.innerHTML = "";

  data.forEach(person => {
    if (person.id === currentUserId) return;

    const button = document.createElement("button");
    button.className = "secondary full";
    button.textContent = person.full_name || "WapGram User";

    button.onclick = () => startChatWithUser(person.id);

    results.appendChild(button);
  });
}
async function startChatWithUser(otherUserId) {
  const results = document.getElementById("chatSearchResults");

  results.textContent = "Starting conversation...";

  const { data, error } = await supabaseClient.rpc(
    "start_conversation",
    { p_other_user_id: otherUserId }
  );

  if (error) {
    results.textContent = "Could not start conversation: " + error.message;
    return;
  }

  results.textContent = "";

  await loadChats();
  await openConversation(data);
}
let activeConversationId = null;

async function openConversation(conversationId) {
  activeConversationId = conversationId;
otherUserId = null;
  const { data: members, error: membersError } = await supabaseClient
  .from("conversation_members")
  .select("user_id")
  .eq("conversation_id", conversationId);

if (membersError) {
  console.error("Could not load call participants:", membersError.message);
  return;
}

const otherMember = members.find(
  member => member.user_id !== currentUserId
);

if (!otherMember) {
  console.error("Other conversation participant not found.");
  return;
}

otherUserId = otherMember.user_id;
  if (window.messageChannel) {
    await supabaseClient.removeChannel(window.messageChannel);
    window.messageChannel = null;
  }

  document.getElementById("chatSearch").style.display = "none";
  document.getElementById("chatSearchResults").style.display = "none";
  document.getElementById("chatList").style.display = "none";
  document.getElementById("messageScreen").style.display = "block";

  const list = document.getElementById("messageList");
  list.textContent = "Loading messages...";

  const status = document.getElementById("userOnlineStatus");
  if (status) status.textContent = "Offline";

  const indicator = document.getElementById("typingIndicator");
  if (indicator) indicator.style.display = "none";

  // Load existing messages
  const { data, error } = await supabaseClient
    .from("messages")
    .select("id, sender_id, body, created_at, attachment_path, attachment_name, attachment_type, delivered_at, read_at, deleted_at, reply_to_message_id")
    .eq("conversation_id", conversationId)
    .order("created_at", { ascending: true });

  if (error) {
  list.textContent = "Could not load messages: " + error.message;
  console.error("Message loading error:", error);
  return;
}

console.log("Conversation ID:", conversationId);
console.log("Message loading error:", error);

async function displayMessages(messages) {
  list.innerHTML = "";

  if (!messages || messages.length === 0) {
    list.textContent = "No messages yet. Start the conversation!";
    return;
  }

  const messageIds = messages.map(message => message.id);

  const { data: hiddenMessages, error: hiddenError } =
    await supabaseClient
      .from("message_hidden_for")
      .select("message_id")
      .eq("user_id", currentUserId)
      .in("message_id", messageIds);

  if (hiddenError) {
    console.error("Hidden messages error:", hiddenError.message);
    return;
  }

  const hiddenIds = new Set(
    (hiddenMessages || []).map(item => item.message_id)
  );

  // Load reactions for all messages
  const { data: allReactions, error: reactionError } =
    await supabaseClient
      .from("message_reactions")
      .select("message_id, user_id, emoji")
      .in("message_id", messageIds);

  if (reactionError) {
    console.error("Reaction loading error:", reactionError.message);
  }

  const reactions = allReactions || [];

  for (const message of messages) {
    if (hiddenIds.has(message.id)) continue;

    const row = document.createElement("div");
    row.className = "message-row";

    const isMine = message.sender_id === currentUserId;
    row.classList.add(isMine ? "mine" : "theirs");
// Swipe right to reply
let swipeStartX = 0;
let swipeStartY = 0;

row.addEventListener("pointerdown", event => {
  swipeStartX = event.clientX;
  swipeStartY = event.clientY;
});

row.addEventListener("pointerup", event => {
  const swipeDistanceX = event.clientX - swipeStartX;
  const swipeDistanceY = event.clientY - swipeStartY;

  if (
    swipeDistanceX > 70 &&
    Math.abs(swipeDistanceX) > Math.abs(swipeDistanceY)
  ) {
    startReply(message.id, message.body);
  }
});
    const bubble = document.createElement("div");
    bubble.className = "message-bubble";

    if (message.deleted_at) {
      const deletedText = document.createElement("i");
      deletedText.textContent = "This message was deleted.";
      bubble.appendChild(deletedText);
    } else {
      if (message.body) {
        const text = document.createElement("div");
        text.textContent = message.body;
        bubble.appendChild(text);
      }

      if (message.attachment_path) {
        const { data: fileData, error: fileError } =
          await supabaseClient.storage
            .from("chat-files")
            .createSignedUrl(message.attachment_path, 3600);

        if (!fileError && fileData?.signedUrl) {
          if (message.attachment_type?.startsWith("image/")) {
            const img = document.createElement("img");
            img.src = fileData.signedUrl;
            img.alt = message.attachment_name || "Shared image";
            img.style.maxWidth = "100%";
            img.style.borderRadius = "10px";
            img.style.marginTop = "8px";
            bubble.appendChild(img);

          } else if (message.attachment_type?.startsWith("video/")) {
            const video = document.createElement("video");
            video.src = fileData.signedUrl;
            video.controls = true;
            video.preload = "metadata";
            video.style.maxWidth = "100%";
            video.style.borderRadius = "10px";
            bubble.appendChild(video);

          } else if (message.attachment_type?.startsWith("audio/")) {
            const audio = document.createElement("audio");
            audio.src = fileData.signedUrl;
            audio.controls = true;
            audio.preload = "metadata";
            audio.style.display = "block";
            audio.style.maxWidth = "100%";
            audio.style.marginTop = "8px";
            bubble.appendChild(audio);

          } else {
            const link = document.createElement("a");
            link.href = fileData.signedUrl;
            link.target = "_blank";
            link.rel = "noopener noreferrer";
            link.textContent = "📎 " + (message.attachment_name || "Download file");
            bubble.appendChild(link);
          }
        } else {
          const notice = document.createElement("small");
          notice.textContent = "Attachment unavailable";
          bubble.appendChild(notice);
        }
      }
    }
    
// Reply preview for an existing reply
if (message.reply_to_message_id) {
  const originalMessage = messages.find(
    item => item.id === message.reply_to_message_id
  );

  const replyQuote = document.createElement("div");
  replyQuote.style.padding = "6px";
  replyQuote.style.marginBottom = "8px";
  replyQuote.style.borderLeft = "3px solid #a3e635";
  replyQuote.style.background = "rgba(0,0,0,0.15)";
  replyQuote.style.borderRadius = "5px";
  replyQuote.textContent = originalMessage?.body || "Original message";

  bubble.appendChild(replyQuote);
}
    // Message time
    const time = document.createElement("small");
    time.className = "message-time";
    time.textContent = new Date(message.created_at)
      .toLocaleTimeString([], {
        hour: "2-digit",
        minute: "2-digit"
      });

    bubble.appendChild(time);

    // Read receipts
    if (isMine && !message.deleted_at) {
      const receipt = document.createElement("small");
      receipt.className = "message-receipt";
      receipt.textContent = message.read_at
        ? "✓✓ Read"
        : message.delivered_at
          ? "✓✓ Delivered"
          : "✓ Sent";

      bubble.appendChild(receipt);
    }

    // Delete menu
    if (!message.deleted_at) {
      let pressTimer = null;

      function showDeleteMenu() {
        document.querySelectorAll(".message-delete-menu").forEach(menu => {
          menu.remove();
        });

        const deleteMenu = document.createElement("div");
        deleteMenu.className = "message-delete-menu";
        deleteMenu.style.display = "flex";
        deleteMenu.style.flexWrap = "wrap";
        deleteMenu.style.gap = "8px";
        deleteMenu.style.marginTop = "10px";

        const deleteForMe = document.createElement("button");
        deleteForMe.type = "button";
        deleteForMe.textContent = "Delete for me";
        deleteForMe.className = "secondary";

        deleteForMe.onclick = async () => {
          if (!confirm("Delete this message for yourself?")) return;

          const { error } = await supabaseClient.rpc(
            "delete_message_for_me",
            { p_message_id: message.id }
          );

          if (error) {
            alert("Could not delete message: " + error.message);
            return;
          }

          await reloadConversationMessages();
        };

        deleteMenu.appendChild(deleteForMe);

        if (isMine) {
          const deleteForEveryone = document.createElement("button");
          deleteForEveryone.type = "button";
          deleteForEveryone.textContent = "Delete for everyone";
          deleteForEveryone.className = "secondary";

          deleteForEveryone.onclick = async () => {
            if (!confirm("Delete this message for everyone?")) return;

            const { error } = await supabaseClient.rpc(
              "delete_message_for_everyone",
              { p_message_id: message.id }
            );

            if (error) {
              alert("Could not delete message: " + error.message);
              return;
            }

            await reloadConversationMessages();
          };

          deleteMenu.appendChild(deleteForEveryone);
        }

        bubble.appendChild(deleteMenu);
      }

      bubble.addEventListener("pointerdown", () => {
        pressTimer = setTimeout(showDeleteMenu, 600);
      });

      bubble.addEventListener("pointerup", () => clearTimeout(pressTimer));
      bubble.addEventListener("pointerleave", () => clearTimeout(pressTimer));
      bubble.addEventListener("pointercancel", () => clearTimeout(pressTimer));
      bubble.addEventListener("pointermove", () => clearTimeout(pressTimer));

      bubble.addEventListener("contextmenu", event => {
        event.preventDefault();
        showDeleteMenu();
      });
    }

    // Reaction display and counts
    if (!message.deleted_at) {
      const messageReactions = reactions.filter(
        reaction => reaction.message_id === message.id
      );

      const reactionBar = document.createElement("div");
      reactionBar.className = "message-reactions";
      reactionBar.style.display = "flex";
      reactionBar.style.flexWrap = "wrap";
      reactionBar.style.gap = "6px";
      reactionBar.style.marginTop = "8px";

      const emojis = ["❤️", "😂", "👍", "😮", "😢"];

      emojis.forEach(emoji => {
        const emojiReactions = messageReactions.filter(
          reaction => reaction.emoji === emoji
        );

        const myReaction = emojiReactions.some(
          reaction => reaction.user_id === currentUserId
        );

        const button = document.createElement("button");
        button.type = "button";
        button.textContent = emoji +
          (emojiReactions.length ? " " + emojiReactions.length : "");

        button.style.padding = "5px 8px";
        button.style.borderRadius = "20px";
        button.style.border = myReaction
          ? "2px solid #9cff57"
          : "1px solid #888";
        button.style.background = myReaction
          ? "rgba(156,255,87,0.15)"
          : "transparent";

        button.onclick = async () => {
          const { data: existing, error: fetchError } =
            await supabaseClient
              .from("message_reactions")
              .select("id, emoji")
              .eq("message_id", message.id)
              .eq("user_id", currentUserId)
              .maybeSingle();

          if (fetchError) {
            alert(fetchError.message);
            return;
          }

          if (existing?.emoji === emoji) {
            const { error } = await supabaseClient
              .from("message_reactions")
              .delete()
              .eq("id", existing.id);

            if (error) {
              alert(error.message);
              return;
            }
          } else {
            const { error } = await supabaseClient
              .from("message_reactions")
              .upsert({
                message_id: message.id,
                user_id: currentUserId,
                emoji
              }, {
                onConflict: "message_id,user_id"
              });

            if (error) {
              alert(error.message);
              return;
            }
          }

          await reloadConversationMessages();
        };

        reactionBar.appendChild(button);
      });

      bubble.appendChild(reactionBar);
    }

    row.appendChild(bubble);
    list.appendChild(row);
  }
}
// Reload messages after deletion
async function reloadConversationMessages() {
  const { data, error } = await supabaseClient
    .from("messages")
    .select("id, sender_id, body, created_at, attachment_path, attachment_name, attachment_type, delivered_at, read_at, deleted_at")
    .eq("conversation_id", conversationId)
    .order("created_at", { ascending: true });

  if (error) {
    console.error("Could not reload messages:", error.message);
    return;
  }
await displayMessages(data);
await updateUnreadChatBadge();
}

// Display messages when conversation first opens
await displayMessages(data);

// Mark incoming messages as read
await supabaseClient.rpc(
  "mark_conversation_read",
  { p_conversation_id: conversationId }
);

await updateUnreadChatBadge();

// Real-time chat updates
window.messageChannel = supabaseClient
  .channel("chat-" + conversationId)
  .on("presence", { event: "sync" }, () => {
    const state = window.messageChannel.presenceState();

    const online = Object.keys(state).some(key =>
      state[key].some(member => member.user_id !== currentUserId)
    );

    if (status) status.textContent = online ? "Online" : "Offline";
  })
  .on("broadcast", { event: "typing" }, (payload) => {
    console.log("Typing signal received:", payload);
    if (indicator) {
      indicator.style.display =
        payload.payload.user_id !== currentUserId &&
        !payload.payload.stopped ? "block" : "none";
    }
  })
 .on("postgres_changes", {
    event: "*",
    schema: "public",
    table: "message_reactions"
  }, async () => {
    const { data: updatedMessages } = await supabaseClient
      .from("messages")
      .select("id, sender_id, body, created_at, attachment_path, attachment_name, attachment_type, delivered_at, read_at, deleted_at")
      .eq("conversation_id", conversationId)
      .order("created_at", { ascending: true });

    if (updatedMessages) {
      await displayMessages(updatedMessages);
    }
  }) 
  .on("postgres_changes", {
    event: "*",
    schema: "public",
    table: "messages",
    filter: "conversation_id=eq." + conversationId
  }, async (payload) => {

    if (
      payload.eventType === "INSERT" &&
      payload.new.sender_id !== currentUserId
    ) {
      await supabaseClient.rpc(
        "mark_conversation_read",
        { p_conversation_id: conversationId }
      );
    }

    const { data: updatedMessages } = await supabaseClient
      .from("messages")
      .select("id, sender_id, body, created_at, attachment_path, attachment_name, attachment_type, delivered_at, read_at, deleted_at")
      .eq("conversation_id", conversationId)
      .order("created_at", { ascending: true });

    if (updatedMessages) {
      await displayMessages(updatedMessages);
    }

    await updateUnreadChatBadge();
  })
  .subscribe(async (statusValue) => {
    if (statusValue === "SUBSCRIBED") {
      await window.messageChannel.track({
        user_id: currentUserId,
        online_at: new Date().toISOString()
      });
    }
  });

  // Typing notifications
 const messageInput = document.getElementById("messageInput");

  messageInput.oninput = () => {
    window.messageChannel.send({
      type: "broadcast",
      event: "typing",
      payload: { user_id: currentUserId }
    });
    console.log("Typing signal sent");
  };

  messageInput.onblur = () => {
    window.messageChannel.send({
      type: "broadcast",
      event: "typing",
      payload: { user_id: currentUserId, stopped: true }
    });
  };

} // End of openConversation
function closeConversation() {
  document.getElementById("messageScreen").style.display = "none";
  document.getElementById("chatSearch").style.display = "block";
  document.getElementById("chatSearchResults").style.display = "block";
  document.getElementById("chatList").style.display = "block";

   if (window.messageChannel) {
  supabaseClient.removeChannel(window.messageChannel);
  window.messageChannel = null;
}
  activeConversationId = null;
  otherUserId = null;
}
 
  async function sendMessage(event) {
  event.preventDefault();

  if (!activeConversationId) {
    alert("Please open a conversation first.");
    return;
  }

  const input = document.getElementById("messageInput");
  const fileInput = document.getElementById("chatFileInput");

  const body = input.value.trim();
  const file = fileInput.files[0];

  if (!body && !file) {
    alert("Please type a message or select a file.");
    return;
  }

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    alert("Please log in first.");
    return;
  }

  let attachmentPath = null;
  let attachmentName = null;
  let attachmentType = null;

  if (file) {
    const allowed =
  file.type.startsWith("image/") ||
  file.type.startsWith("video/") ||
  [
    "application/pdf",
    "application/msword",
    "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
    "text/plain"
  ].includes(file.type);

if (!allowed) {
  alert("This file type is not supported.");
  return;
}
    if (file.size > 50 * 1024 * 1024) {
  alert("File must be smaller than 100 MB.");
  return;
}

    const safeName = file.name.replace(/[^a-zA-Z0-9._-]/g, "_");

    attachmentPath =
      "conversations/" + activeConversationId +
      "/" + user.id +
      "/" + Date.now() + "-" + safeName;

    const { error: uploadError } = await supabaseClient
      .storage
      .from("chat-files")
      .upload(attachmentPath, file);

    if (uploadError) {
      alert("File upload failed: " + uploadError.message);
      return;
    }

    attachmentName = file.name;
    attachmentType = file.type;
  }

  const { error } = await supabaseClient
    .from("messages")
    .insert({
      conversation_id: activeConversationId,
      sender_id: user.id,
      body: body,
      reply_to_message_id: replyToMessageId,
      attachment_path: attachmentPath,
      attachment_name: attachmentName,
      attachment_type: attachmentType
    });

  if (error) {
    alert("Message could not be sent: " + error.message);
    return;
  }

  input.value = "";
  fileInput.value = "";
    cancelReply();

  await openConversation(activeConversationId);
}
let voiceRecorder = null;
let voiceChunks = [];
let isRecordingVoice = false;
let voiceLocked = false;
let voiceCancelled = false;
let voiceStream = null;
let voiceStartPending = false;
let localCallStream = null;
let peerConnection = null;
let activeCallType = null;
let incomingCall = false;
let incomingCallSignal = null; 
let pendingIceCandidates = [];
let callActive = false; 
  const callConfiguration = {
  iceServers: [
    {
      urls: "stun:stun.l.google.com:19302"
    },
    {
      urls: [
        "turn:global.relay.metered.ca:80",
        "turn:global.relay.metered.ca:80?transport=tcp",
        "turn:global.relay.metered.ca:443",
        "turns:global.relay.metered.ca:443?transport=tcp",
      ],
      username: "a173b64cc7d22fbaab0b5bfc",
      credential: "AQ+2deH6qTBBjB8y",
    },
    {
      urls: "stun:stun.relay.metered.ca:80",
    }
  ]
};
 function createPeerConnection() {
 peerConnection = new RTCPeerConnection(callConfiguration);

  peerConnection.onicecandidate = event => {
    if (event.candidate) {
      sendCallSignal("ice-candidate", event.candidate.toJSON());
    }
  };

  peerConnection.onconnectionstatechange = () => {
    console.log("Call connection state:", peerConnection.connectionState);
  };

  peerConnection.ontrack = event => {
    console.log("Remote audio/video stream received.");

    let remoteAudio = document.getElementById("remoteCallAudio");

    if (!remoteAudio) {
      remoteAudio = document.createElement("audio");
      remoteAudio.id = "remoteCallAudio";
      remoteAudio.autoplay = true;
      document.body.appendChild(remoteAudio);
    }

    remoteAudio.srcObject = event.streams[0];

 if (activeCallType === "video") {
  const remoteVideo = document.getElementById("remoteCallVideo");

  if (remoteVideo) {
    remoteVideo.srcObject = event.streams[0];

    remoteVideo.onloadedmetadata = () => {
      remoteVideo.play().catch(error => {
        console.log("Remote video playback error:", error);
      });
    };
  }
}
  };

  return peerConnection;
}
 async function getCallMedia(callType) {
  try {
    localCallStream = await navigator.mediaDevices.getUserMedia({
      audio: true,
      video: callType === "video"
    });

    if (callType === "video") {
      const localVideo = document.getElementById("localCallVideo");

      if (localVideo) {
        localVideo.srcObject = localCallStream;
        localVideo.muted = true;
        localVideo.autoplay = true;
        localVideo.playsInline = true;

        await localVideo.play();
      }
    }

    return localCallStream;

  } catch (error) {
    alert("Could not access your microphone or camera: " + error.message);
    return null;
  }
}
  function addLocalTracks() {
  if (!peerConnection || !localCallStream) return;

  localCallStream.getTracks().forEach(track => {
    peerConnection.addTrack(track, localCallStream);
  });
}
  async function sendCallSignal(type, signalData = null) {
 if (!activeConversationId || !otherUserId) {
  alert(
    "Call participants missing.\nConversation: " +
    activeConversationId +
    "\nOther user: " +
    otherUserId
  );
  return false;
}
  const { error } = await supabaseClient
    console.log("CALL SIGNAL DETAILS:", {
  conversation_id: activeConversationId,
  sender_id: currentUserId,
  recipient_id: otherUserId,
  signal_type: type
});
    .from("call_signals")
    .insert({
      conversation_id: activeConversationId,
      sender_id: currentUserId,
      recipient_id: otherUserId,
      signal_type: type,
      signal_data: signalData
    });
if (error) {
  alert("Supabase call error: " + error.message);
  console.error("Call signal error:", error);
  return false;
}

  return true;
}
 async function startCall(callType) {
  activeCallType = callType;
callActive = true;
  const stream = await getCallMedia(callType);
  if (!stream) return;
   
  showScreen("activeCallScreen");

  createPeerConnection();
  addLocalTracks();

  try {
    const offer = await peerConnection.createOffer();
    await peerConnection.setLocalDescription(offer);

    const sent = await sendCallSignal("offer", {
      sdp: peerConnection.localDescription,
      callType: callType
    });

    if (!sent) {
      alert("Could not send the call invitation.");
      return;
    }

    console.log("Outgoing call signal sent.");

  } catch (error) {
    console.error("Could not start call:", error.name, error.message, error);
    alert("Call error: " + error.name + " — " + error.message);
  }
}
  async function acceptIncomingCall() {
  if (!incomingCallSignal) return;

  try {
    activeConversationId = incomingCallSignal.conversation_id;
    otherUserId = incomingCallSignal.sender_id;
    activeCallType = incomingCallSignal.signal_data.callType;
callActive = true;
    const stream = await getCallMedia(activeCallType);
    if (!stream) return;
    
    showScreen("activeCallScreen");

    createPeerConnection();
    addLocalTracks();

    await peerConnection.setRemoteDescription(
      new RTCSessionDescription(incomingCallSignal.signal_data.sdp)
    );
for (const candidate of pendingIceCandidates) {
  await peerConnection.addIceCandidate(
    new RTCIceCandidate(candidate)
  );
}

pendingIceCandidates = [];
    const answer = await peerConnection.createAnswer();

    await peerConnection.setLocalDescription(answer);

    const sent = await sendCallSignal("answer", {
      sdp: peerConnection.localDescription
    });

    if (!sent) {
      alert("Could not send the call answer.");
      return;
    }

    incomingCall = false;
    incomingCallSignal = null;

    console.log("Call answer sent.");

  } catch (error) {
    console.error("Could not accept call:", error);
    alert("Could not accept the call.");
  }
}
  document.getElementById("acceptIncomingCallButton")
  .addEventListener("click", async () => {
    await acceptIncomingCall();
  });

document.getElementById("declineIncomingCallButton")
  .addEventListener("click", async () => {
    await sendCallSignal("hangup");
    incomingCall = false;
    incomingCallSignal = null;
    showScreen("chatScreen");
  });
  async function endCall(notifyOther = true) {
  if (callActive && notifyOther) {
    await sendCallSignal("hangup");
  }

  callActive = false;
  incomingCall = false;
  incomingCallSignal = null;
  pendingIceCandidates = [];

  if (peerConnection) {
    peerConnection.close();
    peerConnection = null;
  }

  if (localCallStream) {
    localCallStream.getTracks().forEach(track => track.stop());
    localCallStream = null;
  }

  const remoteAudio = document.getElementById("remoteCallAudio");
  const remoteVideo = document.getElementById("remoteCallVideo");
  const localVideo = document.getElementById("localCallVideo");

  if (remoteAudio) {
  remoteAudio.pause();
  remoteAudio.srcObject = null;
  remoteAudio.remove();
}

if (remoteVideo) {
  remoteVideo.pause();
  remoteVideo.srcObject = null;
}

if (localVideo) {
  localVideo.pause();
  localVideo.srcObject = null;
}

  activeCallType = null;
showScreen("chatScreen");
  console.log("Call ended and media devices released.");
}
 const button = document.getElementById("recordVoiceButton");
button.style.touchAction = "none";
let voiceStartX = 0;
let voiceStartY = 0;
let voicePointerActive = false;
let voiceCancelRequested = false;

function resetVoiceButton() {
  button.innerHTML = `
    <svg width="23" height="23" viewBox="0 0 24 24"
         fill="none" stroke="currentColor"
         stroke-width="2" stroke-linecap="round">
      <path d="M2 10v4"/>
      <path d="M6 6v12"/>
      <path d="M10 3v18"/>
      <path d="M14 7v10"/>
      <path d="M18 5v14"/>
      <path d="M22 10v4"/>
    </svg>
  `;
  button.style.background = "#a3e635";
  button.style.color = "#101827";
  button.title = "Hold to record";
}

async function startVoiceRecording() {
  if (isRecordingVoice || voiceStartPending) return;

  voiceStartPending = true;
  voiceCancelled = false;

  try {
    voiceStream = await navigator.mediaDevices.getUserMedia({
      audio: true
    });

    if (!voicePointerActive || voiceCancelRequested) {
      voiceStream.getTracks().forEach(track => track.stop());
      voiceStream = null;
      voiceStartPending = false;
      return;
    }

    voiceChunks = [];
    voiceRecorder = new MediaRecorder(voiceStream);

    voiceRecorder.ondataavailable = event => {
      if (event.data.size > 0) {
        voiceChunks.push(event.data);
      }
    };

    voiceRecorder.onstop = async () => {
      const cancelled = voiceCancelled;

      if (voiceStream) {
        voiceStream.getTracks().forEach(track => track.stop());
        voiceStream = null;
      }

      isRecordingVoice = false;
      voiceLocked = false;
      voiceStartPending = false;
      voicePointerActive = false;

      if (cancelled) {
        voiceChunks = [];
        voiceCancelled = false;
        resetVoiceButton();
        return;
      }

      const audioBlob = new Blob(voiceChunks, {
        type: voiceRecorder.mimeType || "audio/webm"
      });

      voiceChunks = [];

      if (audioBlob.size > 10 * 1024 * 1024) {
        alert("Voice note must be smaller than 10 MB.");
        resetVoiceButton();
        return;
      }

      const file = new File(
        [audioBlob],
        "voice-note-" + Date.now() + ".webm",
        { type: audioBlob.type }
      );

      const { data: { user }, error: userError } =
        await supabaseClient.auth.getUser();

      if (userError || !user || !activeConversationId) {
        alert("Please open a conversation and log in first.");
        resetVoiceButton();
        return;
      }

      const attachmentPath =
        "conversations/" + activeConversationId +
        "/" + user.id +
        "/" + file.name;

      const { error: uploadError } = await supabaseClient
        .storage
        .from("chat-files")
        .upload(attachmentPath, file);

      if (uploadError) {
        alert("Voice upload failed: " + uploadError.message);
        resetVoiceButton();
        return;
      }

      const { error } = await supabaseClient
        .from("messages")
        .insert({
          conversation_id: activeConversationId,
          sender_id: user.id,
          body: "",
          attachment_path: attachmentPath,
          attachment_name: file.name,
          attachment_type: file.type
        });

      if (error) {
        alert("Voice message could not be sent: " + error.message);
        resetVoiceButton();
        return;
      }

      resetVoiceButton();
      await openConversation(activeConversationId);
    };

    voiceRecorder.start();
    isRecordingVoice = true;
    voiceLocked = false;

    button.style.background = "#ef4444";
    button.style.color = "white";
    button.title = "Recording...";

  } catch (error) {
    alert("Microphone access failed: " + error.message);
    resetVoiceButton();
  } finally {
    voiceStartPending = false;
  }
}

button.addEventListener("pointerdown", event => {
  event.preventDefault();

  if (isRecordingVoice && voiceLocked) {
    voiceRecorder.stop();
    resetVoiceButton();
    return;
  }

  if (isRecordingVoice || voiceStartPending) return;

  voicePointerActive = true;
  voiceCancelRequested = false;
  voiceStartX = event.clientX;
  voiceStartY = event.clientY;

  button.setPointerCapture(event.pointerId);
  startVoiceRecording();
});

button.addEventListener("pointermove", event => {
  if (!voicePointerActive || !isRecordingVoice || voiceLocked) return;

  const moveX = event.clientX - voiceStartX;
  const moveY = event.clientY - voiceStartY;

  if (moveY < -40) {
    voiceCancelled = true;
    voicePointerActive = false;
    voiceRecorder.stop();
    resetVoiceButton();
    return;
  }

  if (moveY < -80) {
    voiceLocked = true;
    button.title = "Recording locked. Tap to send";
    button.style.background = "#a3e635";
    button.style.color = "#101827";
  }
});

button.addEventListener("pointerup", () => {
  if (!voicePointerActive) return;

  voicePointerActive = false;

  if (voiceStartPending) {
    voiceCancelRequested = true;
    return;
  }

  if (isRecordingVoice && !voiceLocked) {
    voiceRecorder.stop();
  }
});

button.addEventListener("pointercancel", () => {
  if (!voicePointerActive) return;

  voicePointerActive = false;

  if (voiceStartPending) {
    voiceCancelRequested = true;
    return;
  }

  if (isRecordingVoice && !voiceLocked) {
    voiceCancelled = true;
    voiceRecorder.stop();
  }
});
  
  async function loadAdminDisputes() {
  const message = document.getElementById("adminMessage");
  const list = document.getElementById("adminDisputeList");

  list.replaceChildren();
  message.textContent = "Checking administrator access...";

  const { data: isAdmin, error: adminError } =
    await supabaseClient.rpc("is_sendme_admin");

  if (adminError || !isAdmin) {
    message.textContent = "Access denied. Administrator permission required.";
    return;
  }

  const { data, error } = await supabaseClient
    .from("task_disputes")
    .select("*")
    .order("created_at", { ascending: false });

  if (error) {
    message.textContent = "Could not load disputes: " + error.message;
    return;
  }

  if (!data || data.length === 0) {
    message.textContent = "No disputes available.";
    return;
  }

  message.textContent = data.length + " dispute(s) found.";

  data.forEach(dispute => {
    const card = document.createElement("div");
    card.className = "task";

    const heading = document.createElement("h3");
    heading.textContent = "Dispute: " + dispute.status;

    const reason = document.createElement("p");
    reason.textContent = "Reason: " + dispute.reason;

    const task = document.createElement("p");
    task.textContent = "Task ID: " + dispute.task_id;

    card.append(heading, reason, task);

const viewButton = document.createElement("button");
viewButton.className = "primary full";
viewButton.textContent = "Review Dispute";

viewButton.addEventListener("click", () => {
  reviewAdminDispute(dispute);
});

card.appendChild(viewButton);
    const resolveButton = document.createElement("button");
resolveButton.className = "primary full";
resolveButton.textContent = "Resolve Dispute";

resolveButton.addEventListener("click", () => {
  resolveAdminDispute(dispute);
});

card.appendChild(resolveButton);
    list.appendChild(card);
  });
}
  async function resolveAdminDispute(dispute) {
  const resolution = prompt(
    "Enter the administrator's decision:"
  );

  if (resolution === null) return;

  if (resolution.trim().length < 10) {
    alert("Please enter at least 10 characters.");
    return;
  }

  const { error } = await supabaseClient.rpc(
    "resolve_task_dispute",
    {
      p_dispute_id: dispute.id,
      p_resolution: resolution.trim()
    }
  );

  if (error) {
    alert("Could not resolve dispute: " + error.message);
    return;
  }

  alert("Dispute resolved successfully!");

  loadAdminDisputes();
}
  async function reviewAdminDispute(dispute) {
  const { data: task, error } = await supabaseClient
    .from("tasks")
    .select("completion_report, evidence_url")
    .eq("id", dispute.task_id)
    .single();

  if (error) {
    alert("Could not load worker submission: " + error.message);
    return;
  }

  alert(
    "DISPUTE REVIEW\n\n" +
    "Customer complaint:\n" + dispute.reason + "\n\n" +
    "Worker's completion report:\n" +
    (task.completion_report || "No report provided.") + "\n\n" +
    "Evidence:\n" +
    (task.evidence_url || "No evidence submitted.") + "\n\n" +
    "Resolution status:\n" + dispute.status + "\n\n" +
    "Administrator decision:\n" +
    (dispute.resolution || "No decision recorded yet.")
  );
}
  async function submitTaskDispute() {
  if (!selectedTask) return;

  const reason = document.getElementById("disputeReason").value.trim();

  if (reason.length < 10) {
    alert("Please explain the dispute in at least 10 characters.");
    return;
  }

  const { error } = await supabaseClient.rpc("dispute_task", {
    p_task_id: selectedTask.id,
    p_reason: reason
  });

  if (error) {
    alert("Could not submit dispute: " + error.message);
    return;
  }

  const { data: { user }, error: userError } =
    await supabaseClient.auth.getUser();

  if (userError || !user) {
    alert("Could not identify the logged-in customer.");
    return;
  }

  const { error: disputeError } = await supabaseClient
    .from("task_disputes")
    .insert({
      task_id: selectedTask.id,
      customer_id: user.id,
      worker_id: selectedTask.worker_id,
      reason: reason
    });

  if (disputeError) {
    alert("Task disputed, but dispute record could not be saved: " + disputeError.message);
    return;
  }

  alert("Dispute submitted successfully!");

  document.getElementById("disputeReason").value = "";
  document.getElementById("disputeTaskFields").style.display = "none";

  showScreen("tasksScreen");
  loadTasks();
}
  async function startSelectedTask() {
  const message = document.getElementById("taskDetailsMessage");
  const button = document.getElementById("startTaskButton");

  if (!selectedTask) {
    message.textContent = "Please select a task first.";
    return;
  }

  button.disabled = true;
  message.textContent = "Starting task...";

  const { error } = await supabaseClient.rpc("start_task", {
    p_task_id: selectedTask.id
  });

  if (error) {
    message.textContent = "Could not start task: " + error.message;
    button.disabled = false;
    return;
  }

  selectedTask.status = "in_progress";

  document.getElementById("detailTaskStatus").textContent =
    "Status: in_progress";

  message.textContent = "Task started successfully!";
  button.style.display = "none";
}
document.getElementById("sendSubmissionButton").addEventListener("click", async function () {
  const report = document.getElementById("completionReport").value.trim();
  const evidence = document.getElementById("evidenceUrl").value.trim();
  const message = document.getElementById("taskDetailsMessage");
  const button = document.getElementById("sendSubmissionButton");

  if (!selectedTask) {
    message.textContent = "Please select a task first.";
    return;
  }

  if (report.length < 10) {
    message.textContent = "Please enter at least 10 characters in your report.";
    return;
  }

  button.disabled = true;
  message.textContent = "Submitting completed work...";

  const { error } = await supabaseClient.rpc("submit_task", {
    p_task_id: selectedTask.id,
    p_report: report,
    p_evidence_url: evidence || null
  });

  if (error) {
    message.textContent = "Submission failed: " + error.message;
    button.disabled = false;
    return;
  }

  selectedTask.status = "submitted";

  document.getElementById("detailTaskStatus").textContent =
    "Status: submitted";

  message.textContent = "Work submitted successfully! The customer can now review it.";

  button.disabled = false;
}); 
  document.getElementById("voiceCallButton").addEventListener("click", () => {
  startCall("audio");
});
  document.getElementById("videoCallButton").addEventListener("click", () => {
  startCall("video");
}); 
  const endCallButton = document.getElementById("endCallButton");

if (endCallButton) {
  endCallButton.addEventListener("click", () => {
    console.log("End Call button clicked.");
    endCall();
  });
} else {
  console.error("End Call button not found.");
}
  const callScreenEndButton =
  document.getElementById("callScreenEndButton");

if (callScreenEndButton) {
  callScreenEndButton.addEventListener("click", () => {
    endCall();
  });
}
  const muteCallButton =
  document.getElementById("muteCallButton");

let microphoneMuted = false;

if (muteCallButton) {
  muteCallButton.addEventListener("click", () => {
    if (!localCallStream) return;

    microphoneMuted = !microphoneMuted;

    localCallStream.getAudioTracks().forEach(track => {
      track.enabled = !microphoneMuted;
    });

    muteCallButton.textContent =
      microphoneMuted ? "Unmute" : "Mute";
  });
}
  const cameraCallButton =
  document.getElementById("cameraCallButton");

let cameraDisabled = false;

if (cameraCallButton) {
  cameraCallButton.addEventListener("click", () => {
    if (!localCallStream) return;

    const videoTracks = localCallStream.getVideoTracks();

    if (!videoTracks.length) return;

    cameraDisabled = !cameraDisabled;

    videoTracks.forEach(track => {
      track.enabled = !cameraDisabled;
    });

    cameraCallButton.textContent =
      cameraDisabled ? "Camera On" : "Camera Off";
  });
}
  let callSignalChannel = null;

function listenForIncomingCalls() {
  if (callSignalChannel) {
    supabaseClient.removeChannel(callSignalChannel);
  }

  callSignalChannel = supabaseClient
    .channel("sendme-call-signals")
    .on(
      "postgres_changes",
      {
        event: "INSERT",
        schema: "public",
        table: "call_signals",
        filter: `recipient_id=eq.${currentUserId}`
      },
      async payload => {
        const signal = payload.new;
console.log("Incoming call signal:", signal);
console.log("SIGNAL TYPE:", signal.signal_type);
console.log("SIGNAL DATA:", signal.signal_data);
        console.log("Incoming call signal:", signal);

      if (signal.signal_type === "offer") {
  incomingCallSignal = signal;
  incomingCall = true;

  activeConversationId = signal.conversation_id;
  otherUserId = signal.sender_id;

  const callType = signal.signal_data?.callType === "video"
    ? "video"
    : "voice";

  // Show the incoming call screen immediately
  const callerNameElement =
  document.getElementById("incomingCallerName");

const callerInitialElement =
  document.getElementById("incomingCallerInitial");

const callTypeElement =
  document.getElementById("incomingCallType");

console.log("Incoming screen elements:", {
  callerNameElement,
  callerInitialElement,
  callTypeElement
});

if (!callerNameElement || !callerInitialElement || !callTypeElement) {
  console.error("Incoming call screen HTML elements are missing.");
  return;
}

callerNameElement.textContent = "Someone is calling...";
callerInitialElement.textContent = "W";
callTypeElement.textContent =
  callType === "video"
    ? "Incoming video call"
    : "Incoming voice call";  showScreen("incomingCallScreen");

  console.log("Incoming call screen opened");

  // Load caller information afterwards
  const { data: caller, error } = await supabaseClient
    .from("profiles")
    .select("full_name")
    .eq("id", signal.sender_id)
    .single();

  if (error) {
    console.error("Could not load caller profile:", error);
  }

  const callerName = caller?.full_name || "Someone is calling";

  document.getElementById("incomingCallerName").textContent = callerName;

  document.getElementById("incomingCallerInitial").textContent =
    callerName.charAt(0).toUpperCase();
}

        if (signal.signal_type === "answer" && peerConnection) {
          await peerConnection.setRemoteDescription(
            new RTCSessionDescription(signal.signal_data.sdp)
          );

          console.log("Call answer received.");
          for (const candidate of pendingIceCandidates) {
  await peerConnection.addIceCandidate(
    new RTCIceCandidate(candidate)
  );
}

pendingIceCandidates = [];
        }

        if (signal.signal_type === "ice-candidate") {
  if (
    peerConnection &&
    peerConnection.remoteDescription &&
    peerConnection.remoteDescription.type
  ) {
    try {
      await peerConnection.addIceCandidate(
        new RTCIceCandidate(signal.signal_data)
      );

      console.log("Remote ICE candidate added.");
    } catch (error) {
      console.error("Could not add ICE candidate:", error);
    }
  } else {
    pendingIceCandidates.push(signal.signal_data);
    console.log("ICE candidate saved for later.");
  }
}
        if (signal.signal_type === "hangup") {
   console.log("Hangup sender:", signal.sender_id);
console.log("Current user:", currentUserId);       
  console.log("Other person ended the call.");
  await endCall(false);
 if (document.visibilityState === "visible") {
  alert("The other person ended the call.");
}
}
      }
    )
    .subscribe();
}
</script>

</body>
</html>
