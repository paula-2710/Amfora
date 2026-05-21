#   
body {  
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial;  
    background: #0a1624;  
    color: #eaf2ff;  
    margin: 0;  
    padding: 18px;  
}  
  
h1 {  
    font-size: 22px;  
    margin-bottom: 12px;  
    letter-spacing: 0.5px;  
}  
  
/* Inputs estilo TPV */  
input, select {  
    width: 100%;  
    padding: 14px;  
    margin: 6px 0;  
    border-radius: 12px;  
    border: 1px solid #22364f;  
    background: #13263b;  
    color: #eaf2ff;  
    font-size: 15px;  
    outline: none;  
}  
  
input::placeholder {  
    color: #7f93ad;  
}  
  
/* Botón principal */  
button {  
    width: 100%;  
    padding: 15px;  
    margin-top: 10px;  
    border: none;  
    border-radius: 14px;  
    background: linear-gradient(135deg, #1f8ef1, #2dd4bf);  
    color: #06202e;  
    font-weight: 700;  
    font-size: 16px;  
    cursor: pointer;  
    transition: transform 0.1s ease, opacity 0.2s;  
}  
  
button:active {  
    transform: scale(0.98);  
    opacity: 0.9;  
}  
  
/* Tarjeta de registros */  
.card {  
    background: #0f2236;  
    padding: 14px;  
    margin-top: 18px;  
    border-radius: 16px;  
    border: 1px solid #1d324a;  
}  
  
/* Cada venta */  
.item {  
    padding: 12px;  
    margin-bottom: 10px;  
    border-radius: 12px;  
    background: #13263b;  
    border-left: 4px solid #1f8ef1;  
    font-size: 14px;  
    line-height: 1.4;  
}  
  
/* Botón eliminar más discreto */  
.item button {  
    margin-top: 8px;  
    padding: 8px;  
    font-size: 13px;  
    background: #ff4d4d;  
    color: white;  
    border-radius: 10px;  
}  
  
/* Total caja */  
.total {  
    font-size: 18px;  
    font-weight: bold;  
    margin-top: 12px;  
    padding-top: 10px;  
    border-top: 1px solid #22364f;  
}  
  
/* Mejor UX en móvil */  
input, select, button {  
    box-sizing: border-box;  
}  
  
/* Scroll más suave */  
html {  
    -webkit-text-size-adjust: 100%;  
}  
