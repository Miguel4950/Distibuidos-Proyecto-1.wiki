# 💻 Capas de Red y Hardware

El sistema se divide físicamente en tres máquinas virtuales que NO comparten memoria, emulando un entorno descentralizado clásico de red LAN (Cero acoplamiento, cero estados globales compartidos).

---

## 📡 PC1: Capa Perimetral de Ingesta (192.168.1.100)
Encargada de generar transacciones atómicas de tráfico crudas. Posee:

* **3 Sensores Simulables**: Arrays de Espiras, Cámaras Ópticas y Radares GPS distribuidos en una matriz 5x5 (ej: `INT-A1`).
* **Broker Multihilo ZMQ**: Funciona como un Proxy retransmisor asíncrono ciego. Absorbe todo el estrés de los nodos pasivos y aísla el trabajo pesado, canalizándolo a la capa interior lógica a través del puerto tcp `:5556`.

---

## 🧠 PC2: Servidor Cerebro y Réplica (192.168.1.101)
El nodo central actuador. Su trabajo requiere un consumo de CPU local alto y es el corazón logístico.

* **Motor de Analítica**: Suscrito al Broker en todo momento, recibe los payloads JSON y ejecuta el `if/elif` procedimental descubriendo si la ciudad fluye con normalidad o debe aplicar "Olas Verdes" restrictivas.
* **Control de Semáforos**: Escucha órdenes del analista vía `PULL` para cambiar estados inyectando `locks` (`semaforos[inter]['verde_seg'] = 30`).
* **Base de Datos Réplica (Esclava)**: Actúa como el *"Backup"* infalible del sistema operando el puerto `:5562`.

---

## 💾 PC3: Persistencia Segura y Consola Humana (192.168.1.102)
El nodo donde las terminales humanas entran al entorno para consultar I/O de SQL remoto.

* **Base de Datos Principal**: Escucha en el `tcp://:5570` guardando todo dictamen final transaccional hacia el histórico `trafico.db`.
* **Consola Transaccional (Monitoreo)**: Terminal CLI mediante la cual humanos inyectan un REQ sincrónico, frenan el sistema asíncrono de PC2 hasta lograr paso prioritario a nivel de semáforos, y leen reportes SQLite directos.
