/* Prescription logo patch: faded caduceus in the centre + theme-coloured header logo.
   Needs assets/branding/medical-caduceus.png (transparent PNG). */
(function () {
  var st = document.createElement("style");
  st.textContent =
    "#rx .rx-logo{display:block;width:62px;height:62px;background:var(--a);mix-blend-mode:normal;" +
    "-webkit-mask:url(assets/branding/medical-caduceus.png) center/contain no-repeat;" +
    "mask:url(assets/branding/medical-caduceus.png) center/contain no-repeat}" +
    ".prescription-right{position:relative}" +
    ".prescription-right .watermark,#rx .prescription-right .watermark{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:60%;height:auto;opacity:.06;z-index:0;pointer-events:none;aspect-ratio:1}" +
    "#rx .prescription-right .watermark .rx-logo{display:block;width:100%;height:100%;background:var(--p)}" +
    ".sw .sw-label.table-label{margin-top:9px}" +
    "#rx.medicine-table-design .rt{padding:10px 12px;border:1.5px solid var(--p);border-radius:12px}" +
    "#rx.medicine-table-design .medicine-table-grid{margin-top:12px;border:1px solid var(--a);border-radius:9px;overflow:hidden;background:#fff}" +
    "#rx.medicine-table-design .medicine-table-head,#rx.medicine-table-design .medicine-table-row{display:grid;grid-template-columns:44px minmax(0,1.35fr) minmax(0,1fr);gap:0}" +
    "#rx.medicine-table-design .medicine-table-head{background:var(--p);color:#fff;font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.04em}" +
    "#rx.medicine-table-design .medicine-table-head span{padding:7px 8px}" +
    "#rx.medicine-table-design .medicine-table-row{margin:0;border-top:1px solid color-mix(in srgb,var(--a) 30%,#fff);min-height:48px}" +
    "#rx.medicine-table-design .medicine-table-row>*{min-width:0;padding:8px}" +
    "#rx.medicine-table-design .medicine-table-medicine{display:contents}" +
    "#rx.medicine-table-design .medicine-number{font-weight:700;color:var(--a);text-align:center}" +
    "#rx.medicine-table-design .medicine-name{font-weight:600}" +
    "#rx.medicine-table-design .medicine-table-notes{grid-column:3;margin:0;font-size:12px}" +
    "#rx.medicine-table-design .medicine-table-title{display:block;border-bottom:0;margin-bottom:2px}" +
    "#rx.medicine-table-design .ad{margin-top:14px}";
  document.head.appendChild(st);

  function decoratePicker() {
    var picker = document.querySelector("#sw");
    if (!picker) return;
    var buttons = Array.prototype.slice.call(picker.querySelectorAll("button[data-i]"));
    var intro = picker.previousElementSibling;
    if (intro && intro.classList.contains("hint")) {
      intro.textContent = "Choose from 10 classic letterhead designs or 10 medicine table designs. Each template keeps your clinical content editable and print-ready.";
    }
    var firstLabel = picker.querySelector(".sw-label:not(.table-label)");
    if (firstLabel) firstLabel.textContent = "10 classic letterhead designs";
    var oldTableLabel = picker.querySelector(".table-label");
    if (oldTableLabel) oldTableLabel.remove();
    if (buttons.length > 10) {
      var tableLabel = document.createElement("div");
      tableLabel.className = "sw-label table-label";
      tableLabel.textContent = "10 medicine table designs";
      picker.insertBefore(tableLabel, buttons[10]);
    }
    var letterheadNames = buttons.slice(0, 10).map(function (button) {
      var small = button.querySelector("small");
      if (!small) return "Design";
      if (!button.dataset.designBase) button.dataset.designBase = small.textContent;
      return button.dataset.designBase;
    });
    buttons.forEach(function (button, index) {
      var small = button.querySelector("small");
      if (!small) return;
      var baseName = index < 10 ? letterheadNames[index] : (letterheadNames[index - 10] || small.textContent);
      if (index >= 10 && buttons[index - 10]) button.style.background = buttons[index - 10].style.background;
      var family = index < 10 ? "Letterhead" : "Medicine table";
      small.textContent = family + " " + (index % 10 + 1) + " · " + baseName;
      button.title = family + " design " + (index % 10 + 1) + ": " + baseName;
      button.setAttribute("aria-label", family + " design " + (index % 10 + 1) + ": " + baseName);
    });
  }

  function decorateLibrary() {
    var library = document.querySelector(".design-library");
    var links = library && library.querySelector(".design-links");
    if (!library || !links) return;
    var title = library.querySelector("h3");
    var description = library.querySelector(".design-library-head p");
    if (title) title.textContent = "20 prescription design references";
    if (description) description.textContent = "The two supplied 10-page sets are available for offline reference.";
    links.classList.remove("single");
    links.innerHTML =
      '<div class="design-link"><span><strong>Classic letterhead</strong><br><span>10 supplied designs</span></span><span class="design-actions"><a class="design-action" href="assets/prescription-designs/Prescription_10_Designs_DR_UsamaMuslim.pdf" target="_blank" rel="noopener">Open ↗</a><a class="design-action" href="assets/prescription-designs/Prescription_10_Designs_DR_UsamaMuslim.pdf" download>Save</a></span></div>' +
      '<div class="design-link"><span><strong>Medicine tables</strong><br><span>10 supplied Easy v2 designs</span></span><span class="design-actions"><a class="design-action" href="assets/prescription-designs/Prescription_10_Designs_v2_Easy_DR_UsamaMuslim.pdf" target="_blank" rel="noopener">Open ↗</a><a class="design-action" href="assets/prescription-designs/Prescription_10_Designs_v2_Easy_DR_UsamaMuslim.pdf" download>Save</a></span></div>';
  }

  function decoratePrescription() {
    var sheet = document.querySelector("#rx");
    if (!sheet) return;
    var selected = document.querySelector("#sw button.on");
    var index = selected ? Number(selected.dataset.i) : 0;
    var tableDesign = index >= 10;
    sheet.classList.toggle("classic-letterhead-design", !tableDesign);
    sheet.classList.toggle("medicine-table-design", tableDesign);
    if (!tableDesign) return;
    var right = sheet.querySelector(".rt");
    if (!right) return;
    var rows = Array.prototype.slice.call(right.children).filter(function (el) {
      return el.classList.contains("m");
    });
    if (!rows.length) return;
    var anchor = rows[0];
    var grid = document.createElement("div");
    grid.className = "medicine-table-grid";
    var head = document.createElement("div");
    head.className = "medicine-table-head";
    head.innerHTML = "<span>No.</span><span>Medicine</span><span>Directions / notes</span>";
    grid.appendChild(head);
    rows.forEach(function (row, position) {
      row.classList.add("medicine-table-row");
      var english = row.querySelector(".e");
      if (english) {
        var raw = english.textContent.trim();
        var match = raw.match(/^\\s*(\\d+)\\.\\s*(.*)$/);
        var name = match ? match[2] : raw;
        english.textContent = "";
        english.className = "e medicine-table-medicine";
        var number = document.createElement("span");
        number.className = "medicine-number";
        number.textContent = match ? match[1] : String(position + 1);
        var label = document.createElement("span");
        label.className = "medicine-name";
        label.textContent = name;
        english.appendChild(number);
        english.appendChild(label);
      }
      var urdu = row.querySelector(".u");
      if (urdu) urdu.classList.add("medicine-table-notes");
      grid.appendChild(row);
    });
    var title = right.querySelector(".tx");
    if (title) {
      title.textContent = "Medicines";
      title.classList.add("medicine-table-title");
    }
    right.insertBefore(grid, anchor);
  }

  var original = window.rx;
  window.rx = function () {
    original();
    decoratePicker();
    decorateLibrary();
    document.querySelectorAll("#rx .rt").forEach(function (el) {
      el.classList.add("prescription-right");
    });
    document.querySelectorAll("#rx .wm").forEach(function (el) {
      el.classList.add("watermark");
      var right = document.querySelector("#rx .prescription-right");
      if (right && !right.contains(el)) {
        right.insertBefore(el, right.firstChild);
      }
    });
    decoratePrescription();
    document.querySelectorAll("#rx img.rx-logo").forEach(function (img) {
      var s = document.createElement("span");
      s.className = "rx-logo";
      s.setAttribute("role", "img");
      s.setAttribute("aria-label", "Caduceus");
      img.replaceWith(s);
    });
  };
  setTimeout(function () {
    decoratePicker();
    decorateLibrary();
  }, 0);
})();

