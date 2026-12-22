<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مطاعم حلب</title>

<style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Arial;
background:#fff8f3;
color:#333;
padding-bottom:85px;
}
header{
background:#c90024;
color:white;
padding:20px;
text-align:center;
border-radius:0 0 25px 25px;
}
header h1{margin:5px}
button{
border:0;
border-radius:10px;
padding:12px;
background:#ffca28;
font-weight:bold;
cursor:pointer;
}
input,textarea,select{
width:100%;
padding:12px;
margin:7px 0;
border:1px solid #ddd;
border-radius:10px;
font-size:15px;
}
.page{display:none;padding:15px}
.page.active{display:block}
.card{
background:white;
padding:15px;
margin:12px 0;
border-radius:15px;
box-shadow:0 2px 8px #ddd;
}
.card img{
width:100%;
height:180px;
object-fit:cover;
border-radius:12px;
}
.price{color:#c90024;font-weight:bold}
nav{
position:fixed;
bottom:0;
width:100%;
background:white;
display:flex;
justify-content:space-around;
padding:10px 2px;
box-shadow:0 -2px 10px #ddd;
}
nav button{
background:white;
font-size:12px;
padding:7px 3px;
}
h2{color:#c90024}
.small{font-size:13px;color:#777}
</style>
</head>

<body>

<header>
<h1>🍔 مطاعم حلب</h1>
<p>منصتك للشراء والبيع</p>
</header>

<!-- الرئيسية -->
<section id="home" class="page active">
<h2>أهلاً بك في مطاعم حلب ❤️</h2>
<input id="search" placeholder="ابحث عن وجبة..." oninput="showProducts()">
<div id="products"></div>
</section>

<!-- صفحة البائع -->
<section id="seller" class="page">
<h2>🏪 بضائعي</h2>

<div class="card">
<h3>إضافة منتج جديد</h3>

<input id="productName" placeholder="اسم المنتج">

<textarea id="productDesc" placeholder="وصف المنتج"></textarea>

<input id="productPrice" type="number" placeholder="السعر">

<input id="sellerName" placeholder="اسم البائع أو المطعم">

<label>صورة المنتج:</label>
<input id="productImage" type="file" accept="image/*">

<button onclick="addProduct()">إضافة المنتج</button>
</div>

<h3>منتجاتي</h3>
<div id="myProducts"></div>

<h2>📦 الطلبات الواردة إليّ</h2>
<div id="sellerOrders"></div>
</section>

<!-- السلة -->
<section id="cart" class="page">
<h2>🛒 سلة المشتريات</h2>
<div id="cartItems"></div>
<h3 id="total"></h3>
<input id="buyerName" placeholder="اسم المشتري">
<input id="buyerPhone" placeholder="رقم الهاتف">
<textarea id="buyerAddress" placeholder="عنوان التوصيل"></textarea>
<button onclick="sendOrder()">تأكيد الطلب</button>
</section>

<!-- مشترياتي -->
<section id="myorders" class="page">
<h2>📦 مشترياتي</h2>
<div id="myOrders"></div>
</section>

<!-- لوحة المالكة -->
<section id="admin" class="page">
<h2>👑 لوحة إدارة التطبيق</h2>
<p>جميع الطلبات الواردة إلى المنصة:</p>
<div id="allOrders"></div>
</section>

<!-- الحساب -->
<section id="account" class="page">
<h2>👤 حسابي</h2>
<input id="accountName" placeholder="اسمك">
<button onclick="saveAccount()">حفظ الاسم</button>
<p id="savedName"></p>
</section>

<nav>
<button onclick="openPage('home')">🏠<br>الرئيسية</button>
<button onclick="openPage('seller')">🏪<br>بضائعي</button>
<button onclick="openPage('cart')">🛒<br>السلة</button>
<button onclick="openPage('myorders')">📦<br>مشترياتي</button>
<button onclick="openPage('admin')">👑<br>إدارتي</button>
<button onclick="openPage('account')">👤<br>حسابي</button>
</nav>

<script>

let products=JSON.parse(localStorage.getItem("products")||"[]");
let orders=JSON.parse(localStorage.getItem("orders")||"[]");
let cart=[];

function saveData(){
localStorage.setItem("products",JSON.stringify(products));
localStorage.setItem("orders",JSON.stringify(orders));
}

function openPage(id){
document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
document.getElementById(id).classList.add("active");

showProducts();
showMyProducts();
showCart();
showOrders();
}

function showProducts(){
let box=document.getElementById("products");
let search=document.getElementById("search").value.toLowerCase();
box.innerHTML="";

products.filter(p=>p.name.toLowerCase().includes(search)).forEach(p=>{
box.innerHTML+=`
<div class="card">
${p.image?`<img src="${p.image}">`:""}
<h3>${p.name}</h3>
<p>${p.desc}</p>
<p>البائع: ${p.seller}</p>
<p class="price">${p.price} ل.س</p>
<button onclick="addCart(${p.id})">أضف إلى السلة</button>
</div>`;
});
}

function addProduct(){
let name=document.getElementById("productName").value;
let desc=document.getElementById("productDesc").value;
let price=document.getElementById("productPrice").value;
let seller=document.getElementById("sellerName").value;
let file=document.getElementById("productImage").files[0];

if(!name||!price||!seller){
alert("املئي اسم المنتج والسعر واسم البائع");
return;
}

function finish(image){
products.push({
id:Date.now(),
name,desc,price,seller,image
});
saveData();
showMyProducts();
showProducts();
alert("تمت إضافة المنتج");
}

if(file){
let reader=new FileReader();
reader.onload=()=>finish(reader.result);
reader.readAsDataURL(file);
}else{
finish("");
}
}

function showMyProducts(){
let box=document.getElementById("myProducts");
box.innerHTML="";
products.forEach(p=>{
box.innerHTML+=`
<div class="card">
<h3>${p.name}</h3>
<p>${p.price} ل.س</p>
<button onclick="deleteProduct(${p.id})">حذف المنتج</button>
</div>`;
});
}

function deleteProduct(id){
products=products.filter(p=>p.id!==id);
saveData();
showMyProducts();
showProducts();
}

function addCart(id){
let p=products.find(x=>x.id===id);
cart.push(p);
alert("تمت إضافة المنتج للسلة");
}

function showCart(){
let box=document.getElementById("cartItems");
box.innerHTML="";
let sum=0;

cart.forEach((p,i)=>{
sum+=Number(p.price);
box.innerHTML+=`
<div class="card">
${p.name} - ${p.price} ل.س
<button onclick="cart.splice(${i},1);showCart()">حذف</button>
</div>`;
});

document.getElementById("total").innerText="المجموع: "+sum+" ل.س";
}

function sendOrder(){
let name=document.getElementById("buyerName").value;
let phone=document.getElementById("buyerPhone").value;
let address=document.getElementById("buyerAddress").value;

if(cart.length===0||!name||!phone||!address){
alert("أكملي بيانات الطلب أولاً");
return;
}

let groups={};

cart.forEach(p=>{
if(!groups[p.seller])groups[p.seller]=[];
groups[p.seller].push(p);
});

Object.keys(groups).forEach(seller=>{
orders.push({
id:Date.now()+Math.random(),
buyer:name,
phone,
address,
seller,
items:groups[seller],
status:"طلب جديد"
});
});

saveData();
cart=[];
showCart();
showOrders();
alert("تم تسجيل طلبك بنجاح");
openPage("myorders");
}

function showOrders(){
let sellerBox=document.getElementById("sellerOrders");
let adminBox=document.getElementById("allOrders");
let buyerBox=document.getElementById("myOrders");

sellerBox.innerHTML="";
adminBox.innerHTML="";
buyerBox.innerHTML="";

let seller=document.getElementById("sellerName").value;
let buyer=document.getElementById("buyerName").value;

orders.forEach(o=>{
let details=`
<p>رقم الطلب: ${o.id}</p>
<p>المشتري: ${o.buyer}</p>
<p>الهاتف: ${o.phone}</p>
<p>العنوان: ${o.address}</p>
<p>البائع: ${o.seller}</p>
<p>المنتجات: ${o.items.map(p=>p.name).join("، ")}</p>
<p>الحالة: ${o.status}</p>`;

if(o.seller===seller){
sellerBox.innerHTML+=`
<div class="card">${details}
<button onclick="changeStatus('${o.id}','قيد التجهيز')">قبول الطلب</button>
<button onclick="changeStatus('${o.id}','تم التسليم')">تم التسليم</button>
</div>`;
}

if(o.buyer===buyer){
buyerBox.innerHTML+=`<div class="card">${details}</div>`;
}

adminBox.innerHTML+=`<div class="card">${details}</div>`;
});
}

function changeStatus(id,status){
let order=orders.find(o=>String(o.id)===id);
if(order){
order.status=status;
saveData();
showOrders();
}
}

function saveAccount(){
let name=document.getElementById("accountName").value;
localStorage.setItem("accountName",name);
document.getElementById("savedName").innerText="أهلاً "+name;
}

showProducts();
showMyProducts();
showOrders();

</script>

</body>
</html>
