Esta página explica cómo se controla la **calidad** y el **despliegue** del frontend del proyecto **DevOps Text Toolkit** usando **GitHub Actions** y buenas prácticas de React/TypeScript.

El código vive en el repositorio:

- `microservice-frontend`

La aplicación está desplegada en un bucket S3 en modo static website.  
URL actual del entorno `dev`:

> http://devops-text-toolkit-frontend-dev.s3-website-us-east-1.amazonaws.com/

---

## 🤖 Workflow de CI/CD (GitHub Actions)

El pipeline principal vive en:

- `.github/workflows/ci.yml`

### 🔔 Triggers

El workflow se ejecuta típicamente en:

```yaml
on:
  push:
    branches:
      - main
      - develop
  pull_request:
    branches:
      - main
      - develop
```

Esto permite:

- Validar cada cambio antes de mergear a ramas protegidas.
- Desplegar automáticamente cuando la rama objetivo lo requiere (`main` o `develop`, según cómo lo tengas configurado).

---

## ⚙️ Flujo del workflow (detalle)

A nivel alto, el flujo es:

1. Checkout del código.
2. Instalación de dependencias.
3. Linting (ESLint con TS).
4. Build de producción (Vite).
5. Deploy a S3 si la rama lo permite.

Ejemplo de estructura de jobs:

```yaml
jobs:
  ci-frontend:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Install dependencies
        run: npm install

      - name: Run lint
        run: npm run lint

      - name: Build
        run: npm run build
```

En este job se asegura que el código:

- Compila correctamente.
- Cumple las reglas de lint configuradas.
- No introduce errores de TypeScript ni JavaScript obvios.

---

## 🚀 Job de deploy a S3

El despliegue al bucket S3 del frontend se suele modelar como un segundo job que depende del job de CI:

```yaml
  deploy-frontend:
    runs-on: ubuntu-latest
    needs: ci-frontend
    if: github.ref == 'refs/heads/main'  # o 'refs/heads/develop' según tu estrategia

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Install dependencies
        run: npm install

      - name: Build
        run: npm run build

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Sync build to S3
        run: aws s3 sync dist/ "s3://${{ secrets.FRONTEND_BUCKET_NAME }}" --delete
```

Puntos clave:

- `needs: ci-frontend` garantiza que **solo se despliega si el CI pasó**.
- La condición `if: github.ref == 'refs/heads/main'` evita desplegar desde ramas que no quieras.
- Se usan los secrets:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
  - `AWS_REGION`
  - `FRONTEND_BUCKET_NAME`

El bucket objetivo suele ser algo como:

```text
devops-text-toolkit-frontend-dev
```

y está configurado como static website desde Terraform (`infra-terraform`).

---

## 🔐 Secrets y configuración en GitHub

En el repositorio `microservice-frontend` → **Settings** →  
**Secrets and variables → Actions** se definen:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION` (ej. `us-east-1`)
- `FRONTEND_BUCKET_NAME` (ej. `devops-text-toolkit-frontend-dev`)

Con estos valores, el workflow puede:

- Autenticarse contra AWS.
- Subir el build del frontend (`dist/`) al bucket S3 del entorno `dev`.

El resultado se puede verificar navegando a:

> http://devops-text-toolkit-frontend-dev.s3-website-us-east-1.amazonaws.com/

---

## 🧪 Calidad del código en el frontend

La calidad se soporta en tres pilares:

### 1. TypeScript

- Tipado estricto, evitando `any`.
- Tipos definidos para:
  - Campos de formularios.
  - Respuestas de la API (por ejemplo):

    ```ts
    export interface TextAnalysisResponse {
      original_text: string;
      length: number;
      word_count: number;
      has_numbers: boolean;
      has_uppercase: boolean;
      has_special_chars: boolean;
      is_empty: boolean;
    }

    export interface PasswordAnalysisResponse {
      length: number;
      has_uppercase: boolean;
      has_lowercase: boolean;
      has_numbers: boolean;
      has_special_chars: boolean;
      score: number;
      is_strong: boolean;
    }
    ```

Esto hace que el consumo de la API sea mucho más seguro y predecible.

### 2. ESLint

- Configurado como script de NPM:

  ```json
  {
    "scripts": {
      "lint": "eslint . --max-warnings=0"
    }
  }
  ```

- Ejecutado en CI con:

  ```yaml
  - name: Run lint
    run: npm run lint
  ```

Al usar `--max-warnings=0`, cualquier warning o error rompe el pipeline.  
Esto obliga a mantener el código sin:

- `any` no tipados.
- Variables sin usar.
- Importaciones innecesarias.

### 3. Pruebas manuales

Por tiempos de la prueba técnica, **no se han añadido pruebas unitarias automáticas** en el frontend.

Se validó manualmente el flujo principal:

- Texto válido → `/analyze` retorna métricas que se muestran en el UI.
- Contraseña fuerte/débil → `/analyze/password` retorna `is_strong` correcto.
- Errores de red (por ejemplo, `VITE_API_URL` mal configurada) → se muestran mensajes de error.

---

## 📈 Futuras mejoras en testing

Como trabajo futuro, sería natural añadir:

- **Vitest** (framework de testing para proyectos Vite).
- **React Testing Library** para testear la UI.

Ejemplo conceptual de test (no implementado, pero fácil de añadir):

```ts
import { render, screen, fireEvent, waitFor } from "@testing-library/react";
import App from "./App";

global.fetch = vi.fn().mockResolvedValue({
  ok: true,
  json: () =>
    Promise.resolve({
      original_text: "Hola DevOps 123",
      length: 15,
      word_count: 3,
      has_numbers: true,
      has_uppercase: true,
      has_special_chars: true,
      is_empty: false,
    }),
} as any);

test("analiza texto y muestra resultados", async () => {
  render(<App />);

  const input = screen.getByPlaceholderText(/texto/i);
  fireEvent.change(input, { target: { value: "Hola DevOps 123" } });

  const button = screen.getByText(/analizar texto/i);
  fireEvent.click(button);

  await waitFor(() => {
    expect(screen.getByText(/word_count/i)).toBeInTheDocument();
  });
});
```

Mencionar este tipo de plan como “siguiente paso” demuestra que el diseño del frontend está listo para ser probado de forma automatizada.

---

## 🔁 Estrategia de ramas en el frontend

El repo sigue la misma estrategia que el resto del proyecto:

- `main` → rama estable.
- `develop` → rama de integración.
- `feature/*` → ramas de trabajo (ej. `feature/frontend-ui`, `feature/frontend-api-url`).

Flujo típico de trabajo:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/frontend-mejora-x

# cambios...

git add .
git commit -m "feat: mejora X en el frontend"
git push -u origin feature/frontend-mejora-x
# abrir PR → develop
```

Los merges a `develop` y `main` se realizan solo cuando:

- El pipeline de GitHub Actions está en verde.
- Los cambios han sido revisados por PR.

Esto mantiene alineados:

- La calidad del código.
- La estabilidad del entorno desplegado en S3.
- La coherencia con los repositorios de backend e infraestructura.
