<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:0b3a4a&height=140&section=header&text=Robot%20Framework%20Mobile&fontSize=42&fontColor=e6edf3&fontAlignY=45&desc=Automa%C3%A7%C3%A3o%20mobile%20do%20app%20TED%20com%20Robot%20Framework%20%2B%20Appium&descSize=16&descAlignY=72&descColor=4fd1c5" alt="Robot Framework Mobile" />

<br/>

<img src="https://img.shields.io/badge/Robot_Framework-7.3-0b2a3a?style=for-the-badge&logo=robotframework&logoColor=white" />
<img src="https://img.shields.io/badge/Appium-0b2a3a?style=for-the-badge&logo=appium&logoColor=EE376D" />
<img src="https://img.shields.io/badge/Python-3.13+-0b2a3a?style=for-the-badge&logo=python&logoColor=3776AB" />
<img src="https://img.shields.io/badge/Android-0b2a3a?style=for-the-badge&logo=android&logoColor=3DDC84" />
<img src="https://img.shields.io/badge/☁️_BrowserStack-0b2a3a?style=for-the-badge" />
<img src="https://img.shields.io/badge/GitHub_Actions-0b2a3a?style=for-the-badge&logo=githubactions&logoColor=2088FF" />

</div>

---

## 📖 Sobre

Projeto base de **automação de testes mobile** para o aplicativo **TED**, escrito com **Robot Framework** e **AppiumLibrary**.

Os testes rodam de duas formas: num **emulador ou celular local** ou na nuvem, em dispositivos reais da **BrowserStack**. A execução na nuvem também roda automaticamente pelo **GitHub Actions**.

### ✨ Destaques

- 🧩 **Page Objects**: cada tela do app tem seu próprio `.resource`
- 📄 **Locators em YAML**: separados por tela e por plataforma (`android` / `ios`)
- 🔁 **Keywords customizadas** e reutilizáveis
- ☁️ **Upload automático do APK** para a BrowserStack antes da suíte
- 🔄 **Reexecução de testes instáveis** e relatório no commit via CI

---

## 🧪 Cenários

| Suíte | Cenário | Tag | Status |
|---|---|:-:|:-:|
| `acessar-app.robot` | Acessar o aplicativo sem login | `acessar-1` | ✅ Ativo |
| `acessar-surpreenda-me.robot` | Acessar o "Surprise me!" | `surpreenda-1` | ⏸️ Desativado |
| `acessar-surpreenda-me.robot` | Surprise me, voltar à Home e abrir o perfil | `surpreenda-2` | ⏸️ Desativado |
| `pesquisar-video.robot` | Pesquisar um vídeo | `search-1` | ⏸️ Desativado |
| `pesquisar-video.robot` | Swipe da direita para a esquerda | `search-2` | ⏸️ Desativado |
| `pesquisar-video.robot` | Swipe da esquerda para a direita | `search-3` | ⏸️ Desativado |

> [!NOTE]
> As suítes desativadas usam a tag `robot:exclude`. Para rodá-las, remova `Test Tags    robot:exclude` do arquivo.

---

## 📁 Estrutura

```
robot-framework-mobile/
├── .github/workflows/
│   └── browserstack_test.yml   # pipeline de testes na BrowserStack
├── resource/
│   ├── app/                    # APK do TED
│   ├── lib/                    # DotEnv.py (carrega o .env)
│   ├── locators/               # locators em YAML, por tela
│   ├── pages/                  # page objects (.resource)
│   └── utils/                  # abertura do app e keywords customizadas
├── test/
│   ├── __init__.robot          # setup e teardown da suíte
│   ├── acessar-app.robot
│   ├── acessar-surpreenda-me.robot
│   └── pesquisar-video.robot
├── base.resource               # bibliotecas, locators, pages e variáveis
├── .env.example
└── pyproject.toml
```

---

## ✅ Pré-requisitos

