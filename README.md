<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Carlos Manuel Ruiz Zamora - Perfil Profesional</title>
    <style>
        /* --- RESET Y FUENTES --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #f4f7fc;
            color: #1e2a3a;
            line-height: 1.6;
            padding: 20px;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            padding: 40px 50px;
        }

        /* --- HEADER / PERFIL --- */
        .profile-header {
            display: flex;
            align-items: center;
            gap: 30px;
            flex-wrap: wrap;
            border-bottom: 3px solid #0a66c2;
            padding-bottom: 30px;
            margin-bottom: 30px;
        }

        .avatar {
            width: 130px;
            height: 130px;
            background: #0a66c2;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 60px;
            color: white;
            font-weight: bold;
            flex-shrink: 0;
        }

        .profile-info h1 {
            font-size: 32px;
            color: #0a66c2;
            margin-bottom: 6px;
        }

        .profile-info .title {
            font-size: 18px;
            color: #2c3e50;
            font-weight: 500;
            margin-bottom: 10px;
        }

        .profile-info .badge-linkedin {
            display: inline-block;
            background: #0a66c2;
            color: white;
            padding: 8px 20px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            font-size: 14px;
            transition: background 0.3s;
        }

        .profile-info .badge-linkedin:hover {
            background: #004182;
        }

        /* --- SECCIONES --- */
        .section {
            margin-bottom: 35px;
        }

        .section h2 {
            font-size: 22px;
            color: #0a66c2;
            border-left: 5px solid #0a66c2;
            padding-left: 15px;
            margin-bottom: 20px;
        }

        /* --- EXPERIENCIA --- */
        .experience-item {
            display: flex;
            gap: 20px;
            margin-bottom: 25px;
            padding-left: 10px;
            border-left: 2px solid #e0e7ef;
        }

        .exp-left {
            min-width: 140px;
            font-weight: 600;
            color: #2c3e50;
            font-size: 14px;
        }

        .exp-right {
            flex: 1;
        }

        .exp-right h3 {
            font-size: 18px;
            color: #1e2a3a;
            margin-bottom: 2px;
        }

        .exp-right .company {
            font-weight: 600;
            color: #0a66c2;
            margin-bottom: 4px;
        }

        .exp-right .details {
            font-size: 14px;
            color: #4a5a6e;
            margin-top: 6px;
        }

        /* --- EDUCACIÓN --- */
        .education-item {
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
            padding-left: 10px;
            border-left: 2px solid #e0e7ef;
        }

        .edu-left {
            min-width: 140px;
            font-weight: 600;
            color: #2c3e50;
            font-size: 14px;
        }

        .edu-right {
            flex: 1;
        }

        .edu-right h3 {
            font-size: 17px;
            color: #1e2a3a;
        }

        .edu-right .institution {
            color: #0a66c2;
            font-weight: 500;
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 700px) {
            .container {
                padding: 20px;
            }

            .profile-header {
                flex-direction: column;
                text-align: center;
                gap: 15px;
            }

            .experience-item,
            .education-item {
                flex-direction: column;
                gap: 5px;
                border-left: none;
                padding-left: 0;
                border-top: 1px solid #eef2f7;
                padding-top: 15px;
            }

            .exp-left,
            .edu-left {
                min-width: auto;
                font-size: 13px;
                color: #0a66c2;
            }

            .profile-info h1 {
                font-size: 26px;
            }
        }

        @media (max-width: 480px) {
            .container {
                padding: 15px;
            }
            .avatar {
                width: 100px;
                height: 100px;
                font-size: 45px;
            }
        }

        /* --- FOOTER --- */
        .footer {
            margin-top: 40px;
            text-align: center;
            font-size: 14px;
            color: #8a9aa8;
            border-top: 1px solid #eef2f7;
            padding-top: 20px;
        }

        .footer a {
            color: #0a66c2;
            text-decoration: none;
        }
    </style>
</head>
<body>

