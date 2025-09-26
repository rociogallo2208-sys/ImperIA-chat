<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Chat ImperIA — Santiago</title>

  <!-- Script del widget Retell -->
  <script src="https://cdn.retellai.com/widget.js"></script>
  <script>
    document.addEventListener("DOMContentLoaded", function () {
      Retell.init({
        agentId: "agent_434bb967a3f863f8ec181061f3",   // <- tu Agent ID (cámbialo si es otro)
        publicKey: "public_key_bd48597c0b328829dc0b5"  // <- tu Public Key
      });
    });
  </script>

  <style>
    body{ font-family: Arial, Helvetica, sans-serif; text-align:center; padding:40px; }
    .card{ max-width:720px; margin:0 auto; border-radius:8px; padding:30px; box-shadow:0 6px 18px rgba(0,0,0,0.06); }
    h1{ margin-top:0 }
    .note{ color:#555; margin-top:12px }
    .open-help{ display:inline-block; margin-top:18px; padding:10px 18px; border-radius:6px; background:#0b78d1; color:#fff; text-decoration:none; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Habla con Santiago — ImperIA</h1>
    <p class="note">Haz clic en el icono de chat (abajo a la derecha) para comenzar. Si no aparece, pulsa este botón:</p>
    <a class="open-help" href="javascript:Retell.open && Retell.open()">Abrir chat</a>
    <p class="note">Si necesitas que te llamemos, escribe tu nombre y teléfono en el chat y nos pondremos en contacto.</p>
  </div>
</body>
</html>
