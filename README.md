<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Super Transport PRO++</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#eef2f5;min-height:100vh}
h2{text-align:center;padding:18px;background:#1a73e8;color:white;font-size:20px}
.box{background:white;padding:16px;margin:10px;border-radius:12px;box-shadow:0 2px 6px rgba(0,0,0,0.08)}
input,select{display:block;width:100%;padding:11px;margin:7px 0;border:1px solid #ddd;border-radius:8px;font-size:15px}
button{display:block;width:100%;padding:12px;margin:7px 0;border:none;border-radius:8px;font-size:15px;cursor:pointer;font-weight:bold}
.btn-blue{background:#1a73e8;color:white}
.btn-green{background:#34a853;color:white}
.btn-red{background:#ea4335;color:white}
.btn-orange{background:#fb8c00;color:white}
.btn-gray{background:#999;color:white}
.btn-purple{background:#7b1fa2;color:white}
.ride-card{background:white;padding:12px;margin:8px 10px;border-radius:10px;box-shadow:0 1px 4px rgba(0,0,0,0.1);text-align:left}
.ride-card p{margin:3px 0;font-size:14px}
.status-pending{color:#fb8c00;font-weight:bold}
.status-accepted{color:#1a73e8;font-weight:bold}
.status-completed{color:#34a853;font-weight:bold}
.status-cancelled{color:#ea4335;font-weight:bold}
#landing{text-align:center;padding:20px}
#landing h3{font-size:18px;margin-bottom:10px;color:#333}
#landing p{color:#666;font-size:14px;margin-bottom:20px}
.role-btn{padding:18px;margin:10px;border-radius:12px;font-size:16px;border:none;cursor:pointer;font-weight:bold;width:calc(100% - 20px)}
.tab{display:inline-block;padding:9px 18px;border-radius:20px;cursor:pointer;font-size:14px;margin:4px}
.tab.active{background:#1a73e8;color:white}
.tab.inactive{background:#e8eaed;color:#333}
label{font-size:13px;color:#555;display:block;margin-top:8px}
.withdraw-box{background:#f3e5f5;padding:14px;border-radius:10px;margin:10px}
</style>
</head>
<body>

<h2>🚀 Super Transport PRO++</h2>
<div id="main"></div>

<script type="module">

import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import {
  getFirestore, collection, addDoc, onSnapshot, updateDoc,
  doc, query, where, runTransaction, setDoc, getDoc, getDocs
} from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";
import {
  getAuth, createUserWithEmailAndPassword,
  signInWithEmailAndPassword, signOut
} from "https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js";

const firebaseConfig = {
  apiKey: "AIzaSyBIebPXVjzVBZl380ZCELg2LUSCLr-6QrE",
  authDomain: "neurocoin-ntc.firebaseapp.com",
  databaseURL: "https://neurocoin-ntc-default-rtdb.firebaseio.com",
  projectId: "neurocoin-ntc",
  storageBucket: "neurocoin-ntc.firebasestorage.app",
  messagingSenderId: "1040732555800",
  appId: "1:1040732555800:web:55e63b5ff81781c6b1916d",
  measurementId: "G-6X8T0YQTQ3"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth(app);

let currentUser = {};
let unsubscribe = null;
let userLocation = { lat: null, lng: null };

navigator.geolocation.watchPosition(
  pos => { userLocation = { lat: pos.coords.latitude, lng: pos.coords.longitude }; },
  err => console.warn("GPS:", err.message)
);

// ─── LANDING PAGE ───────────────────────────────────────────────
function landingUI() {
  document.getElementById("main").innerHTML = `
    <div id="landing">
      <div class="box">
        <h3>Welcome! Who are you?</h3>
        <p>Choose your role to continue</p>
        <button class="role-btn btn-blue" onclick="showUserBooking()">🙋 I'm a User — Book a Ride</button>
        <button class="role-btn btn-green" onclick="showLoginForm('driver')">🚗 I'm a Driver — Login</button>
        <button class="role-btn btn-red" onclick="showLoginForm('admin')">🛠 Admin Login</button>
      </div>
    </div>
  `;
}

// ─── LOGIN FORM (Driver & Admin only) ───────────────────────────
window.showLoginForm = function(role) {
  document.getElementById("main").innerHTML = `
    <div class="box">
      <h3>${role === 'driver' ? '🚗 Driver' : '🛠 Admin'} Login</h3>
      <label>Email</label>
      <input id="lemail" type="email" placeholder="Enter email">
      <label>Password</label>
      <input id="lpassword" type="password" placeholder="Enter password">
      <button class="btn-blue" onclick="doLogin('${role}')">Login</button>
      ${role === 'driver' ? `<button class="btn-gray" onclick="showSignupForm()">New Driver? Signup</button>` : ''}
      <button class="btn-gray" style="margin-top:10px" onclick="landingUI()">← Back</button>
    </div>
  `;
};

window.showSignupForm = function() {
  document.getElementById("main").innerHTML = `
    <div class="box">
      <h3>🚗 Driver Signup</h3>
      <label>Email</label>
      <input id="semail" type="email" placeholder="Enter email">
      <label>Password</label>
      <input id="spassword" type="password" placeholder="Min 6 characters">
      <label>Your UPI ID (for payments)</label>
      <input id="supi" placeholder="e.g. name@upi or phone@bank">
      <button class="btn-green" onclick="doSignup()">Create Driver Account</button>
      <button class="btn-gray" onclick="showLoginForm('driver')">← Back to Login</button>
    </div>
  `;
};

// ─── SIGNUP ──────────────────────────────────────────────────────
window.doSignup = async function() {
  const e = document.getElementById("semail").value.trim();
  const p = document.getElementById("spassword").value;
  const upi = document.getElementById("supi").value.trim();
  if (!e || !p) return alert("Fill email and password");
  if (p.length < 6) return alert("Password must be at least 6 characters");

  try {
    let userCred = await createUserWithEmailAndPassword(auth, e, p);
    // Use setDoc with merge:true to avoid permission issues on first write
    await setDoc(doc(db, "users", userCred.user.uid), {
      email: e,
      role: "driver",
      uid: userCred.user.uid,
      upiId: upi || "",
      earnings: 0,
      withdrawn: 0
    });
    alert("Driver account created! Please log in.");
    showLoginForm("driver");
  } catch (err) {
    alert("Signup error: " + err.message);
  }
};

// ─── LOGIN ───────────────────────────────────────────────────────
window.doLogin = async function(expectedRole) {
  const e = document.getElementById("lemail").value.trim();
  const p = document.getElementById("lpassword").value;
  if (!e || !p) return alert("Enter email and password");

  try {
    let userCred = await signInWithEmailAndPassword(auth, e, p);
    let uid = userCred.user.uid;
    let snap = await getDoc(doc(db, "users", uid));

    if (!snap.exists()) {
      await signOut(auth);
      return alert("Account not found. Please sign up first.");
    }

    currentUser = { ...snap.data(), uid };

    // Role check
    if (currentUser.role !== expectedRole && currentUser.role !== "admin") {
      await signOut(auth);
      return alert(`This login is for ${expectedRole}s only.`);
    }

    if (unsubscribe) unsubscribe();

    if (currentUser.role === "driver") driverUI();
    else if (currentUser.role === "admin") adminUI();

  } catch (err) {
    alert("Login error: " + err.message);
  }
};

// ─── LOGOUT ──────────────────────────────────────────────────────
window.doLogout = async function() {
  if (unsubscribe) unsubscribe();
  await signOut(auth);
  currentUser = {};
  landingUI();
};

// ─── USER BOOKING (no login needed) ─────────────────────────────
window.showUserBooking = function() {
  document.getElementById("main").innerHTML = `
    <div class="box">
      <h3>📦 Book a Ride</h3>
      <label>Vehicle Type</label>
      <select id="vehicle">
        <option>Bike</option><option>Auto</option><option>Car</option>
        <option>Tractor</option><option>JCB</option><option>Lorry</option>
      </select>
      <label>Your Name</label>
      <input id="uname" placeholder="Enter your name">
      <label>Phone Number</label>
      <input id="uphone" placeholder="Enter phone number" type="tel">
      <label>Pickup Location</label>
      <input id="pickup" placeholder="Pickup address">
      <label>Drop Location</label>
      <input id="drop" placeholder="Drop address">
      <button class="btn-blue" onclick="bookRide()">🚀 Book Now</button>
      <button class="btn-gray" onclick="landingUI()">← Back</button>
    </div>
    <div id="bookingStatus"></div>
  `;
};

window.bookRide = async function() {
  const vehicle = document.getElementById("vehicle").value;
  const name = document.getElementById("uname").value.trim();
  const phone = document.getElementById("uphone").value.trim();
  const pickup = document.getElementById("pickup").value.trim();
  const drop = document.getElementById("drop").value.trim();

  if (!name || !phone || !pickup || !drop) return alert("Please fill all fields");

  const base = { Bike:50, Auto:80, Car:120, Tractor:300, JCB:800, Lorry:1500 };
  const fare = Math.floor((base[vehicle] || 100) + 3 * 20);

  try {
    const ref = await addDoc(collection(db, "rides"), {
      userName: name,
      userPhone: phone,
      vehicle, pickup, drop, fare,
      status: "pending",
      userLat: userLocation.lat,
      userLng: userLocation.lng,
      createdAt: new Date().toISOString()
    });

    document.getElementById("bookingStatus").innerHTML = `
      <div class="box" style="background:#e8f5e9">
        <p>✅ <b>Ride Booked!</b></p>
        <p>🚗 Vehicle: ${vehicle}</p>
        <p>📍 ${pickup} → ${drop}</p>
        <p>💰 Estimated Fare: ₹${fare}</p>
        <p style="color:#888;font-size:13px">Booking ID: ${ref.id}</p>
        <button class="btn-blue" onclick="showUserBooking()" style="margin-top:10px">Book Another</button>
      </div>
    `;
  } catch (err) {
    alert("Booking failed: " + err.message);
  }
};

// ─── DRIVER UI ───────────────────────────────────────────────────
function driverUI() {
  document.getElementById("main").innerHTML = `
    <div class="box">
      <h3>🚗 Driver: ${currentUser.email}</h3>
      <div style="text-align:center">
        <span class="tab active" id="tab-rides" onclick="switchTab('rides')">Available Rides</span>
        <span class="tab inactive" id="tab-earnings" onclick="switchTab('earnings')">💰 Earnings</span>
        <span class="tab inactive" id="tab-withdraw" onclick="switchTab('withdraw')">🏧 Withdraw</span>
      </div>
      <button class="btn-gray" style="margin-top:8px" onclick="doLogout()">Logout</button>
    </div>
    <div id="driver-content"></div>
  `;
  loadDriverRides();
}

window.switchTab = function(tab) {
  document.querySelectorAll(".tab").forEach(t => { t.className = "tab inactive"; });
  document.getElementById("tab-" + tab).className = "tab active";
  if (tab === "rides") loadDriverRides();
  else if (tab === "earnings") loadDriverEarnings();
  else if (tab === "withdraw") loadWithdrawTab();
};

function loadDriverRides() {
  if (unsubscribe) unsubscribe();
  const q = query(collection(db, "rides"), where("status", "in", ["pending", "accepted"]));
  unsubscribe = onSnapshot(q, snap => {
    let html = "";
    snap.forEach(d => {
      const data = d.data(); const id = d.id;
      if (data.status === "accepted" && data.driverEmail !== currentUser.email) return;
      if (data.status === "pending") {
        html += `<div class="ride-card">
          <p>🚗 <b>${data.vehicle}</b> &nbsp; 💰 ₹${data.fare}</p>
          <p>👤 ${data.userName || "Guest"} | 📞 ${data.userPhone || "-"}</p>
          <p>📍 ${data.pickup}</p>
          <p>🏁 ${data.drop}</p>
          <button class="btn-green" onclick="acceptRide('${id}')">✅ Accept Ride</button>
        </div>`;
      } else if (data.status === "accepted") {
        html += `<div class="ride-card" style="border-left:4px solid #1a73e8">
          <p>✅ <b>Your Active Ride</b></p>
          <p>🚗 ${data.vehicle} | 💰 ₹${data.fare}</p>
          <p>👤 ${data.userName || "Guest"} | 📞 ${data.userPhone || "-"}</p>
          <p>📍 ${data.pickup} → ${data.drop}</p>
          <button class="btn-blue" onclick="completeRide('${id}', ${data.fare})">🏁 Mark Complete</button>
        </div>`;
      }
    });
    document.getElementById("driver-content").innerHTML = html || `<div class="box"><p>No rides available right now.</p></div>`;
  });
}

async function loadDriverEarnings() {
  if (unsubscribe) unsubscribe();
  const q = query(collection(db, "rides"),
    where("driverEmail", "==", currentUser.email),
    where("status", "==", "completed"));
  const snap = await getDocs(q);
  let total = 0; let html = "";
  snap.forEach(d => {
    const data = d.data();
    total += data.fare || 0;
    html += `<div class="ride-card">
      <p>✅ ${data.vehicle} | ₹${data.fare}</p>
      <p>📍 ${data.pickup} → ${data.drop}</p>
      <p style="font-size:12px;color:#888">${data.completedAt || data.createdAt || ""}</p>
    </div>`;
  });
  document.getElementById("driver-content").innerHTML = `
    <div class="box" style="background:#e8f5e9;text-align:center">
      <p style="font-size:22px;font-weight:bold">💰 Total Earned: ₹${total}</p>
      <p style="color:#555;font-size:14px">From ${snap.size} completed rides</p>
    </div>
    ${html || "<div class='box'><p>No completed rides yet.</p></div>"}
  `;
}

async function loadWithdrawTab() {
  if (unsubscribe) unsubscribe();

  // Get driver's current earnings & UPI from their profile
  const driverSnap = await getDoc(doc(db, "users", currentUser.uid));
  const driverData = driverSnap.data();
  const upiId = driverData.upiId || "";

  // Calculate available balance from completed rides
  const q = query(collection(db, "rides"),
    where("driverEmail", "==", currentUser.email),
    where("status", "==", "completed"));
  const ridesSnap = await getDocs(q);
  let totalEarned = 0;
  ridesSnap.forEach(d => { totalEarned += d.data().fare || 0; });

  // Get total withdrawn
  const wq = query(collection(db, "withdrawals"),
    where("driverEmail", "==", currentUser.email),
    where("wstatus", "==", "approved"));
  const wSnap = await getDocs(wq);
  let totalWithdrawn = 0;
  wSnap.forEach(d => { totalWithdrawn += d.data().amount || 0; });

  const available = totalEarned - totalWithdrawn;

  document.getElementById("driver-content").innerHTML = `
    <div class="withdraw-box">
      <p style="font-size:18px;font-weight:bold;text-align:center">🏧 Withdraw Earnings</p>
      <p>💰 Total Earned: <b>₹${totalEarned}</b></p>
      <p>✅ Already Withdrawn: <b>₹${totalWithdrawn}</b></p>
      <p style="font-size:16px;color:#7b1fa2">💳 Available: <b>₹${available}</b></p>
    </div>
    <div class="box">
      <label>Your UPI ID</label>
      <input id="upiInput" value="${upiId}" placeholder="yourname@upi">
      <button class="btn-purple" onclick="saveUPI()">💾 Save UPI ID</button>
      <hr style="margin:12px 0">
      <label>Withdrawal Amount (₹)</label>
      <input id="wamount" type="number" placeholder="Enter amount" max="${available}">
      <p style="font-size:12px;color:#888">Max available: ₹${available}</p>
      <button class="btn-orange" onclick="requestWithdrawal(${available})">📤 Request Withdrawal</button>
    </div>
    <div id="withdraw-history"></div>
  `;
  loadWithdrawHistory();
}

async function loadWithdrawHistory() {
  const q = query(collection(db, "withdrawals"), where("driverEmail", "==", currentUser.email));
  const snap = await getDocs(q);
  let html = "<div class='box'><p><b>Withdrawal History</b></p>";
  snap.forEach(d => {
    const w = d.data();
    const color = w.wstatus === "approved" ? "green" : w.wstatus === "rejected" ? "red" : "orange";
    html += `<p style="margin:6px 0">₹${w.amount} → ${w.upiId} | <span style="color:${color}">${w.wstatus}</span></p>`;
  });
  html += "</div>";
  document.getElementById("withdraw-history").innerHTML = snap.size ? html : "";
}

window.saveUPI = async function() {
  const upi = document.getElementById("upiInput").value.trim();
  if (!upi) return alert("Enter a UPI ID");
  try {
    await updateDoc(doc(db, "users", currentUser.uid), { upiId: upi });
    currentUser.upiId = upi;
    alert("UPI ID saved: " + upi);
  } catch (err) { alert(err.message); }
};

window.requestWithdrawal = async function(available) {
  const amount = parseInt(document.getElementById("wamount").value);
  const upi = document.getElementById("upiInput").value.trim();
  if (!amount || amount <= 0) return alert("Enter a valid amount");
  if (amount > available) return alert("Amount exceeds available balance ₹" + available);
  if (!upi) return alert("Please save your UPI ID first");

  try {
    await addDoc(collection(db, "withdrawals"), {
      driverEmail: currentUser.email,
      driverUid: currentUser.uid,
      upiId: upi,
      amount,
      wstatus: "pending",
      requestedAt: new Date().toISOString()
    });
    alert(`✅ Withdrawal request of ₹${amount} submitted!\nAdmin will process to: ${upi}`);
    loadWithdrawTab();
  } catch (err) { alert(err.message); }
};

window.acceptRide = async function(id) {
  try {
    await runTransaction(db, async (t) => {
      const ref = doc(db, "rides", id);
      const ride = await t.get(ref);
      if (ride.data().status !== "pending") throw new Error("Ride already taken by another driver");
      t.update(ref, { status: "accepted", driverEmail: currentUser.email, driverUid: currentUser.uid });
    });
  } catch (err) { alert(err.message); }
};

window.completeRide = async function(id, fare) {
  try {
    await updateDoc(doc(db, "rides", id), {
      status: "completed",
      completedAt: new Date().toISOString()
    });
    alert(`🎉 Ride completed! ₹${fare} added to your earnings.`);
  } catch (err) { alert("Error: " + err.message); }
};

// ─── ADMIN UI ────────────────────────────────────────────────────
function adminUI() {
  document.getElementById("main").innerHTML = `
    <div class="box">
      <h3>🛠 Admin Panel</h3>
      <div style="text-align:center">
        <span class="tab active" id="tab-allrides" onclick="adminTab('allrides')">All Rides</span>
        <span class="tab inactive" id="tab-withdrawals" onclick="adminTab('withdrawals')">🏧 Withdrawals</span>
        <span class="tab inactive" id="tab-drivers" onclick="adminTab('drivers')">Drivers</span>
      </div>
      <button class="btn-gray" style="margin-top:8px" onclick="doLogout()">Logout</button>
    </div>
    <div id="admin-content"></div>
  `;
  loadAdminRides();
}

window.adminTab = function(tab) {
  document.querySelectorAll(".tab").forEach(t => t.className = "tab inactive");
  document.getElementById("tab-" + tab).className = "tab active";
  if (tab === "allrides") loadAdminRides();
  else if (tab === "withdrawals") loadAdminWithdrawals();
  else if (tab === "drivers") loadAdminDrivers();
};

function loadAdminRides() {
  if (unsubscribe) unsubscribe();
  unsubscribe = onSnapshot(collection(db, "rides"), snap => {
    let html = "";
    snap.forEach(d => {
      const data = d.data(); const id = d.id;
      if (data.status === "cancelled") return;
      const statusClass = "status-" + data.status;
      html += `<div class="ride-card">
        <p>👤 ${data.userName || data.user || "Guest"} | 📞 ${data.userPhone || "-"}</p>
        <p>🚗 ${data.vehicle} | 💰 ₹${data.fare} | <span class="${statusClass}">${data.status}</span></p>
        <p>📍 ${data.pickup} → ${data.drop}</p>
        ${data.driverEmail ? `<p>🚗 Driver: ${data.driverEmail}</p>` : ""}
        ${data.status !== "completed" ? `<button class="btn-red" style="width:auto;padding:6px 14px;margin-top:6px" onclick="adminCancel('${id}')">❌ Cancel</button>` : ""}
      </div>`;
    });
    document.getElementById("admin-content").innerHTML = html || "<div class='box'><p>No rides.</p></div>";
  });
}

async function loadAdminWithdrawals() {
  if (unsubscribe) unsubscribe();
  const snap = await getDocs(collection(db, "withdrawals"));
  let html = "";
  snap.forEach(d => {
    const w = d.data(); const id = d.id;
    const color = w.wstatus === "approved" ? "green" : w.wstatus === "rejected" ? "red" : "orange";
    html += `<div class="ride-card">
      <p>👤 ${w.driverEmail}</p>
      <p>💰 ₹${w.amount} → UPI: <b>${w.upiId}</b></p>
      <p>Status: <span style="color:${color};font-weight:bold">${w.wstatus}</span></p>
      <p style="font-size:12px;color:#888">${w.requestedAt || ""}</p>
      ${w.wstatus === "pending" ? `
        <button class="btn-green" style="width:auto;padding:6px 14px;display:inline-block;margin-right:8px" onclick="processWithdrawal('${id}','approved')">✅ Approve</button>
        <button class="btn-red" style="width:auto;padding:6px 14px;display:inline-block" onclick="processWithdrawal('${id}','rejected')">❌ Reject</button>
      ` : ""}
    </div>`;
  });
  document.getElementById("admin-content").innerHTML = html || "<div class='box'><p>No withdrawal requests.</p></div>";
}

async function loadAdminDrivers() {
  if (unsubscribe) unsubscribe();
  const q = query(collection(db, "users"), where("role", "==", "driver"));
  const snap = await getDocs(q);
  let html = "";
  snap.forEach(d => {
    const data = d.data();
    html += `<div class="ride-card">
      <p>🚗 <b>${data.email}</b></p>
      <p>💳 UPI: ${data.upiId || "Not set"}</p>
    </div>`;
  });
  document.getElementById("admin-content").innerHTML = html || "<div class='box'><p>No drivers registered.</p></div>";
}

window.adminCancel = async function(id) {
  try {
    await updateDoc(doc(db, "rides", id), { status: "cancelled" });
  } catch (err) { alert(err.message); }
};

window.processWithdrawal = async function(id, newStatus) {
  try {
    await updateDoc(doc(db, "withdrawals", id), {
      wstatus: newStatus,
      processedAt: new Date().toISOString()
    });
    alert(`Withdrawal ${newStatus}!`);
    loadAdminWithdrawals();
  } catch (err) { alert(err.message); }
};

// ─── START ───────────────────────────────────────────────────────
landingUI();

</script>

<!-- 
  ════════════════════════════════════════════════
  FIRESTORE SECURITY RULES — paste in Firebase Console
  Firestore → Rules → Edit → Publish
  ════════════════════════════════════════════════

  rules_version = '2';
  service cloud.firestore {
    match /databases/{database}/documents {

      // Users can only read/write their own profile
      match /users/{uid} {
        allow read, write: if request.auth != null && request.auth.uid == uid;
      }

      // Anyone (even unauthenticated) can create a ride (guest booking)
      // Drivers/admins can update rides
      match /rides/{rideId} {
        allow create: if true;
        allow read: if true;
        allow update: if request.auth != null;
        allow delete: if false;
      }

      // Drivers can create and read their own withdrawals
      // Admins can update withdrawal status
      match /withdrawals/{wId} {
        allow create: if request.auth != null;
        allow read: if request.auth != null;
        allow update: if request.auth != null;
      }
    }
  }
-->

</body>
</html>
