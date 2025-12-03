<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>The King Cheats — Key Generator (Demo)</title>
<style>
  /* --- Layout / Styling mirip image: neon green, rounded card --- */
  :root{
    --bg:#172033;
    --card:#e6f0;
    --neon:#39ff14;
    --neon-dark:#12b200;
    --glass: rgba(255,255,255,0.04);
    --muted: rgba(255,255,255,0.14);
    --accent:#9ffb5f;
    font-family: 'Segoe UI', Roboto, Arial, sans-serif;
  }
  html,body{height:100%;margin:0;background:linear-gradient(180deg,#0f2030 0%, #2b3b51 100%);display:flex;align-items:center;justify-content:center}
  .card{
    width:380px;
    background: linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));
    border-radius:18px;
    padding:22px;
    box-shadow: 0 10px 30px rgba(10,10,12,0.6), inset 0 1px 0 rgba(255,255,255,0.02);
    color: #dfffdc;
    backdrop-filter: blur(6px);
    border: 1px solid rgba(57,255,20,0.06);
  }
  .title{
    display:flex;align-items:center;gap:10px;margin-bottom:8px;
  }
  .crown{
    width:44px;height:44px;background:linear-gradient(180deg,var(--neon),var(--neon-dark));
    border-radius:8px;display:flex;align-items:center;justify-content:center;color:#032; font-weight:700;
    box-shadow:0 6px 18px rgba(57,255,20,0.12);
  }
  h1{margin:0;font-size:24px;letter-spacing:2px}
  h2{margin:6px 0 16px 0;font-weight:600;font-size:15px;color:var(--accent)}
  .status{
    background:rgba(57,255,20,0.06);
    border:1px solid rgba(57,255,20,0.06);
    padding:8px;border-radius:8px;color:var(--neon-dark);display:flex;align-items:center;gap:8px;margin-bottom:12px;
  }

  .panel{
    background:linear-gradient(180deg, rgba(0,0,0,0.85), rgba(0,0,0,0.85));
    border-radius:12px;padding:12px;border:1px solid rgba(57,255,20,0.12);box-shadow:0 8px 30px rgba(0,0,0,0.6);
  }
  .input-box{width:100%;height:48px;background:#000;border-radius:10px;border:1px solid rgba(57,255,20,0.06);padding:8px 12px;display:flex;align-items:center;gap:8px;margin-bottom:10px}
  .input-box input, .input-box select{flex:1;background:transparent;border:0;color:var(--neon);font-weight:600;outline:none}
  .btn{
    background: linear-gradient(90deg,var(--neon),var(--neon-dark));
    border: none; padding:10px 18px;border-radius:10px;color:#032;font-weight:700; cursor:pointer;
    box-shadow:0 8px 24px rgba(57,255,20,0.12);
  }
  .muted{color:rgba(255,255,255,0.25);font-size:13px;margin-top:10px}
  .row{display:flex;gap:8px}
  .small{font-size:13px;color:rgba(255,255,255,0.6)}
  .table{width:100%;margin-top:10px;border-collapse:collapse}
  .table td{padding:6px;border-bottom:1px dashed rgba(255,255,255,0.03);font-size:13px}
  .danger{background:#ff5959;color:#fff;padding:6px 8px;border-radius:8px;border:none;cursor:pointer}
  .pill{background:rgba(255,255,255,0.02);padding:6px 10px;border-radius:999px;border:1px solid rgba(57,255,20,0.06);font-size:13px}
  .center{display:flex;justify-content:center}
  .notice{background:rgba(255,255,255,0.02);padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.02);font-size:13px;margin-top:10px}
  .footer{display:flex;justify-content:space-between;align-items:center;margin-top:14px;color:rgba(255,255,255,0.15);font-size:12px}
  /* responsive */
  @media(max-width:420px){ .card{width:92vw} }
</style>
</head>
<body>
  <div class="card" id="mainCard">
    <div class="title">
      <div class="crown">♛</div>
      <div>
        <h1>THE KING<br><span style="color:var(--neon);">CHEATS</span></h1>
      </div>
    </div>
    <h2>⚡ Gerador Automático de Chaves Exclusivas ⚡</h2>

    <div class="status" id="statusBox">🎉 Chave belum didaftarkan — silakan buat key baru</div>

    <!-- Panel generate / show key -->
    <div class="panel" id="generatePanel">
      <div class="small">🔐 Buat Key Baru</div>
      <div style="height:8px"></div>

      <div class="input-box">
        <input id="noteInput" placeholder="Keterangan / tipe key (opsional)" />
      </div>

      <div class="row" style="margin-bottom:8px">
        <div style="flex:1" class="input-box">
          <select id="expirySelect">
            <!-- options akan diisi oleh JS -->
          </select>
        </div>
        <div style="width:120px" class="input-box">
          <input id="devLimit" type="number" min="1" max="50" value="3" />
        </div>
      </div>

      <div class="center" style="margin-bottom:8px">
        <button class="btn" id="genBtn">GET KEY</button>
      </div>

      <div id="generatedArea" style="display:none">
        <div class="pill">🔑 <span id="lastKey"></span></div>
        <div class="muted" id="lastMeta"></div>
      </div>

    </div>

    <!-- User activation panel -->
    <div style="height:12px"></div>

    <div class="panel" id="userPanel">
      <div class="small">🧑 User — Masukkan Key</div>
      <div style="height:8px"></div>
      <div class="input-box">
        <input id="userKeyInput" placeholder="Masukkan key di sini..." />
      </div>
      <div class="row" style="margin-bottom:8px">
        <div style="flex:1" class="input-box">
          <input id="deviceName" placeholder="Nama device (opsional)" />
        </div>
        <div style="width:120px" class="input-box">
          <button class="pill" id="registerBtn">Register</button>
        </div>
      </div>
      <div id="userInfo" class="notice">Belum ada aksi.</div>
    </div>

    <div class="footer">
      <div>🔒 Sistem Futurista de Segurança Avançada</div>
      <div class="small">Admin: <button class="pill" id="openAdmin">Masuk</button></div>
    </div>
  </div>

  <!-- Admin modal (simple) -->
  <div id="adminModal" style="position:fixed;inset:0;display:none;align-items:center;justify-content:center;backdrop-filter: blur(2px);">
    <div style="width:720px;max-width:94vw;background:#071018;padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.03);box-shadow:0 18px 60px rgba(0,0,0,0.7);">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <h3 style="margin:0;color:var(--neon)">Admin Panel</h3>
        <button class="pill" id="closeAdmin">Tutup</button>
      </div>

      <div style="margin-top:12px;display:flex;gap:12px;flex-wrap:wrap">
        <div style="flex:1;min-width:260px" class="panel">
          <div class="small">🔑 Buat Key (Admin)</div>
          <div style="height:8px"></div>
          <input id="adminNote" placeholder="Keterangan (opsional)" style="width:100%;padding:8px;border-radius:8px;background:transparent;border:1px solid rgba(255,255,255,0.03);color:var(--neon);margin-bottom:8px" />
          <div style="display:flex;gap:8px">
            <select id="adminExpiry"></select>
            <input id="adminDevLimit" type="number" min="1" max="50" value="5" style="width:100px;padding:8px;border-radius:8px;background:transparent;border:1px solid rgba(255,255,255,0.03);color:var(--neon)" />
          </div>
          <div style="height:8px"></div>
          <button class="btn" id="adminGenBtn">Create Key</button>
        </div>

        <div style="flex:2;min-width:320px" class="panel">
          <div class="small">📋 Semua Key</div>
          <table class="table" id="keysTable"><tbody></tbody></table>
        </div>
      </div>

      <div style="margin-top:12px;display:flex;gap:8px;align-items:center">
        <div class="small">Password Admin:</div>
        <input type="password" id="adminPass" style="padding:8px;border-radius:8px;background:transparent;border:1px solid rgba(255,255,255,0.03);color:var(--neon)" placeholder="masukkan password sederhana" />
        <button id="adminAuthBtn" class="pill">Authenticate</button>
        <div style="flex:1"></div>
      </div>

      <div style="margin-top:10px;color:rgba(255,255,255,0.25);font-size:12px">Catatan: Demo menyimpan di localStorage browser. Untuk produksi pindahkan ke server (API + DB).</div>
    </div>
  </div>

<script>
/*
  Demo key manager (client-side).
  - keys stored as array in localStorage under key 'tkc_keys'
  - each key object:
    {
      id: "K-ABCD-1234",
      note: "Tipe A",
      createdAt: 1670000000000,
      expiresAt: 1672592000000,  // ms
      deviceLimit: 3,
      devices: [{ deviceId:"d123", name:"Laptop", registeredAt:... }, ...],
      revoked: false
    }
  - no "permanent" keys allowed: max expiry enforced (MAX_DAYS)
*/

const STORAGE_KEY = 'tkc_keys';
const ADMIN_PASSWORD = 'admin123'; // demo only, change in real use
const MAX_EXPIRY_DAYS = 365; // tidak boleh lebih dari ini — sesuai permintaan "tidak bisa buat key selamanya"

function loadKeys(){
  const raw = localStorage.getItem(STORAGE_KEY);
  return raw ? JSON.parse(raw) : [];
}
function saveKeys(arr){
  localStorage.setItem(STORAGE_KEY, JSON.stringify(arr));
}

/* util: generate human-friendly key */
function generateKeyString(){
  // Format: KC-XXXX-XXXX where X adalah A-Z0-9
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
  function part(n){
    let s='';
    for(let i=0;i<n;i++) s += chars[Math.floor(Math.random()*chars.length)];
    return s;
  }
  return `KC-${part(4)}-${part(4)}`;
}

/* create key API (client-side) */
function createKey({note='', days=30, deviceLimit=3}){
  if(days <= 0 || days > MAX_EXPIRY_DAYS) throw new Error('Expiry days invalid');
  const now = Date.now();
  const key = {
    id: generateKeyString(),
    note,
    createdAt: now,
    expiresAt: now + days*24*60*60*1000,
    deviceLimit: Math.max(1, Math.min(50, Number(deviceLimit)||1)),
    devices: [],
    revoked: false
  };
  const arr = loadKeys();
  arr.push(key);
  saveKeys(arr);
  return key;
}

/* validate key usage by device (deviceId) */
function getDeviceId(){
  // generate a device id stored in localStorage to simulate unique device
  let d = localStorage.getItem('tkc_device_id');
  if(!d){
    d = 'dev-' + Math.random().toString(36).slice(2,12);
    localStorage.setItem('tkc_device_id', d);
  }
  return d;
}

/* register device to key */
function registerDeviceToKey(keyId, deviceName=''){
  const arr = loadKeys();
  const idx = arr.findIndex(k=>k.id===keyId);
  if(idx === -1) return {ok:false, msg:'Key tidak ditemukan'};
  const key = arr[idx];
  if(key.revoked) return {ok:false, msg:'Key telah dibatalkan'};
  if(Date.now() > key.expiresAt) return {ok:false, msg:'Key sudah kadaluarsa'};
  const devId = getDeviceId();
  // Check if this device already registered
  const exist = key.devices.find(d=>d.deviceId===devId);
  if(exist) {
    return {ok:true, msg:'Device sudah terdaftar', key};
  }
  // If device limit reached
  if(key.devices.length >= key.deviceLimit) return {ok:false, msg:'Batas device tercapai'};
  // Register
  key.devices.push({deviceId: devId, name: deviceName || ('Device ' + (key.devices.length+1)), registeredAt: Date.now()});
  arr[idx] = key;
  saveKeys(arr);
  return {ok:true, msg:'Berhasil mendaftar', key};
}

/* admin functions */
function revokeKey(keyId){
  const arr = loadKeys();
  const k = arr.find(k=>k.id===keyId);
  if(!k) return false;
  k.revoked = true;
  saveKeys(arr);
  return true;
}
function extendExpiry(keyId, moreDays){
  const arr = loadKeys();
  const k = arr.find(k=>k.id===keyId);
  if(!k) return false;
  const now = Date.now();
  const currentRemaining = Math.max(0, k.expiresAt - now);
  const add = moreDays*24*60*60*1000;
  const newExpiry = now + currentRemaining + add;
  const max = now + MAX_EXPIRY_DAYS*24*60*60*1000;
  k.expiresAt = Math.min(newExpiry, max);
  saveKeys(arr);
  return true;
}
function changeDeviceLimit(keyId, newLimit){
  const arr = loadKeys();
  const k = arr.find(k=>k.id===keyId);
  if(!k) return false;
  k.deviceLimit = Math.max(1, Math.min(50, Number(newLimit)||1));
  // If new limit less than registered devices, trim older devices
  if(k.devices.length > k.deviceLimit){
    k.devices = k.devices.slice(0, k.deviceLimit);
  }
  saveKeys(arr);
  return true;
}

/* UI wiring */
const statusBox = document.getElementById('statusBox');
const genBtn = document.getElementById('genBtn');
const lastKeyEl = document.getElementById('lastKey');
const lastMeta = document.getElementById('lastMeta');
const generatedArea = document.getElementById('generatedArea');
const expirySelect = document.getElementById('expirySelect');
const devLimitInput = document.getElementById('devLimit');
const noteInput = document.getElementById('noteInput');

const userKeyInput = document.getElementById('userKeyInput');
const deviceName = document.getElementById('deviceName');
const registerBtn = document.getElementById('registerBtn');
const userInfo = document.getElementById('userInfo');

const openAdmin = document.getElementById('openAdmin');
const adminModal = document.getElementById('adminModal');
const closeAdmin = document.getElementById('closeAdmin');
const keysTableBody = document.querySelector('#keysTable tbody');
const adminGenBtn = document.getElementById('adminGenBtn');
const adminExpiry = document.getElementById('adminExpiry');
const adminDevLimit = document.getElementById('adminDevLimit');
const adminNote = document.getElementById('adminNote');
const adminPassInput = document.getElementById('adminPass');
const adminAuthBtn = document.getElementById('adminAuthBtn');

let adminAuthenticated = false;

/* populate expiry selects (e.g., 1,7,15,30,90,180,365 days) */
const expiryOptions = [1,7,15,30,60,90,180,365];
function populateExpiry(){
  expirySelect.innerHTML = '';
  adminExpiry.innerHTML = '';
  for(const d of expiryOptions){
    const opt = document.createElement('option');
    opt.value = d;
    opt.textContent = `${d} hari`;
    expirySelect.appendChild(opt);
    const opt2 = opt.cloneNode(true);
    adminExpiry.appendChild(opt2);
  }
  // default safe value
  expirySelect.value = 30;
  adminExpiry.value = 30;
}
populateExpiry();

/* generate button */
genBtn.addEventListener('click', ()=>{
  try{
    const days = Number(expirySelect.value);
    const dl = Number(devLimitInput.value) || 1;
    if(days<=0 || days>MAX_EXPIRY_DAYS) {
      alert('Expiry harus antara 1 dan ' + MAX_EXPIRY_DAYS + ' hari.');
      return;
    }
    const key = createKey({note: noteInput.value||'', days, deviceLimit: dl});
    generatedArea.style.display='block';
    lastKeyEl.textContent = key.id;
    lastMeta.textContent = `Expire: ${new Date(key.expiresAt).toLocaleString()} • Devices: ${key.deviceLimit}`;
    statusBox.textContent = `🎉 Chave registrada com sucesso: ${key.id}`;
    statusBox.style.background='rgba(57,255,20,0.04)';
  }catch(e){
    alert('Gagal membuat key: '+e.message);
  }
  refreshKeysTable();
});

/* user register */
registerBtn.addEventListener('click', ()=>{
  const keyId = (userKeyInput.value||'').trim();
  if(!keyId){ userInfo.textContent = 'Masukkan key terlebih dahulu.'; return; }
  const res = registerDeviceToKey(keyId, deviceName.value||'');
  if(res.ok){
    userInfo.innerHTML = `✅ ${res.msg} <div style="margin-top:8px">Key: <strong>${res.key.id}</strong><br>Expires: ${new Date(res.key.expiresAt).toLocaleString()}<br>Devices used: ${res.key.devices.length}/${res.key.deviceLimit}</div>`;
  } else {
    userInfo.textContent = '❌ ' + res.msg;
  }
  refreshKeysTable();
});

/* admin open */
openAdmin.addEventListener('click', ()=>{ adminModal.style.display='flex'; refreshKeysTable(); });
closeAdmin.addEventListener('click', ()=>{ adminModal.style.display='none'; adminAuthenticated=false; adminPassInput.value=''; });

/* admin authenticate (demo) */
adminAuthBtn.addEventListener('click', ()=>{
  const p = adminPassInput.value;
  if(p === ADMIN_PASSWORD){
    adminAuthenticated = true;
    alert('Admin authenticated (demo). Anda bisa mengelola key.');
    refreshKeysTable();
  } else {
    alert('Password admin salah.');
  }
});

/* admin create key */
adminGenBtn.addEventListener('click', ()=>{
  if(!adminAuthenticated){ alert('Autentikasi diperlukan. Masukkan password dan klik Authenticate.'); return; }
  try{
    const days = Number(adminExpiry.value);
    const dl = Number(adminDevLimit.value) || 1;
    if(days<=0 || days>MAX_EXPIRY_DAYS) { alert('Expiry harus antara 1 dan ' + MAX_EXPIRY_DAYS + ' hari.'); return; }
    const k = createKey({note: adminNote.value||'admin', days, deviceLimit: dl});
    alert('Key dibuat: ' + k.id);
    refreshKeysTable();
  }catch(e){
    alert('Gagal: ' + e.message);
  }
});

/* render keys table with admin controls (only if authenticated) */
function refreshKeysTable(){
  const arr = loadKeys().slice().sort((a,b)=>b.createdAt - a.createdAt);
  keysTableBody.innerHTML = '';
  for(const k of arr){
    const tr = document.createElement('tr');
    const expTxt = (k.revoked ? 'REVOKED' : (Date.now() > k.expiresAt ? 'EXPIRED' : 'ACTIVE'));
    const devicesTxt = `${k.devices.length}/${k.deviceLimit}`;
    tr.innerHTML = `<td style="width:66%"><strong>${k.id}</strong><div class="small">${k.note||'—'} • Created: ${new Date(k.createdAt).toLocaleString()}</div></td>
                    <td style="text-align:right"><div class="small">${new Date(k.expiresAt).toLocaleDateString()}<div style="height:6px"></div><span class="pill">${expTxt}</span></div></td>`;
    const td2 = document.createElement('td');
    td2.style.paddingLeft='8px';
    td2.innerHTML = `<div style="text-align:right" class="small">${devicesTxt}</div>`;
    tr.appendChild(td2);

    // actions (if admin authenticated)
    const actionTd = document.createElement('td');
    actionTd.style.paddingLeft='8px';
    if(adminAuthenticated){
      const revokeBtn = document.createElement('button');
      revokeBtn.className='danger';
      revokeBtn.textContent='Revoke';
      revokeBtn.onclick = ()=>{
        if(confirm('Batalkan key '+k.id+' ?')){ revokeKey(k.id); refreshKeysTable(); }
      };
      const extendBtn = document.createElement('button');
      extendBtn.className='pill';
      extendBtn.style.marginLeft='6px';
      extendBtn.textContent='+7d';
      extendBtn.onclick = ()=>{ extendExpiry(k.id, 7); refreshKeysTable(); };
      const changeBtn = document.createElement('button');
      changeBtn.className='pill';
      changeBtn.style.marginLeft='6px';
      changeBtn.textContent='→ Limit';
      changeBtn.onclick = ()=>{
        const nl = prompt('Masukkan device limit baru (1-50):', k.deviceLimit);
        if(nl!==null) { changeDeviceLimit(k.id, Number(nl)); refreshKeysTable(); }
      };
      const showDevices = document.createElement('button');
      showDevices.className='pill';
      showDevices.style.marginLeft='6px';
      showDevices.textContent='Devices';
      showDevices.onclick = ()=>{
        const list = k.devices.map(d=> `- ${d.name} (${d.deviceId}) — ${new Date(d.registeredAt).toLocaleString()}`).join('\\n') || '(kosong)';
        alert('Devices for '+k.id+'\\n\\n'+list);
      };

      actionTd.appendChild(revokeBtn);
      actionTd.appendChild(extendBtn);
      actionTd.appendChild(changeBtn);
      actionTd.appendChild(showDevices);
    } else {
      actionTd.innerHTML = '<span class="small">🔒 (admin only)</span>';
    }
    tr.appendChild(actionTd);

    keysTableBody.appendChild(tr);
  }

  // update status box with count active keys
  const active = arr.filter(k => !k.revoked && Date.now() <= k.expiresAt).length;
  statusBox.textContent = `Terdapat ${arr.length} key terdaftar — ${active} aktif.`;
}

/* on load */
refreshKeysTable();

/* optional: clean expired keys older than 1 year? (not automatic here) */

/* expose for debugging (window scope) */
window._tkc = { loadKeys, saveKeys, createKey, registerDeviceToKey, revokeKey, extendExpiry, changeDeviceLimit };

</script>
</body>
</html>