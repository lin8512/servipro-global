# 🚀 PASOS EXACTOS - ServiPro Global

## ✅ PROYECTO LISTO

**Ubicación:** `/mnt/okcomputer/output/app/`

**Build exitoso:** ✅ Sin errores

---

## 📋 RESUMEN

- **15 Países**: USA, UAE, Arabia Saudita, Canadá, Australia, Alemania, India, México, España, Francia, Rusia, Japón, China, Israel, Reino Unido
- **Multi-idioma**: 10 idiomas soportados
- **Multi-moneda**: 15 monedas locales
- **KYC**: Verificación completa para profesionales
- **Web + Android + iOS**: Una sola codebase

---

## 🛠️ PASOS PARA EJECUTAR

### 1. INSTALAR DEPENDENCIAS

```bash
cd /mnt/okcomputer/output/app
npm install
```

### 2. CONFIGURAR VARIABLES DE ENTORNO

```bash
cp .env.example .env
```

Edita `.env` con tus credenciales:
- Firebase API keys
- Stripe public key
- PayPal client ID

### 3. EJECUTAR EN DESARROLLO (WEB)

```bash
npm run dev
```

Abre: http://localhost:5173

### 4. COMPILAR PARA PRODUCCIÓN

```bash
npm run build
```

Genera carpeta `dist/` con archivos optimizados.

---

## 📱 CONFIGURAR ANDROID

### Paso 1: Agregar plataforma Android

```bash
npx cap add android
```

### Paso 2: Sincronizar cambios

```bash
npx cap sync android
```

### Paso 3: Abrir en Android Studio

```bash
npx cap open android
```

### Paso 4: Ejecutar en dispositivo/emulador

```bash
npx cap run android
```

---

## 🍎 CONFIGURAR iOS (SOLO MAC)

### Paso 1: Agregar plataforma iOS

```bash
npx cap add ios
```

### Paso 2: Sincronizar cambios

```bash
npx cap sync ios
```

### Paso 3: Abrir en Xcode

```bash
npx cap open ios
```

### Paso 4: Ejecutar en dispositivo/simulador

```bash
npx cap run ios
```

---

## 🔑 CREDENCIALES DE DEMO

| Tipo | Email | Password |
|------|-------|----------|
| **Cliente** | client@demo.com | demo123 |
| **Profesional** | pro@demo.com | demo123 |
| **Admin** | admin@demo.com | demo123 |

---

## 🌍 PAÍSES CONFIGURADOS

| País | Código | Moneda | Idioma | Impuesto |
|------|--------|--------|--------|----------|
| 🇺🇸 USA | US | USD | English | Variable |
| 🇦🇪 UAE | AE | AED | Arabic | 5% VAT |
| 🇸🇦 Arabia Saudita | SA | SAR | Arabic | 15% VAT |
| 🇨🇦 Canadá | CA | CAD | English/French | 13% HST |
| 🇦🇺 Australia | AU | AUD | English | 10% GST |
| 🇩🇪 Alemania | DE | EUR | German | 19% MwSt |
| 🇮🇳 India | IN | INR | Hindi/English | 18% GST |
| 🇲🇽 México | MX | MXN | Spanish | 16% IVA |
| 🇪🇸 España | ES | EUR | Spanish | 21% IVA |
| 🇫🇷 Francia | FR | EUR | French | 20% TVA |
| 🇷🇺 Rusia | RU | RUB | Russian | 20% NDS |
| 🇯🇵 Japón | JP | JPY | Japanese | 10% |
| 🇨🇳 China | CN | CNY | Chinese | 13% |
| 🇮🇱 Israel | IL | ILS | Hebrew | 17% |
| 🇬🇧 Reino Unido | GB | GBP | English | 20% VAT |

---

## 🛡️ KYC PARA PROFESIONALES

Pasos requeridos:
1. **Identity** - Documento de identidad gubernamental
2. **Selfie** - Foto en vivo para verificación facial
3. **Address** - Comprobante de domicilio
4. **Bank** - Cuenta bancaria local
5. **Background** - Verificación de antecedentes
6. **License** - Licencia profesional (opcional)

---

## 💳 MÉTODOS DE PAGO

- Tarjetas de crédito/débito
- PayPal
- Transferencias bancarias
- Wallets locales (por país)

---

## 📁 ESTRUCTURA DEL PROYECTO

```
app/
├── src/
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── Login.tsx
│   │   ├── Register.tsx
│   │   ├── ClientDashboard.tsx
│   │   ├── ProfessionalDashboard.tsx
│   │   ├── AdminDashboard.tsx
│   │   ├── KYCVerification.tsx
│   │   ├── ServiceRequest.tsx
│   │   └── Payment.tsx
│   ├── stores/
│   │   ├── authStore.ts
│   │   └── kycStore.ts
│   ├── services/
│   │   ├── countries.ts (15 países)
│   │   └── pricingAI.ts
│   ├── App.tsx
│   └── main.tsx
├── capacitor.config.ts
├── package.json
└── README.md
```

---

## 🔧 COMANDOS ÚTILES

```bash
# Desarrollo web
npm run dev

# Compilar producción
npm run build

# Previsualizar build
npm run preview

# Sincronizar Capacitor
npx cap sync

# Android
npx cap run android

# iOS
npx cap run ios
```

---

## 📝 NOTAS

- El proyecto usa **React 18 + TypeScript + Vite**
- **Tailwind CSS** para estilos
- **shadcn/ui** para componentes
- **Zustand** para estado global
- **Capacitor** para apps móviles

---

**Todo listo para usar** ✅

**Última actualización:** Febrero 2026
