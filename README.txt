
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PSS | Pickleball Smash Out Series</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg: #080b0a;
      --panel: #111714;
      --panel2: #171f1b;
      --green: #b8ff35;
      --green2: #8bd51b;
      --white: #f5f7f3;
      --muted: #89958c;
      --border: #29332d;
      --red: #ff5757;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--white);
      font-family: Inter, sans-serif;
    }

    button, input { font: inherit; }

    button { cursor: pointer; }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      padding: 16px 5%;
      border-bottom: 1px solid var(--border);
      background: #0c100e;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 13px;
    }

    .brand img {
      width: 55px;
      height: 55px;
      object-fit: contain;
    }

    .brand-name {
      font-family: "Barlow Condensed", sans-serif;
      font-size: 29px;
      font-weight: 900;
      letter-spacing: 1px;
    }

    .brand-name span { color: var(--green); }

    .tagline {
      font-size: 10px;
      color: var(--muted);
      letter-spacing: 1.3px;
      text-transform: uppercase;
      margin-top: 2px;
    }

    .live {
      color: var(--green);
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 1px;
    }

    .live::before {
      content: "";
      display: inline-block;
      width: 7px;
      height: 7px;
      background: var(--green);
      border-radius: 50%;
      margin-right: 7px;
      box-shadow: 0 0 10px var(--green);
    }

    .hero {
      padding: 58px 5% 45px;
      background:
        radial-gradient(ellipse at 85% 30%, rgba(184,255,53,.13), transparent 38%),
        linear-gradient(120deg, #101813, #080b0a 65%);
      border-bottom: 1px solid var(--border);
    }

    .eyebrow {
      color: var(--green);
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 3px;
      text-transform: uppercase;
    }

    h1 {
      font-family: "Barlow Condensed", sans-serif;
      font-size: clamp(48px, 8vw, 88px);
      line-height: .92;
      margin: 15px 0;
      font-weight: 900;
      text-transform: uppercase;
    }

    h1 span { color: var(--green); }

    .hero p {
      color: #aab5ad;
      font-size: 14px;
      max-width: 500px;
      line-height: 1.7;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-top: 35px;
      max-width: 800px;
    }

    .stat {
      padding: 17px;
      background: rgba(255,255,255,.035);
      border: 1px solid var(--border);
      border-radius: 10px;
    }

    .stat strong {
      display: block;
      font-family: "Barlow Condensed", sans-serif;
      font-size: 32px;
      color: var(--green);
    }

    .stat span {
      font-size: 10px;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .tabs {
      display: flex;
      gap: 7px;
      padding: 15px 5%;
      overflow-x: auto;
      border-bottom: 1px solid var(--border);
      background: #0c100e;
    }

    .tab {
      background: transparent;
      color: var(--muted);
      border: 1px solid transparent;
      padding: 11px 17px;
      border-radius: 7px;
      font-size: 12px;
      font-weight: 800;
      white-space: nowrap;
    }

    .tab.active {
      color: var(--green);
      background: rgba(184,255,53,.08);
      border-color: rgba(184,255,53,.25);
    }

    main {
      max-width: 1250px;
      margin: auto;
      padding: 35px 5% 70px;
    }

    .section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 15px;
      margin-bottom: 20px;
    }

    h2 {
      font-family: "Barlow Condensed", sans-serif;
      font-size: 34px;
      margin: 0;
      text-transform: uppercase;
    }

    h2 span { color: var(--green); }

    h3 {
      font-family: "Barlow Condensed", sans-serif;
      font-size: 24px;
      text-transform: uppercase;
      margin: 0 0 15px;
    }

    .muted { color: var(--muted); }

    .group-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
    }

    .panel {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 20px;
    }

    .group-title {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 15px;
    }

    .group-title h3 { margin: 0; }

    .group-title span {
      color: var(--green);
      font-size: 11px;
      font-weight: 800;
    }

    .match {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      align-items: center;
      gap: 10px;
      padding: 13px 0;
      border-top: 1px solid var(--border);
    }

    .team {
      font-size: 12px;
      font-weight: 700;
      line-height: 1.4;
    }

    .team.right { text-align: right; }

    .score {
      min-width: 65px;
      text-align: center;
      font-family: "Barlow Condensed", sans-serif;
      font-size: 22px;
      font-weight: 800;
    }

    .score.pending {
      color: var(--muted);
      font-size: 14px;
    }

    .match-info {
      grid-column: 1 / -1;
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: var(--muted);
      font-size: 10px;
      margin-top: 3px;
    }

    .small-btn {
      border: 1px solid var(--border);
      background: var(--panel2);
      color: var(--green);
      border-radius: 5px;
      padding: 6px 9px;
      font-size: 10px;
      font-weight: 800;
    }

    .table-wrap { overflow-x: auto; }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 500px;
    }

    th {
      color: var(--muted);
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 1px;
      text-align: left;
      padding: 12px 10px;
      border-bottom: 1px solid var(--border);
    }

    td {
      padding: 13px 10px;
      font-size: 12px;
      border-bottom: 1px solid var(--border);
    }

    td:first-child { font-weight: 800; }

    .rank {
      color: var(--green);
      font-family: "Barlow Condensed", sans-serif;
      font-size: 20px;
    }

    .qualified { color: var(--green); }

    .bracket {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .knockout-card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 18px;
    }

    .knockout-card .round {
      color: var(--green);
      font-size: 10px;
      letter-spacing: 1px;
      font-weight: 800;
      margin-bottom: 12px;
    }

    .knockout-team {
      display: flex;
      justify-content: space-between;
      padding: 12px 0;
      border-top: 1px solid var(--border);
      font-size: 12px;
      font-weight: 700;
    }

    .knockout-team strong {
      font-family: "Barlow Condensed", sans-serif;
      font-size: 20px;
    }

    .admin-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-bottom: 20px;
    }

    .btn {
      border: 0;
      background: var(--green);
      color: #10150c;
      padding: 11px 16px;
      border-radius: 6px;
      font-weight: 900;
      font-size: 11px;
      text-transform: uppercase;
    }

    .btn:hover { background: #d0ff79; }

    .btn.secondary {
      background: var(--panel2);
      color: var(--white);
      border: 1px solid var(--border);
    }

    .btn.danger {
      background: #351a1a;
      color: #ff8b8b;
      border: 1px solid #6c3030;
    }

    .notice {
      padding: 13px 15px;
      background: rgba(184,255,53,.06);
      border: 1px solid rgba(184,255,53,.2);
      border-radius: 8px;
      color: #c9d4c9;
      font-size: 12px;
      line-height: 1.6;
      margin-bottom: 20px;
    }

    .empty {
      padding: 25px;
      color: var(--muted);
      text-align: center;
      border: 1px dashed var(--border);
      border-radius: 9px;
      font-size: 12px;
    }

    .login-box {
      max-width: 420px;
      margin: 20px auto;
    }

    .login-box input, .team-input {
      width: 100%;
      padding: 12px;
      background: #090d0b;
      color: white;
      border: 1px solid var(--border);
      border-radius: 6px;
      margin: 7px 0 14px;
      outline: none;
    }

    .login-box input:focus, .team-input:focus {
      border-color: var(--green);
    }

    .team-edit-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }

    .team-edit-grid label {
      color: var(--muted);
      font-size: 10px;
      text-transform: uppercase;
    }

    .hidden { display: none !important; }

    footer {
      border-top: 1px solid var(--border);
      padding: 25px 5%;
      text-align: center;
      color: var(--muted);
      font-size: 10px;
      letter-spacing: 1px;
    }

    footer strong { color: var(--green); }

    @media (max-width: 700px) {
      .group-grid, .bracket { grid-template-columns: 1fr; }
      .stats { grid-template-columns: repeat(2, 1fr); }
      .topbar { padding: 12px 4%; }
      .brand img { width: 43px; height: 43px; }
      .brand-name { font-size: 24px; }
      .hero { padding: 42px 5% 32px; }
      main { padding-top: 25px; }
      .team-edit-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>

<body>

<header class="topbar">
  <div class="brand">
    <img src="pss-logo.png" alt="PSS Logo"
         onerror="this.style.display='none'">
    <div>
      <div class="brand-name">PSS <span>SMASH OUT</span></div>
      <div class="tagline">Pickleball Smash Out Series</div>
    </div>
  </div>
  <div class="live">LIVE SCOREBOARD</div>
</header>

<section class="hero">
  <div class="eyebrow">The competition starts here</div>
  <h1>ONE COURT.<br><span>ONE CHAMPION.</span></h1>
  <p>The smash starts here. Follow fixtures, live scores, group standings and the road to the championship.</p>

  <div class="stats">
    <div class="stat"><strong id="teamCount">8</strong><span>Teams</span></div>
    <div class="stat"><strong id="matchCount">16</strong><span>Total Matches</span></div>
    <div class="stat"><strong id="playedCount">0</strong><span>Matches Played</span></div>
    <div class="stat"><strong id="remainingCount">16</strong><span>Remaining</span></div>
  </div>
</section>

<nav class="tabs">
  <button class="tab active" data-tab="overview">Overview</button>
  <button class="tab" data-tab="fixtures">Fixtures</button>
  <button class="tab" data-tab="standings">Standings</button>
  <button class="tab" data-tab="finals">Finals</button>
  <button class="tab" data-tab="organizer">Organizer</button>
</nav>

<main>
  <section id="overview" class="page">
    <div class="section-head">
      <h2>Tournament <span>Overview</span></h2>
    </div>
    <div class="notice">
      8 teams · 2 groups · Round robin · Top 2 teams from each group qualify for semifinals.
      The semifinal winners advance to the Grand Final.
    </div>
    <div class="group-grid" id="overviewGroups"></div>
    <div class="section-head" style="margin-top:25px">
      <h2>Latest <span>Results</span></h2>
    </div>
    <div class="panel" id="latestResults"></div>
  </section>

  <section id="fixtures" class="page hidden">
    <div class="section-head">
      <h2>Match <span>Fixtures</span></h2>
    </div>
    <div class="group-grid" id="fixtureGroups"></div>
  </section>

  <section id="standings" class="page hidden">
    <div class="section-head">
      <h2>Group <span>Standings</span></h2>
    </div>
    <div class="group-grid">
      <div class="panel">
        <div class="group-title"><h3>Group A</h3><span>TOP 2 QUALIFY</span></div>
        <div class="table-wrap" id="standingsA"></div>
      </div>
      <div class="panel">
        <div class="group-title"><h3>Group B</h3><span>TOP 2 QUALIFY</span></div>
        <div class="table-wrap" id="standingsB"></div>
      </div>
    </div>
    <div class="notice">Win = +2 points · Loss = −2 points. Rankings are decided by wins, then point difference, then points scored.</div>
  </section>

  <section id="finals" class="page hidden">
    <div class="section-head">
      <h2>Road to the <span>Finals</span></h2>
    </div>
    <div class="notice" id="qualificationNotice">
      Complete all group matches to confirm the semifinal teams.
    </div>
    <div class="bracket" id="knockoutMatches"></div>
  </section>

  <section id="organizer" class="page hidden">
    <div class="section-head">
      <h2>Organizer <span>Panel</span></h2>
    </div>

    <div id="loginPanel" class="panel login-box">
      <h3>Organizer Login</h3>
      <p class="muted" style="font-size:12px">Sign in using your Firebase Authentication email and password.</p>
      <label class="muted">Email address</label>
      <input type="email" id="loginEmail" placeholder="Organizer email">
      <label class="muted">Password</label>
      <input type="password" id="loginPassword" placeholder="Password">
      <button class="btn" id="loginButton" onclick="login()">Login</button>
      <p id="loginMessage" class="muted" style="font-size:11px"></p>
    </div>

    <div id="organizerPanel" class="hidden">
      <div class="notice">
        You are logged in. Only your authorized organizer account can update tournament information.
      </div>

      <div class="admin-bar">
        <span id="organizerEmail" class="muted" style="font-size:12px"></span>
        <button class="btn secondary" onclick="logout()">Logout</button>
      </div>

      <div class="panel">
        <h3>Team Names</h3>
        <p class="muted" style="font-size:11px">Enter the 8 team names below. Changing names will reset existing match scores.</p>
        <div class="team-edit-grid" id="teamInputs"></div>
        <button class="btn" onclick="saveTeams()">Save Team Names</button>
      </div>

      <div class="panel">
        <h3>Match Management</h3>
        <p class="muted" style="font-size:11px">Use the Fixtures and Finals sections to enter or edit scores.</p>
        <button class="btn danger" onclick="resetTournament()">Reset All Scores</button>
      </div>
    </div>
  </section>
</main>

<footer>
  <strong>PSS — PICKLEBALL SMASH OUT SERIES</strong><br><br>
  ONE COURT. ONE CHAMPION. THE SMASH STARTS HERE.
</footer>

<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore-compat.js"></script>

<script>
/* -------------------------------------------------------
   1. YOUR EXISTING FIREBASE PROJECT CONFIGURATION
------------------------------------------------------- */

const firebaseConfig = {
  apiKey: "AIzaSyBY69YEsGGwNky-ZiSvFCY_FMI60a_Cqdk",
  authDomain: "pss-pickleball-smashout-series.firebaseapp.com",
  projectId: "pss-pickleball-smashout-series",
  storageBucket: "pss-pickleball-smashout-series.firebasestorage.app",
  messagingSenderId: "356365138348",
  appId: "1:356365138348:web:728b3021f45237a54b6209",
  measurementId: "G-QB8N3V3FW0"
};

firebase.initializeApp(firebaseConfig);

const auth = firebase.auth();
const db = firebase.firestore();

const ORGANIZER_UID = "beMJHnyDsxZABt54R6rkl5nKU3E3";
const TOURNAMENT_COLLECTION = "tournaments";
const TOURNAMENT_DOCUMENT = "main";

const tournamentRef = db
  .collection(TOURNAMENT_COLLECTION)
  .doc(TOURNAMENT_DOCUMENT);


/* -------------------------------------------------------
   2. DEFAULT TOURNAMENT DATA
------------------------------------------------------- */

const DEFAULT_TEAMS = [
  "Team 1", "Team 2", "Team 3", "Team 4",
  "Team 5", "Team 6", "Team 7", "Team 8"
];

function createRoundRobin(teams, group) {
  const matches = [];
  let matchNumber = 1;

  for (let i = 0; i < teams.length; i++) {
    for (let j = i + 1; j < teams.length; j++) {
      matches.push({
        id: group + matchNumber,
        group: group,
        team1: teams[i],
        team2: teams[j]
      });
      matchNumber++;
    }
  }

  return matches;
}

function createDefaultState() {
  const teams = [...DEFAULT_TEAMS];

  return {
    teams: teams,
    groupA: createRoundRobin(teams.slice(0, 4), "A"),
    groupB: createRoundRobin(teams.slice(4, 8), "B"),
    scores: {},
    updatedAt: null
  };
}

let state = createDefaultState();
let currentUser = null;
let isOrganizer = false;
let unsubscribeState = null;


/* -------------------------------------------------------
   3. FIREBASE LIVE DATA
------------------------------------------------------- */

function startLiveUpdates() {
  if (unsubscribeState) unsubscribeState();

  unsubscribeState = tournamentRef.onSnapshot(async (doc) => {
    if (doc.exists) {
      state = doc.data();
      renderEverything();
    } else if (isOrganizer) {
      try {
        await tournamentRef.set(createDefaultState());
      } catch (error) {
        console.error("Could not create tournament:", error);
      }
    } else {
      state = createDefaultState();
      renderEverything();
    }
  }, (error) => {
    console.error("Firestore listener error:", error);
    alert("Unable to load live tournament data. Check your Firebase rules and internet connection.");
  });
}

async function saveState() {
  if (!isOrganizer || !currentUser || currentUser.uid !== ORGANIZER_UID) {
    alert("Only the authorized organizer can make changes.");
    return;
  }

  try {
    state.updatedAt = firebase.firestore.FieldValue.serverTimestamp();
    await tournamentRef.set(state);
  } catch (error) {
    console.error("Save failed:", error);
    alert("Could not save changes: " + error.message);
  }
}


/* -------------------------------------------------------
   4. AUTHENTICATION
------------------------------------------------------- */

auth.onAuthStateChanged((user) => {
  currentUser = user;
  isOrganizer = !!user && user.uid === ORGANIZER_UID;

  document.getElementById("loginPanel").classList.toggle("hidden", isOrganizer);
  document.getElementById("organizerPanel").classList.toggle("hidden", !isOrganizer);

  if (isOrganizer) {
    document.getElementById("organizerEmail").textContent = user.email || "Organizer";
    buildTeamInputs();
  }

  startLiveUpdates();
});

async function login() {
  const email = document.getElementById("loginEmail").value.trim();
  const password = document.getElementById("loginPassword").value;
  const message = document.getElementById("loginMessage");

  if (!email || !password) {
    message.textContent = "Enter your email and password.";
    return;
  }

  message.textContent = "Signing in...";

  try {
    const result = await auth.signInWithEmailAndPassword(email, password);

    if (result.user.uid !== ORGANIZER_UID) {
      await auth.signOut();
      message.textContent = "This account is not authorized as the PSS organizer.";
      return;
    }

    message.textContent = "Login successful.";
  } catch (error) {
    message.textContent = error.message;
  }
}

async function logout() {
  await auth.signOut();
}


/* -------------------------------------------------------
   5. TAB NAVIGATION
------------------------------------------------------- */

document.querySelectorAll(".tab").forEach((button) => {
  button.addEventListener("click", () => {
    document.querySelectorAll(".tab").forEach((tab) => tab.classList.remove("active"));
    document.querySelectorAll(".page").forEach((page) => page.classList.add("hidden"));

    button.classList.add("active");
    document.getElementById(button.dataset.tab).classList.remove("hidden");
  });
});


/* -------------------------------------------------------
   6. GROUP STANDINGS
------------------------------------------------------- */

function isPlayed(matchId) {
  const score = state.scores[matchId];
  return !!score && Number.isFinite(Number(score.a)) && Number.isFinite(Number(score.b));
}

function getStandings(group) {
  const matches = group === "A" ? state.groupA : state.groupB;
  const teams = state.teams.slice(group === "A" ? 0 : 4, group === "A" ? 4 : 8);

  const table = teams.map((name) => ({
    name,
    played: 0,
    wins: 0,
    losses: 0,
    points: 0,
    scored: 0,
    conceded: 0,
    difference: 0
  }));

  matches.forEach((match) => {
    if (!isPlayed(match.id)) return;

    const score = state.scores[match.id];
    const a = Number(score.a);
    const b = Number(score.b);

    const teamA = table.find((team) => team.name === match.team1);
    const teamB = table.find((team) => team.name === match.team2);

    if (!teamA || !teamB) return;

    teamA.played++;
    teamB.played++;

    teamA.scored += a;
    teamA.conceded += b;
    teamB.scored += b;
    teamB.conceded += a;

    if (a > b) {
      teamA.wins++;
      teamA.points += 2;
      teamB.losses++;
      teamB.points -= 2;
    } else if (b > a) {
      teamB.wins++;
      teamB.points += 2;
      teamA.losses++;
      teamA.points -= 2;
    }
  });

  table.forEach((team) => {
    team.difference = team.scored - team.conceded;
  });

  table.sort((a, b) =>
    b.wins - a.wins ||
    b.difference - a.difference ||
    b.scored - a.scored
  );

  return table;
}

function allGroupMatchesPlayed() {
  return [...state.groupA, ...state.groupB].every((match) => isPlayed(match.id));
}


/* -------------------------------------------------------
   7. SCORE ENTRY
------------------------------------------------------- */

async function editScore(matchId, team1, team2) {
  if (!isOrganizer) {
    alert("Only the organizer can enter scores.");
    return;
  }

  const existing = state.scores[matchId] || {};

  const first = prompt(
    "Enter score for " + team1,
    existing.a !== undefined ? existing.a : ""
  );

  if (first === null) return;

  const second = prompt(
    "Enter score for " + team2,
    existing.b !== undefined ? existing.b : ""
  );

  if (second === null) return;

  const a = Number(first);
  const b = Number(second);

  if (
    first.trim() === "" ||
    second.trim() === "" ||
    !Number.isInteger(a) ||
    !Number.isInteger(b) ||
    a < 0 ||
    b < 0 ||
    a === b
  ) {
    alert("Enter valid whole-number scores. A match cannot end in a tie.");
    return;
  }

  state.scores[matchId] = { a, b };
  await saveState();
}


/* -------------------------------------------------------
   8. MATCH DISPLAY
------------------------------------------------------- */

function matchHTML(match) {
  const score = state.scores[match.id];
  const played = isPlayed(match.id);

  return `
    <div class="match">
      <div class="team">${escapeHTML(match.team1)}</div>
      <div class="score ${played ? "" : "pending"}">
        ${played ? `${score.a} - ${score.b}` : "VS"}
      </div>
      <div class="team right">${escapeHTML(match.team2)}</div>

      <div class="match-info">
        <span>Match ${escapeHTML(match.id)}</span>
        ${
          isOrganizer
          ? `<button class="small-btn" onclick="editScore('${match.id}', '${escapeJS(match.team1)}', '${escapeJS(match.team2)}')">${played ? "EDIT SCORE" : "ADD SCORE"}</button>`
          : `<span>${played ? "COMPLETED" : "UPCOMING"}</span>`
        }
      </div>
    </div>
  `;
}

function groupHTML(group, matches) {
  return `
    <div class="panel">
      <div class="group-title">
        <h3>Group ${group}</h3>
        <span>${matches.filter(m => isPlayed(m.id)).length}/${matches.length} PLAYED</span>
      </div>
      ${matches.map(matchHTML).join("")}
    </div>
  `;
}


/* -------------------------------------------------------
   9. FINALS AND QUALIFICATION
------------------------------------------------------- */

function getKnockoutMatches() {
  if (!allGroupMatchesPlayed()) return [];

  const a = getStandings("A");
  const b = getStandings("B");

  const semi1 = {
    id: "SF1",
    label: "SEMIFINAL 1",
    team1: a[0].name,
    team2: b[1].name
  };

  const semi2 = {
    id: "SF2",
    label: "SEMIFINAL 2",
    team1: b[0].name,
    team2: a[1].name
  };

  const winner = (id, team1, team2) => {
    if (!isPlayed(id)) return null;
    const score = state.scores[id];
    return Number(score.a) > Number(score.b) ? team1 : team2;
  };

  const loser = (id, team1, team2) => {
    if (!isPlayed(id)) return null;
    const score = state.scores[id];
    return Number(score.a) > Number(score.b) ? team2 : team1;
  };

  const winner1 = winner("SF1", semi1.team1, semi1.team2);
  const winner2 = winner("SF2", semi2.team1, semi2.team2);
  const loser1 = loser("SF1", semi1.team1, semi1.team2);
  const loser2 = loser("SF2", semi2.team1, semi2.team2);

  return [
    semi1,
    semi2,
    {
      id: "THIRD",
      label: "THIRD-PLACE MATCH",
      team1: loser1 || "Semifinal 1 Loser",
      team2: loser2 || "Semifinal 2 Loser",
      waiting: !loser1 || !loser2
    },
    {
      id: "FINAL",
      label: "GRAND FINAL",
      team1: winner1 || "Semifinal 1 Winner",
      team2: winner2 || "Semifinal 2 Winner",
      waiting: !winner1 || !winner2
    }
  ];
}

function knockoutHTML(match) {
  const played = isPlayed(match.id);
  const score = state.scores[match.id];

  const ready = !match.waiting &&
    !match.team1.startsWith("Semifinal") &&
    !match.team2.startsWith("Semifinal");

  return `
    <div class="knockout-card">
      <div class="round">${match.label}</div>
      <div class="knockout-team">
        <span>${escapeHTML(match.team1)}</span>
        <strong>${played ? score.a : "—"}</strong>
      </div>
      <div class="knockout-team">
        <span>${escapeHTML(match.team2)}</span>
        <strong>${played ? score.b : "—"}</strong>
      </div>
      ${
        isOrganizer && ready
        ? `<button class="small-btn" onclick="editScore('${match.id}', '${escapeJS(match.team1)}', '${escapeJS(match.team2)}')">${played ? "EDIT SCORE" : "ADD SCORE"}</button>`
        : `<div class="muted" style="font-size:10px;margin-top:10px">${played ? "COMPLETED" : (ready ? "UPCOMING" : "WAITING FOR PREVIOUS MATCHES")}</div>`
      }
    </div>
  `;
}


/* -------------------------------------------------------
   10. STANDINGS DISPLAY
------------------------------------------------------- */

function standingsHTML(group) {
  const rows = getStandings(group);

  return `
    <table>
      <thead>
        <tr>
          <th>#</th><th>Team</th><th>MP</th><th>W</th><th>L</th><th>Pts</th><th>PD</th>
        </tr>
      </thead>
      <tbody>
        ${rows.map((team, index) => `
          <tr>
            <td class="rank">${index + 1}</td>
            <td class="${index < 2 ? "qualified" : ""}">${escapeHTML(team.name)} ${index < 2 ? "✓" : ""}</td>
            <td>${team.played}</td>
            <td>${team.wins}</td>
            <td>${team.losses}</td>
            <td>${team.points}</td>
            <td>${team.difference > 0 ? "+" : ""}${team.difference}</td>
          </tr>
        `).join("")}
      </tbody>
    </table>
  `;
}


/* -------------------------------------------------------
   11. RENDER ALL SECTIONS
------------------------------------------------------- */

function renderEverything() {
  if (!state || !Array.isArray(state.teams) || state.teams.length !== 8) {
    state = createDefaultState();
  }

  if (!state.scores) state.scores = {};

  const allMatches = [...state.groupA, ...state.groupB];
  const knockout = getKnockoutMatches();
  const playedGroup = allMatches.filter(m => isPlayed(m.id)).length;
  const playedKnockout = knockout.filter(m => isPlayed(m.id)).length;
  const totalPlayed = playedGroup + playedKnockout;

  document.getElementById("teamCount").textContent = state.teams.length;
  document.getElementById("matchCount").textContent = 16;
  document.getElementById("playedCount").textContent = totalPlayed;
  document.getElementById("remainingCount").textContent = 16 - totalPlayed;

  document.getElementById("overviewGroups").innerHTML =
    groupHTML("A", state.groupA) + groupHTML("B", state.groupB);

  document.getElementById("fixtureGroups").innerHTML =
    groupHTML("A", state.groupA) + groupHTML("B", state.groupB);

  document.getElementById("standingsA").innerHTML = standingsHTML("A");
  document.getElementById("standingsB").innerHTML = standingsHTML("B");

  document.getElementById("qualificationNotice").textContent =
    allGroupMatchesPlayed()
      ? "Group stage completed. The top two teams from each group have qualified for the semifinals."
      : "Complete all 12 group matches to confirm the semifinal teams.";

  document.getElementById("knockoutMatches").innerHTML =
    knockout.length
      ? knockout.map(knockoutHTML).join("")
      : `<div class="empty">Semifinals will appear here after all group matches are completed.</div>`;

  const completed = allMatches
    .filter(m => isPlayed(m.id))
    .slice()
    .reverse()
    .slice(0, 5);

  document.getElementById("latestResults").innerHTML =
    completed.length
      ? completed.map(matchHTML).join("")
      : `<div class="empty">No results yet. Match results will appear here after scores are entered.</div>`;

  if (isOrganizer) buildTeamInputs();
}


/* -------------------------------------------------------
   12. ORGANIZER TEAM EDITING
------------------------------------------------------- */

function buildTeamInputs() {
  const container = document.getElementById("teamInputs");
  if (!container) return;

  container.innerHTML = state.teams.map((team, index) => `
    <label>
      ${index < 4 ? "Group A" : "Group B"} — Team ${index + 1}
      <input class="team-input" id="team${index}" value="${escapeHTML(team)}">
    </label>
  `).join("");
}

async function saveTeams() {
  if (!isOrganizer) return;

  const newTeams = state.teams.map((team, index) => {
    return document.getElementById("team" + index).value.trim();
  });

  if (newTeams.some(name => !name)) {
    alert("Please enter all 8 team names.");
    return;
  }

  if (new Set(newTeams.map(n => n.toLowerCase())).size !== 8) {
    alert("Each team must have a different name.");
    return;
  }

  const hasScores = Object.keys(state.scores || {}).length > 0;

  if (hasScores && !confirm("Changing team names will reset all match scores. Continue?")) {
    return;
  }

  state.teams = newTeams;
  state.groupA = createRoundRobin(newTeams.slice(0, 4), "A");
  state.groupB = createRoundRobin(newTeams.slice(4, 8), "B");
  state.scores = {};

  await saveState();
  alert("Team names saved successfully.");
}


/* -------------------------------------------------------
   13. RESET TOURNAMENT
------------------------------------------------------- */

async function resetTournament() {
  if (!isOrganizer) return;

  const confirmed = confirm(
    "Are you sure you want to reset every match score? Team names will be kept."
  );

  if (!confirmed) return;

  state.scores = {};
  await saveState();

  alert("Tournament scores have been reset.");
}


/* -------------------------------------------------------
   14. BASIC HTML SAFETY HELPERS
------------------------------------------------------- */

function escapeHTML(value) {
  return String(value).replace(/[&<>"']/g, (character) => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#039;"
  })[character]);
}

function escapeJS(value) {
  return String(value)
    .replace(/\\/g, "\\\\")
    .replace(/'/g, "\\'")
    .replace(/"/g, '\\"')
    .replace(/\n/g, " ");
}


/* -------------------------------------------------------
   15. START
------------------------------------------------------- */

renderEverything();
</script>

</body>
</html>
