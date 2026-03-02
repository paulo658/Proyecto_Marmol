# Proyecto_Marmol

En este repositorio voy a hacer una aplicación para una empresa de mármol.

---

## MODELO ESTRUCTURAL DEL PROYECTO

```text
marmoles/
├─ src/                      # Java
│  ├─ model/                 # clases: Cliente, Proyecto...
│  ├─ dao/                   # acceso BD: ClienteDAO (JDBC)
│  └─ servlet/               # controladores: ClienteServlet...
└─ WebContent/               # parte web
   ├─ css/
   ├─ js/
   ├─ img/
   ├─ pages/                 # html o jsp (listado, formularios)
   └─ WEB-INF/
      ├─ web.xml             # configuración
      └─ lib/                # .jar (mysql-connector, etc.)