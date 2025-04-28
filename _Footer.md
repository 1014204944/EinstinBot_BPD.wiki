<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Entrenamiento Bot</title>
</head>
<body>
  <h1>Habla con nuestro Bot</h1>

  <!-- Aquí pega tu miniprograma de código de Salesforce -->
  <script type='text/javascript'>
    function initEmbeddedMessaging() {
      try {
        embeddedservice_bootstrap.settings.language = 'en_US'; // Puedes cambiarlo a 'es' si quieres en español

        embeddedservice_bootstrap.init(
          '00D8gK000001sOw2',
          'Analytic_Einstein_Bot_MS',
          'https://orgfarm-b48790e56f-dev-ed.develop.my.site.com/ESWAnalyticEinsteinBot1744212695281',
          {
            scrt2URL: 'https://orgfarm-b48790e56f-dev-ed.develop.my.salesforce-scrt.com'
          }
        );
      } catch (err) {
        console.error('Error loading Embedded Messaging: ', err);
      }
    }
  </script>
  <script type='text/javascript' src='https://orgfarm-b48790e56f-dev-ed.develop.my.site.com/ESWAnalyticEinsteinBot1744212695281/assets/js/bootstrap.min.js' onload='initEmbeddedMessaging()'></script>
</body>
</html>