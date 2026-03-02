# Lovable i18n SEO Template - Import Guide

Repository pubblico creato e pronto per l'import in qualsiasi progetto Lovable.

## Repository GitHub

```
https://github.com/UmbertoDiP/lovable-i18n-seo-template
```

## Metodo 1: Import Automatico via URL (CONSIGLIATO)

Copia questo URL e aprilo nel browser:

```
https://lovable.dev/?autosubmit=true#prompt=Import%20the%20complete%20i18n%20SEO%20template%20from%20GitHub%20repository%3A%0A%0Ahttps%3A//github.com/UmbertoDiP/lovable-i18n-seo-template%0A%0AThis%20template%20includes%3A%0A-%20320%20typesafe%20translation%20keys%20%28src/lib/i18n/types.ts%29%0A-%2036%20languages%20with%20RTL%20support%20%28src/lib/i18n/config.ts%29%0A-%208%20SEO%20cluster%20strategy%20%28src/lib/seo/config.ts%29%0A-%206%20JSON-LD%20structured%20data%20patterns%20%28src/components/StructuredData/%29%0A-%20Language%20context%20with%20URL%20routing%20%28src/contexts/LanguageContext.tsx%29%0A-%20SEO%20Head%20component%20%28src/components/SEOHead.tsx%29%0A-%20Complete%20test%20suite%20%28tests/%29%0A%0AAfter%20importing%2C%20personalize%3A%0A1.%20Replace%20placeholder%20%5Bxxx%5D%20values%20in%20src/lib/i18n/locales/en.ts%20with%20actual%20translations%0A2.%20Update%20src/lib/seo/config.ts%20with%20your%20domain%20and%20brand%20info%0A3.%20Customize%20SEO%20metadata%20in%20src/components/SEOHead.tsx%0A%0AFollow%20the%20instructions%20in%20PROMPT-DESTINAZIONE.md%20for%20complete%20setup%20guide.
```

Lovable creerà automaticamente un nuovo progetto con il template completo.

## Metodo 2: Import Manuale nella Chat Lovable

1. Apri il tuo progetto Lovable: https://lovable.dev/projects/0709941d-3e18-4002-afac-9c3e25a6c444
2. Nella chat, scrivi:

```
Import the i18n SEO template from this GitHub repository:
https://github.com/UmbertoDiP/lovable-i18n-seo-template

Follow the instructions in PROMPT-DESTINAZIONE.md
```

3. Lovable clona il repository e genera tutti i file

## Metodo 3: Clone Locale + Manual Upload

```bash
git clone https://github.com/UmbertoDiP/lovable-i18n-seo-template.git
cd lovable-i18n-seo-template
```

Poi copia i file uno alla volta nella chat Lovable seguendo l'ordine in PROMPT-DESTINAZIONE.md.

## Personalizzazione Post-Import

Dopo l'import, personalizza questi file:

1. **src/lib/i18n/locales/en.ts**
   - Sostituisci tutti i `[xxx]` placeholder con traduzioni reali

2. **src/lib/seo/config.ts**
   - Aggiorna `SITE_CONFIG` con il tuo dominio, brand, social

3. **src/components/SEOHead.tsx**
   - Personalizza meta tags, Open Graph, Twitter Card

## Test Suite

Esegui i test per verificare integrità:

```bash
npm test
```

Coverage minimo atteso: 85% (vedi tests/coverage-report.test.ts)

## Contenuto Repository

```
lovable-i18n-seo-template/
├── README.md                              # Overview template
├── PROMPT-DESTINAZIONE.md                 # Setup instructions completo
├── LOVABLE-IMPORT-GUIDE.md                # Questa guida
├── template/
│   └── src/
│       ├── lib/
│       │   ├── i18n/
│       │   │   ├── types.ts               # 320 chiavi tipizzate
│       │   │   ├── config.ts              # 36 lingue + RTL
│       │   │   ├── translations.ts        # Aggregatore
│       │   │   └── locales/
│       │   │       └── en.ts              # Placeholder EN
│       │   └── seo/
│       │       └── config.ts              # 8 cluster SEO
│       ├── contexts/
│       │   └── LanguageContext.tsx        # URL routing
│       └── components/
│           ├── SEOHead.tsx                # Meta tags
│           └── StructuredData/
│               ├── PATTERNS.ts            # 6 JSON-LD patterns
│               └── index.ts
└── tests/
    ├── i18n-keys.test.ts                  # Esistenza chiavi
    ├── i18n-consistency.test.ts           # Coerenza cross-lingua
    ├── i18n-fallback.test.ts              # Catena fallback
    ├── seo-structure.test.ts              # Title/desc validation
    ├── seo-hreflang.test.ts               # Hreflang tags
    └── coverage-report.test.ts            # Score 0-100%
```

## Riutilizzo Multi-Progetto

Questo repository è pubblico e riutilizzabile.

Per importare in altri progetti Lovable:
1. Usa lo stesso URL automatico
2. Oppure clona e personalizza per progetto specifico
3. Oppure fork e modifica come template base

## Support

Per domande o issue:
- GitHub Issues: https://github.com/UmbertoDiP/lovable-i18n-seo-template/issues
- Template originale: folder2text.com project

---

**Created**: 2026-03-02
**Maintainer**: Umberto Di Puorto
**License**: MIT (open source riutilizzabile)
