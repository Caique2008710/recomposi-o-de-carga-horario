# 🏫 Projeto EEPD-BH – Sistema Escolar em PHP Puro

Este projeto foi desenvolvido como parte do trabalho de **Recomposição de Dias Letivos** do curso **3º Desenvolvimento de Sistemas**.  
O objetivo é criar um site completo da **Escola Estadual Presidente Dutra – BH**, utilizando **PHP puro**, **Bootstrap**, **MySQL**, **HTML5** e boas práticas de organização.

---

## 📌 Funcionalidades do Projeto

### ✔️ Página Inicial (index.php)
- História da escola  
- Carrossel com **8 imagens randômicas**
- Seção de cursos oferecidos  
- Footer completo da escola  

### ✔️ Páginas internas
- **Cursos**
- **Blog**
- **Contato**
- **Login**
- **Cadastro de alunos e professores**

### ✔️ Sistema de Login
- Autenticação via MySQL  
- Cadastro de usuários  
- Sessões em PHP  

### ✔️ Painel de Administração (Opcional)
- Gerenciamento de alunos  
- Gerenciamento de professores  

---

## 🖼️ Estrutura de Pastas
/projeto/
│
├── index.php
├── conexao.php
├── login.php
├── cadastrar.php
├── cursos.php
├── blog.php
├── contato.php
│
├── /assets/
│ ├── /css/
│ │ estilo.css
│ ├── /js/
│ │ script.js
│ └── /img/
│ └── /carrossel/
│ img1.jpg
│ img2.jpg
│ img3.jpg
│ img4.jpg
│ img5.jpg
│ img6.jpg
│ img7.jpg
│ img8.jpg
│
└── README.md
## 🛠️ Tecnologias Utilizadas

- ✔️ **HTML5**
- ✔️ **CSS3**
- ✔️ **Bootstrap 5**
- ✔️ **PHP 7+ (puro)**
- ✔️ **MySQL**
- ✔️ **XAMPP / Apache**
- ✔️ **Visual Studio Code**
- ✔️ **Git**
- ✔️ **GitHub**

### Tecnologias extras (não utilizadas diretamente no projeto, mas mencionadas)
- React.js  
- Vue.js  
- Spring Boot  

---

## ⚙️ Como rodar o projeto

### **1. Instale o XAMPP**
Baixe em: https://www.apachefriends.org/

### **2. Coloque o projeto na pasta:**
C:/xampp/htdocs/eepd-bh/
### **3. Inicie Apache + MySQL no XAMPP**

### **4. Crie o banco no phpMyAdmin**
Acesse:http://localhost/phpmyadmin
Crie um banco chamado: eepdbh
### **5. Importe o arquivo SQL (caso exista)**  
Ou crie as tabelas manualmente.

### **6. Acesse o sistema no navegador:**
http://localhost/eepd-bh
## 📸 Carrossel Randômico

O projeto utiliza PHP para embaralhar as imagens:

```php
shuffle($imagens);
As imagens devem ficar em:/assets/img/carrossel/
E devem usar os nomes:
img1.jpg a img8.jpg
Contatos da Escola (footer)
ESCOLA PRESIDENTE DUTRA - BH
CNPJ: 000.000/0001-0c
SRE-METROPOLITANA-A
CEP: 00000-000
Endereço: Rua: xxx Nº: xxxx
Belo Horizonte - Minas Gerais - Brasil
Desenvolvido pelo Desenvolvimento de Sistemas © EEPD
Links adicionais:

appdutra-bh.pro.br – Aplicativos
eepd-bh.com.br –
jesusgermanodasilvajunior.edu.br – 
info-bh.com.br – Pode ser utilizado
desenvolvimento-bh.pro.br – Uso exclusivo

👨‍💻 Desenvolvido por:

Turma de Desenvolvimento de Sistemas – EEPD BH
Todos os direitos reservados.


---

# ✔️ Pronto para usar!