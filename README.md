# 🎄 Regalos Navideños 🎁

Un importante personaje cuyo nombre prefiere permanecer en el anonimato nos pidió que modelemos un sistema que le permita definir los regalos para cada persona. Nuestro personaje siempre intenta que todas las personas estén contentas con su regalo 😊.

## 🎯 ¿Le gusta o no le gusta?

Cada persona conoce el criterio de los regalos que le gustan. Existen los siguientes criterios:

- 🙃 **Conformista**: cualquier regalo le gusta. Es el criterio por defecto de todas las personas.
- 💰 **Interesado**: le gustan los regalos que cuesten más de una cierta cantidad mínima de plata.
- 👟📸🍏 **Marquero**: quieren que el regalo sea de una marca determinada. En el criterio se debe configurar la lista de marcas que le gustan (ej: "Nike", "Kodak" y "Apple").
- 🧓 **Antiquarios**: le gustan los regalos antiguos.
- 🔀 **Combindos**: combinan un conjunto de los anteriores criterios. Le gusta un regalo si le gusta **a todos los criterios que combina**

> ⚠️ **Nota Importante**: El críterio **Combinado** lo tienen que implementar **solo** los alumnos que deben el parcial 1 o toda la materia.

## 🎁 Regalos y Personas 🧑‍🤝‍🧑

Los regalos tienen definido un **nombre**, una **marca**, un **valor** y los **años de antigüedad**.  
Se define que un regalo **es antiguo** si tiene al menos **20 años de antigüedad** 🕰️.  
Si se genera un regalo con valor o antigüedad **negativo**, se debe arrojar una excepción de negocio con el mensaje:

> ❌ `"Regalo no válido"`

De las personas solo nos interesa conocer su **DNI** 🪪 y el **criterio** de los regalos que le gustan. Cada persona puede **cambiar el criterio** de los regalos que le gustan cuando lo desee.  
Su DNI, en cambio, **nunca se puede cambiar**.  
Por otro lado, también lleva el **registro de los regalos que recibe** 📜.

## 🧑‍🎄 El Regalón

El **regalón** es el personaje que nos encargó el sistema y quien tiene la bolsa con los regalos 🎒.  
Se permite **agregar nuevos regalos** a la bolsa siempre y cuando el nuevo regalo no genere un error ❗.

Cuando el regalón ejecuta la acción de **visitar** a una persona ocurre lo siguiente:

- 🔍 Busca en la bolsa el **primer regalo adecuado** que encuentre para la persona.
- 🤷‍♂️ En caso de que **ningún regalo resulte adecuado**, se debe generar un regalo con:

  - nombre: `"voucher"`
  - valor: `$20000`
  - marca: `"Papapp"`
  - antigüedad: `0`

  Este voucher está disponible en la aplicación **Papapp** 📱.

- ✅ La persona **recibe el regalo** y actualiza el registro de los regalos recibidos.
- 🗑️ Si el regalo era uno de la bolsa, obviamente **dejá de tenerlo**.

## 📢 Notificar el Registro de Entrega

> ⚠️ **Nota Importante**: este punto lo tienen que implementar solo los alumnos que deben el parcial 2 o toda la materia.

Cada vez que se **entrega un regalo**, se debe **notificar a los interesados** el registro de la entrega.  
Un **registro de entrega** contiene el **regalo** y la **persona que lo recibió** 📦➡️🧑.

Para recibir esta notificación, los interesados deben estar **registrados previamente**.

Actualmente, solo hay **un tipo de interesado**, las 🏭 Fábricas de regalos, pero en el futuro pueden existir muchos otros tipos que reciban las notificaciones, como por ejemplo: Jugueterías, Empresas de Mensajería, etc

### 🏭 Fábricas de Regalos

Cada fábrica conoce la **marca** de los regalos que produce 🏷️.

✅ Solo registran en su historial los registros de entrega si el regalo **es de su marca**.  
🚫 En caso contrario, **ignoran la notificación**.

## Test Regalos y Personas

### A una persona dada ¿ le gusta o no le gusta unas Zapatillas Nike de $100000 nuevas?

Realizar al menos los test sobre 3 criterios. Los que deben el parcial 1 o toda la materia obligatoriamente deben realizar el test sobre el criterio combinado.

### Conformista

- dadaUnaPersonaConCriteroConformista_leGustaCualquierRegalo

### Interasado

- dadaUnaPersonaConCriteroInteresado_leGustaUnRegaloQueSuperaUnValorMinimo
- dadaUnaPersonaConCriteroInteresado_NoleGustaUnRegaloQueNoSSuperaUnValorMinimo

### Marquero

- dadaUnaPersonaConCriteroMarquero_leGustaUnRegaloDeUnaMarcaDeSuPreferencia
- dadaUnaPersonaConCriteroMarquero_NoleGustaUnRegaloDeUnaMarcaQueNoEsSuPreferencia

### Combinado

- dadaUnaPersonaCon
  Combinado_leGustaUnRegaloDeUnaMarcaDeSuPreferenciaYQueSuperaUnValorMinimo
- dadaUnaPersonaConCombinado_NoleGustaUnRegaloQueNoEsDeUnaMarcaDeSuPreferenciaYQueSuperaUnValorMinimo
- dadaUnaPersonaConCombinado_NoleGustaUnRegaloDeUnaMarcaDeSuPreferenciaYQueNoSuperaUnValorMinimo

## Test Regalon

Generar los siguientes 3 regalos y agregarlos a la bolsa del regalon

| #   | Nombre     | Valor  | Marca     | Antiguedd |
| --- | ---------- | ------ | --------- | --------- |
| 1   | zapatillas | 50000  | Adidas    | 0         |
| 2   | celular    | 650000 | Apple     | 0         |
| 3   | Juguete    | 35000  | PlayMovil | 5         |

Generar 2 personas con criterio Interesado
|#|dni|Criterio| Parametro Criterio|
|-|---|---------|--------------------|
|1|123|Interesado| minimo: 100000|
|2|456|Interesado| minimo: 900000|

Realizar los siguientes Test

- Test 1 - Para la Persona 1 dadaUnaPersonaConCriterioInteresadoDeMinimo10000_AlVisitarlaConRegalosQueSuperanElMinimo_SeLeEntregaUno

- Test 2 - Para la Persona 2 dadaUnaPersonaConCriterioInteresadoDeMinimo900000_AlVisitarlaSinRegalosQueSuperanElMinimo_SeLeEntregaUnVoucher

Para el test 1 validar los siguiente

- Que la cantidad de regalos recibidos de la persona sea 1
- Que en la lista de regalos recibios de la persona se encuentre el celular
- Que la cantidad de regalos en la bolsa del regalon sea 2
- Que en la bolsa de regalos no este el celular

Pare el test 2 validar lo siguiente

- Que la cantidad de regalos recibidos de la persona sea 2
- Que la cantidad de regalos en la bolsa del regalon sea 3
