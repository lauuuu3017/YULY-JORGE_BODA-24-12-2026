
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nuestra boda | Invitación</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
:root {
  --marfil: #f8f6ef;
  --oliva: #687052;
  --oliva-oscuro: #303629;
  --dorado: #b49a62;
  --blanco: #fff;
  --negro: #171612;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  background: var(--marfil);
  color: var(--negro);
  font-family: 'Montserrat', sans-serif;
}

button, input, select { font: inherit; }

.portada {
  min-height: 100vh;
  background:
    linear-gradient(rgba(17,16,13,.48), rgba(17,16,13,.68)),
    url("https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=2000&q=85")
    center/cover;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 35px 20px;
  position: relative;
}

.mini-titulo, .etiqueta {
  font-size: 10px;
  letter-spacing: 4px;
  text-transform: uppercase;
  font-weight: 600;
}

.adornito {
  color: #d8c99f;
  font-size: 30px;
  margin-bottom: 15px;
}

.nombres {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(60px, 10vw, 112px);
  line-height: .95;
  font-weight: 400;
  font-style: italic;
  margin: 24px 0 12px;
}

.nombres span { color: #d7c7a0; }

.subtitulo {
  font-family: 'Cormorant Garamond', serif;
  font-size: 30px;
  font-style: italic;
}

.frase-portada {
  max-width: 650px;
  line-height: 1.8;
  margin: 55px 0 25px;
  font-size: 13px;
}

.cuenta-caja {
  border: 1px solid rgba(255,255,255,.45);
  background: rgba(20,20,15,.35);
  padding: 20px 30px;
  min-width: min(90%, 420px);
  backdrop-filter: blur(4px);
}

.cuenta-caja .etiqueta { margin-bottom: 15px; }

.contador {
  display: flex;
  justify-content: center;
  gap: 22px;
}

.contador strong {
  display: block;
  font-family: 'Cormorant Garamond', serif;
  font-size: 35px;
  font-weight: 400;
}

.contador small {
  font-size: 9px;
  letter-spacing: 2px;
}

.boton {
  display: inline-block;
  padding: 15px 25px;
  border: 1px solid var(--dorado);
  color: inherit;
  text-decoration: none;
  background: transparent;
  text-transform: uppercase;
  font-size: 10px;
  letter-spacing: 2px;
  transition: .3s;
  cursor: pointer;
}

.boton:hover {
  background: var(--dorado);
  color: white;
}

.portada .boton { margin-top: 25px; }

.seccion {
  padding: 100px 8%;
}

.ceremonia, .recepcion {
  min-height: 750px;
  display: flex;
  align-items: center;
  color: white;
  background-size: cover;
  background-position: center;
  position: relative;
}

.ceremonia {
  background-image:
    linear-gradient(90deg, rgba(15,14,11,.12), rgba(15,14,11,.92)),
    url("https://images.unsplash.com/photo-1438032005730-c779502df39b?auto=format&fit=crop&w=1800&q=85");
  justify-content: flex-end;
}

.recepcion {
  background-image:
    linear-gradient(90deg, rgba(15,14,11,.92), rgba(15,14,11,.35)),
    url("https://images.unsplash.com/photo-1519167758481-83f550bb49b3?auto=format&fit=crop&w=1800&q=85");
  justify-content: flex-start;
}

.detalle {
  width: min(100%, 510px);
  padding: 30px;
}

.numero {
  display: inline-block;
  border-bottom: 1px solid var(--dorado);
  padding-bottom: 15px;
  letter-spacing: 3px;
  font-size: 12px;
  margin-bottom: 30px;
}

.detalle h2 {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(55px, 7vw, 85px);
  font-weight: 400;
  font-style: italic;
  line-height: 1;
}

.lugar {
  color: #d5c49a;
  letter-spacing: 4px;
  font-size: 10px;
  margin: 20px 0 30px;
  font-weight: 600;
}

.descripcion {
  font-family: 'Cormorant Garamond', serif;
  font-size: 23px;
  line-height: 1.6;
  margin-bottom: 30px;
}

.datos {
  border-top: 1px solid rgba(255,255,255,.3);
  border-bottom: 1px solid rgba(255,255,255,.3);
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 20px;
  padding: 25px 0;
  margin-bottom: 25px;
}

.datos small {
  display: block;
  letter-spacing: 2px;
  font-size: 9px;
  margin-bottom: 12px;
  color: #c8bd9e;
}

.datos p {
  font-family: 'Cormorant Garamond', serif;
  font-size: 24px;
  line-height: 1.25;
}

.vestimenta {
  background: var(--marfil);
  text-align: center;
}

.titulo-seccion {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(48px, 7vw, 75px);
  font-style: italic;
  font-weight: 400;
  margin: 15px 0;
}

.texto-seccion {
  max-width: 680px;
  margin: 0 auto;
  font-family: 'Cormorant Garamond', serif;
  font-size: 22px;
  line-height: 1.5;
}

.vestimenta-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 70px;
  max-width: 900px;
  margin: 70px auto 0;
}

