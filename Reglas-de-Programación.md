# Reglas de programación

## URLS

1. Solo importar las bibliotecas que se vayan a utilizar en el archivo urls.py

2. Si se van a importar varias clases de un archivo, se recomienda importarlas de la siguiente manera:

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/4ebdf308-d025-42e6-974f-ad1ddf189994)

Donde en una sola línea se importa y se abre paréntesis, para añadir las clases necesarias, estas van separadas por coma y se termina cerrando paréntesis.

3. El código del archivo urls.py debe de estar en inglés

4. El path debe de seguir la siguiente estructura, primero debe de tener un nombre a dónde será redireccionado, debe de tener una clase cómo as_view(), y por último la ruta debe de tener un nombre. Cómo sigue en la siguiente imagen:

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/ae88fa31-f54b-4849-9cfe-aa31de89e20d)

## Views

1. El código del archivo views.py debe de ser en inglés

2. Solo importar las bibliotecas que se vayan a usar en el archivo views.py

3. Si se van a importar varias bibliotecas de un archivo, se recomienda importarlas de la siguiente manera

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/c7f5c3de-4aed-4fbb-b5f8-734fb8a853a5)

Donde en una sola línea se importa y se abre paréntesis, para añadir las bibliotecas necesarias, estas van separadas por coma y se termina cerrando paréntesis

4. Todas las vistas deben de ser class TemplateView, cómo se sigue en el siguiente ejemplo:

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/bcff2e53-b827-4a46-91a6-9ece49b1d876)

5. Las clases deben de tener funciones get o post dependiendo del objetivo de la clase

6. Utilizar el arreglo viewData = {} para agregar diferentes atributos y que sea más fácil el manejo de los objetos. A continuación, un ejemplo:

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/ff28f6d9-a437-41c6-96c5-1908af63c085)

7. En cada clase retornar render con los siguientes parámetros request, self.template_name y viewData. De la siguiente forma:

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/f0e34f08-ced2-4c75-8258-af40e7ede81b)

8. Poner el @login_required en las funciones dónde sea necesario que primero el usuario inicie sesión.

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/6dff2930-cd3b-4221-af74-9823024eb199)

## Templates

1. Crear una carpeta diferente para cada una de las clases

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/e3b78703-02c9-4d26-854e-2599bacfb7d5)

2. Solo se deben de tener archivos .html

3. los nombres de los diferentes archivos deben de ser en inglés.

## Models

1. El código escrito en el archivo models.py debe de ser en inglés

2. Cada modelo debe de tener una clase

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/3e20c2f6-eb36-4764-8f1b-283d29fdde65)

3. Se deben de definir limites en los diferentes atributos del modelo por ejemplo haciendo uso de max_length, dónde indicamos que la cadena debe de ser menor o igual a 255 caracteres

![image](https://github.com/mamunetond/Barista-Boutique/assets/47578828/eb8a8f62-95c1-49fe-9405-2dcb266beb4f)
















