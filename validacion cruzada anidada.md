![[Pasted image 20260103200548.png]]

Esto resuelve un problema sutil: Si usamos la Validación Cruzada para elegir el mejor modelo (ajustar hiperparámetros), ¡estamos "gastando" esos datos! Ya no son puros para medir el rendimiento final.

La solución es tener **dos bucles** (uno dentro del otro):

1. **Bucle Interior (Inner Loop):** Sirve para **ajustar** los parámetros (elegir el mejor modelo). Es como hacer simulacros de examen para ver qué estrategia de estudio funciona mejor.
    
2. **Bucle Exterior (Outer Loop):** Sirve **exclusivamente para medir** el rendimiento final del modelo ganador. Es el examen real