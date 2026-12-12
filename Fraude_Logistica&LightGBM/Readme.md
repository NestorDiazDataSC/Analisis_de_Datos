## Regresión Logistica como Benchmark y prueba de LightGBM

El objetivo es construir un modelo que detecte transacciones fraudulentas, priorizando capturar la mayor cantidad posible (Recall) aunque eso signifique tener algunas falsas alarmas.

Flujo de tu trabajo:

Limpieza: Datos con valores nulos e incorrectos (edades con errores, textos).

EDA: De variables más importantes.

Ingeniería: Creación de nuevas variables como Saldo.Utilizado y Riesgo.Total para mejorar la información.

Modelado: Dos enfoques. Un modelo lineal (Regresión Logística) usado en principio como benchmark o modelo a superar y uno de boosting (LightGBM).

EDA
<img width="1268" height="592" alt="image" src="https://github.com/user-attachments/assets/c987e131-496b-4ec6-831d-6ca55a016556" />

<img width="1240" height="530" alt="image" src="https://github.com/user-attachments/assets/b96eed68-3bfe-45ba-ba2f-9eb73cb9282f" />

<img width="1301" height="406" alt="image" src="https://github.com/user-attachments/assets/c83c07fc-4db0-4d85-8416-b87ad22fd90a" />

<img width="1305" height="445" alt="image" src="https://github.com/user-attachments/assets/59eefb99-843e-4477-a14e-7942f9aa16a4" />

Concluciones sobre los modelos evaluados.
<img width="1305" height="646" alt="image" src="https://github.com/user-attachments/assets/4275e594-24a5-402d-9428-f8e8331eba71" />

Importancia de las variables (SHAP)  
<img width="685" height="626" alt="image" src="https://github.com/user-attachments/assets/b1ae020f-37bb-453c-a466-a088433f7ea0" />


## Créditos y autor
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nestor_Diaz-0077B5?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=101010)](https://www.linkedin.com/in/contadornestordiaz/)