<div class="container">

    <!-- HEADER -->
    <div class="profile-header">
        <div class="avatar">CRM</div>
        <div class="profile-info">
            <h1>Carlos Manuel Ruiz Zamora</h1>
            <div class="title">Docente · Especialista en Gestión Pública · Psicología Educativa</div>
            <a href="https://www.linkedin.com/in/carlos-manuel-ruiz-zamora/" target="_blank" class="badge-linkedin">
                🔗 Ver perfil en LinkedIn
            </a>
        </div>
    </div>

    <!-- EXPERIENCIA -->
    <div class="section">
        <h2>💼 Experiencia Profesional</h2>

        <!-- 1 -->
        <div class="experience-item">
            <div class="exp-left">mar 2020 – actualidad<br><span style="font-weight:400;">6 años 6 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">I.E. La Florida · Jornada completa</div>
                <div class="details">Cajamarca, Perú</div>
            </div>
        </div>

        <!-- 2 -->
        <div class="experience-item">
            <div class="exp-left">2016 – 2016<br><span style="font-weight:400;">11 meses</span></div>
            <div class="exp-right">
                <h3>Especialista</h3>
                <div class="company">Universidad Nacional Toribio Rodríguez de Mendoza</div>
                <div class="details">RR-305-2016.pdf</div>
            </div>
        </div>

        <!-- 3 -->
        <div class="experience-item">
            <div class="exp-left">mar 2015 – dic 2015<br><span style="font-weight:400;">10 meses</span></div>
            <div class="exp-right">
                <h3>Docente invitado</h3>
                <div class="company">Universidad Nacional Toribio Rodríguez de Mendoza</div>
                <div class="details">Chachapoyas</div>
            </div>
        </div>

        <!-- 4 -->
        <div class="experience-item">
            <div class="exp-left">mar 2013 – dic 2014<br><span style="font-weight:400;">1 año 10 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">Institución Educativa Estatal Secundaria “CIRO ALEGRÍA BAZÁN”</div>
                <div class="details">Namora - Cajamarca - Perú</div>
            </div>
        </div>

        <!-- 5 -->
        <div class="experience-item">
            <div class="exp-left">mar 2006 – dic 2012<br><span style="font-weight:400;">6 años 10 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">Institución Educativa Estatal Secundaria “RICARDO PALMA”</div>
                <div class="details">Cajabamba - Cajamarca - Perú</div>
            </div>
        </div>

        <!-- 6 -->
        <div class="experience-item">
            <div class="exp-left">mar 2012 – jun 2012<br><span style="font-weight:400;">4 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">Asociación Educativa Davy</div>
                <div class="details">Cajamarca - Perú · Profesor de Humanidades nivel secundario</div>
            </div>
        </div>

        <!-- 7 -->
        <div class="experience-item">
            <div class="exp-left">jul 2004 – ago 2005<br><span style="font-weight:400;">1 año 2 meses</span></div>
            <div class="exp-right">
                <h3>Responsable de la Casa Hogar</h3>
                <div class="company">Nuestros Pequeños Hermanos™</div>
                <div class="details">Cajamarca - Perú · Fundación para niños huérfanos y abandonados</div>
            </div>
        </div>

        <!-- 8 -->
        <div class="experience-item">
            <div class="exp-left">abr 2003 – sept 2003<br><span style="font-weight:400;">6 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">Institución Educativa “DULCE NOMBRE DE JESÚS”</div>
                <div class="details">Jesús - Cajamarca</div>
            </div>
        </div>

        <!-- 9 -->
        <div class="experience-item">
            <div class="exp-left">abr 2002 – oct 2002<br><span style="font-weight:400;">7 meses</span></div>
            <div class="exp-right">
                <h3>Supervisor de operaciones</h3>
                <div class="company">Empresa de Cómputo “SOLUCIONES INTELIGENTES”</div>
                <div class="details">Cajamarca · Encargado de Supervisión y Adquisición</div>
            </div>
        </div>

        <!-- 10 -->
        <div class="experience-item">
            <div class="exp-left">jun 2001 – dic 2001<br><span style="font-weight:400;">7 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">Colegio Estatal de Menores “JAVIER PRADO”</div>
                <div class="details">Polloc - Encañada - Cajamarca</div>
            </div>
        </div>

        <!-- 11 -->
        <div class="experience-item">
            <div class="exp-left">ene 1999 – dic 2001<br><span style="font-weight:400;">3 años</span></div>
            <div class="exp-right">
                <h3>Capacitador a Organizaciones de Base</h3>
                <div class="company">Municipalidad del Distrito de Jesús</div>
                <div class="details">Distrito de Jesús - Cajamarca · Área de Promoción y Desarrollo Social</div>
            </div>
        </div>

        <!-- 12 -->
        <div class="experience-item">
            <div class="exp-left">may 2001 – jun 2001<br><span style="font-weight:400;">2 meses</span></div>
            <div class="exp-right">
                <h3>Fiscalizador Electoral</h3>
                <div class="company">Jurado Nacional de Elecciones</div>
                <div class="details">Matara - Cajamarca · Elecciones Presidenciales 2001</div>
            </div>
        </div>

        <!-- 13 -->
        <div class="experience-item">
            <div class="exp-left">oct 2000 – abr 2001<br><span style="font-weight:400;">7 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">Colegio Particular "Santa Isabel"</div>
                <div class="details">Cajamarca</div>
            </div>
        </div>

        <!-- 14 -->
        <div class="experience-item">
            <div class="exp-left">mar 1999 – dic 2000<br><span style="font-weight:400;">1 año 10 meses</span></div>
            <div class="exp-right">
                <h3>Miembro del cuerpo docente</h3>
                <div class="company">Colegio Particular “SAN IGNACIO DE LOYOLA”</div>
                <div class="details">Cajamarca</div>
            </div>
        </div>

        <!-- 15 -->
        <div class="experience-item">
            <div class="exp-left">ene 1999 – dic 2000<br><span style="font-weight:400;">2 años</span></div>
            <div class="exp-right">
                <h3>Encuestador en Investigadora de Mercado</h3>
                <div class="company">Compañía de Investigación Sociológica y de Mercados “IMASEN”</div>
                <div class="details">Lima</div>
            </div>
        </div>

        <!-- 16 -->
        <div class="experience-item">
            <div class="exp-left">may 2000 – jun 2000<br><span style="font-weight:400;">2 meses</span></div>
            <div class="exp-right">
                <h3>Coordinador Electoral</h3>
                <div class="company">ONPE - Oficina Nacional de Procesos Electorales</div>
                <div class="details">Distrito de Jesús - Cajamarca · Segunda Elección Presidencial</div>
            </div>
        </div>

        <!-- 17 -->
        <div class="experience-item">
            <div class="exp-left">mar 2000 – abr 2000<br><span style="font-weight:400;">2 meses</span></div>
            <div class="exp-right">
                <h3>Coordinador Electoral</h3>
                <div class="company">ONPE - Oficina Nacional de Procesos Electorales</div>
                <div class="details">Distrito de Matara - Cajamarca · Elecciones Presidenciales</div>
            </div>
        </div>

        <!-- 18 -->
        <div class="experience-item">
            <div class="exp-left">abr 1997 – jul 1997<br><span style="font-weight:400;">4 meses</span></div>
            <div class="exp-right">
                <h3>Producción y Emisión del Programa "Dialogando"</h3>
                <div class="company">Radio Líder del Norte</div>
                <div class="details">Cajamarca · Magazín informativo</div>
            </div>
        </div>

    </div>

    <!-- EDUCACIÓN -->
    <div class="section">
        <h2>🎓 Educación</h2>

        <div class="education-item">
            <div class="edu-left">2018 – 2020</div>
            <div class="edu-right">
                <h3>Doctorado en Gestión Pública y Gobernabilidad</h3>
                <div class="institution">Universidad César Vallejo</div>
            </div>
        </div>

        <div class="education-item">
            <div class="edu-left">2016 – 2017</div>
            <div class="edu-right">
                <h3>Licenciado en Educación - Especialidad Historia y Geografía</h3>
                <div class="institution">Universidad Nacional de Cajamarca</div>
            </div>
        </div>

        <div class="education-item">
            <div class="edu-left">2011 – 2013</div>
            <div class="edu-right">
                <h3>Magíster en Psicología Educativa</h3>
                <div class="institution">Universidad César Vallejo</div>
            </div>
        </div>

        <div class="education-item">
            <div class="edu-left">2002</div>
            <div class="edu-right">
                <h3>Bachiller en Educación - Historia y Geografía</h3>
                <div class="institution">Universidad Nacional de Cajamarca</div>
            </div>
        </div>

        <div class="education-item">
            <div class="edu-left">1994 – 2000</div>
            <div class="edu-right">
                <h3>Título de Profesor de Educación Secundaria - Historia y Geografía</h3>
                <div class="institution">Instituto Superior Pedagógico "Hno. Victorino Elorz Goicoechea"</div>
            </div>
        </div>
    </div>

    <!-- FOOTER -->
    <div class="footer">
        <p>© 2026 Carlos Manuel Ruiz Zamora · Conéctate en <a href="https://www.linkedin.com/in/carlos-manuel-ruiz-zamora/" target="_blank">LinkedIn</a></p>
    </div>

</div>

</body>
</html>
