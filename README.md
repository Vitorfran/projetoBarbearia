# 💈 CORTAÌ Barbershop Project

This is a web system developed for a fictional barbershop called **CORTAÌ**, designed to make it easier to book haircuts, beard trims, and related services. The project was developed during class as a practical assignment.

## 👨‍💻 Developers

- **Rômulo Matheus**
- **Vitor Francisco**
- **José Victor**
- **Jamilly Rejane**
- **Giovanna Lopes**

---

## 🛠️ Technologies Used

- **HTML5** + **CSS3** – Front-end structure and styling
- **JavaScript** – Interactive features
- **PHP** – Backend for application logic and database connection
- **MySQL** – Relational database
- Figma prototype link created by the group members:https://www.figma.com/design/O4ZEcYHiuy7w7fj7j4PNHQ/barbearia--Community-?node-id=0-1&p=f&t=OiaZZtVdLieETfIf-0

---

## 📁 Project Structure

```
/assets
  └── css/
       └── home/
       └── styleHeader.css
       └── meusagendamentos.css
  └── js/
  └── imgs/
  └── vids/

/config
  └── database.php

/pages
  └── home.php
  └── login.php
  └── agendamento.php
  └── meus_agendamentos.php

[projetoBarbearia.sql](./projetobarbearia.sql) (database creation file)
```

---

## 🧪 How to Test the Project

### 1. Requirements

- A local server such as **XAMPP** or **WAMP**
- **PHP** and **MySQL** installed

### 2. Setup

1. Clone this repository or download the ZIP and extract it into the `htdocs` folder (if you are using XAMPP).
2. Start Apache and MySQL from the XAMPP control panel.
3. Open `phpMyAdmin` and **create the database** with the name:

```
projetobarbearia
```

4. Import the `projetobarbearia.sql` file, located in the project root. This file will create the tables and insert some initial data:

- Tables: `usuarios`, `servicos`, `planos`, `agendamentos`, `indisponibilidades`, `horarios_trabalho`, `profissionais_servicos`
- Initial inserts for services: Barba, Sobrancelha, Cortes Modernos

5. In the browser, go to:

```
http://localhost/nome-do-projeto/pages/home.php
```

---

## 🧾 Important Notes

- Login is split between **clients** and **professionals**.
- The system is designed to handle **appointments**, **schedule viewing**, **service registration**, and **plans**.
- The visual style is based on modern colors and aesthetics, aiming to appeal to a younger audience.

---


## 📌 License

Non-profit academic project.
