<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Instituto Bio-Marianista para la OI</title>
    <!-- Fuentes de Google -->
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700;800&family=Open+Sans:wght@300;400;600&display=swap" rel="stylesheet">
    <!-- Iconos -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #0F4C81; 
            --secondary: #00A8CC; 
            --accent: #FF6B6B; 
            --marianistas: #003366; /* Azul oscuro institucional */
            --bg-light: #F4F7F9;
            --text-main: #333333;
            --text-muted: #666666;
            --white: #FFFFFF;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Open Sans', sans-serif;
            background-color: var(--bg-light);
            color: var(--text-main);
            line-height: 1.7;
            overflow-x: hidden;
        }

        h1, h2, h3, h4 {
            font-family: 'Montserrat', sans-serif;
            color: var(--primary);
        }

        /* NAVEGACIÓN */
        header {
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0,0,0,0.08);
            padding: 15px 0;
            border-bottom: 3px solid var(--secondary);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }

        .logo {
            font-size: 1.3rem;
            font-weight: 800;
            color: var(--marianistas);
            display: flex;
            align-items: center;
            gap: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .logo i { color: var(--secondary); font-size: 1.8rem; }

        nav ul {
            list-style: none;
            display: flex;
            gap: 25px;
            align-items: center;
        }

        nav ul li a {
            text-decoration: none;
            color: var(--text-main);
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            transition: color 0.3s;
            font-family: 'Montserrat', sans-serif;
            text-transform: uppercase;
        }

        nav ul li a:hover, nav ul li a.active-link { color: var(--secondary); }

        .btn-donate-nav {
            background-color: var(--accent);
            color: var(--white) !important;
            padding: 10px 20px;
            border-radius: 25px;
            box-shadow: 0 4px 10px rgba(255, 107, 107, 0.3);
        }

        .btn-donate-nav:hover { background-color: #e55a5a; }

        /* SECCIONES */
        main { padding-top: 80px; min-height: 80vh; }

        .section {
            display: none;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.5s ease-in-out;
        }

        .section.active {
            display: block;
            opacity: 1;
            transform: translateY(0);
            animation: fadeIn 0.6s ease-out forwards;
        }

        @keyframes fadeIn { to { opacity: 1; transform: translateY(0); } }

        /* HERO BANNERS */
        .hero {
            color: var(--white);
            padding: 120px 20px;
            text-align: center;
            position: relative;
        }

        .hero::after {
            content: '';
            position: absolute;
            bottom: -1px;
            left: 0;
            width: 100%;
            height: 50px;
            background: var(--bg-light);
            clip-path: polygon(0 100%, 100% 100%, 100% 0, 0 100%);
        }

        .hero h1 {
            color: var(--white);
            font-size: 3.5rem;
            margin-bottom: 20px;
            text-shadow: 0 2px 10px rgba(0,0,0,0.4);
            font-weight: 800;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto;
            text-shadow: 0 1px 5px rgba(0,0,0,0.5);
        }

        .container { max-width: 1100px; margin: 0 auto; padding: 40px 20px; }

        /* PESTAÑA 1: LA ENFERMEDAD (BIOLOGÍA PURA) */
        .bio-content {
            background: var(--white);
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            margin-bottom: 30px;
            border-left: 5px solid var(--secondary);
        }

        .bio-content h2 { display: flex; align-items: center; gap: 15px; margin-bottom: 20px; }
        .bio-content p { margin-bottom: 15px; text-align: justify; }

        .genetics-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .gen-card {
            background: var(--bg-light);
            padding: 25px;
            border-radius: 10px;
            border: 1px solid #e1e8ed;
        }

        .gen-card h4 { color: var(--primary); margin-bottom: 10px; font-size: 1.2rem;}
        .gen-card ul { margin-left: 20px; color: var(--text-muted); }

        /* PESTAÑA 2: EL PROYECTO (COLEGIO) */
        .school-banner {
            background: var(--marianistas);
            color: white;
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            margin-bottom: 40px;
            box-shadow: 0 15px 30px rgba(0,51,102,0.2);
        }

        .school-banner h2 { color: white; font-size: 2.5rem; margin-bottom: 15px; }
        .school-banner i { font-size: 3rem; color: var(--secondary); margin-bottom: 20px; }

        .mission-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
        }

        @media (max-width: 768px) { .mission-grid { grid-template-columns: 1fr; } }

        .mission-box {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            text-align: center;
        }

        .mission-box i { font-size: 2.5rem; color: var(--accent); margin-bottom: 15px; }

        /* PESTAÑA 3: INVESTIGADORES */
        .team-wrapper { display: flex; flex-direction: column; gap: 40px; }
        .team-member {
            background: var(--white);
            border-radius: 20px;
            overflow: hidden;
            display: flex;
            box-shadow: 0 15px 40px rgba(0,0,0,0.08);
            align-items: center;
        }
        .team-member.reverse { flex-direction: row-reverse; }
        .member-img {
            flex: 0 0 40%;
            height: 450px;
            background-size: cover;
            background-position: center;
        }
        .img-marc { background-image: url('https://images.unsplash.com/photo-1532094349884-543bc11b234d?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80'); }
        .img-jose { background-image: url('https://images.unsplash.com/photo-1581093458791-9f3c3900df4b?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80'); }
        
        .member-info { padding: 40px; flex: 1; }
        .member-info h2 { font-size: 2.2rem; margin-bottom: 5px; }
        .member-info h4 { color: var(--secondary); font-weight: 600; margin-bottom: 20px; font-size: 1.1rem; text-transform: uppercase; }
        .skills { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 20px; }
        .skill-tag { background: var(--bg-light); padding: 8px 15px; border-radius: 20px; font-size: 0.85rem; font-weight: 600; color: var(--primary); border: 1px solid #ddd; }

        /* PESTAÑA 4: DONACIONES */
        .donation-box {
            background: var(--white);
            border-radius: 20px;
            padding: 50px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.1);
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }
        .progress-container { margin: 40px 0; text-align: left; }
        .amounts-display { display: flex; justify-content: space-between; font-size: 1.2rem; font-weight: 700; color: var(--primary); margin-bottom: 15px; }
        .progress-bar-bg { background: #E0E7FF; height: 35px; border-radius: 20px; overflow: hidden; box-shadow: inset 0 2px 5px rgba(0,0,0,0.1); }
        .progress-bar-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--secondary), #00d2ff);
            width: 0%; 
            transition: width 1.5s cubic-bezier(0.4, 0, 0.2, 1);
            display: flex;
            align-items: center;
            justify-content: flex-end;
            padding-right: 15px;
            color: white;
            font-weight: bold;
            font-size: 1.1rem;
            text-shadow: 0 1px 2px rgba(0,0,0,0.3);
        }
        .preset-amounts { display: flex; gap: 15px; justify-content: center; margin-bottom: 25px; flex-wrap: wrap;}
        .preset-btn { background: var(--bg-light); border: 2px solid var(--secondary); color: var(--primary); padding: 10px 25px; border-radius: 10px; font-weight: 700; cursor: pointer; transition: all 0.3s; }
        .preset-btn:hover, .preset-btn.selected { background: var(--secondary); color: var(--white); }
        .form-row { display: flex; gap: 20px; margin-bottom: 20px; text-align: left; }
        .form-group { flex: 1; }
        .form-group label { display: block; margin-bottom: 8px; font-weight: 600; color: var(--text-muted); font-size: 0.9rem; }
        input { width: 100%; padding: 15px; border: 1px solid #ddd; border-radius: 8px; font-size: 1rem; transition: 0.3s; font-family: 'Open Sans', sans-serif;}
        input:focus { outline: none; border-color: var(--secondary); box-shadow: 0 0 0 3px rgba(0, 168, 204, 0.1); }
        .btn-submit { background: var(--accent); color: white; border: none; width: 100%; padding: 18px; font-size: 1.2rem; font-weight: 700; border-radius: 8px; cursor: pointer; box-shadow: 0 10px 20px rgba(255, 107, 107, 0.3); transition: 0.3s; margin-top: 10px; }
        .btn-submit:hover { background: #ff5252; transform: translateY(-2px); }

        /* FOOTER */
        footer { background: var(--marianistas); color: var(--white); text-align: center; padding: 40px 20px; margin-top: 50px; }

        /* RESPONSIVE */
        @media (max-width: 900px) {
            .nav-container { flex-direction: column; gap: 15px; }
            nav ul { flex-wrap: wrap; justify-content: center; gap: 10px; }
            .team-member, .team-member.reverse { flex-direction: column; }
            .member-img { height: 250px; width: 100%; }
            .form-row { flex-direction: column; gap: 15px; }
            .hero h1 { font-size: 2.2rem; }
            .hero { padding: 80px 20px; }
        }
    </style>
</head>
<body>

    <header>
        <div class="nav-container">
            <div class="logo">
                <i class="fa-solid fa-microscope"></i> Proyecto OI Marianistas
            </div>
            <nav>
                <ul>
                    <li><a onclick="showSection('enfermedad', this)" class="active-link">La Enfermedad</a></li>
                    <li><a onclick="showSection('proyecto', this)">Nuestro Proyecto</a></li>
                    <li><a onclick="showSection('conocenos', this)">Investigadores</a></li>
                    <li><a onclick="showSection('donar', this)" class="btn-donate-nav">Financiar IA</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <main>
        <!-- PESTAÑA 1: LA ENFERMEDAD (MÁS RIGOR CIENTÍFICO) -->
        <section id="enfermedad" class="section active">
            <div class="hero" style="background: linear-gradient(rgba(15, 76, 129, 0.8), rgba(0, 51, 102, 0.9)), url('https://images.unsplash.com/photo-1530026405186-ed1f139313f8?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') center/cover;">
                <h1>Osteogénesis Imperfecta</h1>
                <p>Estudio biológico y genético de la enfermedad de los "huesos de cristal". Un análisis exhaustivo sobre la mutación del colágeno humano.</p>
            </div>

            <div class="container">
                <div class="bio-content">
                    <h2><i class="fa-solid fa-dna" style="color: var(--secondary);"></i> Fisiopatología y Genética</h2>
                    <p>La Osteogénesis Imperfecta (OI) es un trastorno genético del tejido conectivo caracterizado por una fragilidad ósea severa. Biológicamente, se produce por un defecto en la síntesis del <strong>colágeno fibrilar tipo I</strong>, la proteína más abundante en la matriz extracelular del hueso, piel y tendones.</p>
                    <p>En condiciones normales, las moléculas de procolágeno se agrupan en una estructura de triple hélice. Sin embargo, en los pacientes con OI, las mutaciones provocan la sustitución del aminoácido <em>glicina</em> por otros aminoácidos más voluminosos, impidiendo que la hélice se pliegue correctamente. Esto lleva a que los <strong>osteoblastos</strong> (células formadoras de hueso) sinteticen una matriz ósea defectuosa.</p>
                    
                    <div class="genetics-grid">
                        <div class="gen-card">
                            <h4><i class="fa-solid fa-sitemap"></i> Herencia Mendeliana</h4>
                            <p>En el 90% de los casos, la enfermedad presenta un patrón de herencia <strong>autosómico dominante</strong>. Esto significa que basta con heredar una copia del gen mutado de uno de los padres para manifestar la enfermedad. El 10% restante corresponde a mutaciones <em>de novo</em> (espontáneas) o herencia autosómica recesiva (tipos más raros).</p>
                        </div>
                        <div class="gen-card">
                            <h4><i class="fa-solid fa-vial"></i> Genes Afectados</h4>
                            <p>Las mutaciones principales ocurren en los cromosomas 17 y 7, afectando concretamente a dos genes:</p>
                            <ul>
                                <li><strong>COL1A1:</strong> Codifica la cadena alfa-1 del colágeno.</li>
                                <li><strong>COL1A2:</strong> Codifica la cadena alfa-2 del colágeno.</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <div class="bio-content">
                    <h2><i class="fa-solid fa-bone" style="color: var(--secondary);"></i> Tipos Clínicos y Tratamiento</h2>
                    <p>Históricamente, la OI se clasifica según los criterios de Silence (Tipos I al IV), aunque gracias a los avances en biología molecular, hoy en día se reconocen hasta 8 tipos distintos.</p>
                    <ul>
                        <li><strong>Tipo I (Leve):</strong> Cantidad insuficiente de colágeno, pero de calidad normal. Escleróticas azules y fracturas esporádicas.</li>
                        <li><strong>Tipo II (Perinatal letal):</strong> Colágeno de muy mala calidad. Provoca fracturas intrauterinas y subdesarrollo pulmonar.</li>
                        <li><strong>Tipo III (Deformante progresivo):</strong> Talla extremadamente baja, deformidades óseas severas (escoliosis) y fragilidad muy alta.</li>
                    </ul>
                    <p style="margin-top: 15px;"><strong>Tratamiento Médico actual:</strong> Aunque no existe cura genética definitiva, en clínica se utilizan medicamentos inhibidores de la resorción ósea (Bifosfonatos) que reducen la actividad de los <em>osteoclastos</em>, aumentando la densidad mineral. Quirúrgicamente, se recurre a la colocación de "clavos intramedulares telescópicos" (Cirugía de Fassier-Duval) para corregir deformidades.</p>
                </div>
            </div>
        </section>

        <!-- PESTAÑA 2: EL PROYECTO (COLEGIO MARIANISTAS) -->
        <section id="proyecto" class="section">
            <div class="hero" style="background: linear-gradient(rgba(0, 51, 102, 0.85), rgba(0, 168, 204, 0.85)), url('https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') center/cover;">
                <h1>Instituto Bio-Marianista</h1>
                <p>Nuestra iniciativa científica escolar.</p>
            </div>

            <div class="container">
                <div class="school-banner">
                    <i class="fa-solid fa-school"></i>
                    <h2>Colegio Santa María Marianistas (Alboraya)</h2>
                    <p style="font-size: 1.1rem; max-width: 800px; margin: 0 auto;">Este proyecto de investigación ha sido desarrollado en las aulas de nuestro colegio para la asignatura de <strong>Biología</strong>. Hemos fusionado los conceptos biológicos y genéticos estudiados en clase con nuestra pasión por la ingeniería y la medicina.</p>
                </div>

                <div class="mission-grid">
                    <div class="mission-box">
                        <i class="fa-solid fa-lightbulb"></i>
                        <h3>Nuestro Objetivo</h3>
                        <p>Simular el trabajo de una Fundación de Investigación Real. Queremos demostrar cómo los conocimientos adquiridos en Biología (genética, estructura celular, anatomía) son la base para el desarrollo de tecnologías biomédicas que pueden salvar o mejorar la vida de miles de personas.</p>
                    </div>
                    <div class="mission-box">
                        <i class="fa-solid fa-hands-holding-child"></i>
                        <h3>Concienciación Social</h3>
                        <p>Dar visibilidad a la Osteogénesis Imperfecta, considerada una "enfermedad rara". A través de este trabajo académico, buscamos educar a nuestros compañeros y profesores sobre los retos diarios que enfrentan los pacientes con fragilidad ósea extrema.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- PESTAÑA 3: INVESTIGADORES (MARC Y JOSE) -->
        <section id="conocenos" class="section">
            <div class="hero" style="background: linear-gradient(rgba(15, 76, 129, 0.8), rgba(15, 76, 129, 0.9)), url('https://images.unsplash.com/photo-1532187863486-abf9db5c2b1e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') center/cover;">
                <h1>Los Investigadores</h1>
                <p>Alumnos de Biología hoy. Ingenieros Biomédicos mañana.</p>
            </div>

            <div class="container">
                <div class="team-wrapper">
                    <!-- Perfil Marc -->
                    <div class="team-member">
                        <div class="member-img img-marc"></div>
                        <div class="member-info">
                            <h2>Marc Alemany García</h2>
                            <h4>Estudiante Marianista / Ingeniero Biomédico (Ficticio)</h4>
                            <p>En el contexto de nuestro proyecto de Biología, Marc asume el rol de <strong>Director de Biomecánica</strong>. Su investigación escolar se ha centrado en cómo la estructura defectuosa del colágeno afecta a la resistencia mecánica del fémur y la tibia.</p>
                            <br>
                            <p>En nuestra simulación empresarial, Marc diseña prótesis en 3D fabricadas con polímeros reabsorbibles que imitan la elasticidad del hueso natural, evitando que los implantes metálicos rígidos rompan los huesos frágiles de los niños con OI.</p>
                            <div class="skills">
                                <span class="skill-tag"><i class="fa-solid fa-microscope"></i> Biología Celular</span>
                                <span class="skill-tag"><i class="fa-solid fa-cubes"></i> Impresión 3D Médica</span>
                                <span class="skill-tag"><i class="fa-solid fa-wrench"></i> Biomecánica Ósea</span>
                            </div>
                        </div>
                    </div>

                    <!-- Perfil Jose -->
                    <div class="team-member reverse">
                        <div class="member-img img-jose"></div>
                        <div class="member-info">
                            <h2>Jose Muñoz Perez</h2>
                            <h4>Estudiante Marianista / Ingeniero Biomédico (Ficticio)</h4>
                            <p>Para este trabajo académico, Jose toma la dirección del <strong>Análisis Genético y Computacional</strong>. Ha investigado en profundidad la transcripción del ADN y las mutaciones autosómicas dominantes explicadas en clase.</p>
                            <br>
                            <p>En el Instituto Bio-Marianista, Jose "programa" algoritmos de Inteligencia Artificial que leen las densitometrías óseas de los pacientes y predicen, basándose en la herencia genética de cada individuo, el riesgo exacto de fractura ante pequeños impactos cotidianos.</p>
                            <div class="skills">
                                <span class="skill-tag"><i class="fa-solid fa-dna"></i> Genética Mendeliana</span>
                                <span class="skill-tag"><i class="fa-solid fa-laptop-code"></i> Bioinformática</span>
                                <span class="skill-tag"><i class="fa-solid fa-brain"></i> IA Médica</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- PESTAÑA 4: DONACIONES (SIMULACIÓN) -->
        <section id="donar" class="section">
            <div class="hero" style="background: linear-gradient(rgba(0, 168, 204, 0.8), rgba(0, 168, 204, 0.9)), url('https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') center/cover; padding: 100px 20px;">
                <h1>Financiación del Proyecto (Simulador)</h1>
                <p>Ayuda al Instituto Bio-Marianista a continuar su investigación.</p>
            </div>

            <div class="container" style="margin-top: -60px; position: relative; z-index: 10;">
                <div class="donation-box">
                    <h2 style="color: var(--marianistas);">Campaña de Investigación 2026</h2>
                    <p style="color: var(--text-muted); margin-top: 10px;">En este simulador interactivo de nuestro trabajo de Biología, hemos implementado una barra de progreso que muestra los fondos teóricos recaudados para investigar la mutación del gen COL1A1.</p>

                    <div class="progress-container">
                        <div class="amounts-display">
                            <span>Recaudado: <span id="current-amount" style="color: var(--secondary); font-size: 1.8rem;">82.500</span> €</span>
                            <span>Objetivo: 100.000 €</span>
                        </div>
                        <div class="progress-bar-bg">
                            <div class="progress-bar-fill" id="progress-bar">82%</div>
                        </div>
                    </div>

                    <form id="donation-form" onsubmit="processDonation(event)">
                        
                        <div class="preset-amounts">
                            <div class="preset-btn" onclick="setAmount(50)">50€</div>
                            <div class="preset-btn selected" onclick="setAmount(150)">150€</div>
                            <div class="preset-btn" onclick="setAmount(500)">500€</div>
                            <div class="preset-btn" onclick="setAmount('')">Otro</div>
                        </div>

                        <div class="form-row">
                            <div class="form-group">
                                <label>Aportación (€)</label>
                                <input type="number" id="donation-amount" value="150" required min="1">
                            </div>
                            <div class="form-group">
                                <label>Profesor / Evaluador / Donante</label>
                                <input type="text" placeholder="Tu nombre" required>
                            </div>
                        </div>

                        <div class="form-row">
                            <div class="form-group" style="flex: 2;">
                                <label>Tarjeta de Crédito (Cualquier número)</label>
                                <input type="text" placeholder="XXXX XXXX XXXX XXXX" required maxlength="19">
                            </div>
                            <div class="form-group" style="flex: 1;">
                                <label>MM/AA</label>
                                <input type="text" placeholder="12/28" required maxlength="5">
                            </div>
                        </div>

                        <button type="submit" class="btn-submit"><i class="fa-solid fa-graduation-cap"></i> Realizar Aportación Ficticia</button>
                        
                        <p style="margin-top: 20px; font-size: 0.85rem; color: #888;">
                            <i class="fa-solid fa-triangle-exclamation"></i> <strong>Atención:</strong> Esta pasarela de pago es un simulador web programado por Marc y Jose para su proyecto académico. No recoge datos reales ni efectúa cobros.
                        </p>
                    </form>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <div class="container" style="padding-bottom: 0; padding-top: 0;">
            <h3>Colegio Santa María Marianistas de Alboraya</h3>
            <p style="font-size: 1.1rem; margin-top: 10px;">Proyecto de Biología 2026</p>
            <p><strong>Autores:</strong> Marc Alemany García & Jose Muñoz Perez</p>
            <p style="font-size: 0.8rem; margin-top: 30px; color: #a0aec0; border-top: 1px solid rgba(255,255,255,0.2); padding-top: 20px;">
                © 2026. Proyecto escolar. Fines exclusivamente académicos y de calificación. Los datos bancarios del simulador no son procesados.
            </p>
        </div>
    </footer>

    <script>
        // Simulador de barra de donaciones
        let currentAmount = 82500; // He subido el dinero inicial para que se vea más cerca del objetivo
        const goal = 100000;

        const formatCurrency = (num) => {
            return num.toLocaleString('es-ES');
        };

        window.onload = () => {
            updateProgressUI();
            setTimeout(() => {
                document.getElementById('progress-bar').style.width = '82.5%';
            }, 500);
        };

        function showSection(sectionId, element) {
            document.querySelectorAll('nav ul li a').forEach(a => a.classList.remove('active-link'));
            element.classList.add('active-link');

            const sections = document.querySelectorAll('.section');
            sections.forEach(sec => sec.classList.remove('active'));
            
            const targetSection = document.getElementById(sectionId);
            targetSection.classList.add('active');
            window.scrollTo({ top: 0, behavior: 'smooth' });

            if(sectionId === 'donar') {
                document.getElementById('progress-bar').style.width = '0%';
                setTimeout(() => updateProgressUI(), 100);
            }
        }

        function setAmount(amount) {
            document.getElementById('donation-amount').value = amount;
            const btns = document.querySelectorAll('.preset-btn');
            btns.forEach(btn => btn.classList.remove('selected'));
            event.target.classList.add('selected');
        }

        function updateProgressUI() {
            let percentage = (currentAmount / goal) * 100;
            if(percentage > 100) percentage = 100;
            
            const progressBar = document.getElementById('progress-bar');
            progressBar.style.width = percentage + '%';
            progressBar.innerText = Math.round(percentage) + '%';
            
            document.getElementById('current-amount').innerText = formatCurrency(currentAmount);
        }

        function processDonation(event) {
            event.preventDefault(); 
            
            const donationValue = parseFloat(document.getElementById('donation-amount').value);

            if (donationValue > 0) {
                currentAmount += donationValue;
                updateProgressUI();
                
                alert(`¡ÉXITO EN LA SIMULACIÓN!\n\nSe han añadido ${formatCurrency(donationValue)}€ teóricos a nuestro proyecto de Biología.\n\nProfesor, si estás leyendo esto, ¡esperamos nuestro sobresaliente! ;)`);
                
                document.getElementById('donation-form').reset();
                document.getElementById('donation-amount').value = "150";
            }
        }
    </script>
</body>
</html>
