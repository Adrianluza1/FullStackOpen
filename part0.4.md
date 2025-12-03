sequenceDiagram
    participant user as Usuario
    participant browser as Navegador
    participant server as Servidor

    Note over user,browser: El usuario escribe una nota y hace clic en "Save"

    user->>browser: Enviar formulario (submit)

    Note right of browser: El navegador evita comportamiento por defecto<br/>y ejecuta el event handler de JavaScript

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note<br/>con datos del formulario
    activate server
    server-->>browser: Redirección HTTP 302 a /notes
    deactivate server

    Note right of browser: El navegador sigue la redirección

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML actualizado
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    server-->>browser: CSS

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    server-->>browser: JavaScript

    Note right of browser: El navegador ejecuta main.js<br/>que solicita las notas del servidor

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: JSON actualizado con la nueva nota
    deactivate server

    Note right of browser: Renderiza nuevamente la lista de notas en la página
