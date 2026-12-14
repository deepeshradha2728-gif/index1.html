html_v4 = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<meta name="theme-color" content="#0f3d5e" />
<title>Health Block Bharmour — Leave & CPL Portal</title>
<style>
  :root {
    --navy: #0f3d5e;
    --navy-dark: #09273d;
    --navy-light: #e8f1f8;
    --teal: #0d7377;
    --teal-light: #e3f4f4;
    --bg: #f4f7fa;
    --card: #ffffff;
    --text: #16222e;
    --muted: #5b6c7d;
    --border: #dce4ec;
    --ok: #157347;
    --ok-bg: #e6f4ec;
    --warn: #995c00;
    --warn-bg: #fff4e0;
    --bad: #b42318;
    --bad-bg: #fdeceb;
    --radius: 12px;
    --shadow: 0 2px 10px rgba(15, 61, 94, 0.06);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.45;
    padding-bottom: 84px;
  }

  header.app-header {
    background: linear-gradient(135deg, var(--navy-dark), var(--navy));
    color: #fff;
    padding: 14px 18px;
    position: sticky;
    top: 0;
    z-index: 40;
    box-shadow: 0 2px 12px rgba(9, 39, 61, 0.18);
  }

  .header-inner {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    flex-wrap: wrap;
  }

  .brand-block h1 {
    font-size: 1.05rem;
    font-weight: 700;
    letter-spacing: 0.2px;
  }

  .brand-block p {
    font-size: 0.78rem;
    color: #cde2f2;
    margin-top: 2px;
  }

  .header-actions {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  .badge-role {
    background: rgba(255, 255, 255, 0.14);
    border: 1px solid rgba(255, 255, 255, 0.25);
    padding: 5px 10px;
    border-radius: 999px;
    font-size: 0.76rem;
    font-weight: 600;
  }

  .sync-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 5px 10px;
    border-radius: 999px;
    font-size: 0.74rem;
    font-weight: 700;
    border: 1px solid rgba(255, 255, 255, 0.25);
  }
  .sync-live { background: #14532d; color: #dcfce7; }
  .sync-local { background: rgba(255, 244, 224, 0.18); color: #fde68a; }
  .sync-err { background: #7f1d1d; color: #fee2e2; }

  button {
    font-family: inherit;
    cursor: pointer;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    font-size: 0.85rem;
    transition: transform 0.06s ease, opacity 0.15s ease, background 0.15s ease;
  }

  button:active { transform: scale(0.98); }

  .btn-primary {
    background: var(--teal);
    color: #fff;
    padding: 9px 14px;
  }
  .btn-primary:hover { background: #095c5f; }

  .btn-navy {
    background: var(--navy);
    color: #fff;
    padding: 9px 14px;
  }
  .btn-navy:hover { background: var(--navy-dark); }

  .btn-outline {
    background: #fff;
    color: var(--navy);
    border: 1px solid var(--border);
    padding: 8px 12px;
  }
  .btn-outline:hover { background: var(--navy-light); }

  .btn-ghost-light {
    background: rgba(255, 255, 255, 0.12);
    color: #fff;
    border: 1px solid rgba(255, 255, 255, 0.25);
    padding: 7px 11px;
    font-size: 0.78rem;
  }
  .btn-ghost-light:hover { background: rgba(255, 255, 255, 0.22); }

  .btn-sm {
    padding: 6px 10px;
    font-size: 0.78rem;
    border-radius: 6px;
  }

  .btn-approve { background: var(--ok); color: #fff; }
  .btn-reject { background: var(--bad); color: #fff; }
  .btn-danger-soft {
    background: var(--bad-bg);
    color: var(--bad);
    border: 1px solid #f6c7c3;
  }

  .container {
    max-width: 1200px;
    margin: 18px auto;
    padding: 0 14px;
  }

  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 16px;
    box-shadow: var(--shadow);
    margin-bottom: 14px;
  }

  .card-title {
    font-size: 1rem;
    font-weight: 700;
    color: var(--navy);
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    flex-wrap: wrap;
  }

  .muted { color: var(--muted); font-size: 0.85rem; }

  .auth-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
    gap: 16px;
    margin-top: 8px;
  }

  .form-group { margin-bottom: 11px; }
  .form-group label {
    display: block;
    font-size: 0.8rem;
    font-weight: 600;
    color: var(--text);
    margin-bottom: 4px;
  }

  input, select, textarea {
    width: 100%;
    padding: 9px 11px;
    border: 1px solid var(--border);
    border-radius: 8px;
    font-family: inherit;
    font-size: 0.9rem;
    background: #fff;
    color: var(--text);
  }

  input:focus, select:focus, textarea:focus {
    outline: 2px solid rgba(13, 115, 119, 0.25);
    border-color: var(--teal);
  }

  .desktop-tabs {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 14px;
  }

  .tab-btn {
    background: #fff;
    color: var(--navy);
    border: 1px solid var(--border);
    padding: 8px 14px;
    border-radius: 9px;
    font-size: 0.84rem;
  }

  .tab-btn.active {
    background: var(--navy);
    color: #fff;
    border-color: var(--navy);
  }

  nav.mobile-bottom-nav {
    display: none;
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: #fff;
    border-top: 1px solid var(--border);
    box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.06);
    z-index: 45;
    justify-content: space-around;
    padding: 6px 4px;
  }

  .mob-nav-btn {
    background: transparent;
    color: var(--muted);
    display: flex;
    flex-direction: column;
    align-items: center;
    font-size: 0.7rem;
    padding: 4px 6px;
    border-radius: 8px;
    flex: 1;
  }

  .mob-nav-btn.active {
    color: var(--navy);
    background: var(--navy-light);
    font-weight: 700;
  }

  .balance-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(175px, 1fr));
    gap: 12px;
  }

  .balance-box {
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 12px;
    background: #fafcfe;
  }

  .balance-box .code {
    font-size: 0.75rem;
    font-weight: 700;
    color: var(--teal);
    text-transform: uppercase;
  }

  .balance-box .name {
    font-size: 0.88rem;
    font-weight: 600;
    margin-top: 2px;
  }

  .balance-box .avail {
    font-size: 1.5rem;
    font-weight: 800;
    color: var(--navy);
    margin: 6px 0 2px;
  }

  .balance-box .meta {
    font-size: 0.75rem;
    color: var(--muted);
  }

  .pill {
    display: inline-block;
    padding: 3px 9px;
    border-radius: 999px;
    font-size: 0.73rem;
    font-weight: 700;
  }
  .pill-pending { background: var(--warn-bg); color: var(--warn); }
  .pill-approved { background: var(--ok-bg); color: var(--ok); }
  .pill-rejected { background: var(--bad-bg); color: var(--bad); }

  .req-item {
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 12px;
    margin-bottom: 10px;
    background: #fff;
  }

  .req-item.rejected-highlight {
    border-color: #f3b5b0;
    background: #fffafa;
  }

  .req-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 6px;
  }

  .req-actions {
    display: flex;
    gap: 8px;
    margin-top: 10px;
    flex-wrap: wrap;
    align-items: center;
  }

  .table-wrap {
    width: 100%;
    overflow-x: auto;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.84rem;
  }

  th, td {
    text-align: left;
    padding: 9px 10px;
    border-bottom: 1px solid var(--border);
    white-space: nowrap;
  }

  th {
    background: var(--navy-light);
    color: var(--navy);
    font-weight: 700;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 14px;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 12px;
  }

  .calc-summary-box {
    background: var(--teal-light);
    border: 1px solid #b5dfdf;
    border-radius: 10px;
    padding: 11px 14px;
    margin-bottom: 12px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }

  .calc-summary-box.invalid {
    background: var(--warn-bg);
    border-color: #f3d299;
  }

  .toast {
    position: fixed;
    bottom: 84px;
    right: 16px;
    background: var(--navy-dark);
    color: #fff;
    padding: 10px 15px;
    border-radius: 9px;
    font-size: 0.84rem;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.2);
    z-index: 90;
    display: none;
    max-width: 360px;
  }

  .chip-list {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 8px;
  }

  .chip {
    background: var(--teal-light);
    color: var(--teal);
    border: 1px solid #b8e2e2;
    padding: 5px 10px;
    border-radius: 999px;
    font-size: 0.8rem;
    font-weight: 600;
    display: inline-flex;
    align-items: center;
    gap: 6px;
  }

  .chip button {
    background: transparent;
    color: var(--bad);
    padding: 0 2px;
    font-size: 0.9rem;
    line-height: 1;
  }

  .info-banner {
    background: var(--navy-light);
    border-left: 4px solid var(--navy);
    padding: 10px 12px;
    border-radius: 8px;
    font-size: 0.82rem;
    color: var(--navy-dark);
    margin-bottom: 12px;
  }

  .inline-edit-panel {
    background: #f8fbfe;
    border: 1px solid #c9d9e8;
    border-radius: 10px;
    padding: 14px;
    margin-bottom: 14px;
  }

  .split-box {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px;
    background: #fafcfe;
    margin-bottom: 8px;
  }

  .split-row {
    display: grid;
    grid-template-columns: 1.3fr 0.7fr 1fr 1fr auto;
    gap: 8px;
    align-items: end;
    margin-bottom: 8px;
  }

  .admin-decision-box {
    background: #f7fafc;
    border: 1px solid #d7e2ec;
    border-radius: 8px;
    padding: 10px;
    margin-top: 8px;
  }

  @media (max-width: 768px) {
    .desktop-tabs { display: none; }
    nav.mobile-bottom-nav { display: flex; }
    .split-row { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<header class="app-header">
  <div class="header-inner">
    <div class="brand-block">
      <h1 id="headerTitle">Health Block Bharmour — Leave &amp; CPL Portal</h1>
      <p id="headerSub">Department of Health &amp; Family Welfare, Himachal Pradesh • District Chamba</p>
    </div>
    <div class="header-actions" id="headerSessionArea"></div>
  </div>
</header>

<main class="container" id="appRoot"></main>

<nav class="mobile-bottom-nav" id="mobileNav"></nav>
<div class="toast" id="toastBox"></div>

<!-- Firebase Modular SDK (v11.6.1) for Real-Time Multi-Device Sync & Cloud Backup -->
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
  import {
    getFirestore,
    doc,
    getDoc,
    setDoc,
    onSnapshot
  } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

  const STORAGE_KEY = "bharmour_leave_cpl_portal_v4";
  const CLOUD_CFG_KEY = "bharmour_cloud_firebase_cfg_v1";

  const DEFAULT_FACILITIES = [
    "CH Bharmour",
    "CHC Holi",
    "PHC Garola",
    "PHC Mandha",
    "PHC Jagat"
  ];

  const DEFAULT_LEAVE_TYPES = [
    { id: "CL", code: "CL", name: "Casual Leave", quota: 12 },
    { id: "EL", code: "EL", name: "Earned Leave", quota: 30 },
    { id: "ML", code: "ML", name: "Medical / Commuted Leave", quota: 20 },
    { id: "RH", code: "RH", name: "Restricted Holiday", quota: 2 },
    { id: "CPL", code: "CPL", name: "Compensatory Leave (8h = 1d)", quota: 0, isCpl: true }
  ];

  const DEFAULT_STATE = {
    office: {
      controllingOfficer: "Block Medical Officer",
      institutionName: "Health Block Bharmour",
      adminPin: "2026"
    },
    facilities: [...DEFAULT_FACILITIES],
    leaveTypes: [...DEFAULT_LEAVE_TYPES],
    employees: [
      {
        id: "emp-1",
        loginId: "BMR-101",
        password: "pass101",
        name: "Sunita Sharma",
        designation: "Staff Nurse",
        facility: "CH Bharmour",
        balances: { CL: 12, EL: 30, ML: 20, RH: 2, CPL: 2 }
      },
      {
        id: "emp-2",
        loginId: "BMR-102",
        password: "pass102",
        name: "Rakesh Kumar",
        designation: "Pharmacist",
        facility: "CHC Holi",
        balances: { CL: 10, EL: 28, ML: 20, RH: 2, CPL: 1 }
      },
      {
        id: "emp-3",
        loginId: "BMR-103",
        password: "pass103",
        name: "Pooja Thakur",
        designation: "Health Worker (Female)",
        facility: "PHC Garola",
        balances: { CL: 12, EL: 30, ML: 20, RH: 1, CPL: 2 }
      }
    ],
    requests: [
      {
        id: "req-1",
        empId: "emp-1",
        kind: "LEAVE",
        leaveCode: "CL (2d) + CPL (1d)",
        leaveItems: [
          { code: "CL", days: 2, fromDate: "2026-12-16", toDate: "2026-12-17" },
          { code: "CPL", days: 1, fromDate: "2026-12-18", toDate: "2026-12-18" }
        ],
        approvedItems: [],
        fromDate: "2026-12-16",
        toDate: "2026-12-18",
        startTime: "",
        endTime: "",
        days: 3,
        hoursWorked: 0,
        reason: "Combining 2 days CL with 1 day CPL for family travel",
        status: "PENDING",
        adminRemark: ""
      },
      {
        id: "req-2",
        empId: "emp-1",
        kind: "CPL",
        leaveCode: "CPL",
        leaveItems: [],
        approvedItems: [],
        fromDate: "2026-12-06",
        toDate: "2026-12-07",
        startTime: "20:00",
        endTime: "05:00",
        days: 1,
        hoursWorked: 9,
        reason: "Emergency night duty coverage at CH Bharmour",
        status: "PENDING",
        adminRemark: ""
      }
    ],
    adminAdjustments: [],
    updatedAt: "",
    session: null,
    activeTab: "home",
    editingReqId: null,
    editingEmpBalanceId: null,
    draftLeaveItems: []
  };

  function normalizeSharedData(rawObj) {
    const base = structuredClone(DEFAULT_STATE);
    const src = rawObj || {};
    return {
      office: { ...base.office, ...(src.office || {}) },
      facilities: Array.isArray(src.facilities) && src.facilities.length ? src.facilities : [...DEFAULT_FACILITIES],
      leaveTypes: Array.isArray(src.leaveTypes) && src.leaveTypes.length ? src.leaveTypes : [...DEFAULT_LEAVE_TYPES],
      employees: Array.isArray(src.employees) ? src.employees : [...DEFAULT_STATE.employees],
      requests: Array.isArray(src.requests) ? src.requests : [...DEFAULT_STATE.requests],
      adminAdjustments: Array.isArray(src.adminAdjustments) ? src.adminAdjustments : [],
      updatedAt: src.updatedAt || ""
    };
  }

  function loadLocalState() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      const parsed = raw ? JSON.parse(raw) : {};
      const shared = normalizeSharedData(parsed);
      return {
        ...structuredClone(DEFAULT_STATE),
        ...shared,
        session: parsed.session || null,
        activeTab: parsed.activeTab || "home",
        editingReqId: parsed.editingReqId || null,
        editingEmpBalanceId: parsed.editingEmpBalanceId || null,
        draftLeaveItems: Array.isArray(parsed.draftLeaveItems) ? parsed.draftLeaveItems : []
      };
    } catch (e) {
      return structuredClone(DEFAULT_STATE);
    }
  }

  let state = loadLocalState();

  function getSavedCloudConfig() {
    try {
      const raw = localStorage.getItem(CLOUD_CFG_KEY);
      if (!raw) return null;
      const cfg = JSON.parse(raw);
      if (cfg && cfg.apiKey && cfg.projectId) return cfg;
      return null;
    } catch (e) {
      return null;
    }
  }

  let cloudDb = null;
  let cloudDocRef = null;
  let cloudUnsub = null;
  let syncStatus = { mode: "LOCAL", label: "Local Offline Mode", lastSync: "" };
  let isApplyingRemoteSnapshot = false;

  function setSyncBadge(mode, label, lastSync) {
    syncStatus = {
      mode,
      label,
      lastSync: lastSync || syncStatus.lastSync || ""
    };
    renderHeader();
  }

  function writeLocalOnly() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch (e) {
      showToast("Storage warning: local browser storage limit reached.");
    }
  }

  async function pushSharedToCloud(showConfirmationToast = false) {
    state.updatedAt = new Date().toISOString();
    writeLocalOnly();

    if (!cloudDocRef || isApplyingRemoteSnapshot) return;

    const payload = {
      office: state.office,
      facilities: state.facilities,
      leaveTypes: state.leaveTypes,
      employees: state.employees,
      requests: state.requests,
      adminAdjustments: state.adminAdjustments,
      updatedAt: state.updatedAt
    };

    try {
      await setDoc(cloudDocRef, payload, { merge: false });
      const timeStr = new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" });
      setSyncBadge("LIVE", "Real-Time Cloud Synced", timeStr);
      if (showConfirmationToast) showToast("Cloud backup & sync completed.");
    } catch (err) {
      console.error("Firestore write error:", err);
      setSyncBadge("ERR", "Cloud Sync Error (Check Rules)");
      showToast("Could not write to Cloud Firestore. Check Firestore rules/network.");
    }
  }

  function saveState(syncCloud = true, showToastNow = false) {
    writeLocalOnly();
    if (syncCloud && cloudDocRef && !isApplyingRemoteSnapshot) {
      pushSharedToCloud(showToastNow);
    }
  }

  function connectCloudSync(cfg) {
    if (cloudUnsub) {
      cloudUnsub();
      cloudUnsub = null;
    }
    if (!cfg || !cfg.apiKey || !cfg.projectId) {
      cloudDb = null;
      cloudDocRef = null;
      setSyncBadge("LOCAL", "Local Offline Mode");
      return;
    }

    try {
      const appName = "bharmour-portal-" + cfg.projectId;
      const app = initializeApp(cfg, appName);
      cloudDb = getFirestore(app);
      const docPathId = (cfg.docId && cfg.docId.trim()) ? cfg.docId.trim() : "health-block-bharmour-main";
      cloudDocRef = doc(cloudDb, "bharmour_leave_portals", docPathId);

      setSyncBadge("LIVE", "Connecting Cloud...");

      cloudUnsub = onSnapshot(
        cloudDocRef,
        async (snap) => {
          if (!snap.exists()) {
            isApplyingRemoteSnapshot = false;
            await pushSharedToCloud(false);
            return;
          }
          const remoteData = snap.data();
          if (remoteData && remoteData.updatedAt && remoteData.updatedAt === state.updatedAt) {
            const t = new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" });
            setSyncBadge("LIVE", "Real-Time Cloud Synced", t);
            return;
          }

          isApplyingRemoteSnapshot = true;
          const norm = normalizeSharedData(remoteData);
          state.office = norm.office;
          state.facilities = norm.facilities;
          state.leaveTypes = norm.leaveTypes;
          state.employees = norm.employees;
          state.requests = norm.requests;
          state.adminAdjustments = norm.adminAdjustments;
          state.updatedAt = norm.updatedAt;
          writeLocalOnly();
          isApplyingRemoteSnapshot = false;

          const t = new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" });
          setSyncBadge("LIVE", "Real-Time Cloud Synced", t);
          render();
        },
        (err) => {
          console.error("Firestore snapshot error:", err);
          setSyncBadge("ERR", "Cloud Listener Error");
        }
      );
    } catch (err) {
      console.error("Firebase init error:", err);
      setSyncBadge("ERR", "Invalid Firebase Config");
      showToast("Invalid Firebase configuration.");
    }
  }

  function showToast(msg) {
    const el = document.getElementById("toastBox");
    el.textContent = msg;
    el.style.display = "block";
    clearTimeout(showToast._t);
    showToast._t = setTimeout(() => { el.style.display = "none"; }, 3400);
  }

  function ensureEmployeeBalances(emp) {
    if (!emp.balances) emp.balances = {};
    state.leaveTypes.forEach((lt) => {
      if (typeof emp.balances[lt.code] !== "number") {
        emp.balances[lt.code] = lt.quota || 0;
      }
    });
  }

  function calcDaysInclusive(fromStr, toStr) {
    if (!fromStr || !toStr) return 0;
    const d1 = new Date(fromStr + "T00:00:00");
    const d2 = new Date(toStr + "T00:00:00");
    if (isNaN(d1) || isNaN(d2) || d2 < d1) return 0;
    return Math.floor((d2 - d1) / 86400000) + 1;
  }

  function calcCplFromDateTime(startDate, startTime, endDate, endTime) {
    if (!startDate || !startTime || !endDate || !endTime) {
      return { valid: false, hours: 0, days: 0, message: "Select duty start date/time and end date/time." };
    }
    const startDt = new Date(`${startDate}T${startTime}`);
    const endDt = new Date(`${endDate}T${endTime}`);
    if (isNaN(startDt.getTime()) || isNaN(endDt.getTime())) {
      return { valid: false, hours: 0, days: 0, message: "Invalid date or time entered." };
    }
    const diffMs = endDt.getTime() - startDt.getTime();
    if (diffMs <= 0) {
      return { valid: false, hours: 0, days: 0, message: "Duty end date & time must be after start date & time." };
    }
    const exactHours = diffMs / 3600000;
    const roundedHours = Math.round(exactHours * 100) / 100;
    const eligibleDays = Math.floor(exactHours / 8);

    if (eligibleDays < 1) {
      return {
        valid: false,
        hours: roundedHours,
        days: 0,
        message: `Total duty duration is ${roundedHours} hr(s) — minimum 8 hours required to claim 1 day CPL.`
      };
    }

    return {
      valid: true,
      hours: roundedHours,
      days: eligibleDays,
      message: `Total Duty: ${roundedHours} hr(s) → Auto-calculated CPL Claim: ${eligibleDays} full day(s)`
    };
  }

  function getLeaveItemsFromRequest(r) {
    if (Array.isArray(r.leaveItems) && r.leaveItems.length > 0) {
      return r.leaveItems;
    }
    if (r.kind === "LEAVE") {
      return [{ code: r.leaveCode, days: r.days || 0, fromDate: r.fromDate || "", toDate: r.toDate || "" }];
    }
    return [];
  }

  function formatLeaveBreakdown(items) {
    if (!items || !items.length) return "-";
    return items
      .map((it) => {
        const datePart = it.fromDate
          ? ` (${escapeHtml(it.fromDate)}${it.toDate && it.toDate !== it.fromDate ? " to " + escapeHtml(it.toDate) : ""})`
          : "";
        return `${escapeHtml(it.code)}: ${it.days}d${datePart}`;
      })
      .join(" | ");
  }

  function formatDutyWindow(r) {
    if (r.kind !== "CPL") {
      const items = getLeaveItemsFromRequest(r);
      if (items.length > 1) {
        return formatLeaveBreakdown(items);
      }
      return `${escapeHtml(r.fromDate)}${r.toDate && r.toDate !== r.fromDate ? " to " + escapeHtml(r.toDate) : ""}`;
    }
    const startPart = `${escapeHtml(r.fromDate)}${r.startTime ? " " + escapeHtml(r.startTime) : ""}`;
    const endDatePart = r.toDate && r.toDate !== r.fromDate ? escapeHtml(r.toDate) + " " : "";
    const endPart = `${endDatePart}${r.endTime ? escapeHtml(r.endTime) : ""}`;
    return endPart ? `${startPart} → ${endPart}` : startPart;
  }

  function getCurrentEmployee() {
    if (!state.session || state.session.role !== "EMPLOYEE") return null;
    const emp = state.employees.find((e) => e.id === state.session.empId);
    if (emp) ensureEmployeeBalances(emp);
    return emp || null;
  }

  function getFacilityFilter() {
    const sel = document.getElementById("adminFacilityFilter");
    return sel ? sel.value : "ALL";
  }

  function renderHeader() {
    document.getElementById("headerTitle").textContent =
      `${state.office.institutionName} — Leave & CPL Portal`;
    document.getElementById("headerSub").textContent =
      `${state.office.controllingOfficer} • Department of Health & Family Welfare, H.P.`;

    const syncClass =
      syncStatus.mode === "LIVE"
        ? "sync-pill sync-live"
        : syncStatus.mode === "ERR"
        ? "sync-pill sync-err"
        : "sync-pill sync-local";

    const syncHtml = `<span class="${syncClass}" title="Cloud sync status">${escapeHtml(syncStatus.label)}${syncStatus.lastSync ? ` • ${escapeHtml(syncStatus.lastSync)}` : ""}</span>`;

    const area = document.getElementById("headerSessionArea");
    if (!state.session) {
      area.innerHTML = `${syncHtml}<span class="badge-role">Not Signed In</span>`;
      return;
    }

    if (state.session.role === "ADMIN") {
      area.innerHTML = `
        ${syncHtml}
        <span class="badge-role">Admin: ${escapeHtml(state.office.controllingOfficer)}</span>
        <button class="btn-ghost-light" id="btnLogout">Sign Out</button>
      `;
    } else {
      const emp = getCurrentEmployee();
      area.innerHTML = `
        ${syncHtml}
        <span class="badge-role">${escapeHtml(emp ? emp.name : "Employee")} (${escapeHtml(emp ? emp.facility : "")})</span>
        <button class="btn-ghost-light" id="btnLogout">Sign Out</button>
      `;
    }

    const logoutBtn = document.getElementById("btnLogout");
    if (logoutBtn) {
      logoutBtn.onclick = () => {
        state.session = null;
        state.activeTab = "home";
        state.editingReqId = null;
        state.editingEmpBalanceId = null;
        saveState(false);
        render();
        showToast("Signed out.");
      };
    }
  }

  function renderAuthScreen(root, mobNav) {
    mobNav.innerHTML = "";
    root.innerHTML = `
      <div class="info-banner">
        <strong>Health Block Bharmour Portal:</strong> Employees sign in with their <strong>Login ID</strong> and <strong>Password</strong> on any mobile or browser and only view their own balances and reports. When Cloud Sync is connected in <strong>Cloud Sync &amp; Backup</strong> (under Admin), all employees' mobiles and Admin stay synchronized in real time with automatic cloud backup.
      </div>
      <div class="auth-grid">
        <div class="card">
          <div class="card-title">Employee Login</div>
          <p class="muted" style="margin-bottom:12px;">Use the Login ID &amp; Password issued by the Block Medical Officer / Admin.</p>
          <form id="empLoginForm">
            <div class="form-group">
              <label>Employee Login ID</label>
              <input type="text" id="empLoginId" placeholder="e.g. BMR-101" required />
            </div>
            <div class="form-group">
              <label>Password</label>
              <input type="password" id="empPassword" placeholder="Enter your password" required />
            </div>
            <button type="submit" class="btn-primary" style="width:100%;">Sign In as Employee</button>
          </form>
        </div>

        <div class="card">
          <div class="card-title">Admin / Controlling Officer Login</div>
          <p class="muted" style="margin-bottom:12px;">Manage staff credentials, edit/grant leave balances, configure HSCs &amp; leave types, allow specific leaves, and view block reports.</p>
          <form id="adminLoginForm">
            <div class="form-group">
              <label>Admin PIN</label>
              <input type="password" id="adminPinInput" placeholder="Enter Admin PIN" required />
            </div>
            <button type="submit" class="btn-navy" style="width:100%;">Unlock Admin Dashboard</button>
          </form>
          <p class="muted" style="margin-top:10px;font-size:0.76rem;">Default initial Admin PIN: <strong>2026</strong> (change anytime inside Admin Settings).</p>
        </div>
      </div>
    `;

    document.getElementById("empLoginForm").onsubmit = (e) => {
      e.preventDefault();
      const lid = document.getElementById("empLoginId").value.trim();
      const pw = document.getElementById("empPassword").value;
      const found = state.employees.find(
        (emp) => emp.loginId.toLowerCase() === lid.toLowerCase() && emp.password === pw
      );
      if (!found) {
        showToast("Invalid Employee Login ID or Password.");
        return;
      }
      state.session = { role: "EMPLOYEE", empId: found.id };
      state.activeTab = "home";
      state.editingReqId = null;
      saveState(false);
      render();
      showToast(`Welcome, ${found.name}`);
    };

    document.getElementById("adminLoginForm").onsubmit = (e) => {
      e.preventDefault();
      const pin = document.getElementById("adminPinInput").value;
      if (pin !== state.office.adminPin) {
        showToast("Incorrect Admin PIN.");
        return;
      }
      state.session = { role: "ADMIN" };
      state.activeTab = "approvals";
      saveState(false);
      render();
      showToast("Admin unlocked.");
    };
  }

  function renderEmployeePortal(root, mobNav) {
    const emp = getCurrentEmployee();
    if (!emp) {
      state.session = null;
      saveState(false);
      render();
      return;
    }

    const tabs = [
      { id: "home", label: "Home & Balances" },
      { id: "apply", label: "Apply Leave / CPL" },
      { id: "report", label: "My Report" }
    ];

    if (!tabs.some((t) => t.id === state.activeTab)) {
      state.activeTab = "home";
    }

    mobNav.innerHTML = tabs
      .map(
        (t) =>
          `<button class="mob-nav-btn ${state.activeTab === t.id ? "active" : ""}" data-tab="${t.id}">${t.label}</button>`
      )
      .join("");

    const myReqs = state.requests.filter((r) => r.empId === emp.id).slice().reverse();
    const myAdjs = state.adminAdjustments.filter((a) => a.empId === emp.id).slice().reverse();
    const rejectedReqs = myReqs.filter((r) => r.status === "REJECTED");

    let bodyHtml = `
      <div class="desktop-tabs">
        ${tabs
          .map(
            (t) =>
              `<button class="tab-btn ${state.activeTab === t.id ? "active" : ""}" data-tab="${t.id}">${t.label}</button>`
          )
          .join("")}
      </div>
    `;

    if (state.activeTab === "home") {
      const balanceCards = state.leaveTypes
        .map((lt) => {
          const val = emp.balances[lt.code] ?? 0;
          return `
            <div class="balance-box">
              <div class="code">${escapeHtml(lt.code)}</div>
              <div class="name">${escapeHtml(lt.name)}</div>
              <div class="avail">${val} <span style="font-size:0.85rem;font-weight:600;">day(s)</span></div>
              <div class="meta">${lt.isCpl ? "Earned at 8 hrs = 1 day" : `Default quota: ${lt.quota} days`}</div>
            </div>
          `;
        })
        .join("");

      const rejectedHtml = rejectedReqs.length
        ? `<div class="card">
            <div class="card-title">Rejected Requests — Action Required (Edit &amp; Resubmit or Remove)</div>
            ${rejectedReqs
              .map(
                (r) => `
              <div class="req-item rejected-highlight">
                <div class="req-top">
                  <strong>${r.kind === "CPL" ? "CPL Claim" : "Leave"} • ${escapeHtml(r.leaveCode)} (${r.days} day${r.days > 1 ? "s" : ""})</strong>
                  <span class="pill pill-rejected">REJECTED</span>
                </div>
                <div class="muted">Duty/Dates: ${formatDutyWindow(r)}${r.kind === "CPL" ? ` • Duration: ${r.hoursWorked} hr(s)` : ""}</div>
                <div style="margin-top:4px;font-size:0.85rem;">Reason: ${escapeHtml(r.reason)}</div>
                ${r.adminRemark ? `<div style="margin-top:4px;font-size:0.83rem;color:var(--bad);font-weight:600;">Admin Remark: ${escapeHtml(r.adminRemark)}</div>` : ""}
                <div class="req-actions">
                  <button class="btn-primary btn-sm" data-edit-req="${r.id}">Edit &amp; Resubmit</button>
                  <button class="btn-danger-soft btn-sm" data-del-req="${r.id}">Remove</button>
                </div>
              </div>
            `
              )
              .join("")}
          </div>`
        : "";

      bodyHtml += `
        <div class="card">
          <div class="card-title">
            <span>My Leave Balance Summary</span>
            <span class="muted" style="font-weight:500;">ID: ${escapeHtml(emp.loginId)} • ${escapeHtml(emp.designation)} (${escapeHtml(emp.facility)})</span>
          </div>
          <div class="balance-grid">${balanceCards}</div>
        </div>
        ${rejectedHtml}
        <div class="card">
          <div class="card-title">My Recent Leave &amp; CPL Requests</div>
          ${myReqs.length ? renderEmployeeRequestsList(myReqs) : `<p class="muted">No requests submitted yet.</p>`}
        </div>
      `;
    } else if (state.activeTab === "apply") {
      const editingReq = state.editingReqId
        ? state.requests.find((r) => r.id === state.editingReqId && r.empId === emp.id)
        : null;

      const initialKind = editingReq ? editingReq.kind : "LEAVE";
      if (!state.draftLeaveItems || !state.draftLeaveItems.length) {
        if (editingReq && editingReq.kind === "LEAVE") {
          state.draftLeaveItems = structuredClone(getLeaveItemsFromRequest(editingReq));
        } else {
          const firstCode = state.leaveTypes[0] ? state.leaveTypes[0].code : "CL";
          state.draftLeaveItems = [{ code: firstCode, days: 1, fromDate: "", toDate: "" }];
        }
      }

      bodyHtml += `
        <div class="card">
          <div class="card-title">
            <span>${editingReq ? "Edit & Resubmit Request" : "Apply for Leave or Claim CPL"}</span>
            ${editingReq ? `<button class="btn-outline btn-sm" id="cancelEditBtn">Cancel Edit</button>` : ""}
          </div>
          <div class="info-banner">
            <strong>Multiple Leave Types Supported:</strong> Claim single or multiple leave kinds in one application (e.g., <strong>CL + CPL</strong>). When multiple kinds are claimed, the Admin can allow specific leave kind(s) and days.
          </div>
          <form id="leaveCplForm">
            <div class="form-group">
              <label>Request Type</label>
              <select id="reqKind">
                <option value="LEAVE" ${initialKind === "LEAVE" ? "selected" : ""}>Leave Application (Single or Multiple Leave Kinds)</option>
                <option value="CPL" ${initialKind === "CPL" ? "selected" : ""}>Compensatory Leave (CPL) Duty Claim</option>
              </select>
            </div>

            <div id="leaveFields" style="display:${initialKind === "LEAVE" ? "block" : "none"};">
              <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;flex-wrap:wrap;gap:8px;">
                <label style="font-size:0.82rem;font-weight:700;color:var(--navy);">Leave Breakdown (Add 1 or more leave kinds)</label>
                <button type="button" class="btn-outline btn-sm" id="btnAddLeaveRow">+ Add Another Leave Kind</button>
              </div>
              <div id="leaveRowsContainer"></div>
              <p class="muted" id="leaveTotalPreview" style="margin:8px 0 12px;font-weight:600;"></p>
            </div>

            <div id="cplFields" style="display:${initialKind === "CPL" ? "block" : "none"};">
              <div class="grid-2">
                <div class="form-group">
                  <label>Duty Start Date</label>
                  <input type="date" id="cplStartDate" value="${editingReq && editingReq.kind === "CPL" ? escapeHtml(editingReq.fromDate) : ""}" />
                </div>
                <div class="form-group">
                  <label>Duty Start Time</label>
                  <input type="time" id="cplStartTime" value="${editingReq && editingReq.kind === "CPL" ? escapeHtml(editingReq.startTime || "") : ""}" />
                </div>
              </div>
              <div class="grid-2">
                <div class="form-group">
                  <label>Duty Finished Date</label>
                  <input type="date" id="cplEndDate" value="${editingReq && editingReq.kind === "CPL" ? escapeHtml(editingReq.toDate || editingReq.fromDate) : ""}" />
                </div>
                <div class="form-group">
                  <label>Duty Finished Time</label>
                  <input type="time" id="cplEndTime" value="${editingReq && editingReq.kind === "CPL" ? escapeHtml(editingReq.endTime || "") : ""}" />
                </div>
              </div>
              <div class="calc-summary-box invalid" id="cplCalcBox">
                <div>
                  <strong id="cplCalcTitle">Auto-Calculated CPL Claim: 0 day(s)</strong>
                  <div class="muted" id="cplCalcDetail" style="margin-top:2px;">Enter duty start &amp; finish date and time (minimum 8 hours = 1 day).</div>
                </div>
              </div>
            </div>

            <div class="form-group">
              <label>Reason / Extra Duty Details</label>
              <textarea id="reqReason" rows="2" placeholder="Enter reason for leave or extra duty performed" required>${editingReq ? escapeHtml(editingReq.reason) : ""}</textarea>
            </div>

            <button type="submit" class="btn-primary">${editingReq ? "Resubmit Request" : "Submit Request"}</button>
          </form>
        </div>
      `;
    } else if (state.activeTab === "report") {
      const approvedLeaves = myReqs.filter((r) => r.kind === "LEAVE" && r.status === "APPROVED");
      const approvedCpls = myReqs.filter((r) => r.kind === "CPL" && r.status === "APPROVED");
      const totalApprovedLeaveDays = approvedLeaves.reduce((s, r) => s + (r.days || 0), 0);
      const totalApprovedCplDays = approvedCpls.reduce((s, r) => s + (r.days || 0), 0);
      const totalApprovedCplHours = Math.round(approvedCpls.reduce((s, r) => s + (r.hoursWorked || 0), 0) * 100) / 100;

      bodyHtml += `
        <div class="card">
          <div class="card-title">My Personal Leave &amp; CPL Report</div>
          <p class="muted" style="margin-bottom:12px;">Showing strictly your personal records (${escapeHtml(emp.name)} • ${escapeHtml(emp.loginId)} • ${escapeHtml(emp.facility)}).</p>
          <div class="balance-grid" style="margin-bottom:14px;">
            <div class="balance-box">
              <div class="code">APPROVED LEAVE</div>
              <div class="avail">${totalApprovedLeaveDays}d</div>
              <div class="meta">${approvedLeaves.length} approved application(s)</div>
            </div>
            <div class="balance-box">
              <div class="code">APPROVED CPL EARNED</div>
              <div class="avail">${totalApprovedCplDays}d</div>
              <div class="meta">From ${totalApprovedCplHours} verified duty hour(s)</div>
            </div>
            <div class="balance-box">
              <div class="code">TOTAL REQUESTS</div>
              <div class="avail">${myReqs.length}</div>
              <div class="meta">${myReqs.filter((r) => r.status === "PENDING").length} pending • ${rejectedReqs.length} rejected</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Type</th>
                  <th>Claimed</th>
                  <th>Allowed / Approved</th>
                  <th>Duty Window / Dates</th>
                  <th>Days</th>
                  <th>Status</th>
                  <th>Remark</th>
                </tr>
              </thead>
              <tbody>
                ${
                  myReqs.length
                    ? myReqs
                        .map((r) => {
                          const allowedStr =
                            r.status === "APPROVED"
                              ? r.kind === "LEAVE" && Array.isArray(r.approvedItems) && r.approvedItems.length
                                ? formatLeaveBreakdown(r.approvedItems)
                                : `${escapeHtml(r.leaveCode)} (${r.days}d)`
                              : "-";
                          return `
                  <tr>
                    <td>${r.kind === "CPL" ? "CPL Claim" : "Leave"}</td>
                    <td>${r.kind === "LEAVE" ? formatLeaveBreakdown(getLeaveItemsFromRequest(r)) : escapeHtml(r.leaveCode)}</td>
                    <td>${allowedStr}</td>
                    <td>${formatDutyWindow(r)}</td>
                    <td>${r.days}</td>
                    <td><span class="pill pill-${r.status.toLowerCase()}">${r.status}</span></td>
                    <td>${escapeHtml(r.adminRemark || "-")}</td>
                  </tr>
                `;
                        })
                        .join("")
                    : `<tr><td colspan="7" class="muted">No records available.</td></tr>`
                }
              </tbody>
            </table>
          </div>
        </div>

        ${
          myAdjs.length
            ? `<div class="card">
                <div class="card-title">Administrative Balance Grants &amp; Adjustments</div>
                <div class="table-wrap">
                  <table>
                    <thead>
                      <tr>
                        <th>Date</th>
                        <th>Action</th>
                        <th>Leave Type</th>
                        <th>Change</th>
                        <th>New Balance</th>
                        <th>Administrative Ground / Reason</th>
                      </tr>
                    </thead>
                    <tbody>
                      ${myAdjs
                        .map(
                          (a) => `
                        <tr>
                          <td>${escapeHtml(a.date)}</td>
                          <td>${escapeHtml(a.actionType)}</td>
                          <td><strong>${escapeHtml(a.leaveCode)}</strong></td>
                          <td>${a.delta >= 0 ? "+" + a.delta : a.delta}d</td>
                          <td>${a.newBalance}d</td>
                          <td>${escapeHtml(a.reason)}</td>
                        </tr>
                      `
                        )
                        .join("")}
                    </tbody>
                  </table>
                </div>
              </div>`
            : ""
        }
      `;
    }

    root.innerHTML = bodyHtml;
    wireTabClicks();
    wireEmployeeActions(emp);
  }

  function renderEmployeeRequestsList(list) {
    return list
      .map((r) => {
        const isRejected = r.status === "REJECTED";
        const claimedItems = getLeaveItemsFromRequest(r);
        const hasPartialApproval =
          r.status === "APPROVED" &&
          r.kind === "LEAVE" &&
          Array.isArray(r.approvedItems) &&
          r.approvedItems.length > 0;

        return `
          <div class="req-item ${isRejected ? "rejected-highlight" : ""}">
            <div class="req-top">
              <strong>${r.kind === "CPL" ? "CPL Claim" : "Leave"} • ${escapeHtml(r.leaveCode)} (${r.days} day${r.days > 1 ? "s" : ""})</strong>
              <span class="pill pill-${r.status.toLowerCase()}">${r.status}</span>
            </div>
            <div class="muted">
              ${r.kind === "CPL" ? `Duty Period: ${formatDutyWindow(r)} • Duration: <strong>${r.hoursWorked} hr(s)</strong>` : `Claimed: ${formatLeaveBreakdown(claimedItems)}`}
            </div>
            ${
              hasPartialApproval
                ? `<div style="margin-top:4px;font-size:0.83rem;color:var(--ok);font-weight:600;">Allowed by Admin: ${formatLeaveBreakdown(r.approvedItems)}</div>`
                : ""
            }
            <div style="margin-top:4px;font-size:0.85rem;">${escapeHtml(r.reason)}</div>
            ${r.adminRemark ? `<div style="margin-top:4px;font-size:0.82rem;color:${isRejected ? "var(--bad)" : "var(--muted)"};">Remark: ${escapeHtml(r.adminRemark)}</div>` : ""}
            ${
              isRejected
                ? `<div class="req-actions">
                    <button class="btn-primary btn-sm" data-edit-req="${r.id}">Edit &amp; Resubmit</button>
                    <button class="btn-danger-soft btn-sm" data-del-req="${r.id}">Remove</button>
                  </div>`
                : ""
            }
          </div>
        `;
      })
      .join("");
  }

  function renderDraftLeaveRows(emp) {
    const container = document.getElementById("leaveRowsContainer");
    const totalEl = document.getElementById("leaveTotalPreview");
    if (!container) return;

    container.innerHTML = state.draftLeaveItems
      .map((item, idx) => {
        const optionsHtml = state.leaveTypes
          .map(
            (lt) =>
              `<option value="${escapeHtml(lt.code)}" ${item.code === lt.code ? "selected" : ""}>${escapeHtml(lt.code)} — ${escapeHtml(lt.name)} (Avail: ${emp.balances[lt.code] ?? 0}d)</option>`
          )
          .join("");

        return `
          <div class="split-box">
            <div class="split-row">
              <div>
                <label style="font-size:0.75rem;font-weight:600;">Leave Kind #${idx + 1}</label>
                <select data-row-field="code" data-row-idx="${idx}">${optionsHtml}</select>
              </div>
              <div>
                <label style="font-size:0.75rem;font-weight:600;">Days</label>
                <input type="number" min="0.5" step="0.5" data-row-field="days" data-row-idx="${idx}" value="${escapeHtml(String(item.days))}" />
              </div>
              <div>
                <label style="font-size:0.75rem;font-weight:600;">From Date</label>
                <input type="date" data-row-field="fromDate" data-row-idx="${idx}" value="${escapeHtml(item.fromDate || "")}" />
              </div>
              <div>
                <label style="font-size:0.75rem;font-weight:600;">To Date</label>
                <input type="date" data-row-field="toDate" data-row-idx="${idx}" value="${escapeHtml(item.toDate || "")}" />
              </div>
              <div>
                ${
                  state.draftLeaveItems.length > 1
                    ? `<button type="button" class="btn-danger-soft btn-sm" data-remove-row="${idx}">Remove</button>`
                    : ""
                }
              </div>
            </div>
          </div>
        `;
      })
      .join("");

    const totalDays = state.draftLeaveItems.reduce((sum, it) => sum + (parseFloat(it.days) || 0), 0);
    if (totalEl) {
      totalEl.textContent = `Total Claimed Leave Days across ${state.draftLeaveItems.length} item(s): ${totalDays} day(s)`;
    }

    container.querySelectorAll("[data-row-field]").forEach((el) => {
      const idx = parseInt(el.getAttribute("data-row-idx"), 10);
      const field = el.getAttribute("data-row-field");
      const handler = () => {
        if (!state.draftLeaveItems[idx]) return;
        if (field === "days") {
          state.draftLeaveItems[idx].days = parseFloat(el.value) || 0;
        } else {
          state.draftLeaveItems[idx][field] = el.value;
          if (field === "fromDate" && el.value) {
            if (!state.draftLeaveItems[idx].toDate || state.draftLeaveItems[idx].toDate < el.value) {
              state.draftLeaveItems[idx].toDate = el.value;
            }
            const calc = calcDaysInclusive(state.draftLeaveItems[idx].fromDate, state.draftLeaveItems[idx].toDate);
            if (calc > 0) state.draftLeaveItems[idx].days = calc;
            renderDraftLeaveRows(emp);
            return;
          }
          if (field === "toDate" && el.value && state.draftLeaveItems[idx].fromDate) {
            const calc = calcDaysInclusive(state.draftLeaveItems[idx].fromDate, el.value);
            if (calc > 0) state.draftLeaveItems[idx].days = calc;
            renderDraftLeaveRows(emp);
            return;
          }
        }
        const sum = state.draftLeaveItems.reduce((s, it) => s + (parseFloat(it.days) || 0), 0);
        if (totalEl) {
          totalEl.textContent = `Total Claimed Leave Days across ${state.draftLeaveItems.length} item(s): ${sum} day(s)`;
        }
      };
      el.onchange = handler;
      if (field === "days") el.oninput = handler;
    });

    container.querySelectorAll("[data-remove-row]").forEach((btn) => {
      btn.onclick = () => {
        const idx = parseInt(btn.getAttribute("data-remove-row"), 10);
        state.draftLeaveItems.splice(idx, 1);
        renderDraftLeaveRows(emp);
      };
    });
  }

  function wireEmployeeActions(emp) {
    document.querySelectorAll("[data-edit-req]").forEach((btn) => {
      btn.onclick = () => {
        const reqId = btn.getAttribute("data-edit-req");
        const target = state.requests.find((r) => r.id === reqId && r.empId === emp.id);
        state.editingReqId = reqId;
        if (target && target.kind === "LEAVE") {
          state.draftLeaveItems = structuredClone(getLeaveItemsFromRequest(target));
        } else {
          state.draftLeaveItems = [];
        }
        state.activeTab = "apply";
        saveState(false);
        render();
      };
    });

    document.querySelectorAll("[data-del-req]").forEach((btn) => {
      btn.onclick = () => {
        const id = btn.getAttribute("data-del-req");
        state.requests = state.requests.filter((r) => !(r.id === id && r.empId === emp.id));
        if (state.editingReqId === id) state.editingReqId = null;
        saveState(true);
        render();
        showToast("Rejected request removed.");
      };
    });

    const cancelEdit = document.getElementById("cancelEditBtn");
    if (cancelEdit) {
      cancelEdit.onclick = () => {
        state.editingReqId = null;
        state.draftLeaveItems = [];
        saveState(false);
        render();
      };
    }

    const form = document.getElementById("leaveCplForm");
    if (!form) return;

    renderDraftLeaveRows(emp);

    const btnAddLeaveRow = document.getElementById("btnAddLeaveRow");
    if (btnAddLeaveRow) {
      btnAddLeaveRow.onclick = () => {
        const usedCodes = new Set(state.draftLeaveItems.map((i) => i.code));
        const nextType = state.leaveTypes.find((lt) => !usedCodes.has(lt.code)) || state.leaveTypes[0];
        state.draftLeaveItems.push({
          code: nextType ? nextType.code : "CL",
          days: 1,
          fromDate: "",
          toDate: ""
        });
        renderDraftLeaveRows(emp);
      };
    }

    const kindSel = document.getElementById("reqKind");
    const leaveFields = document.getElementById("leaveFields");
    const cplFields = document.getElementById("cplFields");

    const cplStartDate = document.getElementById("cplStartDate");
    const cplStartTime = document.getElementById("cplStartTime");
    const cplEndDate = document.getElementById("cplEndDate");
    const cplEndTime = document.getElementById("cplEndTime");
    const cplCalcBox = document.getElementById("cplCalcBox");
    const cplCalcTitle = document.getElementById("cplCalcTitle");
    const cplCalcDetail = document.getElementById("cplCalcDetail");

    function updateCplPreview() {
      const cplEval = calcCplFromDateTime(
        cplStartDate.value,
        cplStartTime.value,
        cplEndDate.value,
        cplEndTime.value
      );
      cplCalcTitle.textContent = `Auto-Calculated CPL Claim: ${cplEval.days} day(s) ${cplEval.hours > 0 ? `(${cplEval.hours} hrs worked)` : ""}`;
      cplCalcDetail.textContent = cplEval.message;
      if (cplEval.valid) {
        cplCalcBox.classList.remove("invalid");
      } else {
        cplCalcBox.classList.add("invalid");
      }
    }

    kindSel.onchange = () => {
      if (kindSel.value === "CPL") {
        leaveFields.style.display = "none";
        cplFields.style.display = "block";
      } else {
        leaveFields.style.display = "block";
        cplFields.style.display = "none";
      }
      updateCplPreview();
    };

    cplStartDate.onchange = () => {
      if (!cplEndDate.value) {
        cplEndDate.value = cplStartDate.value;
      }
      updateCplPreview();
    };
    cplStartTime.oninput = updateCplPreview;
    cplEndDate.onchange = updateCplPreview;
    cplEndTime.oninput = updateCplPreview;
    updateCplPreview();

    form.onsubmit = (e) => {
      e.preventDefault();
      const kind = kindSel.value;
      const reason = document.getElementById("reqReason").value.trim();
      if (!reason) {
        showToast("Please enter a reason.");
        return;
      }

      let payload = {
        empId: emp.id,
        kind,
        reason,
        status: "PENDING",
        adminRemark: ""
      };

      if (kind === "LEAVE") {
        const items = state.draftLeaveItems.map((it) => ({
          code: it.code,
          days: parseFloat(it.days) || 0,
          fromDate: it.fromDate || "",
          toDate: it.toDate || it.fromDate || ""
        }));

        if (!items.length || items.some((it) => it.days <= 0 || !it.fromDate)) {
          showToast("Please enter valid days and From Date for each claimed leave item.");
          return;
        }

        const requestedPerCode = {};
        for (const it of items) {
          requestedPerCode[it.code] = (requestedPerCode[it.code] || 0) + it.days;
        }

        for (const [code, reqDays] of Object.entries(requestedPerCode)) {
          const avail = emp.balances[code] ?? 0;
          if (reqDays > avail) {
            showToast(`Insufficient ${code} balance (requested ${reqDays}d, available ${avail}d).`);
            return;
          }
        }

        const totalDays = items.reduce((s, it) => s + it.days, 0);
        const allFromDates = items.map((it) => it.fromDate).filter(Boolean).sort();
        const allToDates = items.map((it) => it.toDate || it.fromDate).filter(Boolean).sort();
        const combinedLabel = items.map((it) => `${it.code} (${it.days}d)`).join(" + ");

        payload = {
          ...payload,
          leaveCode: combinedLabel,
          leaveItems: items,
          approvedItems: [],
          fromDate: allFromDates[0] || "",
          toDate: allToDates[allToDates.length - 1] || allFromDates[0] || "",
          startTime: "",
          endTime: "",
          days: totalDays,
          hoursWorked: 0
        };
      } else {
        const cplEval = calcCplFromDateTime(
          cplStartDate.value,
          cplStartTime.value,
          cplEndDate.value,
          cplEndTime.value
        );
        if (!cplEval.valid) {
          showToast(cplEval.message);
          return;
        }
        payload = {
          ...payload,
          leaveCode: "CPL",
          leaveItems: [],
          approvedItems: [],
          fromDate: cplStartDate.value,
          toDate: cplEndDate.value,
          startTime: cplStartTime.value,
          endTime: cplEndTime.value,
          days: cplEval.days,
          hoursWorked: cplEval.hours
        };
      }

      if (state.editingReqId) {
        state.requests = state.requests.map((r) =>
          r.id === state.editingReqId && r.empId === emp.id ? { ...r, ...payload } : r
        );
        state.editingReqId = null;
        showToast("Request updated and resubmitted.");
      } else {
        state.requests.push({
          id: "req-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
          ...payload
        });
        showToast(
          kind === "CPL"
            ? `CPL claim (${payload.days} day(s) for ${payload.hoursWorked}h) submitted.`
            : "Leave application submitted."
        );
      }

      state.draftLeaveItems = [];
      state.activeTab = "home";
      saveState(true);
      render();
    };
  }

  function renderAdminPortal(root, mobNav) {
    const tabs = [
      { id: "approvals", label: "Approvals" },
      { id: "balances", label: "Edit / Grant Balances & Report" },
      { id: "staff", label: "Staff & IDs" },
      { id: "facilities", label: "HSCs & Facilities" },
      { id: "cloud", label: "Cloud Sync & Backup" },
      { id: "leaves", label: "Leave Types & PIN" }
    ];

    if (!tabs.some((t) => t.id === state.activeTab)) {
      state.activeTab = "approvals";
    }

    mobNav.innerHTML = tabs
      .map(
        (t) =>
          `<button class="mob-nav-btn ${state.activeTab === t.id ? "active" : ""}" data-tab="${t.id}">${t.label.split(" ")[0]}</button>`
      )
      .join("");

    const facilityOptions = `
      <option value="ALL">All Facilities in Block Bharmour</option>
      ${state.facilities.map((f) => `<option value="${escapeHtml(f)}">${escapeHtml(f)}</option>`).join("")}
    `;

    let html = `
      <div class="desktop-tabs">
        ${tabs
          .map(
            (t) =>
              `<button class="tab-btn ${state.activeTab === t.id ? "active" : ""}" data-tab="${t.id}">${t.label}</button>`
          )
          .join("")}
      </div>
    `;

    if (state.activeTab === "approvals") {
      const pending = state.requests.filter((r) => r.status === "PENDING");
      const history = state.requests.filter((r) => r.status !== "PENDING").slice().reverse();

      html += `
        <div class="card">
          <div class="card-title">
            <span>Pending Leave &amp; CPL Approvals (${pending.length})</span>
            <span class="muted" style="font-weight:500;">Admin can allow particular leave kind(s) when multiple leaves are claimed</span>
          </div>
          ${
            pending.length
              ? pending
                  .map((r) => {
                    const emp = state.employees.find((e) => e.id === r.empId);
                    if (emp) ensureEmployeeBalances(emp);
                    const empName = emp ? `${emp.name} (${emp.loginId})` : "Unknown Staff";
                    const empFac = emp ? emp.facility : "-";
                    const claimedItems = getLeaveItemsFromRequest(r);

                    let selectiveApprovalHtml = "";
                    if (r.kind === "LEAVE") {
                      selectiveApprovalHtml = `
                        <div class="admin-decision-box">
                          <div style="font-size:0.8rem;font-weight:700;color:var(--navy);margin-bottom:6px;">
                            Select Particular Leave Kind(s) &amp; Days to Allow:
                          </div>
                          ${claimedItems
                            .map((it, idx) => {
                              const avail = emp ? (emp.balances[it.code] ?? 0) : 0;
                              return `
                                <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;padding:5px 0;border-bottom:1px dashed var(--border);">
                                  <label style="display:flex;align-items:center;gap:8px;font-size:0.84rem;cursor:pointer;">
                                    <input type="checkbox" class="allow-leave-chk" data-req-id="${r.id}" data-item-idx="${idx}" checked style="width:auto;" />
                                    <span><strong>${escapeHtml(it.code)}</strong> (Claimed: ${it.days}d • Available Balance: ${avail}d • ${escapeHtml(it.fromDate)}${it.toDate && it.toDate !== it.fromDate ? " to " + escapeHtml(it.toDate) : ""})</span>
                                  </label>
                                  <div style="display:flex;align-items:center;gap:6px;">
                                    <span class="muted" style="font-size:0.78rem;">Allow Days:</span>
                                    <input type="number" step="0.5" min="0.5" max="${it.days}" value="${it.days}" class="allow-leave-days" data-req-id="${r.id}" data-item-idx="${idx}" style="width:82px;padding:5px 8px;" />
                                  </div>
                                </div>
                              `;
                            })
                            .join("")}
                        </div>
                      `;
                    }

                    return `
                      <div class="req-item">
                        <div class="req-top">
                          <div>
                            <strong>${escapeHtml(empName)}</strong> • <span class="muted">${escapeHtml(empFac)}</span>
                          </div>
                          <span class="pill pill-pending">PENDING • ${r.kind === "CPL" ? "CPL CLAIM" : "LEAVE"}</span>
                        </div>
                        <div style="font-size:0.86rem;margin-top:4px;">
                          <strong>${escapeHtml(r.leaveCode)}</strong>: ${formatDutyWindow(r)}
                          • Total Claimed: <strong>${r.days} day(s)</strong>
                          ${r.kind === "CPL" ? ` • Duration: <strong>${r.hoursWorked} hr(s)</strong>` : ""}
                        </div>
                        <div class="muted" style="margin-top:4px;">Reason: ${escapeHtml(r.reason)}</div>
                        ${selectiveApprovalHtml}
                        <div class="form-group" style="margin-top:8px;margin-bottom:6px;">
                          <input type="text" id="remark-${r.id}" placeholder="Optional Admin remark / ground for decision" />
                        </div>
                        <div class="req-actions">
                          <button class="btn-approve btn-sm" data-decide="APPROVE" data-req-id="${r.id}">
                            ${r.kind === "LEAVE" ? "Approve Selected Leave(s)" : "Approve CPL Claim"}
                          </button>
                          <button class="btn-reject btn-sm" data-decide="REJECT" data-req-id="${r.id}">Reject Entire Request</button>
                        </div>
                      </div>
                    `;
                  })
                  .join("")
              : `<p class="muted">No pending requests right now.</p>`
          }
        </div>

        <div class="card">
          <div class="card-title">Processed Requests Log</div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Employee</th>
                  <th>Facility</th>
                  <th>Kind</th>
                  <th>Claimed</th>
                  <th>Allowed / Approved</th>
                  <th>Dates / Duty</th>
                  <th>Status</th>
                  <th>Remark</th>
                </tr>
              </thead>
              <tbody>
                ${
                  history.length
                    ? history
                        .map((r) => {
                          const emp = state.employees.find((e) => e.id === r.empId);
                          const allowedText =
                            r.status === "APPROVED"
                              ? r.kind === "LEAVE" && Array.isArray(r.approvedItems) && r.approvedItems.length
                                ? formatLeaveBreakdown(r.approvedItems)
                                : `${escapeHtml(r.leaveCode)} (${r.days}d)`
                              : "-";
                          return `
                      <tr>
                        <td>${escapeHtml(emp ? emp.name : r.empId)}</td>
                        <td>${escapeHtml(emp ? emp.facility : "-")}</td>
                        <td>${r.kind}</td>
                        <td>${r.kind === "LEAVE" ? formatLeaveBreakdown(getLeaveItemsFromRequest(r)) : escapeHtml(r.leaveCode)}</td>
                        <td>${allowedText}</td>
                        <td>${formatDutyWindow(r)}</td>
                        <td><span class="pill pill-${r.status.toLowerCase()}">${r.status}</span></td>
                        <td>${escapeHtml(r.adminRemark || "-")}</td>
                      </tr>
                    `;
                        })
                        .join("")
                    : `<tr><td colspan="8" class="muted">No processed requests yet.</td></tr>`
                }
              </tbody>
            </table>
          </div>
        </div>
      `;
    } else if (state.activeTab === "balances") {
      const targetEmp = state.editingEmpBalanceId
        ? state.employees.find((e) => e.id === state.editingEmpBalanceId)
        : null;
      if (targetEmp) ensureEmployeeBalances(targetEmp);

      const editBalanceDrawer = targetEmp
        ? `<div class="inline-edit-panel">
            <div class="card-title" style="margin-bottom:8px;">
              <span>Edit / Grant Leave Balance — ${escapeHtml(targetEmp.name)} (${escapeHtml(targetEmp.loginId)} • ${escapeHtml(targetEmp.facility)})</span>
              <button class="btn-outline btn-sm" id="closeBalanceEditorBtn">Close</button>
            </div>
            <div class="grid-2">
              <div>
                <strong style="font-size:0.84rem;color:var(--navy);">Option A: Grant / Add Leave on Administrative Ground</strong>
                <form id="grantLeaveForm" style="margin-top:8px;">
                  <div class="grid-2">
                    <div class="form-group">
                      <label>Leave Type</label>
                      <select id="grantLtCode">
                        ${state.leaveTypes
                          .map(
                            (lt) =>
                              `<option value="${escapeHtml(lt.code)}">${escapeHtml(lt.code)} — ${escapeHtml(lt.name)} (Current: ${targetEmp.balances[lt.code] ?? 0}d)</option>`
                          )
                          .join("")}
                      </select>
                    </div>
                    <div class="form-group">
                      <label>Days to Add (+)</label>
                      <input type="number" step="0.5" min="0.5" id="grantDays" value="1" required />
                    </div>
                  </div>
                  <div class="form-group">
                    <label>Administrative Ground / Order Reference</label>
                    <input type="text" id="grantReason" placeholder="e.g. Special duty / administrative sanction" required />
                  </div>
                  <button type="submit" class="btn-primary btn-sm">Add Leave to Account</button>
                </form>
              </div>

              <div>
                <strong style="font-size:0.84rem;color:var(--navy);">Option B: Directly Edit / Set Exact Balances</strong>
                <form id="directEditBalancesForm" style="margin-top:8px;">
                  <div class="grid-3">
                    ${state.leaveTypes
                      .map(
                        (lt) => `
                      <div class="form-group">
                        <label>${escapeHtml(lt.code)} Balance (d)</label>
                        <input type="number" step="0.5" min="0" data-edit-lt="${escapeHtml(lt.code)}" value="${targetEmp.balances[lt.code] ?? 0}" required />
                      </div>
                    `
                      )
                      .join("")}
                  </div>
                  <div class="form-group">
                    <label>Reason for Manual Correction</label>
                    <input type="text" id="directEditReason" placeholder="e.g. Opening service book reconciliation" required />
                  </div>
                  <button type="submit" class="btn-navy btn-sm">Save Updated Balances</button>
                </form>
              </div>
            </div>
          </div>`
        : "";

      const recentAdjs = state.adminAdjustments.slice().reverse().slice(0, 15);

      html += `
        <div class="card">
          <div class="card-title">
            <span>All Employees — Leave Balances, Administrative Grants &amp; Report</span>
            <select id="adminFacilityFilter" style="max-width:250px;">${facilityOptions}</select>
          </div>
          ${editBalanceDrawer}
          <div id="consolidatedTableContainer"></div>
        </div>

        <div class="card">
          <div class="card-title">Administrative Leave Grants &amp; Balance Edit Log</div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Date</th>
                  <th>Employee</th>
                  <th>Facility</th>
                  <th>Action</th>
                  <th>Leave</th>
                  <th>Adjustment</th>
                  <th>New Balance</th>
                  <th>Administrative Ground / Reason</th>
                </tr>
              </thead>
              <tbody>
                ${
                  recentAdjs.length
                    ? recentAdjs
                        .map(
                          (a) => `
                    <tr>
                      <td>${escapeHtml(a.date)}</td>
                      <td>${escapeHtml(a.empName)}</td>
                      <td>${escapeHtml(a.facility)}</td>
                      <td>${escapeHtml(a.actionType)}</td>
                      <td><strong>${escapeHtml(a.leaveCode)}</strong></td>
                      <td>${a.delta >= 0 ? "+" + a.delta : a.delta}d</td>
                      <td>${a.newBalance}d</td>
                      <td>${escapeHtml(a.reason)}</td>
                    </tr>
                  `
                        )
                        .join("")
                    : `<tr><td colspan="8" class="muted">No administrative grants or manual balance edits recorded yet.</td></tr>`
                }
              </tbody>
            </table>
          </div>
        </div>
      `;
    } else if (state.activeTab === "staff") {
      html += `
        <div class="grid-2">
          <div class="card">
            <div class="card-title">Add New Employee &amp; Issue Credentials</div>
            <form id="addEmployeeForm">
              <div class="form-group">
                <label>Full Name</label>
                <input type="text" id="newEmpName" placeholder="e.g. Vikram Singh" required />
              </div>
              <div class="form-group">
                <label>Designation</label>
                <input type="text" id="newEmpDesig" placeholder="e.g. CHO / Pharmacist / Staff Nurse" required />
              </div>
              <div class="form-group">
                <label>Posting Facility / HSC</label>
                <select id="newEmpFacility">
                  ${state.facilities.map((f) => `<option value="${escapeHtml(f)}">${escapeHtml(f)}</option>`).join("")}
                </select>
              </div>
              <div class="grid-2">
                <div class="form-group">
                  <label>Employee Login ID</label>
                  <input type="text" id="newEmpLoginId" placeholder="e.g. BMR-104" required />
                </div>
                <div class="form-group">
                  <label>Password</label>
                  <input type="text" id="newEmpPassword" placeholder="Set initial password" required />
                </div>
              </div>
              <button type="submit" class="btn-primary">Add Employee</button>
            </form>
          </div>

          <div class="card">
            <div class="card-title">Registered Staff &amp; Credentials (${state.employees.length})</div>
            <div class="table-wrap">
              <table>
                <thead>
                  <tr>
                    <th>Name</th>
                    <th>Facility</th>
                    <th>Login ID</th>
                    <th>Password</th>
                    <th>Action</th>
                  </tr>
                </thead>
                <tbody>
                  ${
                    state.employees.length
                      ? state.employees
                          .map(
                            (emp) => `
                    <tr>
                      <td><strong>${escapeHtml(emp.name)}</strong><br><span class="muted">${escapeHtml(emp.designation)}</span></td>
                      <td>${escapeHtml(emp.facility)}</td>
                      <td><code>${escapeHtml(emp.loginId)}</code></td>
                      <td><code>${escapeHtml(emp.password)}</code></td>
                      <td><button class="btn-danger-soft btn-sm" data-del-emp="${emp.id}">Delete</button></td>
                    </tr>
                  `
                          )
                          .join("")
                      : `<tr><td colspan="5" class="muted">No employees added yet.</td></tr>`
                  }
                </tbody>
              </table>
            </div>
          </div>
        </div>
      `;
    } else if (state.activeTab === "facilities") {
      html += `
        <div class="card">
          <div class="card-title">Health Block Bharmour — Facilities &amp; HSCs</div>
          <p class="muted" style="margin-bottom:10px;">
            Pre-loaded with CH Bharmour, CHC Holi, PHC Garola, PHC Mandha, and PHC Jagat. Add any HSCs here anytime so staff can be posted to them and filtered in reports.
          </p>
          <form id="addFacilityForm" style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:12px;">
            <input type="text" id="newFacilityName" placeholder="e.g. HSC Greema / HSC Kugti" style="max-width:320px;" required />
            <button type="submit" class="btn-primary">Add HSC / Facility</button>
          </form>
          <div class="chip-list">
            ${state.facilities
              .map(
                (f) => `
              <span class="chip">
                ${escapeHtml(f)}
                <button title="Remove facility" data-del-fac="${escapeHtml(f)}">&times;</button>
              </span>
            `
              )
              .join("")}
          </div>
        </div>
      `;
    } else if (state.activeTab === "cloud") {
      const savedCfg = getSavedCloudConfig() || {};
      html += `
        <div class="grid-2">
          <div class="card">
            <div class="card-title">Real-Time Cloud Sync (Firebase Firestore)</div>
            <p class="muted" style="margin-bottom:10px;">
              Paste your Firebase Web App config once so every employee's mobile phone and your Admin dashboard sync leave requests, approvals, and balances live with automatic cloud backup.
            </p>
            <form id="cloudConfigForm">
              <div class="form-group">
                <label>apiKey</label>
                <input type="text" id="cfgApiKey" value="${escapeHtml(savedCfg.apiKey || "")}" placeholder="AIzaSy..." required />
              </div>
              <div class="form-group">
                <label>projectId</label>
                <input type="text" id="cfgProjectId" value="${escapeHtml(savedCfg.projectId || "")}" placeholder="your-project-id" required />
              </div>
              <div class="form-group">
                <label>appId (optional)</label>
                <input type="text" id="cfgAppId" value="${escapeHtml(savedCfg.appId || "")}" placeholder="1:123456:web:abcdef" />
              </div>
              <div class="form-group">
                <label>Cloud Document ID (Shared Block Key)</label>
                <input type="text" id="cfgDocId" value="${escapeHtml(savedCfg.docId || "health-block-bharmour-main")}" required />
              </div>
              <div style="display:flex;gap:8px;flex-wrap:wrap;">
                <button type="submit" class="btn-primary">Save &amp; Connect Cloud Sync</button>
                <button type="button" class="btn-outline" id="btnDisconnectCloud">Use Local Only</button>
              </div>
            </form>
          </div>

          <div class="card">
            <div class="card-title">Cloud Backup &amp; JSON Snapshot</div>
            <p class="muted" style="margin-bottom:12px;">
              Push current records to the cloud immediately or download/restore a JSON backup file anytime.
            </p>
            <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px;">
              <button type="button" class="btn-navy" id="btnBackupNow">Backup to Cloud Now</button>
              <button type="button" class="btn-outline" id="btnExportJson">Export JSON Backup</button>
              <label class="btn-outline" style="cursor:pointer;display:inline-flex;align-items:center;">
                Restore JSON
                <input type="file" id="importJsonInput" accept=".json,application/json" style="display:none;" />
              </label>
            </div>
            <div class="info-banner" style="margin-bottom:0;">
              <strong>Current Status:</strong> ${escapeHtml(syncStatus.label)}
              ${state.updatedAt ? `<br><strong>Last Updated:</strong> ${escapeHtml(state.updatedAt)}` : ""}
            </div>
          </div>
        </div>
      `;
    } else if (state.activeTab === "leaves") {
      html += `
        <div class="grid-2">
          <div class="card">
            <div class="card-title">Add Leave Category for All Employees</div>
            <p class="muted" style="margin-bottom:10px;">Newly added leave types immediately appear on every employee's home screen and balance summary.</p>
            <form id="addLeaveTypeForm">
              <div class="grid-2">
                <div class="form-group">
                  <label>Short Code (e.g. SCL, CCL)</label>
                  <input type="text" id="newLtCode" placeholder="e.g. SCL" required />
                </div>
                <div class="form-group">
                  <label>Annual Quota (Days)</label>
                  <input type="number" min="0" id="newLtQuota" value="5" required />
                </div>
              </div>
              <div class="form-group">
                <label>Leave Name</label>
                <input type="text" id="newLtName" placeholder="e.g. Special Casual Leave" required />
              </div>
              <button type="submit" class="btn-primary">Add Leave Type</button>
            </form>

            <div style="margin-top:16px;">
              <div class="card-title" style="font-size:0.9rem;">Active Leave Categories</div>
              <div class="table-wrap">
                <table>
                  <thead>
                    <tr><th>Code</th><th>Name</th><th>Quota</th></tr>
                  </thead>
                  <tbody>
                    ${state.leaveTypes
                      .map(
                        (lt) => `
                      <tr>
                        <td><strong>${escapeHtml(lt.code)}</strong></td>
                        <td>${escapeHtml(lt.name)}</td>
                        <td>${lt.isCpl ? "8h = 1d" : lt.quota + "d"}</td>
                      </tr>
                    `
                      )
                      .join("")}
                  </tbody>
                </table>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="card-title">Admin &amp; Controlling Officer Settings</div>
            <form id="officeSettingsForm">
              <div class="form-group">
                <label>Institution / Block Name</label>
                <input type="text" id="cfgInstName" value="${escapeHtml(state.office.institutionName)}" required />
              </div>
              <div class="form-group">
                <label>Controlling Officer Title</label>
                <input type="text" id="cfgOfficer" value="${escapeHtml(state.office.controllingOfficer)}" required />
              </div>
              <div class="form-group">
                <label>New Admin PIN</label>
                <input type="password" id="cfgAdminPin" value="${escapeHtml(state.office.adminPin)}" required />
              </div>
              <button type="submit" class="btn-navy">Save Admin Settings</button>
            </form>
          </div>
        </div>
      `;
    }

    root.innerHTML = html;
    wireTabClicks();
    wireAdminActions();
  }

  function renderConsolidatedTable() {
    const container = document.getElementById("consolidatedTableContainer");
    if (!container) return;
    const facFilter = getFacilityFilter();
    const list = state.employees.filter((e) => facFilter === "ALL" || e.facility === facFilter);
    list.forEach(ensureEmployeeBalances);

    const ltHeaders = state.leaveTypes.map((lt) => `<th>${escapeHtml(lt.code)}</th>`).join("");

    const rows = list.length
      ? list
          .map((emp) => {
            const empReqs = state.requests.filter((r) => r.empId === emp.id);
            const appLeaveDays = empReqs
              .filter((r) => r.kind === "LEAVE" && r.status === "APPROVED")
              .reduce((s, r) => s + (r.days || 0), 0);
            const appCplDays = empReqs
              .filter((r) => r.kind === "CPL" && r.status === "APPROVED")
              .reduce((s, r) => s + (r.days || 0), 0);
            const pendingCount = empReqs.filter((r) => r.status === "PENDING").length;

            const cells = state.leaveTypes
              .map((lt) => `<td><strong>${emp.balances[lt.code] ?? 0}</strong>d</td>`)
              .join("");

            return `
              <tr>
                <td><strong>${escapeHtml(emp.name)}</strong><br><span class="muted">${escapeHtml(emp.loginId)} • ${escapeHtml(emp.designation)}</span></td>
                <td>${escapeHtml(emp.facility)}</td>
                ${cells}
                <td>${appLeaveDays}d</td>
                <td>${appCplDays}d</td>
                <td>${pendingCount}</td>
                <td><button class="btn-outline btn-sm" data-open-bal-edit="${emp.id}">Edit / Grant</button></td>
              </tr>
            `;
          })
          .join("")
      : `<tr><td colspan="${state.leaveTypes.length + 6}" class="muted">No employees match the selected facility.</td></tr>`;

    container.innerHTML = `
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Employee</th>
              <th>Facility</th>
              ${ltHeaders}
              <th>Leave Taken</th>
              <th>CPL Earned</th>
              <th>Pending</th>
              <th>Admin Action</th>
            </tr>
          </thead>
          <tbody>${rows}</tbody>
        </table>
      </div>
    `;

    container.querySelectorAll("[data-open-bal-edit]").forEach((btn) => {
      btn.onclick = () => {
        state.editingEmpBalanceId = btn.getAttribute("data-open-bal-edit");
        saveState(false);
        render();
      };
    });
  }

  function wireAdminActions() {
    document.querySelectorAll("[data-decide]").forEach((btn) => {
      btn.onclick = () => {
        const decision = btn.getAttribute("data-decide");
        const reqId = btn.getAttribute("data-req-id");
        const reqObj = state.requests.find((r) => r.id === reqId);
        if (!reqObj || reqObj.status !== "PENDING") return;

        const remarkEl = document.getElementById("remark-" + reqId);
        const remark = remarkEl ? remarkEl.value.trim() : "";
        const emp = state.employees.find((e) => e.id === reqObj.empId);
        if (emp) ensureEmployeeBalances(emp);

        if (decision === "APPROVE") {
          if (reqObj.kind === "CPL") {
            let earnedDays = Math.floor((reqObj.hoursWorked || 0) / 8);
            if (reqObj.fromDate && reqObj.startTime && reqObj.toDate && reqObj.endTime) {
              const recheck = calcCplFromDateTime(reqObj.fromDate, reqObj.startTime, reqObj.toDate, reqObj.endTime);
              if (recheck.valid) {
                reqObj.hoursWorked = recheck.hours;
                earnedDays = recheck.days;
              }
            }
            if (earnedDays < 1) {
              showToast("Minimum 8 hours required for 1 day CPL.");
              return;
            }
            reqObj.days = earnedDays;
            if (emp) {
              emp.balances.CPL = (emp.balances.CPL || 0) + earnedDays;
            }
            reqObj.status = "APPROVED";
            reqObj.adminRemark = remark || `Approved (${earnedDays} day CPL credited for ${reqObj.hoursWorked}h duty)`;
            showToast(`CPL approved: ${earnedDays} day(s) credited.`);
          } else {
            const claimedItems = getLeaveItemsFromRequest(reqObj);
            const selectedApproved = [];

            claimedItems.forEach((it, idx) => {
              const chk = document.querySelector(`.allow-leave-chk[data-req-id="${reqId}"][data-item-idx="${idx}"]`);
              const dayInp = document.querySelector(`.allow-leave-days[data-req-id="${reqId}"][data-item-idx="${idx}"]`);
              if (chk && chk.checked) {
                const allowDays = dayInp ? parseFloat(dayInp.value) || 0 : it.days;
                if (allowDays > 0) {
                  selectedApproved.push({
                    code: it.code,
                    days: allowDays,
                    fromDate: it.fromDate,
                    toDate: it.toDate
                  });
                }
              }
            });

            if (!selectedApproved.length) {
              showToast("Select at least one leave kind to allow, or click Reject Entire Request.");
              return;
            }

            const deductMap = {};
            for (const item of selectedApproved) {
              deductMap[item.code] = (deductMap[item.code] || 0) + item.days;
            }

            if (emp) {
              for (const [code, needed] of Object.entries(deductMap)) {
                const avail = emp.balances[code] ?? 0;
                if (needed > avail) {
                  showToast(`Cannot allow ${needed}d of ${code}: ${emp.name} only has ${avail}d available.`);
                  return;
                }
              }
              for (const [code, needed] of Object.entries(deductMap)) {
                emp.balances[code] = (emp.balances[code] ?? 0) - needed;
              }
            }

            const totalAllowedDays = selectedApproved.reduce((s, it) => s + it.days, 0);
            const allowedSummary = selectedApproved.map((it) => `${it.code} (${it.days}d)`).join(" + ");
            const disallowedCodes = claimedItems
              .filter((c) => !selectedApproved.some((a) => a.code === c.code))
              .map((c) => c.code);

            reqObj.approvedItems = selectedApproved;
            reqObj.days = totalAllowedDays;
            reqObj.status = "APPROVED";
            const autoNote = disallowedCodes.length
              ? `Allowed: ${allowedSummary} (Disallowed: ${disallowedCodes.join(", ")})`
              : `Allowed: ${allowedSummary}`;
            reqObj.adminRemark = remark ? `${autoNote} — ${remark}` : autoNote;
            showToast(`Approved selected leave(s): ${allowedSummary}.`);
          }
        } else {
          reqObj.status = "REJECTED";
          reqObj.adminRemark = remark || "Rejected by Admin";
          showToast("Request marked Rejected.");
        }

        saveState(true);
        render();
      };
    });

    const facFilter = document.getElementById("adminFacilityFilter");
    if (facFilter) {
      renderConsolidatedTable();
      facFilter.onchange = renderConsolidatedTable;
    }

    const closeBalBtn = document.getElementById("closeBalanceEditorBtn");
    if (closeBalBtn) {
      closeBalBtn.onclick = () => {
        state.editingEmpBalanceId = null;
        saveState(false);
        render();
      };
    }

    const grantLeaveForm = document.getElementById("grantLeaveForm");
    if (grantLeaveForm) {
      grantLeaveForm.onsubmit = (e) => {
        e.preventDefault();
        const emp = state.employees.find((x) => x.id === state.editingEmpBalanceId);
        if (!emp) return;
        ensureEmployeeBalances(emp);
        const code = document.getElementById("grantLtCode").value;
        const addDays = parseFloat(document.getElementById("grantDays").value) || 0;
        const reason = document.getElementById("grantReason").value.trim();
        if (addDays <= 0 || !reason) {
          showToast("Enter valid days to add and administrative ground.");
          return;
        }
        emp.balances[code] = (emp.balances[code] ?? 0) + addDays;
        state.adminAdjustments.push({
          id: "adj-" + Date.now(),
          date: new Date().toISOString().slice(0, 10),
          empId: emp.id,
          empName: `${emp.name} (${emp.loginId})`,
          facility: emp.facility,
          actionType: "Admin Grant",
          leaveCode: code,
          delta: addDays,
          newBalance: emp.balances[code],
          reason
        });
        saveState(true);
        render();
        showToast(`Added +${addDays}d ${code} to ${emp.name}'s account.`);
      };
    }

    const directEditBalancesForm = document.getElementById("directEditBalancesForm");
    if (directEditBalancesForm) {
      directEditBalancesForm.onsubmit = (e) => {
        e.preventDefault();
        const emp = state.employees.find((x) => x.id === state.editingEmpBalanceId);
        if (!emp) return;
        ensureEmployeeBalances(emp);
        const reason = document.getElementById("directEditReason").value.trim();
        if (!reason) {
          showToast("Enter reason for manual balance edit.");
          return;
        }
        let changedCount = 0;
        directEditBalancesForm.querySelectorAll("[data-edit-lt]").forEach((inp) => {
          const code = inp.getAttribute("data-edit-lt");
          const newVal = parseFloat(inp.value);
          if (!isNaN(newVal) && newVal >= 0) {
            const oldVal = emp.balances[code] ?? 0;
            if (newVal !== oldVal) {
              emp.balances[code] = newVal;
              changedCount++;
              state.adminAdjustments.push({
                id: "adj-" + Date.now() + "-" + code,
                date: new Date().toISOString().slice(0, 10),
                empId: emp.id,
                empName: `${emp.name} (${emp.loginId})`,
                facility: emp.facility,
                actionType: "Manual Edit",
                leaveCode: code,
                delta: Math.round((newVal - oldVal) * 100) / 100,
                newBalance: newVal,
                reason
              });
            }
          }
        });
        saveState(changedCount > 0);
        render();
        showToast(changedCount ? `Updated ${changedCount} leave balance(s) for ${emp.name}.` : "No balance values were changed.");
      };
    }

    const addEmpForm = document.getElementById("addEmployeeForm");
    if (addEmpForm) {
      addEmpForm.onsubmit = (e) => {
        e.preventDefault();
        const name = document.getElementById("newEmpName").value.trim();
        const designation = document.getElementById("newEmpDesig").value.trim();
        const facility = document.getElementById("newEmpFacility").value;
        const loginId = document.getElementById("newEmpLoginId").value.trim();
        const password = document.getElementById("newEmpPassword").value;

        if (state.employees.some((emp) => emp.loginId.toLowerCase() === loginId.toLowerCase())) {
          showToast("An employee with this Login ID already exists.");
          return;
        }

        const balances = {};
        state.leaveTypes.forEach((lt) => {
          balances[lt.code] = lt.quota || 0;
        });

        state.employees.push({
          id: "emp-" + Date.now(),
          loginId,
          password,
          name,
          designation,
          facility,
          balances
        });
        saveState(true);
        render();
        showToast(`Employee ${name} added with ID ${loginId}.`);
      };
    }

    document.querySelectorAll("[data-del-emp]").forEach((btn) => {
      btn.onclick = () => {
        const empId = btn.getAttribute("data-del-emp");
        state.employees = state.employees.filter((e) => e.id !== empId);
        state.requests = state.requests.filter((r) => r.empId !== empId);
        if (state.editingEmpBalanceId === empId) state.editingEmpBalanceId = null;
        saveState(true);
        render();
        showToast("Employee record deleted.");
      };
    });

    const addFacForm = document.getElementById("addFacilityForm");
    if (addFacForm) {
      addFacForm.onsubmit = (e) => {
        e.preventDefault();
        const name = document.getElementById("newFacilityName").value.trim();
        if (!name) return;
        if (state.facilities.some((f) => f.toLowerCase() === name.toLowerCase())) {
          showToast("Facility already listed.");
          return;
        }
        state.facilities.push(name);
        saveState(true);
        render();
        showToast(`Added ${name}.`);
      };
    }

    document.querySelectorAll("[data-del-fac]").forEach((btn) => {
      btn.onclick = () => {
        const facName = btn.getAttribute("data-del-fac");
        if (state.facilities.length <= 1) {
          showToast("At least one facility must remain.");
          return;
        }
        state.facilities = state.facilities.filter((f) => f !== facName);
        saveState(true);
        render();
        showToast(`Removed ${facName}.`);
      };
    });

    const cloudConfigForm = document.getElementById("cloudConfigForm");
    if (cloudConfigForm) {
      cloudConfigForm.onsubmit = (e) => {
        e.preventDefault();
        const cfg = {
          apiKey: document.getElementById("cfgApiKey").value.trim(),
          projectId: document.getElementById("cfgProjectId").value.trim(),
          appId: document.getElementById("cfgAppId").value.trim(),
          docId: document.getElementById("cfgDocId").value.trim() || "health-block-bharmour-main"
        };
        localStorage.setItem(CLOUD_CFG_KEY, JSON.stringify(cfg));
        connectCloudSync(cfg);
        setTimeout(() => pushSharedToCloud(true), 500);
      };
    }

    const btnDisconnectCloud = document.getElementById("btnDisconnectCloud");
    if (btnDisconnectCloud) {
      btnDisconnectCloud.onclick = () => {
        localStorage.removeItem(CLOUD_CFG_KEY);
        connectCloudSync(null);
        render();
        showToast("Switched to local offline mode.");
      };
    }

    const btnBackupNow = document.getElementById("btnBackupNow");
    if (btnBackupNow) {
      btnBackupNow.onclick = () => {
        if (!cloudDocRef) {
          showToast("Connect Firebase Cloud Sync first or use Export JSON Backup.");
          return;
        }
        pushSharedToCloud(true);
      };
    }

    const btnExportJson = document.getElementById("btnExportJson");
    if (btnExportJson) {
      btnExportJson.onclick = () => {
        const backupObj = normalizeSharedData(state);
        backupObj.exportedAt = new Date().toISOString();
        const blob = new Blob([JSON.stringify(backupObj, null, 2)], { type: "application/json" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = `bharmour-leave-backup-${new Date().toISOString().slice(0, 10)}.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast("JSON backup downloaded.");
      };
    }

    const importJsonInput = document.getElementById("importJsonInput");
    if (importJsonInput) {
      importJsonInput.onchange = (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const parsed = JSON.parse(String(reader.result || "{}"));
            const norm = normalizeSharedData(parsed);
            state.office = norm.office;
            state.facilities = norm.facilities;
            state.leaveTypes = norm.leaveTypes;
            state.employees = norm.employees;
            state.requests = norm.requests;
            state.adminAdjustments = norm.adminAdjustments;
            saveState(true, true);
            render();
            showToast("Backup restored from JSON.");
          } catch (err) {
            showToast("Invalid JSON backup file.");
          }
        };
        reader.readAsText(file);
      };
    }

    const addLtForm = document.getElementById("addLeaveTypeForm");
    if (addLtForm) {
      addLtForm.onsubmit = (e) => {
        e.preventDefault();
        const code = document.getElementById("newLtCode").value.trim().toUpperCase();
        const name = document.getElementById("newLtName").value.trim();
        const quota = parseInt(document.getElementById("newLtQuota").value, 10) || 0;
        if (!code || !name) return;
        if (state.leaveTypes.some((l) => l.code === code)) {
          showToast("Leave code already exists.");
          return;
        }
        state.leaveTypes.push({ id: code, code, name, quota, isCpl: false });
        state.employees.forEach((emp) => {
          ensureEmployeeBalances(emp);
          emp.balances[code] = quota;
        });
        saveState(true);
        render();
        showToast(`Added leave type ${code} (${quota} days) for all staff.`);
      };
    }

    const officeForm = document.getElementById("officeSettingsForm");
    if (officeForm) {
      officeForm.onsubmit = (e) => {
        e.preventDefault();
        state.office.institutionName = document.getElementById("cfgInstName").value.trim() || state.office.institutionName;
        state.office.controllingOfficer = document.getElementById("cfgOfficer").value.trim() || state.office.controllingOfficer;
        const newPin = document.getElementById("cfgAdminPin").value.trim();
        if (newPin.length >= 4) {
          state.office.adminPin = newPin;
        } else {
          showToast("Admin PIN should be at least 4 characters.");
          return;
        }
        saveState(true);
        render();
        showToast("Admin & office settings saved.");
      };
    }
  }

  function wireTabClicks() {
    document.querySelectorAll("[data-tab]").forEach((btn) => {
      btn.onclick = () => {
        state.activeTab = btn.getAttribute("data-tab");
        saveState(false);
        render();
      };
    });
  }

  function escapeHtml(str) {
    return String(str ?? "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&#39;");
  }

  function render() {
    renderHeader();
    const root = document.getElementById("appRoot");
    const mobNav = document.getElementById("mobileNav");

    if (!state.session) {
      renderAuthScreen(root, mobNav);
      return;
    }

    if (state.session.role === "ADMIN") {
      renderAdminPortal(root, mobNav);
    } else {
      renderEmployeePortal(root, mobNav);
    }
  }

  render();
  const initialCloudCfg = getSavedCloudConfig();
  if (initialCloudCfg) {
    connectCloudSync(initialCloudCfg);
  }
</script>
</body>
</html>
"""

with open("bharmour-leave-portal-v4.html", "w", encoding="utf-8") as f:
    f.write(html_v4)

print("Wrote bharmour-leave-portal-v4.html successfully.")
