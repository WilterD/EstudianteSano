# Configuración de Google reCAPTCHA

Este proyecto utiliza Google reCAPTCHA v2 para verificar que los usuarios son humanos durante el registro.

## Pasos para implementar CAPTCHA

### 1. Obtener las claves de reCAPTCHA

1. Ve a [Google reCAPTCHA Admin Console](https://www.google.com/recaptcha/admin)
2. Inicia sesión con tu cuenta de Google
3. Haz clic en el botón **"+"** para crear un nuevo sitio
4. Completa el formulario:
   - **Etiqueta**: Un nombre para identificar tu sitio (ej: "EstudianteSano")
   - **Tipo de reCAPTCHA**: Selecciona **reCAPTCHA v2** → **"No soy un robot" Checkbox**
   - **Dominios**: Agrega los dominios donde se usará:
     - `localhost` (para desarrollo)
     - Tu dominio de producción (ej: `estudiantesano.com`)
   - Acepta los términos de servicio
5. Haz clic en **Enviar**
6. Copia las dos claves que se generan:
   - **Clave del sitio** (Site Key) - Se usa en el frontend
   - **Clave secreta** (Secret Key) - Se usa en el backend (si implementas verificación del lado del servidor)

### 2. Configurar la variable de entorno

1. Crea o edita el archivo `.env` en la raíz del proyecto
2. Agrega la siguiente línea:

```env
VITE_RECAPTCHA_SITE_KEY=tu_clave_del_sitio_aqui
```

**Nota**: Actualmente el proyecto usa una clave de prueba de Google (``) que funciona para desarrollo pero siempre pasa la verificación. **Debes reemplazarla con tu propia clave para producción**.

### 3. Verificación del lado del servidor (Opcional pero recomendado)

Para mayor seguridad, se recomienda verificar el token de CAPTCHA en el servidor antes de procesar el registro. Esto requiere:

1. Instalar un backend (Node.js, Python, etc.) o usar Supabase Edge Functions
2. Enviar el token de CAPTCHA desde el frontend al backend
3. Verificar el token con la API de Google usando tu clave secreta

Ejemplo de verificación en Node.js:

```javascript
const axios = require('axios');

async function verifyCaptcha(token) {
  const response = await axios.post('https://www.google.com/recaptcha/api/siteverify', null, {
    params: {
      secret: process.env.RECAPTCHA_SECRET_KEY,
      response: token
    }
  });
  
  return response.data.success;
}
```

### 4. Actualizar el código (si implementas verificación del servidor)

Si implementas verificación del servidor, actualiza `src/lib/auth.ts` para enviar el token de CAPTCHA al backend y verificar la respuesta antes de crear la cuenta.

## Notas importantes

- La clave de prueba (``) solo funciona en `localhost` y siempre pasa la verificación
- Para producción, **debes usar tu propia clave de reCAPTCHA**
- Google reCAPTCHA tiene límites de uso gratuitos. Revisa los términos de servicio
- Considera implementar verificación del lado del servidor para mayor seguridad

## Solución de problemas

**El CAPTCHA no aparece:**
- Verifica que la clave del sitio esté correctamente configurada en `.env`
- Asegúrate de que el dominio esté registrado en la consola de reCAPTCHA
- Revisa la consola del navegador para errores

**El CAPTCHA siempre falla:**
- Verifica que estés usando tu propia clave, no la de prueba
- Asegúrate de que el dominio coincida con el registrado en reCAPTCHA
- Si estás en desarrollo, agrega `localhost` a los dominios permitidos


