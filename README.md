<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ANA MOTORS | Stock & Billing</title>
<style>
:root{--navy:#14243b;--blue:#1769aa;--bg:#f3f6fa;--ink:#172334;--muted:#64748b;--line:#dce4ee;--green:#16834a;--red:#c0392b}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px Arial,sans-serif}
header{background:linear-gradient(120deg,#101d30,#1c4772);color:white;padding:22px 18px}
.wrap{max-width:1100px;margin:auto}header h1{margin:0;font-size:26px;letter-spacing:1px}header p{margin:6px 0 0;color:#d7e6f5}
nav{display:flex;gap:8px;flex-wrap:wrap;margin:16px 0}nav button,.btn{border:0;border-radius:8px;padding:10px 14px;background:var(--blue);color:white;font-weight:700;cursor:pointer}nav button{background:white;color:var(--navy);border:1px solid var(--line)}nav button.active{background:var(--navy);color:white}
main{max-width:1100px;margin:auto;padding:0 16px 30px}.panel{display:none}.panel.active{display:block}.card{background:white;border:1px solid var(--line);border-radius:12px;padding:18px;margin:12px 0;box-shadow:0 2px 8px #12243b08}
h2{margin:0 0 14px;font-size:20px}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px}
label{display:block;font-size:13px;color:var(--muted);margin-bottom:5px}input,select,textarea{width:100%;padding:10px;border:1px solid #cbd5e1;border-radius:8px;font:inherit;background:white}input:focus,select:focus{outline:2px solid #9bc8ed;border-color:var(--blue)}
.form-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.secondary{background:#e8eef5;color:#1d3553}.danger{background:var(--red)}.success{background:var(--green)}
table{width:100%;border-collapse:collapse;min-width:580px}th,td{text-align:left;padding:10px;border-bottom:1px solid var(--line)}th{font-size:13px;color:var(--muted);background:#f8fafc}
.table-wrap{overflow:auto}.stat{font-size:25px;font-weight:800;margin-top:5px}.muted{color:var(--muted);font-size:13px}.pill{padding:4px 8px;border-radius:20px;background:#eaf5ee;color:#17663b;font-size:12px}.low{background:#fff0e8;color:#a33b16}
.bill-card{border:2px solid #14243b!important;border-radius:12px;padding:24px!important;background:#fff}.bill-head{display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap;border-bottom:3px double #14243b;padding:8px 0 18px}.bill-brand{font-size:32px;letter-spacing:3px;margin:0 0 7px;color:#14243b}.bill-subtitle{font-weight:800;letter-spacing:2px;color:#1769aa;font-size:13px}.bill-tagline{font-size:11px;color:#64748b;letter-spacing:1px;margin-top:6px}.invoice-box{border:1px solid #cbd5e1;border-radius:8px;padding:10px 12px;min-width:190px}.invoice-box label{font-weight:700;color:#64748b}.invoice-box input{border:0;border-bottom:1px solid #cbd5e1;border-radius:0;padding:5px 0;font-weight:700;color:#14243b}.customer-box{border:1px solid #dce4ee;border-radius:8px;padding:14px;margin-top:16px;background:#fbfcfe}.customer-box .grid{gap:14px}.bill-section-title{font-size:13px;letter-spacing:1px;font-weight:800;color:#14243b;margin:0 0 10px}.bill-lines{margin-top:20px}.bill-table{border:1px solid #dce4ee;border-radius:8px;overflow:hidden}.bill-table table{min-width:0}.bill-table th{background:#14243b;color:#fff;font-size:12px;letter-spacing:.5px;text-transform:uppercase}.bill-table td{padding:12px 10px}.bill-table tr:last-child td{border-bottom:0}.bill-table td:nth-child(2),.bill-table td:nth-child(3),.bill-table td:nth-child(4){font-variant-numeric:tabular-nums}.bill-bottom{display:flex;justify-content:space-between;gap:18px;flex-wrap:wrap;margin-top:18px}.bill-payment{font-size:13px;color:#475569;padding-top:8px}.total{margin-left:auto;min-width:260px;max-width:340px;text-align:right;font-size:14px;line-height:2;border:1px solid #dce4ee;border-radius:8px;padding:12px 16px;background:#fbfcfe}.total strong{display:block;border-top:2px solid #14243b;margin-top:5px;padding-top:8px;font-size:22px;color:#14243b}.bill-footer{border-top:1px solid #dce4ee;margin-top:22px;padding-top:14px;text-align:center;color:#475569;font-size:12px}.bill-signatures{display:flex;justify-content:space-between;gap:30px;margin-top:28px;font-size:11px;color:#64748b}.bill-signatures span{border-top:1px solid #94a3b8;padding-top:6px;min-width:145px;text-align:center}
.small-btn{padding:6px 9px;font-size:12px;margin:2px}.empty{text-align:center;color:var(--muted);padding:25px}
footer{text-align:center;color:var(--muted);padding:20px;font-size:12px}
@media(max-width:600px){header h1{font-size:22px}.card{padding:14px}nav button{flex:1}.bill-head>*{width:100%}}
@media print{body{background:white}header,nav,.no-print,footer{display:none!important}main{padding:0;max-width:none}.panel{display:none!important}#billing.panel.active{display:block!important}.card{border:0;box-shadow:none;padding:0}.bill-card{border:2px solid #14243b!important;padding:22px!important;border-radius:0;box-shadow:none!important}.bill-head{border-bottom:3px double #14243b}.bill-lines{overflow:visible}.bill-table{overflow:visible}table{min-width:0}th,td{padding:8px}.print-only{display:block!important}.no-print{display:none!important}.customer-box{background:#fff}.total{background:#fff}.bill-footer{margin-top:28px}}
.print-only{display:none}
</style>
</head>
<body>
<header><div class="wrap"><h1>ANA MOTORS</h1><p>Product Management • Stock Control • Customer Billing</p></div></header>
<section id="authPanel" class="card" style="max-width:460px;margin:22px auto;padding:22px">
<h2>ANA MOTORS Admin Login</h2>
<p class="muted">Sign in with your registered Supabase admin account to access the shared bill book.</p>
<form id="loginForm">
<div style="margin:12px 0"><label>Admin email</label><input id="loginEmail" type="email" autocomplete="username" required></div>
<div style="margin:12px 0"><label>Password</label><input id="loginPassword" type="password" autocomplete="current-password" required></div>
<button class="btn" type="submit">Sign in</button>
<p id="loginMessage" class="muted" role="status"></p>
</form></section>
<main id="appMain" style="display:none">
<nav class="no-print">
<button class="active" data-tab="dashboard">Dashboard</button><button data-tab="products">Products & Stock</button><button data-tab="billing">Create Bill</button><button data-tab="history">Sales History</button><button type="button" onclick="signOutAdmin()">Sign out</button>
</nav>
<section id="dashboard" class="panel active">
<div class="grid">
<div class="card"><div class="muted">Products</div><div class="stat" id="statProducts">0</div></div>
<div class="card"><div class="muted">Units in stock</div><div class="stat" id="statUnits">0</div></div>
<div class="card"><div class="muted">Low stock items</div><div class="stat" id="statLow">0</div></div>
<div class="card"><div class="muted">Total sales income</div><div class="stat" id="statSales">Rs. 0.00</div></div>
<div class="card"><div class="muted">Gross profit</div><div class="stat" id="statProfit">Rs. 0.00</div></div>
</div>
<div class="card"><h2>Date-by-date profit report</h2>
<p class="muted">Daily profit = sales income after discounts minus the recorded purchase cost of items sold.</p>
<div class="table-wrap"><table><thead><tr><th>Date</th><th>Sales income</th><th>Cost of goods</th><th>Profit</th></tr></thead><tbody id="dailyProfitRows"><tr><td colspan="4" class="empty">No sales recorded yet.</td></tr></tbody></table></div>
</div>
<div class="card"><h2>Low stock alert</h2><div id="lowStockList" class="muted">No products need restocking.</div></div>
<div class="card"><h2>Quick actions</h2><div class="form-actions"><button class="btn" onclick="showTab('products')">Add product</button><button class="btn success" onclick="showTab('billing')">Create a bill</button></div></div>
</section>
<section id="products" class="panel">
<div class="card">
<h2 id="productFormTitle">Add a product</h2>
<form id="productForm">
<input type="hidden" id="editId">
<div class="grid">
<div><label>Product name *</label><input id="pName" required placeholder="e.g. Number Plate Holder"></div>
<div><label>Product code / SKU</label><input id="pCode" placeholder="Optional"></div>
<div><label>Category</label><input id="pCategory" placeholder="e.g. Accessories"></div>
<div><label>Selling price (LKR) *</label><input id="pPrice" type="number" min="0" step="0.01" required></div>
<div><label>Purchase cost (LKR)</label><input id="pCost" type="number" min="0" step="0.01" value="0"></div>
<div><label>Quantity in stock *</label><input id="pQty" type="number" min="0" step="1" required></div>
<div><label>Low-stock alert level</label><input id="pMin" type="number" min="0" step="1" value="3"></div>
</div>
<div class="form-actions"><button class="btn" type="submit">Save product</button><button class="btn secondary" type="button" onclick="resetProductForm()">Clear</button></div>
</form></div>
<div class="card"><h2>Product inventory</h2><div class="grid no-print" style="margin-bottom:12px"><div><label>Search products</label><input id="productSearch" placeholder="Search name, code or category" oninput="renderProducts()"></div></div><div class="table-wrap"><table><thead><tr><th>Product</th><th>Code</th><th>Price</th><th>Cost</th><th>Stock</th><th>Status</th><th class="no-print">Actions</th></tr></thead><tbody id="productRows"></tbody></table></div></div>
</section>
<section id="billing" class="panel">
<div class="card bill-card">
<div class="bill-head"><div><h1 class="bill-brand">ANA MOTORS</h1><div class="bill-subtitle">SALES INVOICE</div><div class="bill-tagline">SPARE PARTS • ACCESSORIES • MOTORING</div></div><div class="invoice-box"><label>INVOICE NUMBER</label><input id="invoiceNo" readonly><label style="margin-top:8px">INVOICE DATE</label><input id="billDate" type="date"></div></div>
<div class="customer-box"><div class="bill-section-title">BILL TO / CUSTOMER DETAILS</div><div class="grid">
<div><label>Customer name</label><input id="customerName" placeholder="Customer name"></div>
<div><label>Customer phone</label><input id="customerPhone" placeholder="Phone number"></div>
</div></div>
<div class="bill-lines">
<h2 class="bill-section-title" style="margin-top:18px">ITEMS PURCHASED</h2>
<div class="grid no-print">
<div><label>Product</label><select id="billProduct"><option value="">Select product</option></select></div>
<div><label>Quantity</label><input id="billQty" type="number" min="1" step="1" value="1"></div>
<div style="align-self:end"><button class="btn" onclick="addBillItem()">Add to bill</button></div>
</div>
<div class="table-wrap bill-table"><table><thead><tr><th>Description</th><th>Qty</th><th>Unit price (LKR)</th><th>Amount (LKR)</th><th class="no-print">Remove</th></tr></thead><tbody id="billRows"><tr><td colspan="5" class="empty">No items added yet.</td></tr></tbody></table></div>
<div class="grid no-print" style="margin-top:12px">
<div><label>Discount (LKR)</label><input id="discount" type="number" min="0" step="0.01" value="0" oninput="renderBill()"></div>
<div><label>Payment method</label><select id="payment"><option>Cash</option><option>Bank transfer</option><option>Card</option><option>Other</option></select></div>
</div>
<div class="bill-bottom"><div class="bill-payment print-only"><b>Payment method:</b> <span id="printedPayment">Cash</span><br><b>Payment status:</b> Paid</div><div class="total" id="billTotals">Subtotal: Rs. 0.00<br>Discount: Rs. 0.00<br><strong>Total: Rs. 0.00</strong></div></div>
<div class="bill-signatures print-only"><span>Customer signature</span><span>Authorized signature</span></div>
<div class="bill-footer print-only"><b>THANK YOU FOR YOUR BUSINESS!</b><br>Please keep this invoice for your records.</div>
<div class="form-actions no-print"><button class="btn success" onclick="completeSale()">Save sale & reduce stock</button><button class="btn secondary" onclick="window.print()">Print / Save PDF</button><button class="btn secondary" onclick="clearBill()">Clear bill</button></div>
</div></div>
</section>
<section id="history" class="panel">
<div class="card"><h2>Sales history</h2><div class="table-wrap"><table><thead><tr><th>Invoice</th><th>Date</th><th>Customer</th><th>Items</th><th>Total</th><th>Payment</th><th class="no-print">Action</th></tr></thead><tbody id="salesRows"></tbody></table></div></div>
</section>
</main>
<footer>ANA MOTORS Stock & Billing • Shared cloud data • Supabase</footer>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL='https://jolnpsmwrydrmirppcfq.supabase.co';
const SUPABASE_ANON_KEY='sb_publishable_rxGktXj73XFkBLp-PPxaSQ_Ol6lit2m';
const supabaseClient=window.supabase.createClient(SUPABASE_URL,SUPABASE_ANON_KEY);
let db={products:[],sales:[]};
let billItems=[];
let currentAdmin=null;
let isRefreshing=false;
const loginForm=document.getElementById('loginForm');
const loginMessage=document.getElementById('loginMessage');
loginForm.addEventListener('submit',async e=>{e.preventDefault();loginMessage.textContent='Signing in…';const {data,error}=await supabaseClient.auth.signInWithPassword({email:loginEmail.value.trim(),password:loginPassword.value});if(error){loginMessage.textContent='Login failed: '+error.message;return;}await startAdminSession(data.user);});
async function startAdminSession(user){
 currentAdmin=user;
 const {data:isAdmin,error:adminError}=await supabaseClient.rpc('is_ana_admin');
 if(adminError||isAdmin!==true){await supabaseClient.auth.signOut();currentAdmin=null;loginMessage.textContent='This account is not registered as an ANA MOTORS admin. Add its Auth user ID to ana_admins first.';return;}
 document.getElementById('authPanel').style.display='none';document.getElementById('appMain').style.display='block';
 await loadSharedData();
}
async function signOutAdmin(){await supabaseClient.auth.signOut();currentAdmin=null;db={products:[],sales:[]};billItems=[];document.getElementById('appMain').style.display='none';document.getElementById('authPanel').style.display='block';loginPassword.value='';loginMessage.textContent='Signed out.';}
supabaseClient.auth.getSession().then(async ({data})=>{if(data.session)await startAdminSession(data.session.user);});
supabaseClient.auth.onAuthStateChange((_event,session)=>{if(!session&&currentAdmin){currentAdmin=null;document.getElementById('appMain').style.display='none';document.getElementById('authPanel').style.display='block';}});
async function loadSharedData(){if(!currentAdmin||isRefreshing)return;isRefreshing=true;try{const [pr,sr]=await Promise.all([supabaseClient.from('products').select('*').order('created_at',{ascending:true}),supabaseClient.from('sales').select('*').order('created_at',{ascending:false})]);if(pr.error)throw pr.error;if(sr.error)throw sr.error;db.products=(pr.data||[]).map(p=>({id:p.id,name:p.name,code:p.code||'',category:p.category||'',price:Number(p.price),cost:Number(p.cost||0),qty:Number(p.qty),min:Number(p.min_qty||0)}));db.sales=(sr.data||[]).map(s=>({id:s.id,invoice:s.invoice,date:s.sale_date,customer:s.customer,phone:s.phone,items:s.items||[],subtotal:Number(s.subtotal),discount:Number(s.discount),total:Number(s.total),payment:s.payment}));renderAll();invoiceNo.value=nextInvoice();}catch(err){alert('Could not load shared ANA MOTORS data: '+err.message);}finally{isRefreshing=false;}}
setInterval(()=>{if(currentAdmin&&!document.hidden)loadSharedData();},8000);
const money=n=>'Rs. '+Number(n||0).toLocaleString('en-LK',{minimumFractionDigits:2,maximumFractionDigits:2});
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
function save(){renderAll()}
function showTab(id){document.querySelectorAll('.panel').forEach(x=>x.classList.toggle('active',x.id===id));document.querySelectorAll('nav button').forEach(x=>x.classList.toggle('active',x.dataset.tab===id));if(id==='billing')refreshProductOptions()}
document.querySelectorAll('nav button').forEach(b=>b.addEventListener('click',()=>showTab(b.dataset.tab)));
function resetProductForm(){productForm.reset();editId.value='';pCost.value=0;pMin.value=3;productFormTitle.textContent='Add a product'}
productForm.addEventListener('submit',async e=>{e.preventDefault();if(!currentAdmin)return alert('Please sign in first.');let id=editId.value||crypto.randomUUID();let payload={id,name:pName.value.trim(),code:pCode.value.trim(),category:pCategory.value.trim(),price:+pPrice.value,cost:+pCost.value||0,qty:+pQty.value,min_qty:+pMin.value||0};const {error}=await supabaseClient.from('products').upsert(payload);if(error)return alert('Could not save product: '+error.message);resetProductForm();await loadSharedData();});
function editProduct(id){let p=db.products.find(x=>x.id===id);if(!p)return;editId.value=p.id;pName.value=p.name;pCode.value=p.code;pCategory.value=p.category;pPrice.value=p.price;pCost.value=p.cost;pQty.value=p.qty;pMin.value=p.min;productFormTitle.textContent='Edit product';window.scrollTo({top:0,behavior:'smooth'})}
async function deleteProduct(id){if(!confirm('Delete this product?'))return;const {error}=await supabaseClient.from('products').delete().eq('id',id);if(error)return alert('Could not delete product: '+error.message);await loadSharedData();}
function renderProducts(){let q=(productSearch.value||'').toLowerCase();let list=db.products.filter(p=>(p.name+' '+p.code+' '+p.category).toLowerCase().includes(q));productRows.innerHTML=list.length?list.map(p=>`<tr><td><b>${esc(p.name)}</b><div class="muted">${esc(p.category)}</div></td><td>${esc(p.code)}</td><td>${money(p.price)}</td><td>${money(p.cost)}</td><td>${p.qty}</td><td><span class="pill ${p.qty<=p.min?'low':''}">${p.qty<=p.min?'Low stock':'In stock'}</span></td><td class="no-print"><button class="btn small-btn secondary" onclick="editProduct('${p.id}')">Edit</button><button class="btn small-btn danger" onclick="deleteProduct('${p.id}')">Delete</button></td></tr>`).join(''):'<tr><td colspan="7" class="empty">No products found. Add your first product above.</td></tr>'}
function refreshProductOptions(){billProduct.innerHTML='<option value="">Select product</option>'+db.products.filter(p=>p.qty>0).map(p=>`<option value="${p.id}">${esc(p.name)} — ${money(p.price)} (${p.qty} left)</option>`).join('')}
function addBillItem(){let p=db.products.find(x=>x.id===billProduct.value),qty=+billQty.value;if(!p||qty<1)return alert('Select a product and enter a valid quantity.');let existing=billItems.find(x=>x.id===p.id);let already=existing?existing.qty:0;if(already+qty>p.qty)return alert('Not enough stock. Available: '+p.qty);if(existing)existing.qty+=qty;else billItems.push({id:p.id,name:p.name,price:p.price,cost:p.cost||0,qty});renderBill()}
function renderBill(){printedPayment.textContent=payment.value;billRows.innerHTML=billItems.length?billItems.map((x,i)=>`<tr><td>${esc(x.name)}</td><td>${x.qty}</td><td>${money(x.price)}</td><td>${money(x.price*x.qty)}</td><td class="no-print"><button class="btn small-btn danger" onclick="removeBillItem(${i})">Remove</button></td></tr>`).join(''):'<tr><td colspan="5" class="empty">No items added yet.</td></tr>';let sub=billItems.reduce((s,x)=>s+x.price*x.qty,0),disc=Math.min(Math.max(0,+discount.value||0),sub);billTotals.innerHTML=`Subtotal: ${money(sub)}<br>Discount: ${money(disc)}<br><strong>Total: ${money(sub-disc)}</strong>`}
function removeBillItem(i){billItems.splice(i,1);renderBill()}
function clearBill(){billItems=[];customerName.value='';customerPhone.value='';discount.value=0;renderBill()}
function nextInvoice(){let d=new Date();return 'ANA-'+d.getFullYear()+String(d.getMonth()+1).padStart(2,'0')+String(d.getDate()).padStart(2,'0')+'-'+crypto.randomUUID().slice(0,8).toUpperCase()}
async function completeSale(){if(!currentAdmin)return alert('Please sign in first.');if(!billItems.length)return alert('Add at least one item.');let sub=billItems.reduce((s,x)=>s+x.price*x.qty,0),disc=Math.min(Math.max(0,+discount.value||0),sub);let sale={invoice:invoiceNo.value,date:billDate.value,customer:customerName.value.trim()||'Walk-in customer',phone:customerPhone.value.trim(),items:billItems.map(x=>({...x})),subtotal:sub,discount:disc,total:sub-disc,payment:payment.value};const {error}=await supabaseClient.rpc('complete_ana_sale',{p_sale:sale});if(error){alert('Bill was not saved: '+error.message);return;}await loadSharedData();alert('Bill saved to shared ANA MOTORS database. Both admins can now see it.');clearBill();invoiceNo.value=nextInvoice();refreshProductOptions()}
function renderSales(){salesRows.innerHTML=db.sales.length?db.sales.map((s,i)=>`<tr><td>${esc(s.invoice)}</td><td>${esc(s.date)}</td><td>${esc(s.customer)}</td><td>${s.items.reduce((a,x)=>a+x.qty,0)}</td><td><b>${money(s.total)}</b></td><td>${esc(s.payment)}</td><td class="no-print"><button class="btn small-btn secondary" onclick="reprintSale(${i})">View / Print</button></td></tr>`).join(''):'<tr><td colspan="7" class="empty">No sales recorded yet.</td></tr>'}
function reprintSale(i){let s=db.sales[i];let rows=s.items.map(x=>`<tr><td>${esc(x.name)}</td><td>${x.qty}</td><td>${money(x.price)}</td><td>${money(x.qty*x.price)}</td></tr>`).join('');let w=window.open('','_blank');if(!w)return alert('Please allow pop-ups to print invoices.');w.document.write(`<html><head><title>${esc(s.invoice)}</title><style>body{font:14px Arial;padding:28px;color:#172334;border:2px solid #14243b;margin:18px}h1{margin-bottom:4px;text-align:center;letter-spacing:3px;font-size:30px}h2{text-align:center;font-size:13px;letter-spacing:2px;margin-top:0;border-bottom:3px double #14243b;padding-bottom:16px}table{width:100%;border-collapse:collapse;margin-top:25px}td,th{padding:11px;border-bottom:1px solid #ddd;text-align:left}th{background:#14243b;color:white;text-transform:uppercase;font-size:11px}.right{text-align:right;line-height:2}.meta{background:#f8fafc;padding:12px;border:1px solid #dce4ee;border-radius:6px;line-height:1.8}.grand{font-size:21px;border-top:2px solid #14243b;padding-top:8px}footer{text-align:center;border-top:1px solid #ddd;padding-top:16px;margin-top:30px;font-size:12px}</style></head><body><h1>ANA MOTORS</h1><h2>SALES INVOICE</h2><div class="meta"><b>Invoice:</b> ${esc(s.invoice)}<br><b>Date:</b> ${esc(s.date)}<br><b>Customer:</b> ${esc(s.customer)}<br><b>Phone:</b> ${esc(s.phone)}</div><table><tr><th>Item</th><th>Qty</th><th>Price</th><th>Amount</th></tr>${rows}</table><p class="right">Subtotal: ${money(s.subtotal)}<br>Discount: ${money(s.discount)}<br><b class="grand">TOTAL: ${money(s.total)}</b><br>Payment: ${esc(s.payment)}</p><footer><b>THANK YOU FOR YOUR BUSINESS!</b><br>Please keep this invoice for your records.</footer><script>window.onload=()=>window.print()<\/script></body></html>`);w.document.close()}
function renderDashboard(){let units=db.products.reduce((a,p)=>a+p.qty,0),low=db.products.filter(p=>p.qty<=p.min);statProducts.textContent=db.products.length;statUnits.textContent=units;statLow.textContent=low.length;statSales.textContent=money(db.sales.reduce((a,s)=>a+s.total,0));const profitOf=s=>s.total-s.items.reduce((v,x)=>v+((x.cost||0)*x.qty),0);statProfit.textContent=money(db.sales.reduce((a,s)=>a+profitOf(s),0));const byDate={};db.sales.forEach(s=>{const d=s.date||'Date not recorded';if(!byDate[d])byDate[d]={income:0,cost:0,profit:0};byDate[d].income+=s.total;byDate[d].cost+=s.items.reduce((v,x)=>v+((x.cost||0)*x.qty),0);byDate[d].profit+=profitOf(s)});const dates=Object.keys(byDate).sort((a,b)=>b.localeCompare(a));dailyProfitRows.innerHTML=dates.length?dates.map(d=>`<tr><td>${esc(d)}</td><td>${money(byDate[d].income)}</td><td>${money(byDate[d].cost)}</td><td><b>${money(byDate[d].profit)}</b></td></tr>`).join(''):'<tr><td colspan="4" class="empty">No sales recorded yet.</td></tr>';lowStockList.innerHTML=low.length?low.map(p=>`<div style="padding:7px 0;border-bottom:1px solid var(--line)"><b>${esc(p.name)}</b> — ${p.qty} left (alert at ${p.min})</div>`).join(''):'No products need restocking.'}
function renderAll(){renderProducts();renderDashboard();renderSales();refreshProductOptions();renderBill()}
billDate.value=new Date().toISOString().slice(0,10);
</script>
</body></html>
