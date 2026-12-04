# Práctica Final — Hoja 19: Restaurante Juanillo (triángulo con tolerancia a fallos)

**Autor:** Luis Martín Peña Mejía · Matrícula 2023-4341 · INF-021

Red de tres departamentos (salón, cocina y caja) con tres routers en
triángulo, rutas estáticas principales y flotantes (AD 200), un cuarto
router como ISP con salida a Internet, ACL estándar `BLOQ-RED-COCIN` en
R-CAJA y 4 máquinas virtuales Windows como terminales.

## Contenido

- `CONFIGS/` — salida real de `show running-config` en R-SALON, R-COCIN,
  R-CAJA, R-ISP, SW-SALON, SW-COCIN y SW-CAJA, más `ipconfig /all` de las
  4 VMs
- `GNS3/` — proyecto portable `Practica_Triangulo_Pena_2023-4341.gns3project`
- `INFORME/` — PDF del informe

## Notas

- Los nodos VMware del proyecto son clones enlazados de una VM base Windows
  local (`W10-Tiny-Base`), por lo que sus discos no viajan en el `.gns3project`.
- Interfaces FastEthernet en lugar de GigabitEthernet: nomenclatura real de la
  imagen Cisco 3725 usada en la emulación.
