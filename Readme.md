<img src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExZzk3OTNzazJoOGZiZ3NwamI5d2xwbTBvaHdyaHBybTllZXl6NWZtMyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/IwTWTsUzmIicM/giphy.gif" width="100%" height="auto" />

## Exploración creativa de arte, tecnología y medios digitales interactivos.

### index
## Unidad I.  [Hipervícunlo](#unidad-i--hipervicunlo-) <br> 
1. [Mi Primera página.](#mi-primera-página) <br> 
2. [Enlaces -  Links](#2-enlaces-links) <br> 
3. [Mini sitio / 3 páginas conectadas](#3-mini-sitio-3-páginas-conectadas) <br> 
4. [css-intermedio-interacción-y-layout](#4-css-intermedio-interacción-y-layout) <br>
Resultado de página web: (https://natashacano.github.io/multimedia/w/index.html)

## Unidad II. [Programación visual creativa basada en nodos](#programación-visual-creativa-basada-en-nodos) <br>
1. [Intro ToucDesigner](#1-intro-a-touchdesigner) <br>
2. [Ejercicios:](#2-canasta-de-ejercicios) <br>
##### Nube de puntos con Pop basada en imágenes, Lsystem, Mapping básico 


## Unidad I.  Hipervicunlo ><><><
#### 1. Mi primera página : INDEX

```INDEX:

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Natasha Cano - Portafolio</title>
    <style>
        /* Estética de Galería Contemporánea */
        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            width: 100%;
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            background-color: #000; /* Fondo base antes de cargar imagen */
            color: #ffffff;
            overflow: hidden;
        }

        /* Imagen de fondo sin "ensuciar" */
        .background-image {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url('img/collage\ de\ pinturas.jpg'); 
            background-size: cover;
            background-position: center;
            z-index: 1;
        }

        /* Capa de brillo sutil para asegurar legibilidad si la foto es clara */
        .overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.2); /* Oscurece la foto solo un 20% */
            z-index: 2;
        }

        /* Contenedor de Interfaz (Encima de la imagen) */
        .interface {
            position: relative;
            z-index: 3;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: space-between; /* Empuja el contenido a los extremos */
            padding: 60px; /* Margen de respiro desde los bordes */
            box-sizing: border-box;
        }

        /* Nombre de la artista (como en Zaria Forman o Caroline) */
        h1 {
            font-size: 1.2rem;
            font-weight: 300;
            text-transform: uppercase;
            letter-spacing: 5px; /* Mucho espacio para elegancia */
            margin: 0;
            display: inline-block;
        }

        /* Menú de navegación (Limpio y flotante) */
        nav {
            display: flex;
            gap: 40px; /* Espacio horizontal entre links */
            justify-content: flex-end; /* Alineado a la derecha */
        }

        .link {
            text-decoration: none;
            color: #ffffff;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-weight: 400;
            transition: opacity 0.3s ease;
            border-bottom: 1px solid transparent;
            padding-bottom: 5px;
        }

        .link:hover {
            opacity: 0.6;
            border-bottom: 1px solid #050505;
        }

        /* Texto de apoyo opcional (como en Cerisola) */
        .footer-tag {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            opacity: 0.8;
        }

        /* Ajustes para móviles */
        @media (max-width: 768px) {
            .interface {
                padding: 30px;
            }
            nav {
                flex-direction: column;
                gap: 15px;
                text-align: right;
            }
            h1 {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>

    <div class="background-image"></div>
    <div class="overlay"></div>

    <div class="interface">
        <header style="display: flex; justify-content: space-between; align-items: baseline;">
            <h1>Natasha Cano</h1>
            
            <nav>
                <a href="obras.html" class="link">Obras</a>
                <a href="biografia.html" class="link">Biografía</a>
                <a href="contacto.html" class="link">Contacto</a>
            </nav>
        </header>

        <div class="footer-tag">
            Artista Visual
        </div>
    </div>

</body>
</html>
```
## 2. Segunda página: Contacto.

```
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contacto - Natasha Cano</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,400,0,0" />
    <style>
        /* --- Reset y Estilos Generales --- */
        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            width: 100%;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #dad7d7;
            overflow: hidden;
        }

        /* --- Contenedor Principal --- */
        .grid-container {
            display: grid;
            /* Forzamos las dos columnas para que no se apilen una arriba de otra */
            grid-template-columns: 35% 65%; 
            height: 100vh;
            width: 100vw;
            background-image: url('img/spam\ ojo.jpeg'); 
            background-size: 65%; /* Cambié a cover para que llene mejor el espacio */
            background-position: right;
            background-repeat: no-repeat;
            background-color: #191818;
        }

        /* Ajuste para móviles: si la pantalla es muy chica, el cuadro negro crece */
        @media (max-width: 768px) {
            .grid-container {
                grid-template-columns: 100%;
            }
        }

        /* --- Panel Izquierdo (Info de Contacto) --- */
        .left-panel {
            background-color: #191818;
            display: flex;
            flex-direction: column;
            justify-content: flex-start;
            align-items: flex-start;
            padding: 10% 10%; 
            height: 100%;
            box-sizing: border-box;
            /* Esto asegura que el panel esté por encima del fondo y sea clickeable */
            position: relative;
            z-index: 2;
        }

        h1 {
            font-size: 2.5rem;
            text-transform: uppercase;
            letter-spacing: 0.1rem;
            margin-top: 0;
            margin-bottom: 30px;
            color:#dad7d7;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 25px;
            width: 100%;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 1.1rem;
        }

        .contact-icon {
            color: #972a2af0;
            font-size: 1.8rem;
        }

        .contact-text strong {
            display: block; 
            text-transform: uppercase;
            font-size: 0.8rem;
            color: #b1aaaa;
            margin-bottom: 3px;
        }

        .contact-link {
            text-decoration: none;
            color: #dad7d7;
            font-weight: bold;
            transition: color 0.3s ease;
            position: relative;
            z-index: 10; /* Máxima prioridad para el click */
        }

        .contact-link:hover {
            color: #861111f0;
        }

        .back-btn {
            display: flex;
            align-items: center;
            margin-top: auto; 
            padding-bottom: 40px;
            text-decoration: none;
            color: #888;
            font-size: 0.9rem;
            transition: color 0.3s ease;
            position: relative;
            z-index: 10;
        }

        .back-btn:hover {
            color: #ffffff;
        }

        /* --- Panel Derecho (Transparente para ver la foto) --- */
        .right-panel {
            background: transparent;
            /* Eliminé el ::after porque estaba bloqueando los clicks */
        }

    </style>
</head>
<body>

    <div class="grid-container">
        
        <div class="left-panel">
            <h1>Contacto</h1>

            <div class="contact-details">
                <div class="contact-item">
                    <span class="material-symbols-outlined contact-icon">person</span>
                    <div class="contact-text">
                        <strong>Nombre:</strong>
                        <a href="biografia.html" class="contact-link">Natasha Renee Cano Moya</a>
                    </div>
                </div>

                <div class="contact-item">
                    <span class="material-symbols-outlined contact-icon">mail</span>
                    <div class="contact-text">
                        <strong>Correo:</strong>
                        <a href="mailto:ncanom@uft.edu" class="contact-link">ncanom@uft.edu</a>
                    </div>
                </div>

                <div class="contact-item">
                    <span class="material-symbols-outlined contact-icon">camera_enhance</span>
                    <div class="contact-text">
                        <strong>Instagram:</strong>
                        <a href="https://instagram.com/lagrimitadibuja" target="_blank" class="contact-link">lagrimitadibuja</a>
                    </div>
                </div>
            </div>

            <a href="index.html" class="back-btn">
                <span class="material-symbols-outlined" style="font-size: 1.2rem; margin-right: 5px;">arrow_back</span>
                Volver al inicio
            </a>
        </div>

        <div class="right-panel"></div>

    </div>

</body>
</html>
```
## 3. Tercera Página: Biografía.

```
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>˚₊‧꒰ა 2 ໒꒱ ‧₊˚</title>
</head>

<body>

<h1>ִֶָ𓂃 ࣪˖ ִֶָ🐇་༘࿐</h1>

<a href="pagina1.html">Volver a la página principal</a>
<!--<a href="pagina1.html" target="_blank">Volver a la página principal</a>-->

<!--<a href="https://www.wikipedia.org" target="_blank">Ir a Wikipedia</a>-->


</body>
</html>s
```

## 4. Cuarta Página: Obras
```
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Obras - Natasha Cano</title>
    <style>
        /* Estética Minimalista Curada */
        body {
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            background-color: #efeeee;
            color: #000;
            margin: 0;
            padding: 0;
            -webkit-font-smoothing: antialiased;
        }

        /* Contenedor más estrecho para que la obra no sea gigante */
        .container {
            max-width: 650px; /* Tamaño reducido para mayor elegancia */
            margin: 0 auto;
            padding: 100px 30px;
        }

        header {
            margin-bottom: 120px;
        }

        h1 {
            font-size: 0.8rem;
            font-weight: 400;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin: 0;
            color: #1a1a1a;
        }

        /* Galería en una sola columna */
        .galeria {
            display: flex;
            flex-direction: column;
            gap: 100px; /* Espacio entre cada pieza */
            align-items: center;
        }

        .obra-item {
            width: 100%;
            text-align: left;
        }

        .obra-item img {
            width: 100%; /* Se adapta al ancho de 650px del contenedor */
            height: auto;
            display: block;
            transition: opacity 0.5s ease;
        }

        .obra-item img:hover {
            opacity: 0.8;
        }

        /* Etiquetas sutiles */
        .obra-info {
            margin-top: 20px;
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: #000000;
            font-weight: 300;
        }

        /* Navegación inferior */
        .footer-nav {
            margin-top: 150px;
            padding-top: 40px;
        }

        .btn-volver {
            text-decoration: none;
            color: #000;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-bottom: 1px solid transparent;
            transition: border 0.3s ease;
        }

        .btn-volver:hover {
            border-bottom: 1px solid #000;
        }

        /* Optimización para móviles */
        @media (max-width: 768px) {
            .container {
                padding: 60px 20px;
            }
            header {
                margin-bottom: 70px;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>Natasha Cano — Trabajos</h1>
        </header>

        <main class="galeria">
            <div class="obra-item">
                <img src="img/collage de pinturas.jpg" alt="Pérdida">
                <div class="obra-info">Pérdida, 2026</div>
            </div>


            <div class="obra-item">
                <img src="img/$PAM.jpg" alt="$PAM">
                <div class="obra-info">$PAM, 2025</div>
            </div>


            <div class="obra-item">
                <img src="img/Penitente.jpg" alt="Penitente">
                <div class="obra-info">Penitente, 2025</div>
            </div>

              <div class="obra-item">
                <img src="img/Reflejos.jpeg" alt="Reflejos">
                <div class="obra-info">Reflejos, 2024</div>
            </div>
        
        </main>

        <footer class="footer-nav">
            <a href="index.html" class="btn-volver">Volver al Inicio</a>
        </footer>
    </div>

</body>
</html>
```


## Observaciones
```
Nunca había creado un sitio web, la verdad no soy muy buena con los códigos, pero con ayuda de inteligencia artificial y de mis compañeras pude sacar adelante este trabajo. 

Me pareció interesante el proceso de investigación para este proyecto, ver los sitios de otros artistas es algo que no había hecho (suena sorprendente, ya que ya voy en 4to año de universidad), no se me había pasado por la cabeza. Ver como cada artista contaba con su estilo propio dentro del sitio es algo que me sorprendió.

Me dan ganas de seguir con mi sitio web a futuro, a pesar de no tener conocimientos muy avanzados para esto, ya sé que cuento con las herramientas para poder experimentar y sacarlo adelante.
```






## 4. Aclaración.
```
Dentro de su código, puso varios ejercicios que debíamos ir realizando, no tego uno por uno el cambio de los ejercicios o el proceso de estos, ya que como me costó tanto resolver la problemática de realizar la página solo me enfoqué en avanzar y entender dentro de lo que pude, así que no guardé todos mis fallos, solo tengo registro del resultado final.
```


# II: 


### 1: Ejercicio de TouchDesigner




#### 2. Canasta de ejercicios:
Nube de puntos con Pop basada en imágenes, Lsystem, Mapping básico.
[Ejercicios:](https://drive.google.com/drive/folders/14iyXsOvZwlD-uWK481S4XWNlthqRB1o0?usp=sharing) 


### mapping
<img src="https://media.giphy.com/media/o06e45zWwRd8RBnq2J/giphy.gif" width="100%" height="auto" />


### Lsystem
<img src="https://media.giphy.com/media/NMCmIpGL7On2r95LBE/giphy.gif" width="100%" height="auto" />

### Projecto Touchdesigner
<img src="https://media.giphy.com/media/63N2OUzm3lvwrc2dgu/giphy.gif" width="100%" height="auto" />