.vestimenta-item {
  padding: 20px;
}

.icono-vestido {
  width: 145px;
  height: 145px;
  margin: 25px auto;
  border-radius: 50%;
  background: #efede5;
  display: grid;
  place-items: center;
  font-size: 65px;
}

.vestimenta-item h3 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 27px;
  font-style: italic;
  font-weight: 400;
}

.vestimenta-item p {
  font-size: 12px;
  line-height: 1.8;
  margin-top: 15px;
  color: #65645c;
}

.nota {
  color: var(--oliva);
  font-size: 10px;
  letter-spacing: 2px;
  margin-top: 25px;
  font-weight: 600;
}

.confirmacion {
  background: var(--oliva-oscuro);
  color: white;
  text-align: center;
}

.confirmacion .texto-seccion { margin-bottom: 35px; }

.formulario {
  width: min(100%, 500px);
  margin: auto;
  display: grid;
  gap: 15px;
}

.formulario input, .formulario select {
  padding: 16px;
  background: transparent;
  border: 1px solid rgba(255,255,255,.4);
  color: white;
  outline: none;
}

.formulario select option { color: black; }

.formulario input::placeholder { color: #ddd; }

.formulario button {
  color: white;
  margin-top: 10px;
}

.flores {
  color: var(--dorado);
  font-size: 22px;
  letter-spacing: 8px;
  margin: 20px 0;
}

.final {
  background: var(--negro);
  color: white;
  text-align: center;
  padding: 75px 20px;
}

.final h2 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 48px;
  font-style: italic;
  font-weight: 400;
}

.final p {
  margin-top: 15px;
  color: #d0c8b4;
  font-size: 11px;
  letter-spacing: 2px;
}

.musica {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 10;
  border: 1px solid var(--dorado);
  background: var(--oliva-oscuro);
  color: white;
  border-radius: 50%;
  width: 52px;
  height: 52px;
  cursor: pointer;
  font-size: 20px;
}

@media(max-width:700px) {
  .seccion { padding: 75px 7%; }
  .ceremonia, .recepcion {
    min-height: 700px;
    background-position: center;
  }
  .ceremonia { justify-content: center; }
  .recepcion { justify-content: center; }
  .detalle { padding: 20px 5px; }
  .vestimenta-grid { grid-template-columns: 1fr; gap: 15px; }
  .datos { grid-template-columns: 1fr 1.4fr; }
  .frase-portada { margin-top: 40px; }
  .contador { gap: 13px; }
}
</style>
</head>

<body>

<!-- CONFIGURACIÓN -->
<script>
const CONFIG = {
  novia: "JULY",
  novio: "JORGE",
  fecha: "2026-12-24T17:00:00-05:00",
  telefono: "573504590726",
  ceremonia: "PARROQUIA SAN LAUREANO ",
  direccionCeremonia: "Calle 14 N° 9 - 53",
  horaCeremonia: "5:00 p. m.",
  recepcion: "BANQUETES DEL NORTE ",
  direccionRecepcion: "Avenida Norte N 64 - B11, Tunja, Colombia",
  horaRecepcion: "7:00"
};
</script>

