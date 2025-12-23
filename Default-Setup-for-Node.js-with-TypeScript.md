# Summary of Default Setup

- `npm init -y`
- Install: `typescript`, `ts-node`, `@types/node`
- `tsconfig.json` with rootDir=`src` and outDir=`dist`
- Scripts: `dev`, `build`, `start`
- Entry file: `src/index.ts`

## **1. Create the project folder**

```bash
mkdir my-project
cd my-project
```

---

## **2. Initialize a new Node.js project**

```bash
npm init -y
```

This creates a `package.json`.

---

## **3. Install TypeScript and essential tooling**

```bash
npm install --save-dev typescript ts-node @types/node
```

* **typescript** — compiler
* **ts-node** — run TS directly without building
* **@types/node** — Node.js type declarations

---

## **4. Create a `tsconfig.json` (TypeScript config)**

Generate it:

```bash
npx tsc --init
```

Recommended default tweaks (optional but very standard):

```jsonc
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "skipLibCheck": true
  }
}
```

---

## **5. Create your source folder**

```bash
mkdir src
```

## **6. Add an entry file**

`src/index.ts`:

```ts
console.log("Hello TypeScript!");
```

---

## **7. Add run/build scripts to `package.json`**

```json
{
  "scripts": {
    "dev": "ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  }
}
```

---

## **8. Running the project**

Development mode:

```bash
npm run dev
```

Build:

```bash
npm run build
```

Then run the compiled JS:

```bash
npm start
```

# Dependencies
- https://github.com/rbren/rss-parser
