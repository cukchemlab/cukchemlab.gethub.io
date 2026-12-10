<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#123b35">
  <title>Chemical Request Portal | Central University of Karnataka</title>
  <style>
    :root {
      --green: #123b35;
      --green-light: #eaf3ef;
      --gold: #d3a643;
      --ink: #1d2926;
      --muted: #64716d;
      --line: #dce4e0;
      --paper: #fff;
      --page: #f4f7f5;
      --warning: #fff6df;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--page);
      color: var(--ink);
      font: 16px/1.5 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    header {
      color: white;
      background: var(--green);
      border-bottom: 5px solid var(--gold);
      padding: 28px max(20px, calc((100% - 1120px) / 2));
    }
    .university { font-size: .9rem; letter-spacing: .04em; opacity: .9; }
    h1 { margin: 8px 0 4px; font-size: clamp(1.7rem, 4vw, 2.5rem); line-height: 1.15; }
    header p { margin: 8px 0 0; color: #e3eeea; }
    main { max-width: 1120px; margin: 28px auto; padding: 0 20px 48px; }
    .notice {
      background: var(--warning);
      border: 1px solid #ecd693;
      border-radius: 10px;
      padding: 13px 16px;
      margin-bottom: 20px;
    }
    .notice strong { display: block; margin-bottom: 2px; }
    .layout { display: grid; grid-template-columns: minmax(0, 1fr) 300px; gap: 20px; align-items: start; }
    .card {
      background: var(--paper);
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 22px;
      box-shadow: 0 3px 14px #14392d0b;
      margin-bottom: 18px;
    }
    h2 { font-size: 1.2rem; margin: 0 0 16px; color: var(--green); }
    h3 { font-size: 1rem; margin: 0 0 8px; }
    .grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
    label { display: block; font-size: .9rem; font-weight: 650; margin-bottom: 6px; }
    input, select, textarea {
      width: 100%;
      padding: 10px 11px;
      border: 1px solid #cbd6d1;
      border-radius: 7px;
      color: var(--ink);
      background: white;
      font: inherit;
    }
    input:focus, select:focus, textarea:focus { outline: 3px solid #d5e9e1; border-color: #347b66; }
    textarea { min-height: 84px; resize: vertical; }
    .field { min-width: 0; }
    .help, .muted { color: var(--muted); font-size: .84rem; }
    .help { margin: 5px 0 0; }
    .chem-row {
      display: grid;
      grid-template-columns: 1.5fr .8fr .8fr 1.1fr auto;
      gap: 9px;
      align-items: end;
      padding: 12px 0;
      border-bottom: 1px solid var(--line);
    }
    .chem-row:last-child { border-bottom: 0; }
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      border: 0;
      border-radius: 7px;
      padding: 10px 15px;
      min-height: 42px;
      font: inherit;
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
    }
    .primary { background: var(--green); color: white; }
    .secondary { background: var(--green-light); color: var(--green); }
    .remove { background: #fbecec; color: #8d2929; padding: 9px 11px; }
    .actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 18px; }
    .sidebar { position: sticky; top: 16px; }
    .contact {
      padding: 12px 0;
      border-top: 1px solid var(--line);
    }
    .contact:first-of-type { border-top: 0; padding-top: 0; }
    .contact p { margin: 3px 0; }
    .tag {
      display: inline-block;
      margin-top: 5px;
      border-radius: 999px;
      background: #fff3d4;
      color: #6a5016;
      padding: 3px 8px;
      font-size: .75rem;
      font-weight: 700;
    }
    .check { display: flex; gap: 10px; align-items: flex-start; margin-top: 12px; }
    .check input { width: auto; margin-top: 5px; }
    .check label { font-weight: 450; margin: 0; }
    footer { color: var(--muted); text-align: center; padding: 20px; font-size: .85rem; }
    .status { margin-top: 12px; color: var(--green); font-weight: 650; }
    @media (max-width: 850px) {
      .layout { grid-template-columns: 1fr; }
      .sidebar { position: static; }
    }
    @media (max-width: 640px) {
      .grid { grid-template-columns: 1fr; }
      .chem-row { grid-template-columns: 1fr 1fr; }
      .chem-row .field:first-child, .chem-row .field:last-of-type { grid-column: 1 / -1; }
      .chem-row .remove { grid-column: 2; justify-self: end; }
      .card { padding: 17px; }
    }
    @media print {
      body { background: white; }
      header { padding: 18px; }
      main { margin: 12px auto; }
      .layout { display: block; }
      .sidebar, .actions, .notice, .remove, #addChemical { display: none !important; }
      .card { box-shadow: none; break-inside: avoid; }
      input, select, textarea { border-color: #aaa; }
    }
  </style>
</head>
<body>
  <header>
    <div class="university">CENTRAL UNIVERSITY OF KARNATAKA · KALABURAGI</div>
    <h1>Chemical Request Portal</h1>
    <p>Request chemicals for teaching, laboratory, and approved research activities.</p>
  </header>

  <main>
    <div class="notice">
      <strong>Prototype notice</strong>
      Contact names and approval routing must be confirmed by the University before this page is used for official requests.
      This browser-only version does not submit or store requests on a university server.
    </div>

    <div class="layout">
      <form id="requestForm">
        <section class="card">
          <h2>1. Requester and department</h2>
          <div class="grid">
            <div class="field">
              <label for="requester">Requester name *</label>
              <input id="requester" name="requester" required autocomplete="name">
            </div>
            <div class="field">
              <label for="email">University email *</label>
              <input id="email" name="email" type="email" required autocomplete="email">
            </div>
            <div class="field">
              <label for="designation">Designation / role *</label>
              <input id="designation" name="designation" required placeholder="Faculty, research scholar, student, staff">
            </div>
            <div class="field">
              <label for="department">Department / School *</label>
              <input id="department" name="department" required placeholder="Enter your department">
            </div>
            <div class="field">
              <label for="lab">Laboratory / facility *</label>
              <input id="lab" name="lab" required>
            </div>
            <div class="field">
              <label for="project">Course, project, or grant (if applicable)</label>
              <input id="project" name="project">
            </div>
          </div>
        </section>

        <section class="card">
          <h2>2. Chemical details</h2>
          <p class="muted">Add one row per chemical. Include the preferred grade and package size where known.</p>
          <div id="chemicalRows"></div>
          <button class="btn secondary" type="button" id="addChemical">+ Add chemical</button>
          <div class="grid" style="margin-top:16px">
            <div class="field">
              <label for="purpose">Purpose and intended use *</label>
              <textarea id="purpose" name="purpose" required></textarea>
            </div>
            <div class="field">
              <label for="storage">Storage / handling notes</label>
              <textarea id="storage" name="storage" placeholder="Storage conditions, compatibility, or special handling needs"></textarea>
            </div>
          </div>
          <div class="check">
            <input id="sds" name="sds" type="checkbox" required>
            <label for="sds">I will review the current Safety Data Sheet (SDS) and follow applicable university safety, storage, and disposal procedures. *</label>
          </div>
        </section>

        <section class="card">
          <h2>3. Approval contacts</h2>
          <p class="muted">Confirm the correct approvers with your department. These fields are editable for this request.</p>
          <div class="grid">
            <div class="field">
              <label for="hod">Department Head / HoD name *</label>
              <input id="hod" name="hod" required placeholder="Enter confirmed Head / HoD name">
            </div>
            <div class="field">
              <label for="hodEmail">Department Head / HoD email</label>
              <input id="hodEmail" name="hodEmail" type="email">
            </div>
            <div class="field">
              <label for="incharge">Laboratory In-charge name *</label>
              <input id="incharge" name="incharge" required placeholder="Enter confirmed Lab In-charge name">
            </div>
            <div class="field">
              <label for="inchargeEmail">Laboratory In-charge email</label>
              <input id="inchargeEmail" name="inchargeEmail" type="email">
            </div>
          </div>
          <div class="grid" style="margin-top:14px">
            <div class="field">
              <label for="hodApproval">Head / HoD approval reference</label>
              <input id="hodApproval" name="hodApproval" placeholder="Approval date, reference, or pending">
            </div>
            <div class="field">
              <label for="labApproval">Lab In-charge approval reference</label>
              <input id="labApproval" name="labApproval" placeholder="Approval date, reference, or pending">
            </div>
          </div>
        </section>

        <section class="card">
          <h2>4. Delivery and declaration</h2>
          <div class="grid">
            <div class="field">
              <label for="neededBy">Required by</label>
              <input id="neededBy" name="neededBy" type="date">
            </div>
            <div class="field">
              <label for="location">Delivery / receiving location *</label>
              <input id="location" name="location" required>
            </div>
          </div>
          <div class="check">
            <input id="declaration" name="declaration" type="checkbox" required>
            <label for="declaration">I confirm this request is for authorized university work, quantities are justified, and chemicals will be handled and stored by trained personnel. *</label>
          </div>
          <div class="actions">
            <button class="btn primary" type="submit">Download request</button>
            <button class="btn secondary" type="button" id="printButton">Print / Save as PDF</button>
            <button class="btn secondary" type="reset">Clear form</button>
          </div>
          <div id="status" class="status" role="status" aria-live="polite"></div>
        </section>
      </form>

      <aside class="sidebar">
        <section class="card">
          <h2>Approval contacts</h2>
          <div class="contact">
            <h3>Chemistry Department</h3>
            <p><strong>Reported HoD:</strong> Prof. Pallepogu Raghavaiah</p>
            <p><a href="mailto:raghavaiahp@cuk.ac.in">raghavaiahp@cuk.ac.in</a></p>
            <span class="tag">Verify before use</span>
          </div>
          <div class="contact">
            <h3>Other department heads</h3>
            <p class="muted">Add confirmed names and official contact details after checking with each department.</p>
          </div>
          <div class="contact">
            <h3>Laboratory in-charges</h3>
            <p class="muted">No verified university-wide roster is included in this prototype. Confirm the in-charge for the relevant laboratory.</p>
          </div>
        </section>
        <section class="card">
          <h2>Before submitting</h2>
          <ul class="muted" style="padding-left:20px;margin-bottom:0">
            <li>Check the chemical name, grade, quantity, and package size.</li>
            <li>Include SDS and safety information through the approved university process.</li>
            <li>Obtain required departmental and laboratory approvals.</li>
            <li>Follow current procurement, storage, and disposal procedures.</li>
          </ul>
        </section>
      </aside>
    </div>
  </main>

  <footer>Central University of Karnataka · Chemical Request Portal prototype</footer>

  <script>
    const rows = document.getElementById("chemicalRows");

    function addChemical() {
      const row = document.createElement("div");
      row.className = "chem-row";
      row.innerHTML = `
        <div class="field">
          <label>Chemical name *</label>
          <input name="chemicalName" required placeholder="Name / CAS number">
        </div>
        <div class="field">
          <label>Quantity *</label>
          <input name="quantity" required placeholder="e.g. 500">
        </div>
        <div class="field">
          <label>Unit *</label>
          <select name="unit" required>
            <option value="">Select</option>
            <option>g</option><option>kg</option><option>mL</option><option>L</option>
            <option>package</option><option>other</option>
          </select>
        </div>
        <div class="field">
          <label>Grade / pack size</label>
          <input name="grade" placeholder="e.g. AR, 500 g">
        </div>
        <button class="btn remove" type="button" aria-label="Remove chemical">Remove</button>
      `;
      row.querySelector(".remove").addEventListener("click", () => {
        if (rows.children.length > 1) row.remove();
        else row.querySelectorAll("input").forEach(input => input.value = "");
      });
      rows.appendChild(row);
    }

    addChemical();
    document.getElementById("addChemical").addEventListener("click", addChemical);
    document.getElementById("printButton").addEventListener("click", () => window.print());

    document.getElementById("requestForm").addEventListener("submit", event => {
      event.preventDefault();
      const form = event.currentTarget;
      if (!form.reportValidity()) return;

      const data = Object.fromEntries(new FormData(form).entries());
      data.chemicals = [...rows.querySelectorAll(".chem-row")].map(row => ({
        name: row.querySelector('[name="chemicalName"]').value,
        quantity: row.querySelector('[name="quantity"]').value,
        unit: row.querySelector('[name="unit"]').value,
        gradeOrPackSize: row.querySelector('[name="grade"]').value
      }));
      data.sdsAcknowledged = form.sds.checked;
      data.declarationAccepted = form.declaration.checked;
      data.generatedAt = new Date().toISOString();

      const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
      const link = document.createElement("a");
      link.href = URL.createObjectURL(blob);
      link.download = "cuk-chemical-request.json";
      link.click();
      URL.revokeObjectURL(link.href);
      document.getElementById("status").textContent =
        "Request downloaded. Submit it through the University's approved process.";
    });

    document.getElementById("requestForm").addEventListener("reset", () => {
      setTimeout(() => {
        rows.innerHTML = "";
        addChemical();
        document.getElementById("status").textContent = "";
      }, 0);
    });
  </script>
</body>
</html>
