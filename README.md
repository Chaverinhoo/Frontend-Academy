# Frontend-Academy
Projeto
# Frontend Academy — Portfólio Full Stack (Mobile + Web)

Este projeto é uma **plataforma educacional bilíngue (PT/EN)** focada em Front-end, com:

* Login de usuário
* Progresso salvo no Firebase
* Certificado em PDF
* Modo offline
* Painel Admin Web

Ideal como **projeto pessoal de portfólio profissional** para vagas Júnior/Pleno.

---

## 🎯 Visão Geral da Arquitetura

### Stack

**Mobile:**

* React Native (Expo)
* Firebase Auth
* Firestore
* AsyncStorage
* Expo Print / Sharing

**Web Admin:**

* React.js (Vite ou Next.js)
* Firebase Auth
* Firestore

**Backend:**

* Firebase (BaaS)

---

## 📐 Diagrama Lógico

Usuário → App Mobile → Firebase Auth → Firestore
Admin → Painel Web → Firebase Auth → Firestore

Ambos compartilham a mesma base de dados.

---

## 📁 Estrutura de Pastas (Mobile)

```bash
src/
 ├── assets/
 ├── components/
 │   ├── Header.js
 │   ├── LessonCard.js
 │   ├── ProgressBar.js
 │   └── LanguageToggle.js
 ├── context/
 │   ├── AuthContext.js
 │   └── LanguageContext.js
 ├── data/
 │   ├── modules.js
 │   ├── lessons.js
 │   └── projects.js
 ├── firebase/
 │   └── config.js
 ├── screens/
 │   ├── LoginScreen.js
 │   ├── RegisterScreen.js
 │   ├── HomeScreen.js
 │   ├── ModuleScreen.js
 │   ├── LessonScreen.js
 │   ├── InterviewScreen.js
 │   ├── ProjectsScreen.js
 │   └── CertificateScreen.js
 ├── services/
 │   ├── progressService.js
 │   └── offlineService.js
 ├── navigation/
 │   └── AppNavigator.js
 └── styles/
     └── theme.js
```

---

## 🔐 Firebase Setup

### Instalar dependências

```bash
npm install firebase
npm install @react-native-async-storage/async-storage
npx expo install expo-print expo-sharing
```

### Firebase Config

**src/firebase/config.js**

```javascript
import { initializeApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";

const firebaseConfig = {
  apiKey: "SUA_API_KEY",
  authDomain: "SEU_DOMINIO",
  projectId: "SEU_PROJECT_ID",
  storageBucket: "SEU_BUCKET",
  messagingSenderId: "SEU_ID",
  appId: "SEU_APP_ID"
};

const app = initializeApp(firebaseConfig);

export const auth = getAuth(app);
export const db = getFirestore(app);
```

---

## 👤 Sistema de Login

### AuthContext

```javascript
import { createContext, useContext, useEffect, useState } from "react";
import { auth } from "../firebase/config";
import {
  onAuthStateChanged,
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword,
  signOut
} from "firebase/auth";

const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const unsub = onAuthStateChanged(auth, setUser);
    return unsub;
  }, []);

  return (
    <AuthContext.Provider
      value={{
        user,
        signIn: signInWithEmailAndPassword,
        signUp: createUserWithEmailAndPassword,
        logout: () => signOut(auth)
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```

---

## 📊 Progresso do Aluno

### Firestore Estrutura

```json
users/{userId} {
  name: "João",
  email: "joao@email.com",
  progress: {
    module1: true,
    module2: false,
    module3: false
  },
  lastAccess: "2026-01-20"
}
```

### Serviço de Progresso

```javascript
import { doc, setDoc, getDoc } from "firebase/firestore";
import { db } from "../firebase/config";

export async function saveProgress(userId, progress) {
  await setDoc(doc(db, "users", userId), { progress }, { merge: true });
}

export async function loadProgress(userId) {
  const snap = await getDoc(doc(db, "users", userId));
  return snap.exists() ? snap.data().progress : {};
}
```

---

## 📴 Modo Offline

