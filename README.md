# Laboratorio CCNA: Enrutamiento Estático y Troubleshooting

### 📝 Resumen del Proyecto
Este laboratorio demuestra la configuración y resolución de problemas de rutas estáticas en un entorno multi-router utilizando Cisco Packet Tracer. El objetivo fue establecer conectividad total entre dos hosts ubicados en subredes diferentes.

### 🛠️ Detalles de la Topología
- **Subred PC0:** 172.20.0.0/24
- **Subred PC1:** 172.20.2.0/24
- **Routers:** 3 x Cisco 1841

### 🔍 Proceso de Resolución (Troubleshooting)
1. **Problema Inicial:** Los paquetes de la PC0 no llegaban a la PC1.
2. **Diagnóstico:** El comando `tracert` mostró que los paquetes llegaban al primer gateway (R1) pero se descartaban por falta de ruta hacia la red de destino.
3. **Bucle de Enrutamiento:** Tras configurar R1 y R3, se detectó un bucle en R2, donde los paquetes "rebotaban" entre interfaces sin salir hacia su destino.
4. **Resolución:** Se implementaron rutas estáticas explícitas en R2 apuntando a ambas subredes de los extremos:
   - `ip route 172.20.0.0 255.255.255.0 172.20.1.1` (Hacia PC0)
   - `ip route 172.20.2.0 255.255.255.0 172.20.1.6` (Hacia PC1)

### ✅ Resultado Final
Conectividad total de extremo a extremo verificada mediante `tracert` y `ping` desde ambos hosts con éxito ("Trace complete").
