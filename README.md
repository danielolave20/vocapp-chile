# VocApp Chile — Orientación Vocacional (Chile)

App pública, anónima y lista para desplegar. Recomienda **3 carreras principales** y **2 alternativas** usando:
- Motor local de **heurísticas** (por defecto) **o**
- Integración opcional con **ChatGPT** (OpenAI API).

## 🚀 Demo local

```bash
git clone <tu-repo> vocapp-chile
cd vocapp-chile
cp .env.example .env    # edita si quieres usar GPT
npm i
npm run dev
```

Abre: http://localhost:${PORT:-3000}

## 🔐 Privacidad
- No se guardan datos personales.
- No hay base de datos. Todo se procesa en memoria.
