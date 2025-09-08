<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Raushan's Followers Shop</title>
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#06b6d4; --muted:#94a3b8; --glass: rgba(255,255,255,0.03);
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;color:#e6eef6;background:linear-gradient(180deg,var(--bg),#071025);min-height:100vh;display:flex;align-items:center;justify-content:center;padding:28px}
    .wrap{width:100%;max-width:1100px}
    header{display:flex;align-items:center;gap:18px;margin-bottom:22px}
    .logo{background:linear-gradient(90deg,var(--accent),#7c3aed);padding:12px 16px;border-radius:12px;font-weight:700;color:#021226}
    h1{margin:0;font-size:20px}
    p.lead{color:var(--muted);margin:6px 0 0}

    .grid{display:grid;grid-template-columns:1fr 360px;gap:24px}

    .plans{display:flex;flex-direction:column;gap:16px}
    .plan{background:linear-gradient(180deg,var(--card), #081226);padding:18px;border-radius:12px;box-shadow:0 6px 30px rgba(2,6,23,0.6);border:1px solid rgba(255,255,255,0.02)}
    .plan h3{margin:0;font-size:18px}
    .price{font-weight:800;font-size:28px;margin:8px 0}
    .desc{color:var(--muted);margin-bottom:12px}
    .actions{display:flex;gap:10px;align-items:center}
    .btn{background:var(--accent);color:#022227;padding:10px 14px;border-radius:8px;border:none;cursor:pointer;font-weight:600}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

    .side{position:relative;background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.02)}
    .contact-row{display:flex;align-items:center;gap:12px;margin-bottom:12px}
    .contact-row b{display:block}
    .qr{width:100%;text-align:center;margin-top:12px}
    .qr img{width:200px;height:200px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:var(--glass);padding:8px}
    footer{margin-top:18px;color:var(--muted);font-size:13px}

    .modal-backdrop{position:fixed;inset:0;background:rgba(2,6,23,0.6);display:none;align-items:center;justify-content:center;padding:20px}
    .modal{background:#061226;padding:20px;border-radius:12px;max-width:420px;width:100%;border:1px solid rgba(255,255,255,0.03)}
    .modal h4{margin:0 0 8px}
    .modal .qrbig{display:flex;gap:12px;align-items:center}
    .modal .qrbig img{width:160px;height:160px;border-radius:8px}
    .modal .meta{color:var(--muted)}
    .close{position:absolute;right:14px;top:12px;background:transparent;border:0;color:var(--muted);cursor:pointer}

    @media (max-width:900px){.grid{grid-template-columns:1fr;}.side{order:2}.plans{order:1}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">RAUSHAN</div>
      <div>
        <h1>Followers Shop — Buy Instagram Followers</h1>
        <p class="lead">Buy real-looking followers instantly. Secure UPI payments. Support: WhatsApp / Email.</p>
      </div>
    </header>

    <div class="grid">
      <div class="plans">

        <div class="plan">
          <h3>50 Followers</h3>
          <div class="price">₹10</div>
          <div class="desc">Starter pack for testing.</div>
          <div class="actions">
            <button class="btn" data-amount="10" data-plan="50">Buy Now (UPI)</button>
            <button class="btn ghost" data-amount="10" data-plan="50" data-pay-online="true">Pay & Message</button>
          </div>
        </div>

        <div class="plan">
          <h3>100 Followers</h3>
          <div class="price">₹20</div>
          <div class="desc">Good for boosting small accounts.</div>
          <div class="actions">
            <button class="btn" data-amount="20" data-plan="100">Buy Now (UPI)</button>
            <button class="btn ghost" data-amount="20" data-plan="100" data-pay-online="true">Pay & Message</button>
          </div>
        </div>

        <div class="plan">
          <h3>200 Followers</h3>
          <div class="price">₹35</div>
          <div class="desc">Double boost for new users.</div>
          <div class="actions">
            <button class="btn" data-amount="35" data-plan="200">Buy Now (UPI)</button>
            <button class="btn ghost" data-amount="35" data-plan="200" data-pay-online="true">Pay & Message</button>
          </div>
        </div>

        <div class="plan">
          <h3>500 Followers</h3>
          <div class="price">₹45</div>
          <div class="desc">Solid growth for your profile.</div>
          <div class="actions">
            <button class="btn" data-amount="45" data-plan="500">Buy Now (UPI)</button>
            <button class="btn ghost" data-amount="45" data-plan="500" data-pay-online="true">Pay & Message</button>
          </div>
        </div>

        <div class="plan">
          <h3>1,000 Followers</h3>
          <div class="price">₹80</div>
          <div class="desc">Fast delivery. Best for small accounts.</div>
          <div class="actions">
            <button class="btn" data-amount="80" data-plan="1000">Buy Now (UPI)</button>
            <button class="btn ghost" data-amount="80" data-plan="1000" data-pay-online="true">Pay & Message</button>
          </div>
        </div>

        <div class="plan">
          <h3>2,000 Followers</h3>
          <div class="price">₹150</div>
          <div class="desc">Level up your reach quickly.</div>
          <div class="actions">
            <button class="btn" data-amount="150" data-plan="2000">Buy Now (UPI)</button>
            <button class="btn ghost" data-amount="150" data-plan="2000" data-pay-online="true">Pay & Message</button>
          </div>
        </div>

        <div class="plan">
          <h3>10,000 Followers</h3>
          <div class="price">₹700</div>
          <div class="desc">Massive growth package.</div>
          <div class="actions">
            <button class="btn" data-amount="700" data-plan="10000">Buy Now (UPI)</button>
            <button class="btn ghost" data-amount="700" data-plan="10000" data-pay-online="true">Pay & Message</button>
          </div>
        </div>

      </div>

      <aside class="side">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
          <div>
            <div style="color:var(--muted);font-size:13px">WhatsApp</div>
            <div><b>+91 92795 16933</b></div>
          </div>
          <div>
            <div style="color:var(--muted);font-size:13px">Email</div>
            <div><b>kraushankumar437@gmail.com</b></div>
          </div>
        </div>

        <div style="border-top:1px solid rgba(255,255,255,0.02);padding-top:12px">
          <div style="color:var(--muted);font-size:13px">UPI ID</div>
          <div style="font-weight:700;margin-top:6px">9279516033@fam</div>

          <div class="qr">
            <div style="color:var(--muted);font-size:13px">Scan to Pay</div>
            <img id="side-qr" alt="UPI QR">
          </div>

          <div style="margin-top:12px;display:flex;gap:8px">
            <a id="wa-link" class="btn" href="#">Message on WhatsApp</a>
            <a class="btn ghost" href="mailto:kraushankumar437@gmail.com">Email Us</a>
          </div>
        </div>

        <footer>
          <div>Need help? Message on WhatsApp and send your Instagram handle after payment.</div>
        </footer>
      </aside>
    </div>
  </div>

  <div id="modal-back" class="modal-backdrop">
    <div class="modal">
      <button class="close" id="close-modal">✕</button>
      <h4 id="modal-title">Pay with UPI</h4>
      <div class="qrbig" style="margin-top:8px">
        <img id="modal-qr" alt="UPI QR">
        <div style="flex:1">
          <div class="meta">UPI ID: <b>9279516033@fam</b></div>
          <div style="height:8px"></div>
          <div class="meta">Amount: <b id="modal-amount">₹10</b></div>
          <div style="height:12px"></div>
          <div style="display:flex;gap:8px">
            <button class="btn" id="open-upi">Open in UPI App</button>
            <button class="btn ghost" id="copy-upi">Copy UPI</button>
          </div>
          <div style="height:12px"></div>
          <div style="color:var(--muted);font-size:13px">After payment, message us on WhatsApp with your Instagram handle to receive followers.</div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const UPI_ID = '9279516033@fam';
    const UPI_NAME = 'Raushan';
    const WA_NUMBER = '919279516933';

    function upiUri(amount, note){
      const tn = note || 'Buy Followers';
      return `upi://pay?pa=${encodeURIComponent(UPI_ID)}&pn=${encodeURIComponent(UPI_NAME)}&am=${encodeURIComponent(amount)}&cu=INR&tn=${encodeURIComponent(tn)}`;
    }

    function qrFor(data, size='200x200'){
      return `https://api.qrserver.com/v1/create-qr-code/?size=${size}&data=${encodeURIComponent(data)}`;
    }

    document.getElementById('side-qr').src = qrFor(upiUri(1), '200x200');
    document.getElementById('wa-link').href = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent('Hello, I want to buy Instagram followers.')}`;

    const modalBack = document.getElementById('modal-back');
    const modalAmount = document.getElementById('modal-amount');
    const modalQr = document.getElementById('modal-qr');
    const modalTitle = document.getElementById('modal-title');
    const openUpiBtn = document.getElementById('open-upi');
    const copyUpiBtn = document.getElementById('copy-upi');

    function openModal(amount, plan){
      modalAmount.textContent = '₹' + amount;
      modalTitle.textContent = `Pay for ${plan} followers`;
      const uri = upiUri(amount, `Payment for ${plan} followers`);
      modalQr.src = qrFor(uri, '300x300');
      modalBack.style.display = 'flex';

      openUpiBtn.onclick = () => { window.location.href = uri; };
      copyUpiBtn.onclick = async () => {
        try{
          await navigator.clipboard.writeText(uri);
          copyUpiBtn.textContent = 'Copied!';
          setTimeout(()=> copyUpiBtn.textContent = 'Copy UPI', 1600);
        }catch(e){ alert('Copy failed — please copy manually: ' + uri); }
      };
    }

    document.getElementById('close-modal').onclick = ()=> modalBack.style.display='none';
    modalBack.onclick = (e)=>{ if(e.target===modalBack) modalBack.style.display='none'; };

    document.querySelectorAll('.plan .btn').forEach(btn=>{
      btn.addEventListener('click', (e)=>{
        const amount = e.currentTarget.getAttribute('data-amount');
        const plan = e.currentTarget.getAttribute('data-plan');
        if(e.currentTarget.hasAttribute('data-pay-online')){
          const wa = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent('I paid ₹' + amount + ' for ' + plan + ' followers. My Instagram handle:')}`;
          window.open(wa, '_blank');
          openModal(amount, plan);
        } else {
          const uri = upiUri(amount, `Payment for ${plan} followers`);
          openModal(amount, plan);
          setTimeout(()=>{ window.location.href = uri; }, 300);
        }
      });
    });
  </script>
</body>
</html>
