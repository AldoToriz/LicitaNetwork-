# LicitaNetwork- <!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Plataforma LicitaNetwork</title>
    <!-- Incluir Tailwind CSS para un estilo rápido y responsivo -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            color: #1f2937;
        }
    </style>
</head>
<body class="bg-gray-100 min-h-screen">

    <!-- Encabezado (Header) -->
    <header class="bg-white shadow-sm py-4">
        <div class="container mx-auto px-4 flex justify-between items-center">
            <a href="#" class="text-2xl font-bold text-gray-900">
                LicitaNetwork
            </a>
            <nav class="hidden md:flex space-x-6">
                <a href="#" class="text-gray-600 hover:text-blue-600 transition-colors duration-200">Inicio</a>
                <a href="#" class="text-gray-600 hover:text-blue-600 transition-colors duration-200">Acerca de</a>
                <a href="#" class="text-gray-600 hover:text-blue-600 transition-colors duration-200">Precios</a>
                <a href="#" class="text-gray-600 hover:text-blue-600 transition-colors duration-200">Contacto</a>
            </nav>
            <button class="md:hidden text-gray-600 hover:text-blue-600 focus:outline-none">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
            </button>
        </div>
    </header>

    <!-- Sección Principal (Hero) -->
    <main class="py-16">
        <div class="container mx-auto px-4 text-center">
            <h1 class="text-4xl sm:text-5xl md:text-6xl font-bold text-gray-900 mb-4">
                Encuentra las Licitaciones que Importan
            </h1>
            <p class="text-lg sm:text-xl text-gray-600 mb-8 max-w-2xl mx-auto">
                Accede a miles de licitaciones públicas del BID, PNUD, CAF, BCIE, Compranet y más, actualizadas en tiempo real.
            </p>

            <!-- Formulario de Búsqueda -->
            <form class="max-w-xl mx-auto bg-white rounded-xl shadow-lg p-3 flex items-center space-x-2">
                <input type="text" id="searchInput" placeholder="Buscar por palabra clave, entidad o sector..." class="w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition-colors duration-200">
                <button type="submit" class="bg-blue-600 text-white font-semibold py-3 px-6 rounded-lg hover:bg-blue-700 transition-colors duration-200">
                    Buscar
                </button>
            </form>
        </div>
    </main>

    <!-- Sección de Licitaciones Destacadas -->
    <section class="py-12 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-gray-900 mb-8 text-center">Licitaciones Recientes</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

                <!-- Tarjeta de Licitación de ejemplo - BID -->
                <div class="bg-gray-50 rounded-xl shadow-md overflow-hidden p-6 border-l-4 border-blue-500">
                    <h3 class="text-xl font-semibold text-gray-800 mb-2">Proyecto de infraestructura vial</h3>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Entidad:</span> BID - Banco Interamericano de Desarrollo
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Fecha de cierre:</span> 15 de septiembre de 2025
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Descripción:</span> Se invita a empresas a presentar ofertas para la construcción de una carretera en la región X.
                    </p>
                    <a href="#" class="text-blue-600 hover:text-blue-800 font-medium transition-colors duration-200">
                        Ver detalles &rarr;
                    </a>
                </div>

                <!-- Tarjeta de Licitación de ejemplo - PNUD -->
                <div class="bg-gray-50 rounded-xl shadow-md overflow-hidden p-6 border-l-4 border-yellow-500">
                    <h3 class="text-xl font-semibold text-gray-800 mb-2">Servicios de consultoría ambiental</h3>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Entidad:</span> PNUD - Programa de las Naciones Unidas para el Desarrollo
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Fecha de cierre:</span> 20 de septiembre de 2025
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Descripción:</span> Contratación de consultores para un estudio de impacto ambiental.
                    </p>
                    <a href="#" class="text-blue-600 hover:text-blue-800 font-medium transition-colors duration-200">
                        Ver detalles &rarr;
                    </a>
                </div>

                <!-- Tarjeta de Licitación de ejemplo - Compranet -->
                <div class="bg-gray-50 rounded-xl shadow-md overflow-hidden p-6 border-l-4 border-green-500">
                    <h3 class="text-xl font-semibold text-gray-800 mb-2">Suministro de equipo médico</h3>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Entidad:</span> Compranet - México
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Fecha de cierre:</span> 30 de septiembre de 2025
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Descripción:</span> Adquisición de equipo médico para hospitales públicos.
                    </p>
                    <a href="#" class="text-blue-600 hover:text-blue-800 font-medium transition-colors duration-200">
                        Ver detalles &rarr;
                    </a>
                </div>

                <!-- Tarjeta de Licitación de ejemplo - BCIE -->
                <div class="bg-gray-50 rounded-xl shadow-md overflow-hidden p-6 border-l-4 border-red-500">
                    <h3 class="text-xl font-semibold text-gray-800 mb-2">Construcción de puente</h3>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Entidad:</span> BCIE - Banco Centroamericano de Integración Económica
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Fecha de cierre:</span> 5 de octubre de 2025
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Descripción:</span> Licitación para la construcción de un puente que conecta dos comunidades.
                    </p>
                    <a href="#" class="text-blue-600 hover:text-blue-800 font-medium transition-colors duration-200">
                        Ver detalles &rarr;
                    </a>
                </div>

                <!-- Tarjeta de Licitación de ejemplo - CAF -->
                <div class="bg-gray-50 rounded-xl shadow-md overflow-hidden p-6 border-l-4 border-purple-500">
                    <h3 class="text-xl font-semibold text-gray-800 mb-2">Servicios de consultoría financiera</h3>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Entidad:</span> CAF - Banco de Desarrollo de América Latina
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Fecha de cierre:</span> 10 de octubre de 2025
                    </p>
                    <p class="text-gray-600 mb-4">
                        <span class="font-medium">Descripción:</span> Convocatoria para consultores expertos en finanzas y desarrollo de proyectos.
                    </p>
                    <a href="#" class="text-blue-600 hover:text-blue-800 font-medium transition-colors duration-200">
                        Ver detalles &rarr;
                    </a>
                </div>

            </div>
        </div>
    </section>

    <!-- Sección de Fuentes -->
    <section class="py-12 bg-gray-100">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-gray-900 mb-8 text-center">Fuentes de Licitaciones</h2>
            <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-8 text-center">
                <div class="bg-white p-6 rounded-xl shadow-md hover:shadow-lg transition-shadow duration-300">
                    <img src="https://placehold.co/100x100/A0B9E8/1f2937?text=BID" alt="Logo BID" class="mx-auto mb-4 rounded-full">
                    <h4 class="font-semibold text-gray-800">BID</h4>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-md hover:shadow-lg transition-shadow duration-300">
                    <img src="https://placehold.co/100x100/F9D342/1f2937?text=PNUD" alt="Logo PNUD" class="mx-auto mb-4 rounded-full">
                    <h4 class="font-semibold text-gray-800">PNUD</h4>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-md hover:shadow-lg transition-shadow duration-300">
                    <img src="https://placehold.co/100x100/A2D2A5/1f2937?text=CAF" alt="Logo CAF" class="mx-auto mb-4 rounded-full">
                    <h4 class="font-semibold text-gray-800">CAF</h4>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-md hover:shadow-lg transition-shadow duration-300">
                    <img src="https://placehold.co/100x100/F58C8C/1f2937?text=BCIE" alt="Logo BCIE" class="mx-auto mb-4 rounded-full">
                    <h4 class="font-semibold text-gray-800">BCIE</h4>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-md hover:shadow-lg transition-shadow duration-300">
                    <img src="https://placehold.co/100x100/98A8A1/1f2937?text=COMPRANET" alt="Logo Compranet" class="mx-auto mb-4 rounded-full">
                    <h4 class="font-semibold text-gray-800">Compranet</h4>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-md hover:shadow-lg transition-shadow duration-300">
                    <img src="https://placehold.co/100x100/96B8E1/1f2937?text=OTRAS" alt="Otros" class="mx-auto mb-4 rounded-full">
                    <h4 class="font-semibold text-gray-800">Otras...</h4>
                </div>
            </div>
        </div>
    </section>

    <!-- Pie de página (Footer) -->
    <footer class="bg-gray-800 text-white py-6">
        <div class="container mx-auto px-4 text-center">
            <p>&copy; 2025 LicitaNetwork. Todos los derechos reservados.</p>
            <div class="flex justify-center space-x-4 mt-4">
                <a href="#" class="hover:text-blue-400 transition-colors duration-200">Política de Privacidad</a>
                <span class="text-gray-400">|</span>
                <a href="#" class="hover:text-blue-400 transition-colors duration-200">Términos de Servicio</a>
            </div>
        </div>
    </footer>

</body>
</html>