| Para rodar… | Você precisa de |
|---|---|
| **Em qualquer ambiente** | [Python 3.13+](https://www.python.org/downloads/) e [Poetry](https://python-poetry.org/docs/#installation) |
| **Localmente** | [Node.js](https://nodejs.org/), [JDK](https://www.oracle.com/java/technologies/downloads/), Android SDK com ADB (via Android Studio) e [Appium](https://appium.io/) com o driver UiAutomator2 |
| **Na BrowserStack** | Uma conta na [BrowserStack](https://www.browserstack.com/) (usuário e access key) |

---

## ⚙️ Configuração

```bash
# 1. Clone o repositório
git clone https://github.com/lichyot/robot-framework-mobile.git
cd robot-framework-mobile

# 2. Instale as dependências
poetry install

# 3. Crie o .env a partir do exemplo e preencha suas credenciais
cp .env.example .env
```

```dotenv
BS_USERNAME=seu-usuario-browserstack
BS_ACCESS_KEY=sua-access-key-browserstack
```

<details>
<summary><b>📱 Preparando o ambiente local (Appium)</b></summary>

<br/>

```bash
# Instale o Appium e o driver Android
npm install -g appium
appium driver install uiautomator2

# (Opcional) confira se o ambiente está correto
npm install -g appium-doctor
appium-doctor --android

# Suba o servidor no caminho que o projeto espera
appium --base-path /wd/hub

# Em outro terminal, confirme o emulador ou o celular conectado
adb devices
```

</details>

---

## 🚀 Como executar

O ambiente padrão é a **BrowserStack** (`EMULATOR=browserstack`), num **Google Pixel 7 com Android 13**.

```bash
# ☁️ Todos os testes na BrowserStack
poetry run robot -d results test/

# 📱 Todos os testes no emulador ou celular local
poetry run robot -d results -v EMULATOR:local test/

# 🔖 Apenas um cenário, pela tag
poetry run robot -d results -v EMULATOR:local -i acessar-1 test/
```

Variáveis que podem ser trocadas com `-v`:

| Variável | Padrão | Descrição |
|---|---|---|
| `EMULATOR` | `browserstack` | `browserstack` ou `local` |
| `PLATFORM_NAME` | `android` | Plataforma dos locators |
| `DEVICE_NAME` | `Google Pixel 7` | Dispositivo na BrowserStack |
| `OS_VERSION` | `13.0` | Versão do sistema |

---

## 🔄 Integração contínua

O workflow **`BS APP TED`** roda a cada `push` ou `pull request` na `main`, e também manualmente:

1. Executa os testes na BrowserStack.
2. Se algo falhar, **reexecuta só os testes que falharam** e junta os relatórios.
3. Publica os relatórios como artefato e **comenta o resultado no commit ou no PR**.

Configure os *secrets* `BS_USERNAME` e `BS_ACCESS_KEY` em **Settings → Secrets and variables → Actions**.

---

## 📊 Relatórios

Depois de cada execução, a pasta `results/` traz:

| Arquivo | Conteúdo |
|---|---|
| `report.html` | Resumo geral dos testes |
| `log.html` | Detalhamento passo a passo |
| `output.xml` | Resultado bruto (usado pelo `rebot`) |

---

## 🤝 Contribuição

Contribuições são bem-vindas! Abra uma *issue* com sugestões, ou faça um *fork*, crie uma *branch* e envie um *pull request* seguindo o padrão do projeto.

---

<div align="center">

Feito por **[Douglas](https://github.com/lichyot)** 🤖📱

<a href="https://www.linkedin.com/in/douglas-ferreira-ti/"><img src="https://img.shields.io/badge/LinkedIn-0b2a3a?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzdhYTJmNyIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOTQgMS42MzctMi4xMTUgMy4zNjgtMi4xMTUgMy42MDIgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" /></a>
<a href="https://github.com/lichyot"><img src="https://img.shields.io/badge/GitHub-0b2a3a?style=flat-square&logo=github&logoColor=white" /></a>

</div>
