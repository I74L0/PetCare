# PetCare+ 🐾

PetCare+ é um aplicativo mobile desenvolvido em [Flutter](https://flutter.dev/) focado no cuidado de animais de estimação. Ele oferece uma plataforma robusta que utiliza o Firebase como backend para autenticação e gerenciamento de dados.

## 🚀 Recursos Principais

- **Autenticação:** Login seguro de usuários (incluindo autenticação com Google) utilizando `firebase_auth` e `google_sign_in`.
- **Banco de Dados:** Armazenamento e gerenciamento de dados na nuvem com `cloud_firestore`.
- **Geração de Relatórios/Documentos:** Capacidade de gerar e imprimir documentos PDF utilizando os pacotes `pdf` e `printing`.
- **Design Moderno:** Interface de usuário construída com as diretrizes do Material Design, utilizando SVGs (`flutter_svg`) e tipografia personalizada (fonte Quicksand).

## 🛠️ Tecnologias Utilizadas

- **Frontend:** Flutter & Dart
- **Backend/BaaS:** Firebase (Auth, Firestore)
- **Pacotes Principais:**
  - `firebase_core`, `firebase_auth`, `cloud_firestore`
  - `google_sign_in`
  - `flutter_svg`
  - `pdf`, `printing`

## ⚙️ Pré-requisitos

Antes de começar, certifique-se de ter o seguinte instalado em sua máquina:
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (versão ^3.11.5 ou superior)
- [Dart SDK](https://dart.dev/get-dart)
- IDE de sua preferência (VS Code, Android Studio, etc.) com os plugins do Flutter e Dart instalados.
- Um emulador configurado (Android/iOS) ou um dispositivo físico conectado.

## 🏃 Como rodar o projeto localmente

1. **Clone o repositório** (se aplicável)
   ```bash
   git clone <URL_DO_SEU_REPOSITORIO>
   cd PetCare+
   ```

2. **Instale as dependências**
   Na raiz do projeto, execute:
   ```bash
   flutter pub get
   ```

3. **Configuração do Firebase**
   O projeto utiliza o Firebase. Certifique-se de que os arquivos de configuração (como `google-services.json` para Android e `GoogleService-Info.plist` para iOS) estejam presentes nos diretórios correspondentes. Caso precise reconfigurar, utilize o [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/).

4. **Execute o aplicativo**
   ```bash
   flutter run
   ```

## 🎨 Tipografia e Assets
O projeto utiliza a família de fontes **Quicksand** e gerencia suas imagens e ícones através da pasta `assets/`.

---
Desenvolvido com 💙 usando Flutter.
