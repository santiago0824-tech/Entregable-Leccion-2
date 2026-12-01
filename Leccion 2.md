# Entregable — Lección 2: Conjunto de Prompts — del error al acierto

**Nombre:** Santiago López

## 1. Tema elegido

Resolución de ecuaciones de primer grado.

El objetivo es utilizar la inteligencia artificial para aprender a resolver ecuaciones matemáticas, comprender los procedimientos y practicar con diferentes ejercicios.

## 2. Prompt inicial

Actúa como un profesor de matemáticas y explícame cómo resolver una ecuación de primer grado. Utiliza un lenguaje sencillo, incluye un ejemplo y explica el procedimiento para encontrar el valor de X.

## 3. Prompt con Chain of Thought

Actúa como un profesor de matemáticas. Enséñame a resolver la siguiente ecuación de primer grado: 3x + 5 = 20.

Organiza la solución en pasos ordenados. Explica qué operación se realiza en cada paso, por qué se realiza y cómo se obtiene el resultado. Al final, comprueba que el valor de X sea correcto sustituyéndolo en la ecuación original.

## 4. Prompt con Step-back

Antes de resolver una ecuación de primer grado, explica qué es una ecuación, cuáles son sus elementos principales y qué reglas matemáticas se deben conocer para resolverla.

Después, utiliza esos conocimientos para resolver la ecuación 3x + 5 = 20, explicando cómo se aplican las reglas en el ejercicio.

## 5. Prompt con Few-shot

Actúa como un profesor de matemáticas. Quiero que resuelvas ecuaciones de primer grado siguiendo el estilo de estos ejemplos:

**Ejemplo 1:**

Ecuación: x + 4 = 10

Procedimiento:
- Restamos 4 en ambos lados.
- x = 10 - 4.
- Resultado: x = 6.

**Ejemplo 2:**

Ecuación: 2x = 14

Procedimiento:
- Dividimos ambos lados entre 2.
- x = 14 / 2.
- Resultado: x = 7.

**Ahora resuelve esta ecuación siguiendo el mismo formato:**

3x + 5 = 20.

Explica cada operación y comprueba el resultado.

## 6. Mini-comparación de resultados

El prompt inicial dio una explicación general sobre cómo resolver ecuaciones. Con Chain of Thought, la respuesta fue más detallada y organizada en pasos. Con Step-back, primero se explicaron los conocimientos necesarios