<!-- PORTADA -->
<header class="portada">
  <div class="adornito">✧ ❀ ✧</div>
  <div class="mini-titulo">Con la bendición de Dios y nuestras familias</div>

  <h1 class="nombres">
    <span id="nombreNovia"></span>
    <br>&amp;
    <br><span id="nombreNovio"></span>
  </h1>

  <p class="subtitulo">Nos casamos</p>

  <p class="frase-portada">
    Hay momentos que merecen ser compartidos.
    Nos encantaría que nos acompañaras en este día
    tan especial de nuestras vidas.
  </p>

  <div class="cuenta-caja">
    <div class="etiqueta">Cuenta regresiva</div>
    <div class="contador">
      <div><strong id="dias">00</strong><small>DÍAS</small></div>
      <div><strong id="horas">00</strong><small>HORAS</small></div>
      <div><strong id="minutos">00</strong><small>MIN</small></div>
      <div><strong id="segundos">00</strong><small>SEG</small></div>
    </div>
  </div>

  <a href="#ceremonia" class="boton">Descubrir invitación ↓</a>
</header>

<!-- CEREMONIA -->
<section class="ceremonia seccion" id="ceremonia">
  <div class="detalle">
    <div class="mini-titulo">El gran día</div>
    <br><br>
    <div class="numero">01</div>
    <h2>Ceremonia<br>religiosa</h2>
    <div class="lugar" id="iglesia"></div>

    <p class="descripcion">
      Comenzaremos el día con la ceremonia religiosa,
      el momento en que celebraremos nuestra unión
      y recibiremos la bendición de Dios.
    </p>

    <div class="datos">
      <div>
        <small>HORA</small>
        <p id="horaIglesia"></p>
      </div>
      <div>
        <small>DÓNDE</small>
        <p id="direccionIglesia"></p>
      </div>
    </div>

    <a class="boton" id="mapaCeremonia" target="_blank" rel="noopener">
      Ver ubicación →
    </a>
  </div>
</section>

<!-- RECEPCIÓN -->
<section class="recepcion seccion" id="recepcion">
  <div class="detalle">
    <div class="mini-titulo">Continuamos celebrando</div>
    <br><br>
    <div class="numero">02</div>
    <h2>Recepción</h2>
    <div class="lugar" id="finca"></div>

    <p class="descripcion">
      Después de la ceremonia seguiremos con la celebración:
      comida, brindis, música y momentos especiales
      para compartir con las personas que queremos.
    </p>

    <div class="datos">
      <div>
        <small>HORA</small>
        <p id="horaFinca"></p>
      </div>
      <div>
        <small>DÓNDE</small>
        <p id="direccionFinca"></p>
      </div>
    </div>

    <a class="boton" id="mapaRecepcion" target="_blank" rel="noopener">
      Ver ubicación →
    </a>
  </div>
</section>

<!-- CÓDIGO DE VESTIMENTA -->
<section class="vestimenta seccion">
  <div class="mini-titulo">Un día para recordar</div>
  <h2 class="titulo-seccion">Código de vestimenta</h2>
  <p class="texto-seccion">
    Queremos una celebración elegante, cómoda y natural.
    Agradecemos tener en cuenta estas sugerencias
    para mantener la armonía de nuestro día.
  </p>

  <div class="flores">✧ ❀ ✧</div>

  <div class="vestimenta-grid">
    <div class="vestimenta-item">
      <div class="etiqueta">Hombres</div>
      <div class="icono-vestido">🤵🏻</div>
      <h3>Traje formal.</h3>
      <p>
        Prohibido el azul oscuro.
        Elegir tonos sobrios y elegantes.
      </p>
    </div>

    <div class="vestimenta-item">
      <div class="etiqueta">Mujeres</div>
      <div class="icono-vestido">👗</div>
      <h3>Vestido largo. </h3>
      <p>
        Prohibido colores como el blanco, palo de rosa
        y los colores demasiado vivos.
      </p>
    </div>
  </div>

  <p class="nota">ELEGANTE FORMAL</p>
  <p class="texto-seccion" style="font-size:17px;margin-top:20px">
    Recuerda que queremos que disfrutes de cada momento.
    ¡Tu compañía es lo más importante!
  </p>
</section>

