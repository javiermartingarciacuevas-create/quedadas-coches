# quedadas-coches <!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🏁 Quedadas de Coches - Comunidad Automovilística</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .header h1 {
            color: #1e3c72;
            font-size: 2.5rem;
            margin-bottom: 10px;
        }

        .header p {
            color: #666;
            font-size: 1.1rem;
        }

        .section {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .section:hover {
            transform: translateY(-5px);
        }

        .section h2 {
            color: #1e3c72;
            margin-bottom: 15px;
            font-size: 1.8rem;
        }

        .evento {
            background: #f8f9fa;
            border-left: 5px solid #2a5298;
            padding: 15px;
            margin: 15px 0;
            border-radius: 8px;
        }

        .evento h3 {
            color: #1e3c72;
            margin-bottom: 8px;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            transition: transform 0.3s;
            margin: 5px;
        }

        .btn:hover {
            transform: scale(1.05);
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #1e3c72;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            border-color: #667eea;
            outline: none;
        }

        .contact-info {
            background: #e8f4f8;
            padding: 20px;
            border-radius: 10px;
            margin: 15px 0;
        }

        .galeria {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }

        .galeria img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 10px;
            transition: transform 0.3s;
        }

        .galeria img:hover {
            transform: scale(1.1);
        }

        .stats {
            display: flex;
            justify-content: space-around;
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
        }

        .stat {
            text-align: center;
        }

        .stat h3 {
            color: #1e3c72;
            font-size: 2rem;
        }

        .stat p {
            color: #666;
        }

        @media (max-width: 600px) {
            .header h1 {
                font-size: 2rem;
            }
            
            .container {
                padding: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🏁 Quedadas de Coches</h1>
            <p>¡Bienvenido a la comunidad más apasionada del automovilismo!</p>
            <p>Contacto: <strong>javiermartingarciavuevas@colegioarenales.com</strong></p>
        </div>

        <div class="section">
            <h2>📊 Estadísticas de la Comunidad</h2>
            <div class="stats">
                <div class="stat">
                    <h3>150+</h3>
                    <p>Miembros</p>
                </div>
                <div class="stat">
                    <h3>25+</h3>
                    <p>Quedadas</p>
                </div>
                <div class="stat">
                    <h3>50+</h3>
                    <p>Coches</p>
                </div>
            </div>
        </div>

        <div class="section">
            <h2>📅 Próximas Quedadas</h2>
            
            <div class="evento">
                <h3>🚗 Quedada Clásicos Madrid</h3>
                <p><strong>📅 Fecha:</strong> 15 de febrero de 2025</p>
                <p><strong>📍 Lugar:</strong> Parque del Retiro, Madrid</p>
                <p><strong>⏰ Hora:</strong> 10:00 AM</p>
                <p><strong>📝 Descripción:</strong> Trae tu coche clásico y únete a nosotros para una mañana de pasión automovilística. Habrá premios para los mejores vehículos.</p>
                <button class="btn" onclick="apuntarse('Madrid')">Apuntarse</button>
            </div>

            <div class="evento">
                <h3>🏎️ Ruta Deportivos Cataluña</h3>
                <p><strong>📅 Fecha:</strong> 22 de febrero de 2025</p>
                <p><strong>📍 Lugar:</strong> Circuito de Montmeló, Barcelona</p>
                <p><strong>⏰ Hora:</strong> 9:00 AM</p>
                <p><strong>📝 Descripción:</strong>Ruta por carreteras de montaña con coches deportivos. Recorrido de 150km con parada para comida.</p>
                <button class="btn" onclick="apuntarse('Barcelona')">Apuntarse</button>
            </div>

            <div class="evento">
                <h3>🚙 Quedada Todoterrenos Valencia</h3>
                <p><strong>📅 Fecha:</strong> 8 de marzo de 2025</p>
                <p><strong>📍 Lugar:</strong> Parque Natural de la Albufera, Valencia</p>
                <p><strong>⏰ Hora:</strong> 11:00 AM</p>
                <p><strong>📝 Descripción:</strong>Ruta off-road para todos los niveles. Trae tu 4x4 y disfruta de la naturaleza.</p>
                <button class="btn" onclick="apuntarse('Valencia')">Apuntarse</button>
            </div>
        </div>

        <div class="section">
            <h2>➕ Crear Nueva Quedada</h2>
            <form id="formulario-quedada">
                <div class="form-group">
                    <label for="titulo">Título de la quedada:</label>
                    <input type="text" id="titulo" placeholder="Ej: Quedada Coches Clásicos Sevilla" required>
                </div>
                
                <div class="form-group">
                    <label for="fecha">Fecha:</label>
                    <input type="date" id="fecha" required>
                </div>
                
                <div class="form-group">
                    <label for="lugar">Lugar:</label>
                    <input type="text" id="lugar" placeholder="Ej: Parque María Luisa, Sevilla" required>
                </div>
                
                <div class="form-group">
                    <label for="hora">Hora:</label>
                    <input type="time" id="hora" required>
                </div>
                
                <div class="form-group">
                    <label for="descripcion">Descripción:</label>
                    <textarea id="descripcion" rows="4" placeholder="Describe tu quedada..." required></textarea>
                </div>
                
                <button type="submit" class="btn">🚀 Crear Quedada</button>
            </form>
        </div>

        <div class="section">
            <h2>📸 Galería de Fotos</h2>
            <div class="galeria">
                <img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=300&h=200&fit=crop" alt="Coche clásico">
                <img src="https://images.unsplash.com/photo-1544636331-e26879cd4d9b?w=300&h=200&fit=crop" alt="Coche deportivo">
                <img src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?w=300&h=200&fit=crop" alt="Coche modificado">
                <img src="https://images.unsplash.com/photo-1583121274602-3e2820c69888?w=300&h=200&fit=crop" alt="Coche antiguo">
            </div>
            <button class="btn" onclick="añadirFoto()">📷 Añadir Foto</button>
        </div>

        <div class="section">
            <h2>📞 Contacto</h2>
            <div class="contact-info">
                <p><strong>✉️ Email:</strong> javiermartingarciavuevas@colegioarenales.com</p>
                <p><strong>📱 WhatsApp:</strong> +34 600 000 000</p>
                <p><strong>🕒 Horario:</strong> Lunes a Viernes, 9:00 - 18:00</p>
                <p><strong>📍 Ubicación:</strong> Madrid, España</p>
            </div>
        </div>

        <div class="section">
            <h2>💬 Envíanos un Mensaje</h2>
            <form id="formulario-contacto">
                <div class="form-group">
                    <label for="nombre">Tu nombre:</label>
                    <input type="text" id="nombre" placeholder="Tu nombre completo" required>
                </div>
                
                <div class="form-group">
                    <label for="email">Tu email:</label>
                    <input type="email" id="email" placeholder="tu@email.com" required>
                </div>
                
                <div class="form-group">
                    <label for="mensaje">Mensaje:</label>
                    <textarea id="mensaje" rows="4" placeholder="¿Qué quieres contarnos?" required></textarea>
                </div>
                
                <button type="submit" class="btn">📤 Enviar Mensaje</button>
            </form>
        </div>
    </div>

    <script>
        // Función para apuntarse a quedadas
        function apuntarse(ciudad) {
            alert(`¡Genial! Te has apuntado a la quedada de ${ciudad}. Te enviaremos más información a: javiermartingarciavuevas@colegioarenales.com`);
        }

        // Función para añadir nueva quedada
        document.getElementById('formulario-quedada').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const titulo = document.getElementById('titulo').value;
            const fecha = document.getElementById('fecha').value;
            const lugar = document.getElementById('lugar').value;
            const hora = document.getElementById('hora').value;
            const descripcion = document.getElementById('descripcion').value;
            
            alert(`¡Quedada creada con éxito!\n\n${titulo}\n📅 ${fecha}\n📍 ${lugar}\n⏰ ${hora}\n\nSe ha enviado la información a: javiermartingarciavuevas@colegioarenales.com`);
            
            // Limpiar formulario
            this.reset();
        });

        // Función para enviar mensaje de contacto
        document.getElementById('formulario-contacto').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const nombre = document.getElementById('nombre').value;
            const email = document.getElementById('email').value;
            const mensaje = document.getElementById('mensaje').value;
            
            alert(`¡Mensaje enviado con éxito!\n\nGracias ${nombre}, hemos recibido tu mensaje.\nTe responderemos pronto a: ${email}\n\nTambién puedes contactarnos directamente en: javiermartingarciavuevas@colegioarenales.com`);
            
            // Limpiar formulario
            this.reset();
        });

        // Función para añadir foto
        function añadirFoto() {
            const url = prompt('Introduce la URL de una imagen de coche:');
            if (url) {
                const galeria = document.querySelector('.galeria');
                const nuevaImg = document.createElement('img');
                nuevaImg.src = url;
                nuevaImg.alt = 'Nueva foto de coche';
                galeria.appendChild(nuevaImg);
                alert('¡Foto añadida con éxito!');
            }
        }

        // Animación de bienvenida
        window.addEventListener('load', function() {
            alert('¡Bienvenido a Quedadas de Coches! 🏁\n\nTu email de contacto: javiermartingarciavuevas@colegioarenales.com\n\n¡Disfruta de nuestra comunidad!');
        });
    </script>
</body>
</html>
