create new file<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Room Check-In SOP</title>
  <style>
    :root {
      --primary: #1e3a8a;
      --bg: #f8fafc;
      --card: #ffffff;
      --border: #e2e8f0;
      --text: #0f172a;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      margin: 0;
      padding: 16px;
      padding-bottom: 32px;
    }

    .container {
      max-width: 600px;
      margin: 0 auto;
    }

    .header {
      text-align: center;
      margin-bottom: 20px;
    }

    .header h1 {
      font-size: 1.25rem;
      margin: 0;
      color: var(--primary);
    }

    .header p {
      font-size: 0.8rem;
      color: #64748b;
      margin: 4px 0 0 0;
    }

    .card {
      background: var(--card);
      border-radius: 8px;
      padding: 16px;
      margin-bottom: 16px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.1);
    }

    .input-group {
      margin-bottom: 12px;
    }

    .input-group label {
      display: block;
      font-size: 0.75rem;
      font-weight: bold;
      text-transform: uppercase;
      margin-bottom: 4px;
      color: #475569;
    }

    .input-group input, .input-group textarea {
      width: 100%;
      padding: 8px;
      border: 1px solid var(--border);
      border-radius: 4px;
      box-sizing: border-box;
      font-size: 0.9rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .section-title {
      font-size: 0.9rem;
      font-weight: bold;
      background: var(--primary);
      color: white;
      padding: 8px;
      border-radius: 4px;
      margin-top: 20px;
      margin-bottom: 12px;
    }

    .item-card {
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
      margin-bottom: 12px;
    }

    .item-title {
      font-weight: bold;
      font-size: 0.95rem;
    }

    .item-desc {
      font-size: 0.8rem;
      color: #64748b;
      margin: 4px 0 8px 0;
    }

    .status-options {
      display: flex;
      gap: 12px;
      margin-bottom: 8px;
    }

    .status-options label {
      font-size: 0.85rem;
      display: flex;
      align-items: center;
      gap: 4px;
      cursor: pointer;
    }

    .btn {
      width: 100%;
      background: var(--primary);
      color: white;
      border: none;
      padding: 12px;
      font-size: 1rem;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 16px;
    }

    @media print {
      .btn { display: none; }
    }
  </style>
</head>
<body>

<div class="container">
  <div class="header">
    <h1>EVERYDAY ROOM CHECK-IN</h1>
    <p>SOP & QUALITY INSPECTION CHECKLIST (SOP-HK-042)</p>
  </div>

  <!-- Header Details -->
  <div class="card">
    <div class="input-group">
      <label>Room Number</label>
      <input type="text" id="roomNumber">
    </div>
    <div class="input-group">
      <label>Inspector Name</label>
      <input type="text" id="inspectorName">
    </div>
    <div class="grid-2">
      <div class="input-group">
        <label>Date</label>
        <input type="date" id="inspectDate">
      </div>
      <div class="input-group">
        <label>Time</label>
        <input type="time" id="inspectTime">
      </div>
    </div>
  </div>

  <!-- Checklist Sections -->
  <form id="inspectionForm">
    
    <!-- Zone 1 -->
    <div class="section-title">1. ENTRANCE & HALLWAY ZONE</div>
    
    <div class="item-card">
      <div class="item-title">Room Bell</div>
      <div class="item-desc">Rings clearly, button functions properly without sticking</div>
      <div class="status-options">
        <label><input type="radio" name="bell" value="OP" checked> OP</label>
        <label><input type="radio" name="bell" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Door & Handle</div>
      <div class="item-desc">Lock and latch operate smoothly; handle secure and firm</div>
      <div class="status-options">
        <label><input type="radio" name="door" value="OP" checked> OP</label>
        <label><input type="radio" name="door" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Entrance Walls</div>
      <div class="item-desc">Clean, free from scuffs, handprints, and marks</div>
      <div class="status-options">
        <label><input type="radio" name="walls" value="OP" checked> OP</label>
        <label><input type="radio" name="walls" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <!-- Zone 2 -->
    <div class="section-title">2. MAIN LIVING AREA</div>

    <div class="item-card">
      <div class="item-title">Room Lighting</div>
      <div class="item-desc">All bulbs functional; keycard and wall switches operate</div>
      <div class="status-options">
        <label><input type="radio" name="lighting" value="OP" checked> OP</label>
        <label><input type="radio" name="lighting" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Thermostat</div>
      <div class="item-desc">Display active, responds to controls, set to target temp</div>
      <div class="status-options">
        <label><input type="radio" name="thermostat" value="OP" checked> OP</label>
        <label><input type="radio" name="thermostat" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">AC Filter & Grille</div>
      <div class="item-desc">Filter clean; louver/grille free of dust and noise</div>
      <div class="status-options">
        <label><input type="radio" name="ac" value="OP" checked> OP</label>
        <label><input type="radio" name="ac" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Clothing Closet</div>
      <div class="item-desc">Hangers aligned, interior clean, doors open smoothly</div>
      <div class="status-options">
        <label><input type="radio" name="closet" value="OP" checked> OP</label>
        <label><input type="radio" name="closet" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Cabinets</div>
      <div class="item-desc">Drawers & shelves clean, dust-free, operating smoothly</div>
      <div class="status-options">
        <label><input type="radio" name="cabinets" value="OP" checked> OP</label>
        <label><input type="radio" name="cabinets" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Room Roster / Directory</div>
      <div class="item-desc">Present, correct folder, undamaged, fully updated</div>
      <div class="status-options">
        <label><input type="radio" name="roster" value="OP" checked> OP</label>
        <label><input type="radio" name="roster" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <!-- Zone 3 -->
    <div class="section-title">3. ELECTRONICS & MEDIA</div>

    <div class="item-card">
      <div class="item-title">TV & Minibar</div>
      <div class="item-desc">TV turns on/remote sanitized; minibar cold and restocked</div>
      <div class="status-options">
        <label><input type="radio" name="tv_minibar" value="OP" checked> OP</label>
        <label><input type="radio" name="tv_minibar" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Telephone</div>
      <div class="item-desc">Dial tone active, keypad clean, cable tidy</div>
      <div class="status-options">
        <label><input type="radio" name="phone" value="OP" checked> OP</label>
        <label><input type="radio" name="phone" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <!-- Zone 4 -->
    <div class="section-title">4. BATHROOM ZONE</div>

    <div class="item-card">
      <div class="item-title">Bathroom Door</div>
      <div class="item-desc">Opens/closes properly, lock functions smoothly</div>
      <div class="status-options">
        <label><input type="radio" name="bath_door" value="OP" checked> OP</label>
        <label><input type="radio" name="bath_door" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Glass Door / Enclosure</div>
      <div class="item-desc">Clean, streak-free, seals intact, opens smoothly</div>
      <div class="status-options">
        <label><input type="radio" name="glass_door" value="OP" checked> OP</label>
        <label><input type="radio" name="glass_door" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">Washbasin Tap</div>
      <div class="item-desc">Hot/cold water flows properly, no leaks, drains quickly</div>
      <div class="status-options">
        <label><input type="radio" name="tap" value="OP" checked> OP</label>
        <label><input type="radio" name="tap" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <div class="item-card">
      <div class="item-title">WC / Toilet</div>
      <div class="item-desc">Flushes properly, seat secure & sanitized, no leaks</div>
      <div class="status-options">
        <label><input type="radio" name="toilet" value="OP" checked> OP</label>
        <label><input type="radio" name="toilet" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <!-- Zone 5 -->
    <div class="section-title">5. REAR EXIT / BALCONY</div>

    <div class="item-card">
      <div class="item-title">Back Door & Lock</div>
      <div class="item-desc">Securely locks, latch/deadbolt operates, glass clean</div>
      <div class="status-options">
        <label><input type="radio" name="back_door" value="OP" checked> OP</label>
        <label><input type="radio" name="back_door" value="OF"> OF</label>
      </div>
      <input type="text" placeholder="Notes / Action Needed">
    </div>

    <!-- Sign-off Section -->
    <div class="section-title">SIGN-OFF & MAINTENANCE</div>
    <div class="card">
      <div class="input-group">
        <label>General Maintenance / Follow-Up Work Required</label>
        <textarea rows="3" id="maintNotes"></textarea>
      </div>
      <div class="input-group">
        <label>Inspector Signature & Date</label>
        <input type="text" id="inspectorSig">
      </div>
      <div class="input-group">
        <label>Supervisor Approval / Sign-Off</label>
        <input type="text" id="superSig">
      </div>
    </div>

    <button type="button" class="btn" onclick="window.print()">Export / Print Report</button>
  </form>
</div>

<script>
  // Auto-fill today's date
  document.getElementById('inspectDate').valueAsDate = new Date();
</script>
</body>
</html>
# room-checkin-app