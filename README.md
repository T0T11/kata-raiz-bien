# 📐 KATA RAIZ BIEN

Este proyecto implementa una solución para calcular las raíces de ecuaciones de segundo grado, considerando distintos casos especiales como coeficientes nulos, división por cero y raíces imaginarias. Está diseñado con una arquitectura modular y pruebas unitarias para garantizar la robustez del código.

## 📁 Estructura del Proyecto

KATA_RAIZ_BIEN/ 
├── src/ 
│ ├── init.py 
│ └── raiz_ecuacion_segundo_grado.py
 ├── tst/
│ ├── init.py
│ ├── test_b_c_nulo.py
│ ├── test_b_nulo.py
│ ├── test_c_nulo.py
│ ├── test_division_cero.py
│ ├── test_raiz_imaginaria.py
│ └── test_square_root.py
├── .gitignore
├── pytest.ini
├── README.md 
└── requirement.txt

## ⚙️ Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/T0T11/KATA_RAIZ_BIEN.git
   cd KATA_RAIZ_BIEN
2. Crea y activa un entorno virtual (opcional pero recomendado)
 python -m venv venv
source venv/bin/activate  # En Linux/macOS
venv\Scripts\activate     # En Windows

3. Instala las dependencias:
pip install -r requirement.txt

🧪 Ejecución de Pruebas

Este proyecto utiliza pytest para ejecutar pruebas unitarias. Para correr todas las pruebas:

También puedes ejecutar pruebas específicas:

pytest tst/test_b_nulo.py

📦 Requerimientos

El archivo requirement.txt debe incluir las siguientes dependencias mínimas:
pytest>=7.0.0

Si usas funciones matemáticas avanzadas o manejo de excepciones específicas, podrías necesitar:
numpy

🧠 Casos contemplados en las pruebas

    b y c nulos

    b nulo

    c nulo

    división por cero

    raíces imaginarias

    raíz cuadrada válida
