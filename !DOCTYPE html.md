#   
<!DOCTYPE html>  
<html lang="es">  
<head>  
<meta charset="UTF-8">  
<title>TPV Buceo</title>  
<style>  
body {  
    font-family: Arial;  
    background:#0b1b2b;  
    color:white;  
    margin:0;  
    padding:20px;  
}  
h1 { font-size:20px; }  
  
input, select {  
    width:100%;  
    padding:10px;  
    margin:5px 0;  
    border-radius:8px;  
    border:none;  
}  
  
button {  
    padding:12px;  
    margin-top:10px;  
    width:100%;  
    border:none;  
    border-radius:10px;  
    background:#1f8ef1;  
    color:white;  
    font-weight:bold;  
}  
  
.card {  
    background:#12263a;  
    padding:10px;  
    margin-top:10px;  
    border-radius:10px;  
}  
  
.item {  
    border-bottom:1px solid #2a3b52;  
    padding:10px 0;  
    font-size:14px;  
}  
  
.total {  
    font-size:18px;  
    margin-top:15px;  
}  
</style>  
</head>  
  
<body>  
  
<h1>TPV Centro de Buceo</h1>  
  
<input id="nombre" placeholder="Nombre cliente (obligatorio)">  
<input id="hora" type="time">  
<input id="dni" placeholder="DNI (obligatorio)">  
  
<select id="seguro">  
    <option value="">Seguro (obligatorio)</option>  
    <option>DAN Europe</option>  
    <option>DiveAssure</option>  
    <option>AXA</option>  
    <option>Allianz</option>  
    <option>ScubaMed</option>  
    <option>Otro</option>  
</select>  
  
<input id="titulo" placeholder="Título de buceo">  
<input id="material" placeholder="Material">  
  
<input id="precio" type="number" placeholder="Precio (€) obligatorio">  
  
<select id="pago">  
    <option value="">Método de pago (obligatorio)</option>  
    <option>Efectivo</option>  
    <option>Tarjeta</option>  
    <option>Transferencia</option>  
    <option>Otro</option>  
</select>  
  
<button onclick="add()">Añadir venta</button>  
  
<div class="card">  
    <h3>Registros</h3>  
    <div id="lista"></div>  
    <div class="total" id="total"></div>  
</div>  
  
<script>  
let data = JSON.parse(localStorage.getItem("tpv")) || [];  
  
function render(){  
    let lista = document.getElementById("lista");  
    lista.innerHTML = "";  
    let total = 0;  
  
    data.forEach((d,i)=>{  
        total += Number(d.precio);  
  
        lista.innerHTML += `  
        <div class="item">  
            <b>${d.nombre}</b> - ${d.hora}<br>  
            DNI: ${d.dni}<br>  
            Seguro: ${d.seguro}<br>  
            Título: ${d.titulo || "-"}<br>  
            Material: ${d.material || "-"}<br>  
            Precio: €${d.precio} (${d.pago})<br>  
            <button onclick="del(${i})">Eliminar</button>  
        </div>`;  
    });  
  
    document.getElementById("total").innerText = "TOTAL: €" + total.toFixed(2);  
    localStorage.setItem("tpv", JSON.stringify(data));  
}  
  
function add(){  
    let nombre = document.getElementById("nombre").value;  
    let hora = document.getElementById("hora").value;  
    let dni = document.getElementById("dni").value;  
    let seguro = document.getElementById("seguro").value;  
    let titulo = document.getElementById("titulo").value;  
    let material = document.getElementById("material").value;  
    let precio = document.getElementById("precio").value;  
    let pago = document.getElementById("pago").value;  
  
    if(!nombre || !hora || !dni || !seguro || !precio || !pago){  
        alert("Rellena todos los campos obligatorios");  
        return;  
    }  
  
    data.push({nombre,hora,dni,seguro,titulo,material,precio,pago});  
  
    document.querySelectorAll("input").forEach(i=>i.value="");  
    document.querySelectorAll("select").forEach(s=>s.value="");  
  
    render();  
}  
  
function del(i){  
    data.splice(i,1);  
    render();  
}  
  
render();  
</script>  
  
</body>  
</html>  