/* MediAssist replacement medicine workflow. The cards retain the existing
   .med field contract consumed by safety review and prescription printing. */
(function () {
  "use strict";

  var t3 = document.getElementById("t3");
  if (!t3) return;

  var fallbackCatalog = [
    { name: "Paracetamol", aliases: ["Panadol", "Calpol", "Tylenol"], strengths: ["500 mg", "650 mg", "120 mg/5 ml"], forms: ["Tablet", "Syrup", "Suspension"], routes: ["po"] },
    { name: "Amoxicillin", aliases: ["Amoxil", "Moxatag"], strengths: ["250 mg", "500 mg", "125 mg/5 ml"], forms: ["Capsule", "Tablet", "Suspension"], routes: ["po"] },
    { name: "Amoxicillin + Clavulanic Acid", aliases: ["Augmentin", "Co-amoxiclav"], strengths: ["375 mg", "625 mg", "1.2 g", "457 mg/5 ml"], forms: ["Tablet", "Injection", "Suspension"], routes: ["po", "iv"] },
    { name: "Azithromycin", aliases: ["Zithromax", "Azi-Once"], strengths: ["250 mg", "500 mg", "200 mg/5 ml"], forms: ["Tablet", "Capsule", "Suspension"], routes: ["po"] },
    { name: "Diclofenac", aliases: ["Voltral", "Voltaren", "Cataflam"], strengths: ["25 mg", "50 mg", "75 mg", "100 mg"], forms: ["Tablet", "Injection", "Suppository", "Gel"], routes: ["po", "im", "pr", "topical"] },
    { name: "Mefenamic Acid", aliases: ["Ponstan"], strengths: ["250 mg", "500 mg"], forms: ["Tablet", "Capsule", "Suspension"], routes: ["po"] },
    { name: "Omeprazole", aliases: ["Losec", "Omez"], strengths: ["10 mg", "20 mg", "40 mg"], forms: ["Capsule", "Tablet", "Injection"], routes: ["po", "iv"] },
    { name: "Pantoprazole", aliases: ["Protonix", "Pantoloc"], strengths: ["20 mg", "40 mg"], forms: ["Tablet", "Injection"], routes: ["po", "iv"] },
    { name: "Metformin", aliases: ["Glucophage", "Siofor"], strengths: ["500 mg", "850 mg", "1000 mg"], forms: ["Tablet", "Extended-release tablet"], routes: ["po"] },
    { name: "Valsartan", aliases: ["Diovan"], strengths: ["40 mg", "80 mg", "160 mg", "320 mg"], forms: ["Tablet"], routes: ["po"] },
    { name: "Valproic Acid", aliases: ["Depakene", "Epilim"], strengths: ["200 mg", "300 mg", "500 mg"], forms: ["Tablet", "Capsule", "Syrup"], routes: ["po"] },
    { name: "Vancomycin", aliases: ["Vancocin"], strengths: ["500 mg", "1 g"], forms: ["Injection", "Capsule"], routes: ["iv", "po"] },
    { name: "Amlodipine", aliases: ["Norvasc", "Amlocard"], strengths: ["2.5 mg", "5 mg", "10 mg"], forms: ["Tablet"], routes: ["po"] },
    { name: "Atorvastatin", aliases: ["Lipitor", "Atorva"], strengths: ["10 mg", "20 mg", "40 mg", "80 mg"], forms: ["Tablet"], routes: ["po"] },
    { name: "Cefixime", aliases: ["Suprax", "Cefspan"], strengths: ["100 mg", "200 mg", "400 mg"], forms: ["Tablet", "Capsule", "Suspension"], routes: ["po"] },
    { name: "Ceftriaxone", aliases: ["Rocephin"], strengths: ["500 mg", "1 g", "2 g"], forms: ["Injection"], routes: ["iv"] },
    { name: "Ciprofloxacin", aliases: ["Cipro", "Ciprobay"], strengths: ["250 mg", "500 mg", "750 mg"], forms: ["Tablet", "Infusion"], routes: ["po", "iv"] },
    { name: "Metronidazole", aliases: ["Flagyl", "Metro"], strengths: ["200 mg", "400 mg", "500 mg"], forms: ["Tablet", "Suspension", "Infusion"], routes: ["po", "iv"] },
    { name: "Doxycycline", aliases: ["Vibramycin"], strengths: ["100 mg"], forms: ["Capsule", "Tablet"], routes: ["po"] },
    { name: "Aspirin", aliases: [], strengths: ["75 mg", "300 mg"], forms: ["Tablet"], routes: ["po"] }
  ];

  var css = document.createElement("style");
  css.textContent = [
    "#t3 .mediassist-builder{--ma-ink:#17343a;--ma-teal:#087e78;--ma-gold:#e3ad3a;--ma-mist:#eef6f4;background:linear-gradient(145deg,#f9fcfb 0%,#eef6f4 100%);border:1px solid #cfe0de;border-radius:18px;padding:22px;box-shadow:0 14px 36px #17343a12}",
    "#t3 .ma-builder-head{display:flex;align-items:flex-start;justify-content:space-between;gap:18px;margin-bottom:20px}",
    "#t3 .ma-kicker{font-size:11px;text-transform:uppercase;letter-spacing:.15em;color:#9a6b16;font-weight:700;margin:0 0 5px}",
    "#t3 .ma-builder-head h2{font-family:'Libre Baskerville',serif;color:var(--ma-ink);font-size:24px;margin:0 0 5px}",
    "#t3 .ma-builder-head p{color:#5c7479;margin:0;font-size:14px}",
    "#t3 .ma-mark{width:46px;height:46px;border:1px solid #e4c982;border-radius:14px;background:#fff9e9;color:#8d6516;display:grid;place-items:center;font:700 20px Georgia;flex:none}",
    "#t3 .ma-label{display:block;font-size:13px;font-weight:700;color:var(--ma-ink);margin:0 0 6px}",
    "#t3 .ma-search-shell{position:relative;margin-bottom:18px}",
    "#t3 .ma-search-shell input{border:2px solid var(--ma-gold);min-height:55px;border-radius:13px;background:#fff;font-size:16px;padding:13px 15px;box-shadow:0 5px 14px #8a651415}",
    "#t3 .ma-search-shell input:focus{outline:3px solid #f3d98b;border-color:#c79121}",
    "#t3 .ma-suggestions{display:none;position:absolute;z-index:8;top:calc(100% + 6px);left:0;right:0;max-height:286px;overflow:auto;background:#fff;border:1px solid #d4e2e0;border-radius:12px;box-shadow:0 14px 30px #17343a24;padding:5px}",
    "#t3 .ma-suggestion{display:block;width:100%;text-align:left;background:#fff;color:var(--ma-ink);border-radius:9px;padding:10px 12px;min-height:0;border-bottom:1px solid #edf3f2}",
    "#t3 .ma-suggestion:hover,#t3 .ma-suggestion.active{background:#e7f4f1}",
    "#t3 .ma-suggestion strong{display:block;color:var(--ma-teal);font-size:14px}",
    "#t3 .ma-suggestion small{display:block;color:#70858a;margin-top:2px;font-size:12px}",
    "#t3 .ma-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:13px;margin-bottom:14px}",
    "#t3 .ma-field{min-width:0}",
    "#t3 .ma-grid input,#t3 .ma-grid select,#t3 .ma-duration input,#t3 .ma-duration select,#t3 .ma-meal select,#t3 .ma-advanced input{background:#fff;min-height:43px;border:1px solid #cbdcda;border-radius:10px;font-size:14px;padding:9px 10px}",
    "#t3 .ma-grid input:focus,#t3 .ma-grid select:focus,#t3 .ma-duration input:focus,#t3 .ma-duration select:focus,#t3 .ma-meal select:focus,#t3 .ma-advanced input:focus{outline:2px solid #f1ce70;border-color:#bd8b22}",
    "#t3 .ma-duration{display:grid;grid-template-columns:100px 160px;gap:10px;max-width:390px;margin-bottom:14px}",
    "#t3 .ma-meal{max-width:360px;margin-bottom:16px}",
    "#t3 .ma-advanced{border-top:1px solid #dce9e7;padding-top:10px;margin:4px 0 14px}",
    "#t3 .ma-advanced summary{cursor:pointer;color:var(--ma-teal);font-size:14px;font-weight:700}",
    "#t3 .ma-advanced[open] summary{margin-bottom:10px}",
    "#t3 .ma-notice{display:flex;gap:10px;align-items:flex-start;background:#fff8e5;border:1px solid #ead28e;border-radius:11px;padding:11px 13px;color:#765616;font-size:13px;margin-bottom:15px}",
    "#t3 .ma-notice b{color:#9a6b16}",
    "#t3 .ma-actions{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:21px}",
    "#t3 .ma-actions button{min-height:42px;border-radius:10px;font-size:14px}",
    "#t3 .ma-add{background:var(--ma-teal);color:#fff;box-shadow:0 5px 12px #087e7830}",
    "#t3 .ma-manual{background:#fff4d7;color:#79570f;border:1px solid #e8ce88}",
    "#t3 .ma-selected{border-top:1px solid #d5e3e1;padding-top:17px}",
    "#t3 .ma-selected-head{display:flex;align-items:end;justify-content:space-between;gap:12px;margin-bottom:8px}",
    "#t3 .ma-selected h3{color:var(--ma-ink);font-family:'Libre Baskerville',serif;font-size:18px;margin:0}",
    "#t3 .ma-selected-count{font-size:12px;color:#6d8287}",
    "#t3 .ma-empty{border:1px dashed #b9ceca;border-radius:12px;padding:16px;color:#6c8185;font-size:13px;background:#ffffff88}",
    "#t3 .ma-card{background:#fff;border:1px solid #d5e3e1;border-radius:13px;padding:14px;margin-top:10px;box-shadow:0 5px 13px #17343a0b}",
    "#t3 .ma-card-head{display:flex;align-items:flex-start;justify-content:space-between;gap:12px}",
    "#t3 .ma-card h4{color:var(--ma-teal);font-size:16px;margin:0 0 5px}",
    "#t3 .ma-card p{margin:3px 0;color:#536d72;font-size:13px}",
    "#t3 .ma-card-actions{display:flex;gap:6px;flex:none}",
    "#t3 .ma-card-actions button{min-height:31px;padding:0 9px;font-size:12px;border-radius:8px}",
    "#t3 .ma-edit{background:#edf6f5;color:var(--ma-teal)}",
    "#t3 .ma-remove{background:#fff0ef;color:#a63730}",
    "#t3 .ma-card-note{color:#8b6819!important;font-size:12px!important;margin-top:8px!important}",
    "#t3 .ma-safety-enhanced{margin-top:18px}",
    "#t3 .safety-patient-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px;margin:16px 0}",
    "#t3 .safety-patient-grid label{display:block;font-size:13px;font-weight:700;color:#17343a;margin:0 0 5px}",
    "#t3 .safety-patient-grid input,#t3 .safety-patient-grid select{width:100%;min-height:42px;padding:9px 10px;border:1px solid #cbdcda;border-radius:9px;background:#fff;color:#17343a}",
    "#t3 .safety-patient-grid input:focus,#t3 .safety-patient-grid select:focus{outline:2px solid #f1ce70;border-color:#bd8b22}",
    "#t3 .ma-safety-check{background:#087e78;color:#fff!important}",
    "#t3 .ma-safety-ai{background:#e9efff;color:#294f9c!important}",
    "#t3 .ma-safety-disclaimer{font-size:12px;color:#6d8287;line-height:1.55;border-top:1px solid #dce9e7;margin:16px 0 0;padding-top:12px}",
    "@media(max-width:650px){#t3 .ma-grid{grid-template-columns:repeat(2,minmax(0,1fr))}#t3 .ma-builder-head h2{font-size:21px}}",
    "@media(max-width:650px){#t3 .safety-patient-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}",
    "@media(max-width:430px){#t3 .mediassist-builder{padding:15px}#t3 .ma-grid{grid-template-columns:1fr}#t3 .ma-duration{grid-template-columns:1fr 1fr}#t3 .ma-builder-head{gap:10px}#t3 .safety-patient-grid{grid-template-columns:1fr}}"
  ].join("");
  document.head.appendChild(css);

  t3.innerHTML = '<div class="mediassist-builder">' +
    '<div class="ma-builder-head"><div><p class="ma-kicker">MediAssist AI · prescribing workspace</p><h2>Medical prescription</h2><p>Search a generic or brand name, confirm the formulation, then build a reviewable prescription.</p></div><div class="ma-mark" aria-hidden="true">Rx</div></div>' +
    '<div class="ma-search-shell"><label class="ma-label" for="maMedicineSearch">Medicine / generic or brand name</label><input id="maMedicineSearch" type="text" placeholder="Search a medicine or type a manual entry…" autocomplete="off" role="combobox" aria-autocomplete="list" aria-controls="maSuggestions" aria-expanded="false"><div id="maSuggestions" class="ma-suggestions" role="listbox"></div></div>' +
    '<div class="ma-grid"><div class="ma-field"><label class="ma-label" for="maStrength">Strength</label><select id="maStrength"><option value="">Select strength</option></select></div><div class="ma-field"><label class="ma-label" for="maForm">Dosage form</label><select id="maForm"><option value="">Select form</option></select></div><div class="ma-field"><label class="ma-label" for="maRoute">Route</label><select id="maRoute"></select></div><div class="ma-field"><label class="ma-label" for="maDose">Dose</label><input id="maDose" placeholder="e.g. 1 tablet"></div><div class="ma-field"><label class="ma-label" for="maUnit">Unit</label><select id="maUnit"></select></div><div class="ma-field"><label class="ma-label" for="maFrequency">Frequency</label><input id="maFrequency" placeholder="e.g. BD, TDS, OD"></div></div>' +
    '<label class="ma-label" for="maDuration">Duration</label><div class="ma-duration"><input id="maDuration" type="number" min="1" placeholder="7"><select id="maDurationUnit"><option>days</option><option>weeks</option><option>months</option></select></div>' +
    '<div class="ma-meal"><label class="ma-label" for="maMeal">Meal instructions</label><select id="maMeal"><option value="">Not specified</option><option>Before meals</option><option>After meals</option><option>With meals</option><option>Empty stomach</option><option>At bedtime</option><option>With water</option><option>With milk</option></select></div>' +
    '<details class="ma-advanced"><summary>Advanced dose and monitoring fields</summary><div class="ma-grid" style="margin-top:11px"><div class="ma-field"><label class="ma-label" for="maMaxDose">Maximum daily dose</label><input id="maMaxDose" placeholder="Manual entry"></div><div class="ma-field"><label class="ma-label" for="maInstructions">Special instructions</label><input id="maInstructions" placeholder="Instructions"></div><div class="ma-field"><label class="ma-label" for="maMonitoring">Monitoring</label><input id="maMonitoring" placeholder="Monitoring requirements"></div></div></details>' +
    '<div class="ma-notice"><b>Safety pause</b><span>Verify the medicine, strength, formulation, route, dose, patient factors and current product information before prescribing.</span></div>' +
    '<div class="ma-actions"><button id="addMed" class="ma-add" type="button">Add medicine to prescription</button><button id="maManual" class="ma-manual" type="button">Enter medicine manually</button></div>' +
    '<section class="ma-selected"><div class="ma-selected-head"><h3>Prescription medicines</h3><span id="maMedicineCount" class="ma-selected-count">No medicines added</span></div><div id="meds"><div class="ma-empty">Your prescription is empty. Search for a medicine above to begin.</div></div></section>' +
    '<div id="safetyPanel" class="safety"><h3>Prescription safety review</h3><p class="hint">The local checker reviews selected duplicate, interaction, allergy, high-risk route, paediatric, pregnancy/lactation, renal, hepatic, QT, sedation and condition signals. It is not a comprehensive interaction database; verify every medicine against current product information.</p><div id="safetyResults" class="hint">Add a medicine and enter the patient allergy/history to review warnings.</div><div class="save-row"><button id="aiInteractions" class="b2 small-button" type="button">AI interaction check</button><span id="aiInterStatus" class="hint" aria-live="polite"></span></div><div id="aiInterResults"></div></div>' +
    '<p class="hint">Use the classic medicine format: dose, frequency, duration and instructions. Urdu directions are written automatically on the prescription.</p></div>';

  var safetyPanel = document.getElementById("safetyPanel");
  var safetyResults = document.getElementById("safetyResults");
  if (safetyPanel && safetyResults) {
    safetyPanel.classList.add("ma-safety-enhanced");
    var safetyGrid = document.createElement("div");
    safetyGrid.className = "safety-patient-grid";
    safetyGrid.innerHTML = '<div><label for="safetyAge">Patient age (years)</label><input id="safetyAge" type="number" min="0" placeholder="Age"></div>' +
      '<div><label for="safetyWeight">Weight (kg)</label><input id="safetyWeight" type="number" min="0" placeholder="Weight"></div>' +
      '<div><label for="safetyPregnancy">Pregnancy status</label><select id="safetyPregnancy"><option value="unknown">Not documented</option><option value="no">Not pregnant</option><option value="yes">Pregnant</option></select></div>' +
      '<div><label for="safetyLactation">Breastfeeding</label><select id="safetyLactation"><option value="unknown">Not documented</option><option value="no">No</option><option value="yes">Yes</option></select></div>' +
      '<div><label for="safetyRenal">Renal function</label><select id="safetyRenal"><option value="unknown">Not documented</option><option value="normal">Normal</option><option value="mild">Mild impairment</option><option value="moderate">Moderate impairment</option><option value="severe">Severe impairment</option></select></div>' +
      '<div><label for="safetyAllergies">Allergies (generic names)</label><input id="safetyAllergies" placeholder="e.g. penicillin, aspirin"></div>';
    safetyPanel.insertBefore(safetyGrid, safetyResults);
    var safetyIntro = safetyPanel.querySelector("h3");
    if (safetyIntro) safetyIntro.textContent = "Prescription Safety Review";
    var safetyCopy = safetyPanel.querySelector(".hint");
    if (safetyCopy) safetyCopy.textContent = "Checks selected interactions, contraindications, allergies and patient-specific risks.";
    var safetyActions = safetyPanel.querySelector(".save-row");
    var aiButton = document.getElementById("aiInteractions");
    var safetyCheck = document.createElement("button");
    safetyCheck.id = "safetyCheckButton";
    safetyCheck.type = "button";
    safetyCheck.className = "b2 small-button ma-safety-check";
    safetyCheck.textContent = "Check prescription safety";
    safetyActions.insertBefore(safetyCheck, aiButton);
    if (aiButton) {
      aiButton.classList.add("ma-safety-ai");
      aiButton.textContent = "AI interaction check";
    }
    var disclaimer = document.createElement("p");
    disclaimer.className = "ma-safety-disclaimer";
    disclaimer.textContent = "Clinical decision support only. This checker is not a comprehensive interaction database and cannot establish that a prescription is safe. Verify all findings against current prescribing information and clinical references.";
    safetyPanel.appendChild(disclaimer);
  }

  function safetyValue(id) { var field = document.getElementById(id); return field ? field.value : ""; }
  function setPatientValue(id, value) { var field = document.getElementById(id); if (field) field.value = value; }
  function syncSafetyToPatient() {
    setPatientValue("pAge", safetyValue("safetyAge"));
    setPatientValue("pWt", safetyValue("safetyWeight"));
    setPatientValue("pAl", safetyValue("safetyAllergies"));
    var pregnancy = safetyValue("safetyPregnancy");
    var lactation = safetyValue("safetyLactation");
    setPatientValue("pPreg", pregnancy === "yes" && lactation === "yes" ? "Pregnant / breastfeeding" : pregnancy === "yes" ? "Pregnant" : lactation === "yes" ? "Breastfeeding" : pregnancy === "no" && lactation === "no" ? "Not pregnant / not breastfeeding" : pregnancy === "no" ? "Not pregnant" : lactation === "no" ? "Not breastfeeding" : "");
  }
  function syncPatientToSafety() {
    var age = document.getElementById("pAge"), weight = document.getElementById("pWt"), allergies = document.getElementById("pAl"), pregnancy = document.getElementById("pPreg");
    if (age && !safetyValue("safetyAge")) document.getElementById("safetyAge").value = age.value;
    if (weight && !safetyValue("safetyWeight")) document.getElementById("safetyWeight").value = weight.value;
    if (allergies && !safetyValue("safetyAllergies")) document.getElementById("safetyAllergies").value = allergies.value;
    var pregnancyText = pregnancy ? normal(pregnancy.value) : "";
    if (pregnancyText.indexOf("pregnant") >= 0) document.getElementById("safetyPregnancy").value = pregnancyText.indexOf("not pregnant") >= 0 ? "no" : "yes";
    if (pregnancyText.indexOf("breastfeeding") >= 0) document.getElementById("safetyLactation").value = pregnancyText.indexOf("not breastfeeding") >= 0 ? "no" : "yes";
  }
  function refreshSafety() {
    syncSafetyToPatient();
    if (typeof upd === "function") upd();
    if (typeof window.__refreshLocalInteractions === "function") window.__refreshLocalInteractions();
  }
  document.querySelectorAll("#safetyReview input,#safetyReview select,#safetyPanel input,#safetyPanel select").forEach(function (field) {
    field.addEventListener("input", refreshSafety);
    field.addEventListener("change", refreshSafety);
  });
  document.addEventListener("input", function (event) {
    if (["pAge", "pWt", "pAl", "pPreg"].indexOf(event.target.id) >= 0) syncPatientToSafety();
  });
  document.addEventListener("change", function (event) {
    if (["pAge", "pWt", "pAl", "pPreg"].indexOf(event.target.id) >= 0) syncPatientToSafety();
  });
  var safetyCheckButton = document.getElementById("safetyCheckButton");
  if (safetyCheckButton) safetyCheckButton.addEventListener("click", refreshSafety);
  syncPatientToSafety();

  var search = document.getElementById("maMedicineSearch");
  var suggestions = document.getElementById("maSuggestions");
  var strength = document.getElementById("maStrength");
  var form = document.getElementById("maForm");
  var route = document.getElementById("maRoute");
  var unit = document.getElementById("maUnit");
  var selected = null;
  var results = [];
  var activeIndex = -1;
  var editingCard = null;

  function normal(value) { return String(value || "").toLowerCase().trim(); }
  function escapeText(value) { return String(value == null ? "" : value).replace(/[&<>"']/g, function (character) { return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[character]; }); }
  function routeName(id) {
    var labels = { po: "Oral", iv: "Intravenous (IV)", im: "Intramuscular (IM)", sc: "Subcutaneous (SC)", topical: "Topical", ophth: "Eye (ophthalmic)", otic: "Ear (otic)", nasal: "Nasal", inh: "Inhalation", pr: "Rectal", pv: "Vaginal", td: "Transdermal", sl: "Sublingual", rinse: "Mouth rinse" };
    return typeof routeLabel === "function" ? routeLabel(id) : labels[id] || id;
  }
  function routeUnitList(id) {
    return typeof routeUnits === "function" ? routeUnits(id) : ({ po: ["tablet", "capsule", "ml", "sachet", "drops", "spoon"], iv: ["mg", "ml", "vial", "ampoule"], im: ["mg", "ml", "vial", "ampoule"], topical: ["apply", "thin layer"] }[id] || ["dose"]);
  }
  function getCatalog() {
    var source = fallbackCatalog.slice();
    if (typeof FORMULARY !== "undefined" && Array.isArray(FORMULARY) && FORMULARY.length) source = source.concat(FORMULARY);
    var items = source.map(function (item) { return { name: item.genericName || item.name || "", aliases: item.aliases || item.brands || [], strengths: item.strengths || [], forms: item.forms || [], routes: item.routes || ["po"] }; }).filter(function (item) { return item.name; });
    var seen = {};
    return items.filter(function (item) { var key = normal(item.name); if (seen[key]) return false; seen[key] = true; return true; });
  }
  function fillSelect(element, values, placeholder) {
    element.innerHTML = "";
    var first = document.createElement("option"); first.value = ""; first.textContent = placeholder; element.appendChild(first);
    (values || []).filter(function (value, index, list) { return value && list.indexOf(value) === index; }).forEach(function (value) { var option = document.createElement("option"); option.value = value; option.textContent = value; element.appendChild(option); });
  }
  function fillForm(medicine, manual) {
    fillSelect(strength, medicine && medicine.strengths || [], manual ? "Manual / verify" : "Select strength");
    fillSelect(form, medicine && medicine.forms || [], manual ? "Manual / verify" : "Select form");
    route.innerHTML = "";
    (medicine && medicine.routes || ["po"]).forEach(function (id) { var option = document.createElement("option"); option.value = id; option.textContent = routeName(id); route.appendChild(option); });
    route.value = medicine && medicine.routes && medicine.routes[0] || "po";
    refreshUnits();
  }
  function refreshUnits() {
    var previous = unit.value;
    fillSelect(unit, routeUnitList(route.value), "Select unit");
    if (routeUnitList(route.value).indexOf(previous) >= 0) unit.value = previous;
  }
  function searchCatalog(query) {
    var q = normal(query); if (!q) return [];
    return getCatalog().filter(function (medicine) { return [medicine.name].concat(medicine.aliases).some(function (value) { return normal(value).indexOf(q) === 0 || normal(value).indexOf(q) >= 0; }); }).sort(function (a, b) { return Number(normal(b.name).indexOf(q) === 0) - Number(normal(a.name).indexOf(q) === 0); }).slice(0, 12);
  }
  function closeSuggestions() { suggestions.style.display = "none"; search.setAttribute("aria-expanded", "false"); activeIndex = -1; }
  function renderSuggestions() {
    suggestions.innerHTML = "";
    if (!results.length) { var empty = document.createElement("div"); empty.className = "ma-suggestion"; empty.textContent = "No matching medicine. Use manual entry if appropriate."; suggestions.appendChild(empty); }
    results.forEach(function (medicine, index) { var item = document.createElement("button"); item.type = "button"; item.className = "ma-suggestion" + (index === activeIndex ? " active" : ""); item.setAttribute("role", "option"); var name = document.createElement("strong"); name.textContent = medicine.name; var details = document.createElement("small"); details.textContent = (medicine.aliases || []).slice(0, 3).join(", ") + (medicine.forms.length ? " · " + medicine.forms.slice(0, 3).join(", ") : ""); item.append(name, details); item.addEventListener("mousedown", function (event) { event.preventDefault(); chooseMedicine(index); }); suggestions.appendChild(item); });
    suggestions.style.display = "block"; search.setAttribute("aria-expanded", "true");
  }
  function chooseMedicine(index) { selected = results[index]; if (!selected) return; search.value = selected.name; fillForm(selected, false); closeSuggestions(); }
  function clearEntry() { search.value = ""; selected = null; fillSelect(strength, [], "Select strength"); fillSelect(form, [], "Select form"); fillSelect(route, ["po"], "Select route"); route.value = "po"; refreshUnits(); document.getElementById("maDose").value = ""; document.getElementById("maFrequency").value = ""; document.getElementById("maDuration").value = ""; document.getElementById("maMaxDose").value = ""; document.getElementById("maInstructions").value = ""; document.getElementById("maMonitoring").value = ""; document.getElementById("maMeal").value = ""; editingCard = null; }
  function collectEntry() {
    var value = function (id) { return document.getElementById(id).value.trim(); };
    return { n: value("maMedicineSearch"), strength: value("maStrength") || (selected && !selected.strengths.length ? "Manual / verify" : ""), form: value("maForm") || (selected && !selected.forms.length ? "Manual / verify" : ""), route: route.value, d: value("maDose"), unit: value("maUnit"), f: value("maFrequency"), u: value("maDuration"), t: document.getElementById("maDurationUnit").value, i: document.getElementById("maMeal").value, max: value("maMaxDose"), hold: value("maMonitoring"), prn: value("maInstructions"), loading: "", maintenance: "", rate: "", dilution: "", administrationTime: "" };
  }
  function setHidden(card, className, value) { var input = card.querySelector("." + className); if (input) input.value = value || ""; }
  function renderCard(card, medicine) {
    card.className = "card med ma-card";
    card.innerHTML = '<div class="ma-card-head"><div><h4></h4><p class="ma-card-details"></p><p class="ma-card-dose"></p><p class="ma-card-note"></p><p class="formulary-note" hidden></p><div class="route-warning" hidden></div></div><div class="ma-card-actions"><button type="button" class="ma-edit">Edit</button><button type="button" class="ma-remove">Remove</button></div></div>' + ["mn", "mstrength", "mform", "mroute", "md", "munit", "mf", "mu", "mt", "mi", "mmax", "mhold", "mprn", "mload", "mmaint", "mrate", "mdilute", "matime"].map(function (className) { return '<input type="hidden" class="' + className + '">'; }).join("");
    card.querySelector("h4").textContent = medicine.n;
    card.querySelector(".ma-card-details").textContent = "Strength: " + medicine.strength + " · Form: " + medicine.form + " · Route: " + routeName(medicine.route);
    card.querySelector(".ma-card-dose").textContent = "Dose: " + medicine.d + " " + medicine.unit + " · Frequency: " + medicine.f + " · Duration: " + (medicine.u ? medicine.u + " " + medicine.t : "Not specified") + (medicine.i ? " · " + medicine.i : "");
    card.querySelector(".ma-card-note").textContent = [medicine.max && "Maximum: " + medicine.max, medicine.prn && "Instructions: " + medicine.prn, medicine.hold && "Monitoring: " + medicine.hold].filter(Boolean).join(" · ");
    ["mn", "mstrength", "mform", "mroute", "md", "munit", "mf", "mu", "mt", "mi", "mmax", "mhold", "mprn", "mload", "mmaint", "mrate", "mdilute", "matime"].forEach(function (className) { var key = { mn: "n", mstrength: "strength", mform: "form", mroute: "route", md: "d", munit: "unit", mf: "f", mu: "u", mt: "t", mi: "i", mmax: "max", mhold: "hold", mprn: "prn", mload: "loading", mmaint: "maintenance", mrate: "rate", mdilute: "dilution", matime: "administrationTime" }[className]; setHidden(card, className, medicine[key]); });
    card._mediAssistMedicine = medicine;
  }
  function refreshCount() { var count = document.querySelectorAll("#meds .med").length; document.getElementById("maMedicineCount").textContent = count ? count + (count === 1 ? " medicine added" : " medicines added") : "No medicines added"; var empty = document.querySelector("#meds .ma-empty"); if (empty) empty.hidden = count > 0; }
  function sync() { refreshCount(); if (typeof upd === "function") upd(); if (typeof window.__refreshLocalInteractions === "function") window.__refreshLocalInteractions(); }
  function addMedicine() {
    var medicine = collectEntry();
    if (!medicine.n) { search.focus(); return; }
    if (!selected || normal(selected.name) !== normal(medicine.n)) { search.focus(); search.setCustomValidity("Select a medicine from the suggestions or choose manual entry."); search.reportValidity(); return; }
    search.setCustomValidity("");
    if (!medicine.strength || !medicine.form || !medicine.d || !medicine.unit || !medicine.f) { document.getElementById("maDose").focus(); return; }
    var card = editingCard || document.createElement("article");
    if (!editingCard) document.getElementById("meds").appendChild(card);
    renderCard(card, medicine); clearEntry(); sync(); search.focus();
  }
  function manualEntry() { var name = search.value.trim(); if (!name) { search.focus(); return; } selected = { name: name, aliases: [], strengths: [], forms: [], routes: ["po"] }; fillForm(selected, true); }
  function editMedicine(card) { var medicine = card._mediAssistMedicine; if (!medicine) return; editingCard = card; selected = getCatalog().find(function (item) { return normal(item.name) === normal(medicine.n); }) || { name: medicine.n, aliases: [], strengths: [], forms: [], routes: [medicine.route] }; search.value = medicine.n; fillForm(selected, false); strength.value = medicine.strength === "Manual / verify" ? "" : medicine.strength; form.value = medicine.form === "Manual / verify" ? "" : medicine.form; route.value = medicine.route; refreshUnits(); document.getElementById("maDose").value = medicine.d; unit.value = medicine.unit; document.getElementById("maFrequency").value = medicine.f; document.getElementById("maDuration").value = medicine.u; document.getElementById("maDurationUnit").value = medicine.t; document.getElementById("maMeal").value = medicine.i; document.getElementById("maMaxDose").value = medicine.max; document.getElementById("maInstructions").value = medicine.prn; document.getElementById("maMonitoring").value = medicine.hold; search.focus(); }

  search.addEventListener("input", function () { selected = null; activeIndex = -1; results = searchCatalog(search.value); renderSuggestions(); });
  search.addEventListener("keydown", function (event) { if (event.key === "ArrowDown" && results.length) { event.preventDefault(); activeIndex = Math.min(activeIndex + 1, results.length - 1); renderSuggestions(); } else if (event.key === "ArrowUp" && results.length) { event.preventDefault(); activeIndex = Math.max(activeIndex - 1, 0); renderSuggestions(); } else if (event.key === "Enter" && activeIndex >= 0) { event.preventDefault(); chooseMedicine(activeIndex); } else if (event.key === "Escape") closeSuggestions(); });
  route.addEventListener("change", refreshUnits);
  document.getElementById("addMed").addEventListener("click", addMedicine);
  document.getElementById("maManual").addEventListener("click", manualEntry);
  document.getElementById("meds").addEventListener("click", function (event) { var edit = event.target.closest(".ma-edit"), remove = event.target.closest(".ma-remove"); if (edit) editMedicine(edit.closest(".med")); if (remove) { remove.closest(".med").remove(); editingCard = null; sync(); } });
  document.addEventListener("click", function (event) { if (!event.target.closest(".ma-search-shell")) closeSuggestions(); });

  var clearButton = document.getElementById("clear");
  if (clearButton) { var oldClear = clearButton.onclick; clearButton.onclick = function (event) { if (oldClear) oldClear.call(this, event); var list = document.getElementById("meds"); if (list) list.innerHTML = '<div class="ma-empty">Your prescription is empty. Search for a medicine above to begin.</div>'; clearEntry(); refreshCount(); ["safetyAge", "safetyWeight", "safetyAllergies"].forEach(function (id) { var field = document.getElementById(id); if (field) field.value = ""; }); ["safetyPregnancy", "safetyLactation", "safetyRenal"].forEach(function (id) { var field = document.getElementById(id); if (field) field.value = "unknown"; }); if (typeof window.__refreshLocalInteractions === "function") window.__refreshLocalInteractions(); }; }
  var aiButton = document.getElementById("aiInteractions");
  if (aiButton) {
    aiButton.onclick = async function () {
      var status = document.getElementById("aiInterStatus");
      var output = document.getElementById("aiInterResults");
      var medicines = typeof meds === "function" ? meds().filter(function (medicine) { return medicine.n; }) : [];
      if (!medicines.length) { status.textContent = "Add at least one medicine first."; return; }
      status.textContent = "Checking…";
      try {
        var data = await callSupport("interactions");
        var warnings = data.interactions || [];
        output.innerHTML = warnings.length ? warnings.map(function (warning) {
          var level = ["critical", "warning", "info"].indexOf(warning.level) >= 0 ? warning.level : "info";
          return '<div class="med-alert safety-' + level + '"><b>' + level.toUpperCase() + " · " + escapeText(warning.text || "") + '</b><br><small>' + escapeText(warning.ref || "AI suggestion, verify") + "</small></div>";
        }).join("") : '<span class="hint">No interactions flagged by the AI check. This is not clearance to prescribe.</span>';
        status.textContent = "AI result, for review only. Verify against a current interaction reference.";
      } catch (error) {
        status.textContent = "AI service unavailable. Only the built-in checks above are active.";
      }
    };
  }
  fillSelect(route, ["po"], "Select route"); route.value = "po"; refreshUnits(); refreshCount();
  var restoreTimer = setInterval(function () {
    if (typeof FORMULARY !== "undefined" && Array.isArray(FORMULARY) && FORMULARY.length) {
      document.querySelectorAll("#meds .ma-card").forEach(function (card) { if (card._mediAssistMedicine) renderCard(card, card._mediAssistMedicine); });
      refreshCount();
      clearInterval(restoreTimer);
    }
  }, 250);
  setTimeout(function () { clearInterval(restoreTimer); }, 5000);
})();

/* Local prescription interaction and patient-safety review. This runs against
   the existing medicine cards and patient fields, so no patient data leaves
   the browser unless the clinician explicitly requests the AI review. */
(function () {
  "use strict";

  var GROUPS = {
    nsaid: ["ibuprofen", "diclofenac", "naproxen", "mefenamic acid", "ketorolac", "indomethacin", "piroxicam", "celecoxib", "etoricoxib", "meloxicam", "aspirin"],
    anticoagulant: ["warfarin", "apixaban", "rivaroxaban", "dabigatran", "edoxaban", "heparin", "enoxaparin"],
    antiplatelet: ["aspirin", "clopidogrel", "ticagrelor", "prasugrel", "dipyridamole"],
    acei: ["enalapril", "lisinopril", "ramipril", "captopril", "perindopril"],
    arb: ["losartan", "valsartan", "telmisartan", "olmesartan", "candesartan", "irbesartan"],
    diuretic: ["furosemide", "hydrochlorothiazide", "indapamide", "torsemide", "bumetanide", "chlorthalidone"],
    potassium: ["potassium chloride", "potassium citrate", "potassium supplement"],
    opioid: ["morphine", "tramadol", "codeine", "oxycodone", "fentanyl", "hydromorphone", "methadone", "buprenorphine"],
    benzodiazepine: ["diazepam", "lorazepam", "alprazolam", "clonazepam", "midazolam", "clobazam", "bromazepam"],
    gabapentinoid: ["gabapentin", "pregabalin"],
    ssri: ["fluoxetine", "sertraline", "escitalopram", "citalopram", "paroxetine", "fluvoxamine"],
    snri: ["venlafaxine", "duloxetine", "desvenlafaxine"],
    maoi: ["phenelzine", "tranylcypromine", "isocarboxazid", "selegiline"],
    sedative: ["zolpidem", "zopiclone", "promethazine", "hydroxyzine", "diphenhydramine", "chlorpheniramine", "phenobarbital"],
    tetracycline: ["doxycycline", "tetracycline", "minocycline"],
    qt: ["amiodarone", "sotalol", "dofetilide", "quinidine", "procainamide", "azithromycin", "clarithromycin", "erythromycin", "moxifloxacin", "levofloxacin", "ciprofloxacin", "haloperidol", "quetiapine", "ziprasidone", "citalopram", "escitalopram", "ondansetron", "domperidone", "methadone"],
    serotonergic: ["fluoxetine", "sertraline", "escitalopram", "citalopram", "paroxetine", "fluvoxamine", "venlafaxine", "duloxetine", "desvenlafaxine", "tramadol", "linezolid", "lithium", "amitriptyline", "clomipramine", "imipramine"],
    paracetamol: ["paracetamol", "acetaminophen"]
  };

  var ALIASES = {
    "panadol": "paracetamol", "calpol": "paracetamol", "tylenol": "paracetamol",
    "acetaminophen": "paracetamol", "voltaren": "diclofenac", "voltral": "diclofenac",
    "ponstan": "mefenamic acid", "brufen": "ibuprofen", "glucophage": "metformin",
    "lipitor": "atorvastatin", "zithromax": "azithromycin", "flagyl": "metronidazole",
    "diovan": "valsartan", "rocephin": "ceftriaxone", "augmentin": "amoxicillin clavulanic acid",
    "co-amoxiclav": "amoxicillin clavulanic acid"
  };

  function normalize(value) {
    return String(value || "").toLowerCase().replace(/\([^)]*\)/g, " ").replace(/[^a-z0-9+\s-]/g, " ").replace(/\s+/g, " ").trim();
  }

  function escapeText(value) {
    return String(value == null ? "" : value).replace(/[&<>"']/g, function (character) {
      return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[character];
    });
  }

  function medicineName(medicine) {
    var raw = normalize(medicine && (medicine.n || medicine.name || medicine.generic));
    var keys = Object.keys(ALIASES).sort(function (a, b) { return b.length - a.length; });
    for (var i = 0; i < keys.length; i += 1) {
      if (raw === keys[i] || raw.indexOf(keys[i] + " ") === 0 || raw.indexOf(" " + keys[i] + " ") >= 0) return ALIASES[keys[i]];
    }
    var known = [];
    Object.keys(GROUPS).forEach(function (group) { known = known.concat(GROUPS[group]); });
    known.sort(function (a, b) { return b.length - a.length; });
    for (var j = 0; j < known.length; j += 1) {
      if (raw === known[j] || raw.indexOf(known[j] + " ") === 0 || raw.indexOf(" " + known[j] + " ") >= 0) return known[j];
    }
    return raw;
  }

  function has(medicines, drug) {
    var wanted = normalize(drug);
    return medicines.some(function (medicine) {
      var name = medicineName(medicine);
      return name === wanted || name.indexOf(wanted) >= 0;
    });
  }

  function inGroup(medicines, group) {
    return (GROUPS[group] || []).some(function (drug) { return has(medicines, drug); });
  }

  function countGroup(medicines, group) {
    return medicines.filter(function (medicine) {
      var name = medicineName(medicine);
      return (GROUPS[group] || []).some(function (drug) { return name === drug || name.indexOf(drug) >= 0; });
    }).length;
  }

  function patient() {
    var value = function (id) { var el = document.getElementById(id); return el ? String(el.value || "") : ""; };
    var safetyAge = value("safetyAge").trim();
    var safetyWeight = value("safetyWeight").trim();
    var safetyPregnancy = normalize(value("safetyPregnancy"));
    var safetyLactation = normalize(value("safetyLactation"));
    var safetyRenal = normalize(value("safetyRenal"));
    var legacyPregnancy = normalize(value("pPreg"));
    var ageText = safetyAge || value("pAge").trim();
    var age = parseFloat(ageText);
    var pregnancy = safetyPregnancy === "yes" ? "pregnant" : safetyPregnancy === "no" ? "not pregnant" : legacyPregnancy;
    var lactation = safetyLactation === "yes" ? "yes" : safetyLactation === "no" ? "no" : legacyPregnancy.indexOf("breastfeeding") >= 0 ? "yes" : "unknown";
    return {
      age: isFinite(age) ? age : 0,
      ageText: ageText,
      weight: parseFloat(safetyWeight || value("pWt")),
      pregnancy: pregnancy,
      lactation: lactation,
      renal: safetyRenal,
      allergies: normalize(value("safetyAllergies") || value("pAl")),
      history: normalize(value("pChronic"))
    };
  }

  function review(medicines, p) {
    var warnings = [];
    var seen = {};
    var add = function (id, level, title, message, action) {
      if (!warnings.some(function (item) { return item.id === id; })) warnings.push({ id: id, level: level, title: title, message: message, action: action });
    };
    var pair = function (a, b) { return inGroup(medicines, a) && inGroup(medicines, b); };

    medicines.forEach(function (medicine) {
      var name = medicineName(medicine);
      if (name) seen[name] = (seen[name] || 0) + 1;
    });
    Object.keys(seen).forEach(function (name) {
      if (seen[name] > 1) add("duplicate-" + name, "high", "Duplicate active ingredient", name + " appears " + seen[name] + " times in the prescription.", "Confirm that duplicate therapy is intentional.");
    });

    if (countGroup(medicines, "nsaid") >= 2) add("duplicate-nsaid", "high", "Multiple NSAIDs", "Two or more NSAIDs may increase gastrointestinal bleeding, renal injury and cardiovascular adverse effects.", "Review the indication and select one appropriate regimen.");
    if (pair("anticoagulant", "antiplatelet")) add("anticoagulant-antiplatelet", "high", "Anticoagulant plus antiplatelet", "Combined antithrombotic treatment increases bleeding risk.", "Verify indication, duration and bleeding risk before proceeding.");
    if (pair("anticoagulant", "nsaid")) add("anticoagulant-nsaid", "high", "Anticoagulant plus NSAID", "The combination increases gastrointestinal and other bleeding risk.", "Review alternatives and the patient's bleeding history.");
    if (pair("acei", "arb")) add("acei-arb", "high", "ACE inhibitor plus ARB", "Dual renin-angiotensin blockade can cause hyperkalaemia, hypotension and acute kidney injury.", "Avoid routine combination unless a specialist indication is documented.");
    if ((inGroup(medicines, "acei") || inGroup(medicines, "arb")) && inGroup(medicines, "potassium")) add("ras-potassium", "high", "Renin-angiotensin medicine plus potassium", "The combination may cause clinically important hyperkalaemia.", "Check potassium and renal function.");
    if ((inGroup(medicines, "acei") || inGroup(medicines, "arb")) && inGroup(medicines, "diuretic") && inGroup(medicines, "nsaid")) add("triple-whammy", "high", "Three-drug acute kidney injury risk", "ACE inhibitor or ARB plus diuretic plus NSAID may precipitate acute kidney injury.", "Review renal function, hydration, blood pressure and electrolytes.");
    if (pair("opioid", "benzodiazepine")) add("opioid-benzo", "critical", "Opioid plus benzodiazepine", "The combination may cause profound sedation, respiratory depression, coma and death.", "Avoid where possible; if essential, document risk assessment and monitoring.");
    if (pair("opioid", "gabapentinoid")) add("opioid-gabapentinoid", "high", "Opioid plus gabapentinoid", "Combined CNS depression may increase sedation and respiratory depression.", "Review doses, necessity and respiratory risk.");
    if (inGroup(medicines, "opioid") && inGroup(medicines, "sedative")) add("opioid-sedative", "high", "Opioid plus sedating medicine", "Combined CNS depression may cause excessive sedation and respiratory compromise.", "Review necessity, dose and monitoring.");
    if (has(medicines, "tramadol") && (inGroup(medicines, "ssri") || inGroup(medicines, "snri") || inGroup(medicines, "maoi"))) add("tramadol-serotonergic", "high", "Tramadol plus serotonergic medicine", "The combination may cause serotonin toxicity and seizures.", "Consider alternatives and monitor for agitation, clonus, tremor, hyperreflexia and fever.");
    if ((inGroup(medicines, "ssri") || inGroup(medicines, "snri")) && inGroup(medicines, "maoi")) add("antidepressant-maoi", "critical", "Antidepressant plus MAOI", "This combination can cause life-threatening serotonin syndrome.", "Do not combine outside a specialist switching protocol and washout schedule.");
    if (pair("nitrate", "pde5")) add("nitrate-pde5", "critical", "Nitrate plus PDE5 inhibitor", "The combination can cause profound and dangerous hypotension.", "Do not combine; verify the medication history and required separation interval.");
    if (countGroup(medicines, "qt") >= 2) add("multiple-qt", "high", "Multiple QT-prolonging medicines", "Combining QT-prolonging medicines may increase torsades de pointes and ventricular arrhythmia risk.", "Check the exact combination, ECG/QTc, potassium, magnesium and other risk factors.");
    if (inGroup(medicines, "tetracycline") && (has(medicines, "iron") || has(medicines, "calcium"))) add("absorption-chelation", "moderate", "Tetracycline plus iron or calcium", "Iron or calcium may reduce tetracycline absorption.", "Separate administration according to the product information.");
    if (countGroup(medicines, "paracetamol") >= 2) add("duplicate-paracetamol", "high", "Multiple paracetamol products", "Duplicate paracetamol exposure may lead to excessive total daily dosing.", "Calculate total exposure from every product and review liver status and dosing intervals.");

    if (p.allergies) {
      var allergyTerms = p.allergies.split(/[,;]+/).map(function (x) { return x.trim(); }).filter(Boolean);
      medicines.forEach(function (medicine) {
        var name = medicineName(medicine);
        if (allergyTerms.some(function (allergy) {
          return name === allergy || (allergy.length >= 4 && name.indexOf(allergy) >= 0) || (allergy.indexOf("penicillin") >= 0 && (name.indexOf("amoxicillin") >= 0 || name.indexOf("ampicillin") >= 0));
        })) add("allergy-" + name, "critical", "Possible documented allergy match", medicine.n + " overlaps with the recorded allergy information.", "Verify the exact substance, previous reaction, severity and cross-reactivity before prescribing.");
      });
    }

    if (p.pregnancy.indexOf("pregnant") >= 0) {
      ["isotretinoin", "methotrexate", "warfarin", "valproate", "valproic acid", "enalapril", "lisinopril", "ramipril", "losartan", "valsartan", "misoprostol"].forEach(function (drug) {
        if (has(medicines, drug)) add("pregnancy-" + drug, "critical", "Pregnancy contraindication review", drug + " requires urgent pregnancy-specific review.", "Verify gestational age, indication, current product information and specialist guidance.");
      });
      if (inGroup(medicines, "nsaid")) add("pregnancy-nsaid", "high", "NSAID in pregnancy", "NSAIDs require gestational-age-specific review; fetal renal and other risks are particularly important from 20 weeks onward.", "Review pregnancy guidance and avoid use in the third trimester unless specifically directed.");
    }
    if ((p.lactation === "yes" || p.pregnancy.indexOf("breastfeeding") >= 0) && ["codeine", "tramadol", "lithium", "amiodarone", "methotrexate", "isotretinoin"].some(function (drug) { return has(medicines, drug); })) add("lactation-review", "high", "Lactation safety review", "One or more medicines require a medicine-specific breastfeeding assessment.", "Check infant age, prematurity, milk exposure and current lactation references.");

    var renal = ["mild", "moderate", "severe"].indexOf(p.renal) >= 0 || /renal|kidney|ckd|creatinine|egfr|dialysis/.test(p.history);
    if (renal && ["metformin", "gabapentin", "pregabalin", "enoxaparin", "rivaroxaban", "dabigatran", "apixaban", "digoxin", "lithium", "allopurinol", "colchicine", "ciprofloxacin", "levofloxacin", "amoxicillin", "vancomycin", "spironolactone"].some(function (drug) { return has(medicines, drug); })) add("renal-review", "high", "Renal dose and safety assessment", "One or more medicines may require adjustment or additional precautions in renal impairment.", "Obtain current eGFR or creatinine clearance and check product-specific recommendations.");
    if (/liver|hepatic|cirrhosis|hepatitis/.test(p.history) && ["paracetamol", "valproate", "methotrexate", "isoniazid", "rifampicin", "carbamazepine", "phenytoin", "simvastatin", "atorvastatin"].some(function (drug) { return has(medicines, drug); })) add("hepatic-review", "high", "Hepatic safety review", "One or more medicines may require hepatic precautions.", "Review liver function, dose, indication and current product guidance.");
    if (p.ageText && /month|week/.test(p.ageText) || p.age > 0 && p.age < 18) {
      if (!isFinite(p.weight) || p.weight <= 0) add("paediatric-weight", "high", "Paediatric weight missing", "Weight is required for many paediatric dosing calculations.", "Obtain an accurate weight before verifying weight-based prescriptions.");
      add("paediatric-review", "info", "Paediatric patient", "Adult dosing must not be assumed in a child.", "Check age, weight, maximum dose, formulation, route and indication for every medicine.");
      if (["aspirin", "doxycycline", "ciprofloxacin", "codeine", "tramadol"].some(function (drug) { return has(medicines, drug); })) add("paediatric-restriction", "high", "Paediatric medicine review", "A medicine with age-dependent restrictions or precautions is present.", "Verify the exact age-specific recommendation and indication.");
    }
    if (/qt|long qt|arrhythmia/.test(p.history) && countGroup(medicines, "qt") > 0) add("qt-history", "high", "QT or arrhythmia history", "A QT-related history is recorded alongside a QT-prolonging medicine.", "Review ECG/QTc, electrolytes and reversible risk factors.");
    if (/abnormal electrolyte|hypokal|hypomag|low potassium|low magnesium/.test(p.history) && countGroup(medicines, "qt") > 0) add("qt-electrolyte", "high", "QT risk with electrolyte abnormality", "Electrolyte abnormalities may increase arrhythmia risk with QT-prolonging medicines.", "Check potassium, magnesium, calcium and ECG as clinically indicated.");
    if (/asthma/.test(p.history) && inGroup(medicines, "nsaid")) add("asthma-nsaid", "high", "NSAID in patient with asthma", "NSAIDs can precipitate bronchospasm in susceptible patients.", "Check previous NSAID reactions and respiratory history.");
    if (/(peptic ulcer|gi bleed|gastrointestinal bleed)/.test(p.history) && (inGroup(medicines, "nsaid") || inGroup(medicines, "anticoagulant"))) add("gi-bleed-risk", "high", "Gastrointestinal bleeding risk", "NSAID or anticoagulant treatment needs careful review with the recorded ulcer or bleeding history.", "Assess indication, alternatives and gastroprotection where indicated.");
    if (/heart failure/.test(p.history) && inGroup(medicines, "nsaid")) add("heart-failure-nsaid", "high", "NSAID in heart failure", "NSAIDs can cause fluid retention and worsen heart failure.", "Review necessity and alternatives.");
    if (/(epilepsy|seizure)/.test(p.history) && has(medicines, "tramadol")) add("seizure-tramadol", "high", "Tramadol in seizure disorder", "Tramadol can lower the seizure threshold.", "Review alternatives and seizure history.");
    return warnings;
  }

  function render() {
    var target = document.getElementById("safetyResults");
    if (!target) return;
    var aiOutput = document.getElementById("aiInterResults");
    var aiStatus = document.getElementById("aiInterStatus");
    if (aiOutput) aiOutput.innerHTML = "";
    if (aiStatus) aiStatus.textContent = "";
    var previous = document.getElementById("localInteractionResults");
    if (previous) previous.remove();
    var medicines = typeof window.meds === "function" ? window.meds().filter(function (m) { return m.n; }) : Array.prototype.slice.call(document.querySelectorAll(".med")).map(function (el) { var input = el.querySelector(".mn"); return { n: input ? input.value.trim() : "" }; }).filter(function (m) { return m.n; });
    if (!medicines.length) return;
    var warnings = review(medicines, patient());
    var box = document.createElement("div");
    box.id = "localInteractionResults";
    box.setAttribute("aria-live", "polite");
    if (!warnings.length) {
      box.innerHTML = '<div class="med-alert safety-info"><b>LOCAL REVIEW</b> · No selected starter-rule interaction or patient-factor warnings were triggered. This is not clearance to prescribe.</div>';
    } else {
      var critical = warnings.filter(function (w) { return w.level === "critical"; }).length;
      box.innerHTML = '<div class="hint"><b>Local interaction review:</b> ' + warnings.length + " review item(s), including " + critical + " critical.</div>" + warnings.map(function (w) {
        var css = w.level === "critical" ? "critical" : w.level === "info" ? "info" : "warning";
        return '<div class="med-alert safety-' + css + '"><b>' + w.level.toUpperCase() + " · " + escapeText(w.title) + '</b><br>' + escapeText(w.message) + '<br><small><b>Suggested review:</b> ' + escapeText(w.action) + "</small></div>";
      }).join("");
    }
    target.appendChild(box);
    window.__localInteractionWarnings = warnings;
  }

  var timer;
  function schedule() {
    clearTimeout(timer);
    timer = setTimeout(render, 0);
  }

  document.addEventListener("input", function (event) {
    if (event.target.closest("#meds") || ["pAge", "pWt", "pAl", "pPreg", "pChronic", "safetyAge", "safetyWeight", "safetyPregnancy", "safetyLactation", "safetyRenal", "safetyAllergies"].indexOf(event.target.id) >= 0) schedule();
  });
  document.addEventListener("change", function (event) {
    if (event.target.closest("#meds") || ["pAge", "pWt", "pAl", "pPreg", "pChronic", "safetyAge", "safetyWeight", "safetyPregnancy", "safetyLactation", "safetyRenal", "safetyAllergies"].indexOf(event.target.id) >= 0) schedule();
  });
  document.addEventListener("click", function (event) {
    if (event.target.closest("#meds")) schedule();
  });

  var button = document.getElementById("aiInteractions");
  if (button) {
    var originalClick = button.onclick;
    button.onclick = function (event) {
      render();
      return originalClick ? originalClick.call(this, event) : undefined;
    };
  }
  window.__refreshLocalInteractions = render;
  setTimeout(render, 0);
})();