### Cache Local

```javascript
import AsyncStorage from "@react-native-async-storage/async-storage";

export async function saveOfflineData(key, data) {
  await AsyncStorage.setItem(key, JSON.stringify(data));
}

export async function loadOfflineData(key) {
  const data = await AsyncStorage.getItem(key);
  return data ? JSON.parse(data) : null;
}
```

O app:

* Baixa aulas quando online
* Salva progresso localmente
* Sincroniza com Firebase quando reconectar

---

## 📄 Certificado em PDF

### Gerar Certificado

```javascript
import * as Print from "expo-print";
import * as Sharing from "expo-sharing";

export async function generateCertificate(name) {
  const html = `
    <h1>Certificate of Completion</h1>
    <p>This certifies that</p>
    <h2>${name}</h2>
    <p>has successfully completed the Frontend Academy Program</p>
    <p>Date: ${new Date().toLocaleDateString()}</p>
  `;

  const file = await Print.printToFileAsync({ html });
  await Sharing.shareAsync(file.uri);
}
```

---

## 🌍 Sistema Bilíngue

Idiomas controlados por **LanguageContext**:

* Português
* Inglês

Todas aulas, módulos e botões usam `t.key` para tradução.

---

## 🧑‍💻 Painel Admin Web

### Funcionalidades

* Login Admin
* Criar módulos
* Criar aulas
* Editar conteúdo
* Ver usuários
* Ver progresso dos alunos
* Exportar relatórios (CSV)

---

## 🌐 Estrutura Web Admin

```bash
web-admin/
 ├── src/
 │   ├── pages/
 │   │   ├── Login.jsx
 │   │   ├── Dashboard.jsx
 │   │   ├── Modules.jsx
 │   │   └── Users.jsx
 │   ├── components/
 │   │   ├── Sidebar.jsx
 │   │   └── StatsCard.jsx
 │   ├── firebase.js
 │   └── App.jsx
```

### Firebase Web Config

```javascript
import { initializeApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";

const firebaseConfig = { /* mesma config do mobile */ };

const app = initializeApp(firebaseConfig);

export const auth = getAuth(app);
export const db = getFirestore(app);
```

---

## 📌 Repositório GitHub Modelo

### Estrutura do Repositório

```bash
frontend-academy/
 ├── mobile/
 │   └── (App React Native + Expo)
 ├── web-admin/
 │   └── (Painel React)
 ├── docs/
 │   ├── architecture.md
 │   └── api.md
 ├── README.md
 └── .gitignore
```

### README (Modelo)

```md
# Frontend Academy — Full Stack Education Platform

Mobile and Web platform to teach Front-end development with bilingual support, offline-first architecture, cloud progress tracking and admin dashboard.

## Features
- React Native Mobile App
- Firebase Authentication
- Cloud Progress Sync
- Offline Mode
- PDF Certificate Generator
- Admin Dashboard (React Web)

## Tech Stack
- React Native (Expo)
- React.js
- Firebase (Auth + Firestore)

## How to Run

### Mobile
cd mobile
npm install
npx expo start

### Web Admin
cd web-admin
npm install
npm run dev
```

### Commits Profissionais

Sugestão de padrão:

* `feat: add firebase authentication`
* `feat: implement offline progress sync`
* `ui: improve lesson screen layout`
* `docs: update architecture diagram`

---

## 🎨 Layout UI — Figma (Guia de Design)

### Paleta de Cores

* Azul Principal: `#2563EB`
* Verde Sucesso: `#16A34A`
* Cinza Fundo: `#F1F5F9`
* Texto: `#0F172A`

### Tipografia

* Títulos: Inter Bold
* Texto: Inter Regular

### Telas para Criar no Figma

#### Mobile

1. Login
2. Cadastro
3. Home Dashboard
4. Lista de Módulos
5. Tela de Aula
6. Progresso do Aluno
7. Certificado

#### Web Admin

1. Login
2. Dashboard
3. Gerenciar Módulos
4. Gerenciar Usuários

### Componentes Reutilizáveis

