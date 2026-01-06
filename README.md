# APS6S - Sistema de Autenticação Biométrica e Controlo Ambiental

Este projeto é uma aplicação Desktop desenvolvida em Java que implementa um sistema de autenticação biométrica (facial e digital) para controlar o acesso a dados sensíveis sobre propriedades rurais e o uso de agrotóxicos.

O sistema utiliza algoritmos de Visão Computacional para verificar a identidade dos utilizadores e conceder permissões de visualização baseadas em níveis hierárquicos (Público, Diretores e Ministros).

## 📋 Funcionalidades

* **Autenticação Biométrica:**
    * **Reconhecimento Facial:** Utiliza a webcam para capturar e identificar rostos em tempo real utilizando *Haar Cascades* para deteção e algoritmo *ORB* para extração de características.
    * **Leitura de Impressão Digital:** Comparação de imagens de impressões digitais utilizando descritores ORB e correspondência via *BFMatcher*.
* **Gestão de Utilizadores:**
    * Registo de novos utilizadores com recolha de dados biométricos.
    * Atribuição de níveis de acesso (1 a 3).
* **Controlo de Acesso a Dados (RBAC):**
    * O sistema exibe informações sobre propriedades rurais e impacto ambiental de acordo com a credencial do utilizador:
        * **Nível 1 (Público):** Acesso a propriedades com impacto ambiental baixo ou monitorizado.
        * **Nível 2 (Restrito - Diretores):** Acesso a dados de médio/alto risco (ex: contaminação de lençóis freáticos).
        * **Nível 3 (Secreto - Ministros):** Acesso a dados críticos e substâncias proibidas (ex: Endossulfan, Carbofurano).
* **Base de Dados:** Armazenamento local persistente utilizando SQLite.

## 🛠 Tecnologias Utilizadas

O projeto foi construído utilizando as seguintes tecnologias e bibliotecas, conforme definido no `pom.xml`:

* **Linguagem:** Java (Versão 25)
* **Interface Gráfica:** JavaFX (Versão 21 - módulos `controls` e `fxml`)
* **Visão Computacional:** JavaCV (Versão 1.5.10 - Wrapper para OpenCV)
* **Base de Dados:** SQLite (Driver JDBC 3.43.0.0)
* **Gestor de Dependências:** Maven

## ⚙️ Pré-requisitos

Para executar este projeto, necessita de ter instalado:

1.  **JDK 25** (Java Development Kit).
2.  **Maven** (para gestão de dependências e *build*).
3.  **Webcam** funcional (obrigatório para o reconhecimento facial).

## 🚀 Como Executar

1.  **Clonar o repositório:**
    ```bash
    git clone [https://github.com/o-teu-utilizador/APS6SEM.git](https://github.com/o-teu-utilizador/APS6SEM.git)
    cd APS6SEM
    ```

2.  **Instalar as dependências:**
    Na raiz do projeto, execute:
    ```bash
    mvn clean install
    ```

3.  **Executar a aplicação:**
    Utilize o Maven para iniciar a aplicação JavaFX:
    ```bash
    mvn javafx:run
    ```

## 📂 Estrutura do Projeto

A estrutura segue o padrão MVC (Model-View-Controller) com DAO:

* `src/main/java/org/example/`
    * `controller/`: Controladores das vistas JavaFX.
    * `dao/`: Camada de acesso a dados. O `DatabaseService.java` cria e popula as tabelas `usuarios` e `propriedades_rurais`.
    * `model/`: Classes de domínio (`Propriedade`, `UsuarioBiometria`).
    * `service/`: Lógica de negócio, destacando-se o `BiometriaService.java`.
    * `Main.java`: Classe principal que inicializa o JavaFX.
* `src/main/resources/`
    * `classifiers/`: Contém o modelo `haarcascade_frontalface_alt.xml`.
    * `view/`: Ficheiros `.fxml` da interface.

## 🧠 Detalhes da Implementação Biométrica

A classe `BiometriaService` implementa a lógica:

* **Algoritmo:** ORB (Oriented FAST and Rotated BRIEF) para extração de pontos-chave.
* **Deteção Facial:** `CascadeClassifier` com Haarcascade.
* **Matching:** `BFMatcher` (Brute Force) com norma de Hamming.
* **Validação:** A autenticação requer um mínimo de 15 pontos de correlação (`LIMIAR_MINIMO_PONTOS`) para ser considerada válida.

## 🔒 Exemplos de Dados (População Inicial)

O sistema inicia com dados pré-carregados para demonstração dos níveis de segurança:

| Nível | Exemplo de Propriedade | Agrotóxico | Impacto Ambiental |
| :--- | :--- | :--- | :--- |
| **1 (Público)** | Sítio das Flores | Óleo de Neem | Nenhum |
| **2 (Restrito)** | Fazenda Rio Turvo | Atrazina | Alto Risco - Lençóis Freáticos |
| **3 (Secreto)** | Grupo Terra Forte | Paraquate (Proibido) | Dano Crítico - Intoxicação |

---
*Este projeto foi desenvolvido como parte de uma Atividade Prática Supervisionada (APS).*
