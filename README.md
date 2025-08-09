# Proyecto para detectar Spam

Este proyecto implementa una aplicación web desarrollada con Flask que permite detectar si un mensaje es "spam" o "no spam" utilizando un csv con datos de mensajes para entrenar la detección.  
Los resultados se almacenan en Firebase para su consulta.

---
## Tecnologías utilizadas

- **Python 3.x**
- **Flask** – Framework web
- **Pandas** – Manejo de datos
- **Scikit-learn** – Entrenamiento y uso del modelo Naive Bayes
- **Firebase Admin SDK** – Conexión y almacenamiento en Firebase
- **HTML / CSS** – Interfaz de usuario

---

#Estructura del proyecto

proyecto_spam/
│
├── app.py
├── model_spam.py
├── firebase_key.json
├── templates/
│ └── index.html 
├── requirements.txt
└── README.md


---

#Instalación y ejecución

1. Clonar el repositorio

git clone https://github.com/utm23090778/proyecto_spam.git
cd proyecto_spam 

2. Abrir en el entorno de su preferencia
3. instalar dependencias: pip install -r requirements.txt
4. agregar el archivo privado firebase_key.json
5. Ejecutar con: python app.py
6. Abrir el navegador de su preferencia y buscar: http://localhost:5000
