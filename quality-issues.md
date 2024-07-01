Cuando hicimos el analisis se nos mostro lo siguiente:

![image](https://github.com/IBM-S/INF225-2024-1-GRUPO-17/assets/65192356/3ad0dc88-1800-41f0-a1a9-b05ff014fd93)

De las cuales elegimos las siguientes Quality Issues a mejorar:

# 1 Quality issue: Unexpected var, use let or const instead.

![image](https://github.com/IBM-S/INF225-2024-1-GRUPO-17/assets/65192356/7a9adfcb-115b-4be8-8f79-37c55f255ec4)

Este problema básicamente es el mal uso de la declaración con "var", y la solución es cambiarlo por "let" o por "const". En este caso, la aplicación reconoce esto como una severidad alta. Las consecuencias de este problema son varias, entre ellas están el function-scoped y hoisting.

Function-scoped se refiere a que las variables "var" son accesibles de cualquier parte del código, mientras que si se ocupa "let" o "const" son block-scoped, es decir, son solo accesibles dentro del bloque en el que se declaran. Al utilizar "var" puede llevar a generar confusiones y errores si no se utiliza con cuidado, ya que no se sabría que valor de variable se esta ocupando en cierta parte del código.

Hoisting en pocas palabras se refiere a un mecanismo del lenguaje JavaScript que eleva las declaraciones de variables y funciones al principio de su alcance (scope) antes de que se ejecute el código. Al igual que el anterior problema al utilizar "var" en distintas parte del código, el hoisting puede hacer que sea difícil saber a que variable se hace referencia, lo que puede provocar errores.

En ambos casos el problema se soluciona con cambiar el uso de var por let o const. La aplicacion recomienda hacer el cambio a let ya que ayudara a disminuir muchos de los problemas.
En nuestro codigo hicimos el cambio en los archivos que se mencionaban y disminuimos en aproximadamente 300 las severidades altas.

# 2 Quality issue: Unknown property 'class' found, use 'className' instead

![image](https://github.com/IBM-S/INF225-2024-1-GRUPO-17/assets/65192356/37b44d79-2e6f-4e03-9b84-cce700b03032)

Al igual que el anterior Quality Issue, este ocurre por un mal uso del atributo class en lugar de className en JSX. La aplicación lo reconoce como una severidad baja. Esto puede generar confusión y ambigüedad.

React tiene su propio set de propiedades y atributos, y es esencial evitar usar propiedades desconocidas o invalidas para prevenir comportamientos inesperados.

Las recomendaciones hechas por SonarQube indican cambiar class por className. En nuestro código, realizamos este cambio en los archivos que se mencionaban, reduciendo en aproximadamente 50 las severidades bajas.

# Comentarios de Sonar

Basado en la información de los Issues que nos mencionaba SonarQube como tags como duplicate, unused, bad-practice, se llego a la conclusión de eliminar varios archivos que no se ocupaban, que estaban duplicados y hacer cambios en el código. Esto ayudo a la mantenibilidad y legibilidad del código.

Luego de todo lo anterior asi que quedo las issues totales, el antes y el despues:

![image](https://github.com/IBM-S/INF225-2024-1-GRUPO-17/assets/65192356/8b261e27-799a-4d5b-8d23-a3143109abcd)

Disminuyendo las Issues en aproximadamente un 90%.