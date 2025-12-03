sequenceDiagram
    participant user as Usuario
    participant browser as Navegador
    participant server as Servidor

    user->>browser: Usuario escribe nota y hace clic en "Save"

    Note right of browser: spa.js captura el evento submit<br/>y evita recargar la página

    browser->>server: POST /new_note_spa<br/>con cuerpo JSON {"content": "...", "date": "..."}
    activate server
    server-->>browser: 201 Created (sin redirección)
    deactivate server

    Note right of browser: El navegador actualiza la lista de notas<br/>agregando la nueva sin recargar

    browser->>server: (opcional) GET /data.json<br/>para sincronizar si la app lo requiere
    server-->>browser: JSON actualizado

    Note right of browser: La lista en pantalla se re-renderiza automáticamente
