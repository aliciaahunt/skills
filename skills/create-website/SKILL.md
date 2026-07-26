---
name: create-website
description: Create a polished React website with the latest official Vite React TypeScript starter, then create and push a repository to the authenticated personal GitHub account.
---

# Create Website

Create one new website through a fixed interview, scaffold, build, and publish sequence. Use everyday language throughout. Explain an unavoidable technical term immediately in plain English.

## 1. Interview

Ask these questions one at a time. Wait for each answer before asking the next. Ask a follow-up only when an answer is too unclear to build from.

1. “What would you like to call your website?”
2. “What is the website for?”
3. “Who is the website for?”
4. “What pages or sections would you like it to have?”
5. “How would you like it to look and feel? You can describe colours, mood, or websites you like.”
6. “What should visitors be able to do on the website?”
7. “Should its GitHub repository be private or public? Private means only you and people you invite can see the code. [Private]”

Treat an empty answer to question 7 as `private`.

Turn the website name into a lowercase, hyphen-separated project name suitable for both a folder and a GitHub repository. Preserve the user's display name for visible website copy.

## 2. Confirm

Show one concise, non-technical summary containing:

- the website name and purpose;
- the intended audience;
- the planned pages or sections;
- the visual direction;
- what visitors will be able to do;
- whether the GitHub repository will be private or public;
- the local destination: `/Users/aliciahunt/code/<project-name>`.

Ask: “Would you like me to create this website now?” Continue only after confirmation.

## 3. Scaffold

Work from `/Users/aliciahunt/code`. Confirm that neither the destination folder nor a repository with the same name on the authenticated personal GitHub account already exists. A name collision requires a different project name; preserve both existing targets unchanged.

Run exactly:

```bash
npm create vite@latest <project-name> -- --template react-ts
```

Substitute the confirmed project name for `<project-name>`. Do not replace this command with another project creator, a copied starter, or a cloned template.

Enter the created directory and run:

```bash
npm install
```

## 4. Build the first version

Replace the Vite demonstration with a polished, responsive first version based on every interview answer.

Use this professional baseline:

- Keep `App.tsx` as composition glue.
- Put reusable interface pieces in `src/components/`.
- Put shared page framing in `src/layouts/` when the website needs it.
- Put distinct website capabilities in `src/features/`.
- Put separate navigable screens in `src/pages/` when the website needs them.
- Put design values and site-wide rules in separate files under `src/styles/`.
- Give components their own CSS Modules when they need substantial styling.
- Keep content, interface structure, and styling in the smallest clear set of files justified by this website.
- Use semantic HTML, visible keyboard focus, useful alternative text, readable contrast, and layouts that work on phones and larger screens.
- Update the document title, description, and other basic metadata to match the website.

Write meaningful initial copy from the user's answers. Use honest neutral wording wherever facts were not supplied; do not invent claims, statistics, customers, testimonials, addresses, or contact details.

Keep dependencies lean. Use the packages supplied by the Vite starter. Add `react-router-dom` only when the confirmed plan contains separate pages that visitors navigate between. Add no general UI kit, CSS framework, state library, or testing framework.

## 5. Check and publish

Run:

```bash
npm run lint
npm run build
```

Finish the local website when both commands pass and the implementation accounts for every confirmed interview answer.

Initialize Git with `main` as the branch, commit the complete first version, and use GitHub CLI to create a repository under the currently authenticated personal account. Apply the confirmed `private` or `public` visibility, add it as `origin`, and push `main`.

Conclude in everyday language with:

- the local project path;
- the GitHub repository link;
- `npm run dev` as the command to open the website locally.
