# Integración con Apex

Esta página deja el punto de continuación para conectar Consensus con Apex cuando el equipo defina el proveedor, el tenant y el flujo de identidad. Apex se trata como un adaptador externo: las reglas de votación siguen en Soroban y el backend no debe recibir claves privadas.

## Secuencia recomendada

1. Crear un proyecto o tenant de Apex para desarrollo y registrar la URL de callback.
2. Guardar `APEX_BASE_URL`, `APEX_CLIENT_ID` y `APEX_CLIENT_SECRET` como secretos del entorno; nunca subirlos al repositorio.
3. Implementar en `backend/src/adapters/` un `ApexIdentityGateway` que exponga solo `verify_identity()` y devuelva un identificador opaco de prueba.
4. Validar el segundo factor en Apex o WebAuthn antes de llamar a `authorize_voter` en Soroban.
5. Enviar al contrato únicamente el identificador hash, la opción y la firma de la cuenta Stellar.
6. Registrar en la evidencia la fecha, red, hash de transacción y versión del adaptador, sin imágenes ni tokens.

## Variables de entorno sugeridas

```text
APEX_BASE_URL=https://sandbox.example.invalid
APEX_CLIENT_ID=replace-me
APEX_CLIENT_SECRET=replace-me
APEX_REDIRECT_URI=http://localhost:8080/auth/apex/callback
```

## Criterios de integración

- El flujo de desarrollo usa datos sintéticos y un tenant separado.
- La API devuelve `opaque_id` y `eligible`; nunca devuelve una plantilla biométrica.
- La pérdida de disponibilidad de Apex no altera el estado del contrato.
- El contrato no hace llamadas HTTP: el adaptador valida fuera de cadena y después firma una transacción Stellar.
- Antes de usar identidades reales se requiere revisión de privacidad, seguridad y cumplimiento.

## Prueba local

Mientras Apex no esté conectado, `encryption/biometric/main.py` simula la respuesta con embeddings sintéticos. Sustituir ese adaptador por Apex no debe cambiar los casos de uso del dominio ni las funciones del contrato.
