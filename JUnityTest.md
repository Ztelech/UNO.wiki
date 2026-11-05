### Tests Jugador

El método de prueba testCalcularPuntosMano() valida el requisito funcional "RQ19: Los puntos de la mano suman el valor de cada carta"
<img width="1250" height="584" alt="image" src="https://github.com/user-attachments/assets/0cf39475-314f-4337-9adf-15529c9180d1" />

RQ19: Los puntos de la mano suman el valor de cada carta, Comprueba mediante assertEquals(75, ...) que la suma de los valores de las cartas asignadas en el setUp coincida exactamente con 75 (5 del ROJO + 20 del AZUL + 50 del COMODIN_TOMA_CUATRO).
<img width="912" height="224" alt="image" src="https://github.com/user-attachments/assets/7b64edfd-519b-4a3c-9eb3-3de85e57059b" />

Requisito / Objetivo: "jugarCarta saca la carta indicada de la mano
Requisito / Objetivo: "Los DTO son Serializable: un Jugador sobrevive a la serialización binaria"
<img width="943" height="555" alt="image" src="https://github.com/user-attachments/assets/c0709344-dc20-400f-8932-8234b3a77613" />

### Tests Carta
testMismoColorEsJugable
Verifica el requerimiento RQ08. Valida que una carta del mismo color (AZUL) que la carta activa en mesa sea válida para jugar.
<img width="899" height="416" alt="Captura de pantalla 2026-11-04 221122" src="https://github.com/user-attachments/assets/b875e144-7b96-4a50-9915-78118511097f" />

testMismoNumeroEsJugable y testDistintoNumeroYColorNoEsJugable
Mismo número: Comprueba que se pueda jugar una carta si coincide el número (7), independientemente del color (ROJO sobre AZUL).   
Distinto número y color: Confirma que no sea posible descartar una carta que difiera tanto en número como en color (rojo5 sobre azul7).
<img width="896" height="449" alt="Captura de pantalla 2026-11-04 221233" src="https://github.com/user-attachments/assets/023b7ac1-9e58-43c1-b7d7-fbcedf3eab4d" />

testMismoTipoEspecialEsJugable y testEspecialDeOtroColorSobreNumeroNoEsJugable
Mismo tipo especial: Valida que una carta de acción/especial pueda jugarse sobre otra del mismo tipo (por ejemplo, un SALTO rojo sobre un SALTO azul).   Especial sobre número: Verifica que no se permita jugar una carta especial de diferente color (tomaDosRojo) directamente sobre una carta numérica de color distinto (azul7).
<img width="895" height="432" alt="Captura de pantalla 2026-11-04 221354" src="https://github.com/user-attachments/assets/cae6bd54-75c0-45ac-8746-227c9c3a0ccf" /> 

testComodinSiempreEsJugable y testSobreComodinMandaColorActivo
Comodines: Evalúa que las cartas comodín de color NEGRO siempre sean jugables sin importar la carta en mesa.   
Color activo sobre comodín: Asegura que una vez jugado un comodín, las siguientes cartas deban respetar el nuevo color activo declarado (VERDE),
rechazando colores diferentes (ROJO).
<img width="896" height="440" alt="Captura de pantalla 2026-11-04 221442" src="https://github.com/user-attachments/assets/72e184f5-6011-4dfe-9d7a-60ff90382b58" />
