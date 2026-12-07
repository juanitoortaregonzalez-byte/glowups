<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="theme-color" content="#0b0d10">
<title>Glow Up</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; -webkit-tap-highlight-color: transparent; }
  body { background: #0b0d10; color: #f2f4f7; min-height: 100vh; padding: 24px 20px; }
  .pantalla { display: none; max-width: 440px; margin: 0 auto; }
  .pantalla.activa { display: block; }
  .logo { font-size: 13px; letter-spacing: 4px; color: #3b82f6; font-weight: 700; text-transform: uppercase; margin-top: 10px; }
  h1 { font-size: 34px; font-weight: 800; margin: 8px 0 6px; letter-spacing: -0.5px; }
  h2 { font-size: 24px; font-weight: 700; margin-bottom: 8px; }
  .sub { color: #8b93a1; font-size: 15px; margin-bottom: 26px; line-height: 1.4; }
  button { width: 100%; padding: 17px; margin: 7px 0; border: none; border-radius: 10px; font-size: 16px; font-weight: 700; background: #2563eb; color: #fff; cursor: pointer; letter-spacing: 0.3px; }
  button:active { background: #1d4ed8; }
  button.sec { background: #161a20; color: #e5e9f0; border: 1px solid #262c36; }
  button.sec:active { background: #1d222a; }
  label.campo { display: block; color: #8b93a1; font-size: 13px; text-transform: uppercase; letter-spacing: 1.5px; margin: 14px 0 6px; }
  input[type=time] { width: 100%; padding: 15px; font-size: 22px; font-weight: 600; border-radius: 10px; border: 1px solid #262c36; background: #161a20; color: #fff; color-scheme: dark; }
  .tarjeta { background: #12161b; border: 1px solid #222832; border-radius: 12px; padding: 14px 16px; margin: 9px 0; }
  .dia label { display: flex; align-items: center; gap: 12px; font-size: 17px; font-weight: 600; }
  .dia input[type=checkbox] { width: 22px; height: 22px; accent-color: #2563eb; }
  .dia input[type=time] { margin-top: 12px; font-size: 18px; padding: 11px; }
  .estado { display: inline-block; background: #12161b; border: 1px solid #222832; color: #cbd5e1; padding: 9px 14px; border-radius: 8px; font-size: 14px; margin-bottom: 20px; }
  .estado b { color: #3b82f6; }
  .tarea { display: flex; align-items: center; gap: 12px; font-size: 17px; font-weight: 600; cursor: pointer; }
  .check { width: 24px; height: 24px; border: 2px solid #3a4352; border-radius: 6px; display: flex; align-items: center; justify-content: center; font-size: 15px; flex-shrink: 0; }
  .tarea.hecho { border-color: #2563eb; }
  .tarea.hecho .check { background: #2563eb; border-color: #2563eb; color: #fff; }
  .tarea.hecho span.t { color: #8b93a1; text-decoration: line-through; }
  #alarma { display: none; position: fixed; inset: 0; background: #05070a; z-index: 9999; padding: 30px; flex-direction: column; justify-content: center; align-items: center; text-align: center; }
  #alarma .franja { position: absolute; top: 0; left: 0; right: 0; height: 6px; background: #2563eb; }
  #alarma .hora { font-size: 64px; font-weight: 800; letter-spacing: -2px; }
  #alarma h1 { font-size: 30px; margin: 14px 0 10px; text-transform: uppercase; letter-spacing: 2px; }
  #alarma p { font-size: 18px; color: #aab2c0; margin-bottom: 36px; max-width: 320px; line-height: 1.4; }
  #alarma button { max-width: 340px; padding: 20px; font-size: 18px; }
</style>
</head>
<body>

<div id="alarma">
  <div class="franja"></div>
  <div class="hora" id="horaAlarma">17:00</div>
  <h1>Es tu hora</h1>
  <p id="textoAlarma">Hoy toca avanzar en tu cambio.</p>
  <button onclick="yaLoHice()">Ya lo voy a hacer</button>
</div>

<div id="inicio" class="pantalla activa">
  <div class="logo">Glow Up</div>
  <h1>Empieza tu cambio.</h1>
  <p class="sub">Constancia todos los días. La alarma no se quita hasta que te comprometas.</p>
  <button onclick="ir('horaDiaria')">Estoy listo para empezar mi glow up</button>
</div>

<div id="horaDiaria" class="pantalla">
  <div class="logo">Glow Up</div>
  <h2>Hora diaria</h2>
  <p class="sub">¿A qué hora quieres que inicie cada día?</p>
  <input type="time" id="horaInicio" value="17:00">
  <button onclick="guardarHora()">Guardar hora</button>
</div>

<div id="menu" class="pantalla">
  <div class="logo">Glow Up</div>
  <h1>Mi progreso</h1>
  <div class="estado" id="resumen"></div>
  <button onclick="ir('ejercicio')">Hacer ejercicio</button>
  <button class="sec" onclick="ir('hoy')">Mi lista de hoy</button>
  <button class="sec" onclick="ir('horaDiaria')">Cambiar hora diaria</button>
  <button class="sec" onclick="probarAlarma()">Probar alarma</button>
</div>

<div id="ejercicio" class="pantalla">
  <div class="logo">Glow Up</div>
  <h2>Días de ejercicio</h2>
  <p class="sub">Elige los días que vas a entrenar y la hora de cada uno.</p>
  <div id="listaDias"></div>
  <button onclick="guardarEjercicio()">Guardar días</button>
  <button class="sec" onclick="ir('menu')">Volver</button>
</div>

<div id="hoy" class="pantalla">
  <div class="logo">Glow Up</div>
  <h2>Lo de hoy</h2>
  <p class="sub">Toca cada tarea cuando la completes.</p>
  <div id="tareasHoy"></div>
  <button class="sec" onclick="ir('menu')">Volver</button>
</div>

<script>
const DIAS = ['Domingo','Lunes','Martes','Miércoles','Jueves','Viernes','Sábado'];
let datos = JSON.parse(localStorage.getItem('glowup') || '{"hora":"","ejercicio":{},"hechoHoy":{}}');

function guardar() { localStorage.setItem('glowup', JSON.stringify(datos)); }

function ir(id) {
  document.querySelectorAll('.pantalla').forEach(p => p.classList.remove('activa'));
  document.getElementById(id).classList.add('activa');
  if (id === 'ejercicio') dibujarDias();
  if (id === 'hoy') dibujarHoy();
  if (id === 'horaDiaria' && datos.hora) document.getElementById('horaInicio').value = datos.hora;
  if (id === 'menu') {
    document.getElementById('resumen').innerHTML = datos.hora ? 'Alarma diaria: <b>' + datos.hora + '</b>' : 'Sin hora configurada';
  }
}

function guardarHora() {
  datos.hora = document.getElementById('horaInicio').value;
  guardar();
  ir('menu');
}

function dibujarDias() {
  const cont = document.getElementById('listaDias');
  cont.innerHTML = '';
  [1,2,3,4,5,6,0].forEach(i => {
    const d = datos.ejercicio[i] || {activo:false, hora:'17:00'};
    cont.innerHTML += '<div class="tarjeta dia"><label><input type="checkbox" id="chk'+i+'" '+(d.activo?'checked':'')+'> '+DIAS[i]+'</label><input type="time" id="hr'+i+'" value="'+d.hora+'"></div>';
  });
}

function guardarEjercicio() {
  [0,1,2,3,4,5,6].forEach(i => {
    datos.ejercicio[i] = { activo: document.getElementById('chk'+i).checked, hora: document.getElementById('hr'+i).value };
  });
  guardar();
  ir('menu');
}

function fechaHoy() {
  const f = new Date();
  return f.getFullYear() + '-' + String(f.getMonth()+1).padStart(2,'0') + '-' + String(f.getDate()).padStart(2,'0');
}

function dibujarHoy() {
  const cont = document.getElementById('tareasHoy');
  const hoy = new Date().getDay();
  const clave = fechaHoy();
  cont.innerHTML = '';
  const tareas = [{id:'glow', texto:'Mi glow up del día'}];
  const e = datos.ejercicio[hoy];
  if (e && e.activo) tareas.push({id:'ejer', texto:'Ejercicio a las ' + e.hora});
  tareas.forEach(t => {
    const hecho = datos.hechoHoy[clave + t.id];
    cont.innerHTML += '<div class="tarjeta tarea '+(hecho?'hecho':'')+'" onclick="marcar(\''+t.id+'\')"><div class="check">'+(hecho?'✓':'')+'</div><span class="t">'+t.texto+'</span></div>';
  });
}

function marcar(id) {
  const k = fechaHoy() + id;
  datos.hechoHoy[k] = !datos.hechoHoy[k];
  guardar();
  dibujarHoy();
}

function mostrarAlarma(texto, hora) {
  document.getElementById('textoAlarma').textContent = texto;
  document.getElementById('horaAlarma').textContent = hora || datos.hora || '';
  document.getElementById('alarma').style.display = 'flex';
}

function yaLoHice() {
  document.getElementById('alarma').style.display = 'none';
  datos.ultimaAlarma = fechaHoy();
  guardar();
}

function probarAlarma() { mostrarAlarma('Esta es una prueba de tu alarma.', datos.hora); }

function revisarAlarma() {
  if (!datos.hora) return;
  const ahora = new Date();
  const hhmm = String(ahora.getHours()).padStart(2,'0') + ':' + String(ahora.getMinutes()).padStart(2,'0');
  if (hhmm >= datos.hora && datos.ultimaAlarma !== fechaHoy()) {
    const e = datos.ejercicio[ahora.getDay()];
    let msg = 'Hoy toca avanzar en tu cambio. Sin excusas.';
    if (e && e.activo) msg = 'Hoy toca ejercicio a las ' + e.hora + '. Sin excusas.';
    mostrarAlarma(msg, datos.hora);
  }
}

if (datos.hora) ir('menu');
setInterval(revisarAlarma, 10000);
revisarAlarma();
</script>
</body>
</html>