* Card de Aula
* Barra de Progresso
* Botão Primário
* Menu Lateral

### Grid

* Mobile: 8pt Grid
* Web: 12 Column Grid

---

## 📋 Checklist de Publicação

### Mobile (Play Store)

* [ ] Criar conta Google Play Developer
* [ ] Gerar build com EAS
* [ ] Criar ícone e splash screen
* [ ] Definir nome, descrição e screenshots
* [ ] Configurar política de privacidade
* [ ] Teste em modo release
* [ ] Publicar na loja

### Web Admin

* [ ] Build de produção
* [ ] Configurar Firebase Hosting / Vercel
* [ ] Criar domínio (opcional)
* [ ] Habilitar HTTPS

### GitHub

* [ ] README profissional
* [ ] Screenshots do app
* [ ] Diagrama de arquitetura
* [ ] Issues e milestones

---

## 🏆 Portfólio Profissional

### Texto para Currículo / LinkedIn

> Desenvolvi uma plataforma educacional full stack (Mobile + Web) para formação de desenvolvedores Front-end, com autenticação Firebase, sistema bilíngue, sincronização de progresso em nuvem, modo offline, geração automática de certificados em PDF e painel administrativo web.

### Habilidades Demonstradas

* Arquitetura Full Stack
* React Native + React Web
* Firebase
* UX educacional
* Offline-first apps
* Internacionalização
* DevOps básico (deploy)

---

## 🚀 Roadmap de Evolução

* Gamificação (XP, badges)
* Ranking de alunos
* Notificações push
* Pagamentos (Stripe)
* IA para simular entrevistas

---

## 🎯 Resultado Final

Você termina com:

* App mobile profissional
* Plataforma web administrativa
* Projeto internacional
* Portfólio de alto impacto

---

Se quiser, posso te entregar:

📦 **Template GitHub pronto para fork**
🎨 **Link de Figma editável**
📝 **Modelo de apresentação para entrevistas**

Só me diga 👍

---

# 📦 PACOTE COMPLETO — ENTREGA PROFISSIONAL

Tudo abaixo foi pensado para você **clonar, subir no GitHub e usar em entrevistas técnicas** como se fosse um produto real.

---

## 🧱 TEMPLATE DE REPOSITÓRIO (COPIAR E COLAR)

### Estrutura Final

```bash
frontend-academy/
 ├── mobile/
 │   ├── src/
 │   │   ├── assets/
 │   │   ├── components/
 │   │   ├── context/
 │   │   ├── data/
 │   │   ├── firebase/
 │   │   ├── navigation/
 │   │   ├── screens/
 │   │   ├── services/
 │   │   └── styles/
 │   ├── App.js
 │   └── package.json
 ├── web-admin/
 │   ├── src/
 │   │   ├── components/
 │   │   ├── pages/
 │   │   ├── services/
 │   │   └── firebase.js
 │   ├── index.html
 │   └── package.json
 ├── docs/
 │   ├── architecture.md
 │   ├── figma.md
 │   └── interview.md
 ├── .gitignore
 └── README.md
```

---

## 📄 README.md — PROFISSIONAL (PRONTO)

````md
# Frontend Academy — Full Stack Education Platform

A bilingual (PT/EN) mobile and web platform designed to teach Front-end development and prepare students for professional job interviews.

## 🚀 Features
- 📱 React Native Mobile App (Expo)
- 🔐 Firebase Authentication
- ☁️ Cloud Progress Sync (Firestore)
- 📴 Offline Mode
- 📄 PDF Certificate Generator
- 🧑‍💻 Admin Dashboard (React Web)
- 🌍 Bilingual Support (PT/EN)

## 🧠 Architecture
This project follows a BaaS architecture using Firebase for authentication and data persistence. Both mobile and web clients share the same backend.

## 🛠️ Tech Stack
**Mobile:** React Native, Expo, Firebase, AsyncStorage  
**Web:** React, Vite, Firebase  
**Backend:** Firebase (Auth + Firestore)

## ▶️ How to Run