<!-- CONFIRMACIÓN -->
<section class="confirmacion seccion" id="confirmacion">
  <div class="mini-titulo">Tu presencia es nuestro mejor regalo</div>
  <div class="flores">✧ ❀ ✧</div>
  <h2 class="titulo-seccion">¿Nos acompañas?</h2>
  <p class="texto-seccion">
    Nos haría muy felices contar contigo.
    Confirma tu asistencia a través del siguiente formulario.
  </p>

  <form class="formulario" id="formulario">
    <input type="text" id="invitado"
      placeholder="Nombre completo" required>

    <select id="asistencia" required>
      <option value="">¿Podrás acompañarnos?</option>
      <option value="Sí, asistiré">Sí, asistiré</option>
      <option value="No podré asistir">No podré asistir</option>
    </select>

    <button type="submit" class="boton">
      Confirmar por WhatsApp →
    </button>
  </form>
</section>

<!-- FINAL -->
<footer class="final">
  <div class="flores">✧ ❀ ✧</div>
  <h2 id="fraseFinal"></h2>
  <p>GRACIAS POR SER PARTE DE NUESTRA HISTORIA</p>
  <div class="flores">✧ ❀ ✧</div>
</footer>

<!-- MÚSICA -->
<audio id="musica" loop>
  <source src="musica.mp3" type="audio/mpeg">
</audio>

<button class="musica" id="botonMusica"
  aria-label="Reproducir o pausar música">♫</button>

<script>
// Mostrar nombres y detalles
document.getElementById("nombreNovia").textContent = CONFIG.novia;
document.getElementById("nombreNovio").textContent = CONFIG.novio;
document.getElementById("iglesia").textContent = CONFIG.ceremonia;
document.getElementById("horaIglesia").textContent = CONFIG.horaCeremonia;
document.getElementById("direccionIglesia").textContent = CONFIG.direccionCeremonia;
document.getElementById("finca").textContent = CONFIG.recepcion;
document.getElementById("horaFinca").textContent = CONFIG.horaRecepcion;
document.getElementById("direccionFinca").textContent = CONFIG.direccionRecepcion;

document.getElementById("fraseFinal").textContent =
  CONFIG.novia + " & " + CONFIG.novio;

// Crear enlaces de Google Maps
document.getElementById("mapaCeremonia").href =
  "https://www.google.com/maps/search/?api=1&query=" +
  encodeURIComponent(CONFIG.direccionCeremonia);

document.getElementById("mapaRecepcion").href =
  "https://www.google.com/maps/search/?api=1&query=" +
  encodeURIComponent(CONFIG.direccionRecepcion);

// Cuenta regresiva
function actualizarCuenta() {
  const destino = new Date(CONFIG.fecha).getTime();
  const ahora = Date.now();
  const diferencia = destino - ahora;

  if (diferencia <= 0) {
    ["dias", "horas", "minutos", "segundos"].forEach(id => {
      document.getElementById(id).textContent = "00";
    });
    return;
  }

  document.getElementById("dias").textContent =
    Math.floor(diferencia / 86400000);

  document.getElementById("horas").textContent =
    Math.floor((diferencia % 86400000) / 3600000);

  document.getElementById("minutos").textContent =
    Math.floor((diferencia % 3600000) / 60000);

  document.getElementById("segundos").textContent =
    Math.floor((diferencia % 60000) / 1000);
}

actualizarCuenta();
setInterval(actualizarCuenta, 1000);

// Confirmación por WhatsApp
document.getElementById("formulario").addEventListener("submit", function(e) {
  e.preventDefault();

  const nombre = document.getElementById("invitado").value.trim();
  const respuesta = document.getElementById("asistencia").value;

  if (!nombre || !respuesta) return;

  const mensaje =
    "Hola, soy " + nombre +
    ". Mi confirmación para la boda de " +
    CONFIG.novia + " y " + CONFIG.novio +
    " es: " + respuesta + ".";

  const enlace = "https://wa.me/" + CONFIG.telefono +
    "?text=" + encodeURIComponent(mensaje);

  window.open(enlace, "_blank");
});

// Botón de música
const musica = document.getElementById("musica");
const botonMusica = document.getElementById("botonMusica");

botonMusica.addEventListener("click", async () => {
  if (musica.paused) {
    try {
      await musica.play();
      botonMusica.textContent = "Ⅱ";
    } catch (error) {
      alert("No se pudo reproducir la música. Revisa que musica.mp3 esté en la misma carpeta.");
    }
  } else {
    musica.pause();
    botonMusica.textContent = "♫";
  }
});
</script>

</body>
</html>
