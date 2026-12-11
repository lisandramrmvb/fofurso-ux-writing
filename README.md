# Fofurso — UX writing case study

Product copy for **Fofurso**, a fictional app for a children's toy and plush store in Madeira, Portugal. I designed the app and wrote every string: onboarding, sign-up, log-in, password recovery, location and home.

The copy was written in **European Portuguese** and localized into **English (US)** and **Spanish (Spain)**.

- 📄 **Case study (PDF):** [Estudo de UX Copywriting aplicado a uma app](https://drive.google.com/drive/folders/1CD0E1a81xi2Q2AOdKWqkrChsAjOnnt_R?usp=drive_link)
- 🎨 **Screens in Figma:** [Fofurso — App (Design)](https://www.figma.com/design/ZdmY3cRMHXsice7GKUcOrU)

## In numbers

| Screens | Strings | Error messages | Languages |
|---|---|---|---|
| 19 | 94 | 7 | 3 |

## Screens

![Welcome, location and home](fofurso-ux-writing/screens/01-welcome-location-home.png)
![Sign-up form and its five error states](fofurso-ux-writing/screens/02-sign-up-errors.png)
![Email verification, log-in and password recovery](fofurso-ux-writing/screens/03-verify-login-reset.png)

## How I write error messages

1. **Say what happened**, in everyday language, with no codes or jargon.
2. **Say what to do next**, so the reader always knows the next step.
3. **Never blame, never expose.** No "invalid" or "error", and no account details revealed by accident.

| Common in many apps | My version |
|---|---|
| Erro 401: credenciais inválidas. | O email ou a palavra-passe não estão certos. Tenta outra vez. |
| Formato inválido. | Esta data não existe. Confirma o dia e o mês. |
| A palavra-passe não cumpre os requisitos. | Quase! Junta um número e usa 8 caracteres ou mais. |

## Localization

The strings live in [`fofurso-ux-writing/locales/`](fofurso-ux-writing/locales), one JSON file per language, with the same keys in each:

```
locales/
├── pt-PT.json   (source)
├── en.json
└── es.json
```

- **Readable keys, grouped by screen:** `signup.name.error.surname_missing`, `login.error.invalid_credentials`.
- **Variables, not hard-coded data:** `{{email}}`, `{{code}}`, `{{time}}`, `{{store}}`, `{{distance}}`.
- **Links kept inside the sentence**, so translators can change word order: `"Ainda não tens conta? <link>Criar conta</link>"`.
- **Adapted, not translated word for word:** a US date is `MM/DD/YYYY`; in Spain people have two surnames, so the Spanish error asks for *tus apellidos*.

## Workflow

**Figma** (screens, each text layer named after its key) → **JSON** (94 strings) → **Lokalise** (translation into EN and ES) → one JSON file per language.

## Tools

Figma · Lokalise · JSON · Claude (review and translation drafts, always checked by me)

---

Lisandra Villas Bôas · [LinkedIn](https://linkedin.com/in/lisandramrmvb) · lisandramrmarques@gmail.com