### Mobile
```bash
cd mobile
npm install
npx expo start
````

### Web Admin

```bash
cd web-admin
npm install
npm run dev
```

## 🏆 Portfolio Statement

This project demonstrates full stack architecture, offline-first design, cloud integration, internationalization and professional UI/UX practices.

## 📜 License

MIT

```

---

## 🎨 FIGMA — TEMPLATE DUPLICÁVEL

### Arquivo Base

Crie um novo arquivo no Figma com o nome:

```

Frontend Academy — Design System & UI

```

### Página 1 — Design System

Crie estes estilos:

### 🎨 Colors
- Primary → `#2563EB`
- Success → `#16A34A`
- Background → `#F1F5F9`
- Danger → `#DC2626`
- Text → `#0F172A`

### ✍️ Typography
- Font: Inter
- Title Large → 28px Bold
- Title Medium → 22px SemiBold
- Body → 16px Regular
- Caption → 13px Regular

---

### 📱 Página 2 — Mobile Screens

Crie frames (iPhone 14):

1. Login Screen
2. Register Screen
3. Home Dashboard
4. Modules List
5. Lesson View
6. Progress Dashboard
7. Certificate Screen

### Componentes para criar

- Primary Button
- Input Field
- Lesson Card
- Progress Bar
- Language Toggle

Transforme todos em **Componentes Reutilizáveis (Ctrl + Alt + K)**

---

### 🧑‍💻 Página 3 — Web Admin

Frames Desktop (1440px):

1. Admin Login
2. Dashboard
3. Module Manager
4. Users Manager

### Componentes

- Sidebar
- Stats Card
- Table Row
- Action Button

---

## 📋 CHECKLIST FINAL DE PUBLICAÇÃO

### 📱 Mobile (Play Store)

- [ ] Criar conta Google Play Developer
- [ ] Criar ícone 1024x1024
- [ ] Criar Splash Screen
- [ ] Gerar build com EAS
- [ ] Testar APK/AAB
- [ ] Criar Política de Privacidade
- [ ] Subir screenshots
- [ ] Publicar

---

### 🌐 Web Admin

- [ ] Build de produção
- [ ] Deploy Vercel/Netlify
- [ ] HTTPS ativo
- [ ] Testar login admin

---

### 🧠 GitHub

- [ ] README formatado
- [ ] Screenshots do Figma
- [ ] Diagrama de arquitetura
- [ ] Issues abertas
- [ ] Milestones criadas

---

## 🎤 ROTEIRO PARA ENTREVISTA TÉCNICA

### Apresentação (60 segundos)

> Desenvolvi uma plataforma educacional full stack composta por um aplicativo mobile em React Native e um painel administrativo web em React. O sistema utiliza Firebase como backend, com autenticação, persistência de dados em nuvem e sincronização offline-first. O projeto é bilíngue e gera certificados em PDF automaticamente após a conclusão dos módulos.

---

### Perguntas que você já está preparado para responder

**1. Por que Firebase?**  
Usei Firebase como BaaS para acelerar o desenvolvimento, garantir autenticação segura e sincronização em tempo real sem precisar manter um backend próprio.

**2. Como funciona o modo offline?**  
Os dados das aulas e progresso são armazenados localmente usando AsyncStorage. Quando o app detecta conexão, ele sincroniza automaticamente com o Firestore.

**3. Como você estruturou a arquitetura?**  
Utilizei separação por camadas: UI, contextos globais, serviços e persistência. Mobile e Web compartilham a mesma base de dados e regras de autenticação.

**4. Como garantiu escalabilidade?**  
A estrutura permite migração futura para backend próprio, uso de Cloud Functions e expansão do sistema de usuários e módulos sem refatoração pesada.

---

## 🏆 FRASE FINAL DE IMPACTO PARA LINKEDIN

> Concluí o desenvolvimento de uma plataforma educacional full stack (Mobile + Web) com React Native, React e Firebase, incluindo autenticação, sistema bilíngue, sincronização offline-first, painel administrativo e geração automática de certificados em PDF.
