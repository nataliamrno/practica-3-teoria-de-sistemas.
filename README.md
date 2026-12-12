# practica-3-teoria-de-sistemas.
# Simulación de inventario y capital de una perfumería

Práctica de Teoría de Sistemas. El modelo, desarrollado en Vensim PLE, simula durante doce meses el inventario y el capital disponible de una perfumería ficticia con demanda estacional.

## Escenarios

| Archivo | Qué simula |
| --- | --- |
| `Perfumeria_Escenario_Base.mdl` | El funcionamiento habitual de la perfumería, con compras de 500 perfumes al mes. |
| `Perfumeria_Escenario_2.mdl` | Un aumento del 15 % en el coste de adquisición a partir de julio. |
| `Perfumeria_Escenario_3.mdl` | Un descuento del 20 % en noviembre, con un aumento supuesto del 30 % sobre la demanda prevista para ese mes. |
| `Perfumeria_Escenario_4.mdl` | Un aumento del 50 % en las compras de noviembre y diciembre. |

## Resultado principal

Con la demanda prevista, las compras del escenario base cubren todas las ventas. Aumentarlas en noviembre y diciembre deja 490 perfumes adicionales en inventario y reduce el capital final en 10.000 €, con el mismo volumen de ventas durante el año simulado.

## Cómo ejecutar los modelos

Descarga el archivo `.mdl` del escenario que quieras consultar, ábrelo en Vensim PLE y ejecuta la simulación.
