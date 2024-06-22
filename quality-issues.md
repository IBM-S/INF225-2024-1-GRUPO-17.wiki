# 1 Quality issue



# 2 Quality issue: Unexpected var, use let or const instead.

Este problema básicamente es el mal uso de la declaración con "var", y la solución es cambiarlo por "let" o por "const". En este caso, la aplicación reconoce esto como una severidad alta. Las severidades que puede traer esto son varias, entre ellas están el function-scoped y hoisting. Function-scoped se refiere a que las variables "var" son accesibles de cualquier parte del código, mientras que si se ocupa "let" o "const" son block-scoped, es decir, son solo accesibles demtro del bloque en el que se declaran. Esto puede generar