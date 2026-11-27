# Gestor de Tasques — AEA03 (Interfícies Declaratives)

Projecte desenvolupat per a l'assignatura **MP0488 — Desenvolupament d'Interfícies** (Institut de l'Ebre, curs 2026–2027). Consisteix en l'adaptació del gestor de tasques a una interfície pensada per a pantalles estretes (disseny de referència de 390 unitats a Figma), implementant les vistes de **Llista** i **Formulari** amb dades en memòria i comparant les aproximacions declaratives amb **FXML (JavaFX)**, **HTML/CSS/JS** i **XAML (.NET MAUI)**.

## Autoria

- **Saül, Cinta i Guillem**

## Tecnologia i entorn

- **Via principal implementada:** FXML amb JavaFX (Java JDK 21 i CSS)
- **Tecnologies complementàries / comparatives incloses:** HTML5 + CSS3 + JavaScript i XAML (.NET MAUI)
- **Gestió de projecte i dependències (JavaFX):** Apache Maven (`pom.xml`)
- **IDE utilitzat:** IntelliJ IDEA / Visual Studio Code

## Punt d'entrada i càrrega de les vistes

- **Aplicació JavaFX (`gestor-tasques`):**
  - **Punt d'entrada:** `cat.iesebre.gestor.Launcher` (arrenca `cat.iesebre.gestor.App`).
  - **Càrrega de vistes:** Mitjançant `FXMLLoader` sobre `llista.fxml` (`ListController`) i `formulari.fxml` (`FormController`), amb els estils definits a `base.css`.
- **Prototip / Implementació Web (HTML):**
  - **Punt d'entrada:** `Gestor_tasques_Interficies.html` (o `index.html` juntament amb `gestor.css` i `gestor.js`), executable directament en qualsevol navegador web modern amb vista adaptable mòbil.
- **Implementació XAML (.NET MAUI):**
  - **Punt d'entrada i vistes:** `App.xaml` (recursos i estils globals) i `FormulariPage.xaml` amb el seu code-behind `FormulariPage.xaml.cs`.

## Dependències necessàries

Per al projecte JavaFX, les dependències es gestionen automàticament amb Maven (`pom.xml`):

- **JDK 21** (o versió compatible configurada a l'entorn)
- **Apache Maven** (o integració de Maven dins d'IntelliJ IDEA)
- **Navegador web** (per obrir la versió HTML/CSS/JS)
- **.NET SDK amb càrrega de treball MAUI** (en cas de compilar els fitxers XAML)

## Instruccions d'execució

### 1. Projecte JavaFX (Maven)
1. Obre la carpeta `gestor-tasques` a **IntelliJ IDEA** (o situa't dins del directori des de la terminal).
2. Executa les proves unitàries per validar el magatzem de dades:
   ```bash
   mvn clean test
