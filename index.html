<!DOCTYPE html>
<html lang="ml">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Teccom — App</title>
  <style>
    :root{--accent:#00ff80}
    body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#071019;color:#fff}
    .centered{max-width:1000px;margin:18px auto;padding:12px}
    header{background:rgba(0,0,0,0.6);padding:12px 16px;border-bottom:1px solid rgba(255,255,255,0.03)}
    .box{background:rgba(0,0,0,0.6);padding:18px;border-radius:10px;margin:12px 0}
    input,select,button,textarea{width:100%;padding:10px;margin:8px 0;border-radius:8px;border:none}
    button{cursor:pointer;font-weight:700}
    .btn-accent{background:var(--accent);color:#000}
    .btn-danger{background:#ff5c5c;color:#fff}
    .nav-inline button{display:inline-block;width:auto;margin-right:8px}
    ul.logs{max-height:300px;overflow:auto;padding-left:18px}
    table{width:100%;border-collapse:collapse}
    table th,table td{padding:8px;border-bottom:1px solid rgba(255,255,255,0.06);text-align:left;color:#e6f7ee}
    .hidden{display:none}
    .small{font-size:0.9rem;color:#cfeee0}
    .muted{color:#9fbdb2;font-size:0.9rem}
    .topbar{display:flex;justify-content:space-between;align-items:center}
    .linklike{background:transparent;border:none;color:var(--accent);cursor:pointer;padding:0}
  </style>
</head>
<body>
  <div class="centered">
    <header>
      <div class="topbar">
        <div><strong>Teccom</strong></div>
        <div id="top-user" class="small muted">Not signed in</div>
      </div>
    </header>

    <!-- LOGIN -->
    <div id="view-login" class="box">
      <h3>Login</h3>
      <input id="loginEmail" type="email" placeholder="Email" />
      <input id="loginPass" type="password" placeholder="Password" />
      <button class="btn-accent" onclick="doLogin()">Login</button>
      <p class="small">If you do not have an account: <button class="linklike" onclick="showView('signup')">Sign up</button></p>
    </div>

    <!-- SIGNUP -->
    <div id="view-signup" class="box hidden">
      <h3>Sign Up</h3>
      <input id="suName" placeholder="Name (optional)" />
      <input id="suEmail" type="email" placeholder="Email" />
      <input id="suPass" type="password" placeholder="Password" />
      <select id="suLang"><option value="">Language</option><option>English</option><option>Malayalam</option><option>Hindi</option><option>Tamil</option></select>
      <button class="btn-accent" onclick="doSignup()">Register</button>
      <p class="small">Already have account? <button class="linklike" onclick="showView('login')">Login</button></p>
    </div>

    <!-- WELCOME / NAV -->
    <div id="view-welcome" class="box hidden">
      <h3>Welcome</h3>
      <div class="nav-inline">
        <button onclick="showView('home')" class="nav-btn">HOME</button>
        <button onclick="openMenu()" class="nav-btn">MENU</button>
        <button onclick="showView('edit')" class="nav-btn">EDIT PROFILE</button>
        <button class="btn-danger" onclick="doLogout()">LOGOUT</button>
      </div>
      <p id="welcomeInfo" class="small muted">—</p>
    </div>

    <!-- HOME -->
    <div id="view-home" class="box hidden">
      <h3>Home</h3>
      <p id="homeIntro" class="small muted">Press GET HACKING to open the registration form.</p>
      <div style="display:flex;gap:10px;flex-wrap:wrap">
        <button class="btn-accent" onclick="openHackForm()">GET HACKING</button>
        <button onclick="doHackingClick()">HACKING</button>
      </div>
      <p class="small"><button class="linklike" onclick="showView('welcome')">← Back</button></p>
    </div>

    <!-- GET HACKING FORM -->
    <div id="view-hackform" class="box hidden">
      <h3>GET HACKING — Form</h3>
      <input id="hfName" placeholder="Name" />
      <input id="hfAge" type="number" placeholder="Age" />
      <input id="hfLocation" placeholder="Place / Location" />
      <input id="hfDob" type="date" />
      <input id="hfVcode" placeholder="Verification Code" />
      <input id="hfEmail" type="email" placeholder="Email ID" />
      <input id="hfPass" type="password" placeholder="Create Password" />
      <select id="hfLang"><option value="">Select Language</option><option>English</option><option>Malayalam</option><option>Hindi</option><option>Tamil</option></select>
      <div style="display:flex;gap:8px">
        <button class="btn-accent" onclick="submitHackForm()">Submit</button>
        <button class="linklike" onclick="showView('home')">Cancel</button>
      </div>
    </div>

    <!-- EDIT PROFILE -->
    <div id="view-edit" class="box hidden">
      <h3>Edit Profile</h3>
      <p class="small">Change your own password here. Admin can change any user's password from the admin menu.</p>
      <input id="epCurrent" type="password" placeholder="Current Password" />
      <input id="epNew" type="password" placeholder="New Password" />
      <button class="btn-accent" onclick="changeOwnPassword()">Update My Password</button>

      <div id="admin-change-block" class="box hidden" style="margin-top:12px">
        <h4>Admin: Change any user's password</h4>
        <input id="adminTargetEmail" placeholder="Target user's email" />
        <input id="adminTargetNew" type="password" placeholder="New password for target" />
        <button class="btn-accent" onclick="adminChangePassword()">Change Target Password</button>
      </div>

      <p class="small"><button class="linklike" onclick="showView('welcome')">← Back</button></p>
    </div>

    <!-- MENU / ADMIN DASHBOARD -->
    <div id="view-menu" class="box hidden">
      <h3>MENU — Admin</h3>
      <div style="display:flex;gap:10px;margin-bottom:12px">
        <button onclick="displayAdminOverview()">Overview</button>
        <button onclick="displayActivityLog()">Activity Log</button>
        <button onclick="displaySubmissions()">Form Submissions</button>
        <button class="linklike" onclick="showView('home')" style="margin-left:auto">Back to Home</button>
      </div>

      <div id="admin-output" class="box small muted">
        <em>Choose a view: Overview / Activity Log / Form Submissions</em>
      </div>
    </div>

    <div class="small muted" style="margin-top:10px">Important: ഈ സൈറ്റ് client-side only ആണ്; production-ലെ സുരക്ഷയ്ക്ക് സേർവറും proper auth വേണം.</div>
  </div>

<script>
  // --- constants and storage ---
  const ADMIN_EMAIL = "ajesh654@email.com";
  const ADMIN_PASS = "ajesh654456";

  let users = {
    "ajesh@gmail.com":"ajesh@@",
    "ajesh1@gmail.com":"ajesh1@@",
    "ajesh2@gmail.com":"ajesh2@@",
    "ajesh3@gmail.com":"ajesh3@@",
    "ajesh4@gmail.com":"ajesh4@@",
    "ajesh5@gmail.com":"ajesh5@@",
    "ajesh6@gmail.com":"ajesh6@@",
    [ADMIN_EMAIL]: ADMIN_PASS
  };

  let hackSubmissions = []; // newest first
  let activityLog = [];     // newest first
  let currentUser = null;

  // --- helpers ---
  function nowISO(){ return (new Date()).toISOString(); }
  function pushActivity(user, action, details=""){ activityLog.unshift({ts:nowISO(), user, action, details}); }

  function showView(name){
    document.querySelectorAll('[id^="view-"]').forEach(v=>v.classList.add('hidden'));
    document.getElementById('top-user').textContent = currentUser ? ("Signed in: "+currentUser) : "Not signed in";
    document.getElementById('view-'+name).classList.remove('hidden');
    if(name==='edit'){
      if(currentUser === ADMIN_EMAIL) document.getElementById('admin-change-block').classList.remove('hidden');
      else document.getElementById('admin-change-block').classList.add('hidden');
    }
  }

  // --- signup / login / logout ---
  function doSignup(){
    const email = document.getElementById('suEmail')?.value?.trim();
    const pass = document.getElementById('suPass')?.value;
    const name = document.getElementById('suName')?.value?.trim() || "";
    const lang = document.getElementById('suLang')?.value || "";
    if(!email || !pass){ alert("Email & password required"); return; }
    if(users[email]){ alert("Account exists"); return; }
    users[email] = pass;
    pushActivity(email, "signup", `name=${name};lang=${lang}`);
    alert("Registered — please login");
    document.getElementById('suEmail').value=""; document.getElementById('suPass').value=""; document.getElementById('suName').value=""; document.getElementById('suLang').value="";
    showView('login');
  }

  function doLogin(){
    const email = document.getElementById('loginEmail')?.value?.trim();
    const pass = document.getElementById('loginPass')?.value;
    if(!email || !pass){ alert("Provide credentials"); return; }
    if(users[email] && users[email] === pass){
      currentUser = email;
      pushActivity(currentUser, "login");
      document.getElementById('loginEmail').value=""; document.getElementById('loginPass').value="";
      document.getElementById('welcomeInfo').textContent = `Hello ${currentUser}`;
      showView('welcome');
    } else {
      alert("Wrong credentials");
    }
  }

  function doLogout(){
    if(currentUser) pushActivity(currentUser, "logout");
    currentUser = null;
    showView('login');
  }

  // --- home / hacking ---
  function openHackForm(){
    if(!currentUser){ alert("Login first"); return; }
    pushActivity(currentUser, "open_hack_form");
    showView('hackform');
  }
  function doHackingClick(){
    if(!currentUser){ alert("Login first"); return; }
    pushActivity(currentUser, "clicked_hacking");
    alert("HACKING clicked");
  }

  function submitHackForm(){
    if(!currentUser){ alert("Please login"); return; }
    const s = {
      ts: nowISO(),
      submitBy: currentUser,
      name: document.getElementById('hfName').value.trim(),
      age: document.getElementById('hfAge').value.trim(),
      location: document.getElementById('hfLocation').value.trim(),
      dob: document.getElementById('hfDob').value,
      vcode: document.getElementById('hfVcode').value.trim(),
      email: document.getElementById('hfEmail').value.trim(),
      pass: document.getElementById('hfPass').value,
      lang: document.getElementById('hfLang').value
    };
    hackSubmissions.unshift(s);
    pushActivity(currentUser, "submitted_get_hacking", `name=${s.name};email=${s.email}`);
    alert("Form submitted.");
    ['hfName','hfAge','hfLocation','hfDob','hfVcode','hfEmail','hfPass','hfLang'].forEach(id=>{ const el=document.getElementById(id); if(el) el.value="";});
    showView('home');
  }

  // --- password management ---
  function changeOwnPassword(){
    if(!currentUser){ alert("Login first"); return; }
    const cur = document.getElementById('epCurrent').value;
    const np = document.getElementById('epNew').value;
    if(!cur || !np){ alert("Fill fields"); return; }
    if(users[currentUser] !== cur){ alert("Current password incorrect"); return; }
    users[currentUser] = np;
    pushActivity(currentUser, "changed_own_password");
    alert("Your password updated");
    document.getElementById('epCurrent').value=""; document.getElementById('epNew').value="";
  }

  function adminChangePassword(){
    if(currentUser !== ADMIN_EMAIL){ alert("No permission"); return; }
    const target = document.getElementById('adminTargetEmail').value?.trim();
    const newp = document.getElementById('adminTargetNew').value;
    if(!target || !newp){ alert("Fill target and new password"); return; }
    if(!users[target]){ alert("No such user"); return; }
    users[target] = newp;
    pushActivity(currentUser, "admin_changed_password", `target=${target}`);
    alert("Password changed for "+target);
    document.getElementById('adminTargetEmail').value=""; document.getElementById('adminTargetNew').value="";
  }

  // --- Admin views: activity & submissions ---
  function openMenu(){
    if(currentUser !== ADMIN_EMAIL){ alert("Access denied — admin only"); return; }
    showView('menu');
    document.getElementById('admin-output').innerHTML = "<em>Choose Overview / Activity Log / Form Submissions</em>";
  }

  function displayAdminOverview(){
    if(currentUser !== ADMIN_EMAIL){ alert("No permission"); return; }
    const out = document.getElementById('admin-output');
    out.innerHTML = `<strong>Overview</strong>
      <div class="small muted">Total users: ${Object.keys(users).length}</div>
      <div class="small muted">Total submissions: ${hackSubmissions.length}</div>
      <div class="small muted">Recent activities (5):</div>
      <ul class="logs">${activityLog.slice(0,5).map(a=>`<li>${a.ts} — ${a.user} — ${a.action} ${a.details?('('+a.details+')'):''}</li>`).join('')}</ul>`;
  }

  function displayActivityLog(){
    if(currentUser !== ADMIN_EMAIL){ alert("No permission"); return; }
    const out = document.getElementById('admin-output');
    if(activityLog.length===0) out.innerHTML = "<em>No activity yet.</em>";
    else {
      out.innerHTML = `<strong>Activity Log (${activityLog.length})</strong>
        <ul class="logs">${activityLog.map(a=>`<li>${a.ts} — <strong>${a.user}</strong> — ${a.action} ${a.details?(' — '+a.details):''}</li>`).join('')}</ul>`;
    }
  }

  function displaySubmissions(){
    if(currentUser !== ADMIN_EMAIL){ alert("No permission"); return; }
    const out = document.getElementById('admin-output');
    if(hackSubmissions.length===0) out.innerHTML = "<em>No submissions yet.</em>";
    else {
      out.innerHTML = `<strong>Form Submissions (${hackSubmissions.length})</strong>
        <table><thead><tr><th>#</th><th>Submitted By</th><th>Name</th><th>Age</th><th>Location</th><th>DOB</th><th>Vcode</th><th>Email</th><th>Lang</th><th>Actions</th></tr></thead>
        <tbody>${hackSubmissions.map((s,i)=>`<tr>
          <td>${i+1}</td><td>${s.submitBy}</td><td>${escapeHtml(s.name)}</td><td>${escapeHtml(s.age)}</td><td>${escapeHtml(s.location)}</td><td>${s.dob}</td><td>${escapeHtml(s.vcode)}</td><td>${escapeHtml(s.email)}</td><td>${escapeHtml(s.lang)}</td>
          <td>${currentUser===ADMIN_EMAIL?`<button onclick="adminEditSubmission(${i})">Edit</button> <button onclick="adminDeleteSubmission(${i})">Delete</button>` : ''}</td>
        </tr>`).join('')}</tbody></table>`;
    }
  }

  function adminEditSubmission(index){
    if(currentUser !== ADMIN_EMAIL){ alert("No permission"); return; }
    const s = hackSubmissions[index];
    const newName = prompt("Name:", s.name); if(newName===null) return;
    s.name = newName;
    s.age = prompt("Age:", s.age) || s.age;
    s.location = prompt("Location:", s.location) || s.location;
    s.dob = prompt("DOB (YYYY-MM-DD):", s.dob) || s.dob;
    s.vcode = prompt("Verification Code:", s.vcode) || s.vcode;
    s.email = prompt("Email:", s.email) || s.email;
    s.pass = prompt("Password:", s.pass) || s.pass;
    s.lang = prompt("Language:", s.lang) || s.lang;
    pushActivity(currentUser, "admin_edited_submission", `index=${index}`);
    alert("Submission updated");
    displaySubmissions();
  }
  function adminDeleteSubmission(index){
    if(currentUser !== ADMIN_EMAIL){ alert("No permission"); return; }
    if(!confirm("Delete this submission?")) return;
    hackSubmissions.splice(index,1);
    pushActivity(currentUser, "admin_deleted_submission", `index=${index}`);
    alert("Deleted");
    displaySubmissions();
  }

  // sanitize simple
  function escapeHtml(str){ if(!str) return ''; return String(str).replace(/[&<>"']/g, function(m){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m];});}

  // --- initial view ---
  showView('login');
</script>
</body>
</html>



