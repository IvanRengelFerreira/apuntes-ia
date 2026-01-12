El método más común es el **K-Fold** (K-Pliegues). El proceso es el siguiente:

1. **Dividir:** Partimos los datos en $K$ trozos iguales (pliegues)4.
    
2. **Iterar:** Repetimos el experimento $K$ veces.
    
3. **Rotar:** En cada vuelta, usamos **un pliegue distinto** como examen (test) y el resto ($K-1$) para estudiar (entrenar)5.
    

Al final, **promediamos** las notas de los $K$ exámenes. Así, si un trozo era "muy difícil", se compensa con los otros.