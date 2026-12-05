# Agenda · Expertos en Bichectomía

Aplicativo web (instalable en el celular) para administrar lo que ofrece el asistente de WhatsApp:

- **Ciudades y fechas de gira**: alta y edición de sedes (dirección, enlace de Maps, zona horaria, alias),
  activar/desactivar y periodos de gira. Una ciudad aparece en WhatsApp si está activa y tiene fechas de hoy en adelante.
- **Horario general** y **horario propio por ciudad**: bloques por día y duración de cada cita.
- **Agenda**: citas apartadas y confirmadas (solo lectura).
- **Accesos**: correos autorizados.

Se conecta directo a Supabase con la clave *publicable*; los datos los protegen las políticas RLS
(`es_admin()` + tabla `administradores`) y las funciones `admin_guardar_fechas`, `admin_guardar_horario`
y `admin_agenda` (migraciones 015 y 016). El acceso es con enlace mágico enviado por correo.
