# Oracle SQL Developer Classic

Tema claro para VS Code que imita el aspecto clásico de Oracle SQL Developer:
fondo blanco, palabras reservadas en azul oscuro negrita, strings en azul,
comentarios en verde, números en rojo oscuro, y cromo gris metálico.

## Instalar

```bash
cd oracle-sql-developer-classic
npm install -g @vscode/vsce
vsce package
code --install-extension oracle-sql-developer-classic-0.0.1.vsix
```

Luego selecciona el tema: `Ctrl/Cmd + K, Ctrl/Cmd + T` → **Oracle SQL Developer Classic**.

## Sin empaquetar (desarrollo)

Copia esta carpeta a `~/.vscode/extensions/` y reinicia VS Code.
