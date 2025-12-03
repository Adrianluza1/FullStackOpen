sequenceDiagram
    participant browser as Navegador
    participant server as Servidor

    browser->>server: GET /spa
    activate server
    server-->>browser: HTML del SPA
    deactivate server

    browser->>server: GET /main.css
    server-->>browser: CSS

    browser->>server: GET /spa.js
    server-->>browser: JavaScript del SPA

    Note right of browser: El navegador ejecuta spa.js<br/>que realiza una petición AJAX al servidor

    browser->>server: GET /data.json
    activate server
    server-->>browser: JSON con todas las notas
    deactivate server

    Note right of browser: El navegador renderiza las notas dinámicamente<br/>sin recargar la página
