# Task 05 — Ichiraku Counter: Reservation Modal

**Branch:** `task/05-reservation-modal`
**Complexity:** Low-Medium (~70 lines HTML+JS)
**File to EDIT:** `ichiraku-counter.html`
**Depends on:** nothing (standalone feature)

---

## Goal
Add a dark-themed modal overlay triggered by `.btn-reserve` ("Reserve Lounge Booth").
The modal has a date/time/party-size form and a confirmation toast.

---

## Step 1 — Add modal HTML

Insert this HTML just before the closing `</div>` of `.screen` (the outermost div):

```html
<div id="reservation-modal" style="display:none;position:fixed;inset:0;z-index:100;
  background:#000000BB;align-items:center;justify-content:center;">
  <div style="max-width:480px;width:90%;background:#171A22;border:1px solid #FFFFFF1A;
    border-radius:24px;padding:32px;display:flex;flex-direction:column;gap:18px;
    box-shadow:0 24px 48px #00000099;">

    <div style="font-family:'Anton',sans-serif;font-size:28px;color:#F5F5F7;">Reserve a Booth</div>
    <div style="font-size:13px;color:#8E8E93;line-height:1.5;">
      Select your date, time, and party size. Our team will confirm within 15 minutes.
    </div>

    <div style="display:flex;flex-direction:column;gap:6px;">
      <label style="font-size:12px;font-weight:600;color:#8E8E93;letter-spacing:0.06em;">DATE</label>
      <input id="res-date" type="date" style="background:#0D1018;border:1px solid #FFFFFF1A;
        border-radius:10px;padding:10px 14px;color:#F5F5F7;font-family:'Inter',sans-serif;
        font-size:14px;outline:none;width:100%;color-scheme:dark;">
    </div>

    <div style="display:flex;gap:14px;">
      <div style="display:flex;flex-direction:column;gap:6px;flex:1;">
        <label style="font-size:12px;font-weight:600;color:#8E8E93;letter-spacing:0.06em;">TIME</label>
        <input id="res-time" type="time" style="background:#0D1018;border:1px solid #FFFFFF1A;
          border-radius:10px;padding:10px 14px;color:#F5F5F7;font-family:'Inter',sans-serif;
          font-size:14px;outline:none;width:100%;color-scheme:dark;">
      </div>
      <div style="display:flex;flex-direction:column;gap:6px;flex:1;">
        <label style="font-size:12px;font-weight:600;color:#8E8E93;letter-spacing:0.06em;">PARTY SIZE</label>
        <select id="res-party" style="background:#0D1018;border:1px solid #FFFFFF1A;
          border-radius:10px;padding:10px 14px;color:#F5F5F7;font-family:'Inter',sans-serif;
          font-size:14px;outline:none;width:100%;cursor:pointer;">
          <option value="">Select</option>
          <option>1</option><option>2</option><option>3</option><option>4</option>
          <option>5</option><option>6</option><option>7</option><option>8</option>
        </select>
      </div>
    </div>

    <div style="display:flex;flex-direction:column;gap:6px;">
      <label style="font-size:12px;font-weight:600;color:#8E8E93;letter-spacing:0.06em;">SPECIAL REQUESTS</label>
      <textarea id="res-notes" placeholder="Any notes for the team..." rows="3"
        style="background:#0D1018;border:1px solid #FFFFFF1A;border-radius:10px;
        padding:10px 14px;color:#F5F5F7;font-family:'Inter',sans-serif;font-size:14px;
        outline:none;width:100%;resize:none;color-scheme:dark;"></textarea>
    </div>

    <div style="display:flex;gap:12px;">
      <button id="res-confirm" style="flex:1;background:#FF6B00;color:#111;padding:12px 20px;
        border-radius:12px;font-size:14px;font-weight:700;cursor:pointer;border:none;
        box-shadow:0 8px 20px #FF6B0066;">Confirm Reservation</button>
      <button id="res-cancel" style="background:transparent;color:#C8CDD8;padding:12px 20px;
        border-radius:12px;font-size:14px;font-weight:500;cursor:pointer;
        border:1px solid #FFFFFF1A;">Cancel</button>
    </div>
  </div>
</div>
```

---

## Step 2 — Focus styles (add to existing `<style>` block)

Add this inside the existing `<style>` tag in the `<head>`:
```css
#res-date:focus, #res-time:focus, #res-party:focus, #res-notes:focus {
  border-color: #FF6B00 !important;
}
```

---

## Step 3 — JavaScript (add to inline `<script>` before `</body>`)

```js
// Modal open/close
var modal = document.getElementById('reservation-modal');

function openModal() { modal.style.display = 'flex'; }
function closeModal() { modal.style.display = 'none'; }

document.querySelector('.btn-reserve').addEventListener('click', openModal);
document.getElementById('res-cancel').addEventListener('click', closeModal);

// Close on overlay click (not on inner card click)
modal.addEventListener('click', function(e) {
  if (e.target === modal) closeModal();
});

// Confirm
document.getElementById('res-confirm').addEventListener('click', function() {
  var date = document.getElementById('res-date').value;
  var time = document.getElementById('res-time').value;
  if (!date || !time) {
    showToast('Please select a date and time.');
    return;
  }
  // Format: "June 12" style
  var d = new Date(date + 'T' + time);
  var dateStr = d.toLocaleDateString('en-US', { month: 'long', day: 'numeric' });
  var timeStr = d.toLocaleTimeString('en-US', { hour: 'numeric', minute: '2-digit' });
  showToast('Booth reserved for ' + dateStr + ' at ' + timeStr + '!');
  closeModal();
  // Reset form
  document.getElementById('res-date').value = '';
  document.getElementById('res-time').value = '';
  document.getElementById('res-party').value = '';
  document.getElementById('res-notes').value = '';
});
```

(Requires `showToast` — copy the toast helper from Task 02 into this script block if not present.)

---

## Constraints
- The modal uses only inline styles and does NOT add new CSS classes
- The existing `.btn-reserve` button HTML must NOT be modified
- Pressing Escape key should also close the modal (optional enhancement):
  `document.addEventListener('keydown', function(e){ if(e.key==='Escape') closeModal(); })`
