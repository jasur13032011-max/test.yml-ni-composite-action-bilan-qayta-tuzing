# test.yml-ni-composite-action-bilan-qayta-tuzing
Quyida `.github/actions/setup-backend/action.yml` composite action'i va undan foydalanadigan yangilangan `.github/workflows/test.yml` keltirilgan. (Men sizning repozitoriyangizga bevosita `push` qila olmayman — fayllarni shu yo‘llarga saqlab `push` qilganingizda `Backend (pytest)` va `Frontend (Jest)` job'lari avvalgidek ishlaydi.)

### 1. `.github/actions/setup-backend/action.yml`

```yaml
name: Setup Backend
description: Set up Python and install backend dependencies

inputs:
  python-version:
    description: Python version to install
    required: false
    default: "3.12"
  backend-dir:
    description: Backend directory path
    required: false
    default: "backend"

runs:
  using: composite
  steps:
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: ${{ inputs.python-version }}

    - name: Install backend dependencies
      shell: bash
      run: |
        set -euo pipefail
        if [ -f "${{ inputs.backend-dir }}/requirements.txt" ]; then
          python -m pip install --upgrade pip
          pip install -r "${{ inputs.backend-dir }}/requirements.txt"
        elif [ -f "requirements.txt" ]; then
          python -m pip install --upgrade pip
          pip install -r requirements.txt
        else
          python -m pip install --upgrade pip
          pip install pytest
        fi

```

---

### 2. `.github/workflows/test.yml`

```yaml
name: CI Tests

on:
  pull_request:
    branches: ["master"]
  push:
    branches: ["master"]
  workflow_dispatch:

jobs:
  Backend (pytest):
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup backend environment
        uses: ./.github/actions/setup-backend
        with:
          python-version: "3.12"
          backend-dir: "backend"

      - name: Run pytest
        shell: bash
        run: |
          set -euo pipefail
          pytest

  Frontend (Jest):
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install and run Jest
        shell: bash
        run: |
          set -euo pipefail
          npm ci
          npm test -- --watchAll=false

```

---

### Talablar bajarilgani va tekshirish

* **`runs: using: composite`:** `.github/actions/setup-backend/action.yml` faylida `runs: using: composite` aniq belgilangan.
* **Har bir `run:` da `shell: bash`:** Composite action ichidagi `run:` qadamida ham, `test.yml` dagi `run:` qadamlarida ham `shell: bash` ko‘rsatilgan.
* **Checkout'dan keyin chaqirilish va avvalgi natija:** `Backend (pytest)` job'ida avval `actions/checkout@v4` bajariladi, keyin `./.github/actions/setup-backend` chaqiriladi va oxirida `pytest` ishga tushadi. Push qilgach **Actions** tabida `Backend (pytest)` va `Frontend (Jest)` job'lari avvalgidek o‘tishini tekshirishingiz mumkin.
Backend kodlari va `requirements.txt` boshqa papkada (masalan, `api/`, `server/` yoki `services/backend/`) joylashgan bo‘lsa, `setup-backend` action'ga `backend-dir` inputini o‘sha papka yo‘liga moslab uzatasiz va `pytest` ni o‘sha papkada (`--rootdir` yoki `cd` / `working-directory`) ishga tushirasiz.

### 1. `.github/actions/setup-backend/action.yml` ni moslashtirish

Agar action allaqachon `backend-dir` inputiga ega bo‘lsa, `requirements.txt` ni `inputs.backend-dir` ichidan qidiradi; agar `requirements.txt` boshqa joyda (masalan, `api/requirements.txt` yoki `pyproject.toml`) bo‘lsa, shartni moslab yozing:

```yaml
name: Setup Backend
description: Set up Python and install backend dependencies

inputs:
  python-version:
    description: Python version to install
    required: false
    default: "3.12"
  backend-dir:
    description: Backend directory path relative to repo root
    required: false
    default: "api"

runs:
  using: composite
  steps:
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: ${{ inputs.python-version }}

    - name: Install backend dependencies
      shell: bash
      run: |
        set -euo pipefail
        REQ_FILE="${{ inputs.backend-dir }}/requirements.txt"
        python -m pip install --upgrade pip
        if [ -f "$REQ_FILE" ]; then
          pip install -r "$REQ_FILE"
        elif [ -f "${{ inputs.backend-dir }}/pyproject.toml" ]; then
          pip install "${{ inputs.backend-dir }}"
        else
          echo "Error: requirements.txt or pyproject.toml not found in ${{ inputs.backend-dir }}" >&2
          exit 1
        fi

```

---

### 2. `.github/workflows/test.yml` da `backend-dir` va `pytest` ni sozlash

`pytest` ni to‘g‘ri papkada ishga tushirishning ikki qulay usuli bor:

* **`working-directory: api` (yoki `cd api`):** `pytest` bevosita backend papkasi ichida ishlaydi (`PYTHONPATH` va nisbiy yo‘llar ko‘pincha muammosiz ishlaydi).
* **`pytest api` (repo ildizidan):** testlar repo ildizidan turib yuritiladi; importlarda muammo chiqsa, `PYTHONPATH=.` yoki `working-directory` ishlatiladi.

```yaml
  Backend (pytest):
    runs-on: ubuntu-latest
    defaults:
      run:
        shell: bash
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup backend environment
        uses: ./.github/actions/setup-backend
        with:
          python-version: "3.12"
          backend-dir: "api"

      - name: Run pytest
        shell: bash
        working-directory: api
        run: |
          set -euo pipefail
          pytest

```

### Tekshirish

1. `with: backend-dir: "..."` qiymati repo ildizidan hisoblaganda haqiqiy backend papkasi nomiga (masalan, `api` yoki `apps/backend`) to‘g‘ri mos kelishini tekshiring.
2. Agar testlar `api/tests/` ichida bo‘lsa-yu, kod `api/app/` ichida bo‘lsa, `working-directory: api` bilan `pytest` avtomatik ravishda `api/tests/` ni topib ishga tushiradi.
3. Push qilib, `Backend (pytest)` job'i `requirements.txt` ni o‘rnatib, testlarni yashil yakunlayotganini **Actions** tabida tekshiring.
`pytest` ishga tushganda `ModuleNotFoundError` chiqsa, sababi odatda Python'ning modul qidirish yo‘li (`sys.path` / `PYTHONPATH`) backend papkasini yoki repozitoriy ildizini o‘z ichiga olmaganligi (yoki `pytest` noto‘g‘ri ishchi katalogdan chaqirilganligi)dir.

1. **PYTHONPATH ni ko‘rsating va python -m pytest ishlating:** GitHub Actions (test.yml).
`python -m pytest` joriy katalog va `PYTHONPATH` ni `sys.path` ga qo‘shib ishga tushiradi. Agar kod `backend/` (yoki `api/`) ichida bo‘lsa, `PYTHONPATH` ga shu papkani (va kerak bo‘lsa ildizni) bering:

```yaml
  - name: Run pytest
    shell: bash
    run: |
      set -euo pipefail
      PYTHONPATH=backend python -m pytest

```

Agar testlar `backend/tests` ichida bo‘lsa-yu, importlar `from app.main import ...` ko‘rinishida yozilgan bo‘lsa, `PYTHONPATH=backend python -m pytest backend` ko‘rinishida ishlating.
*Verification:* `pytest` bosqichida `ModuleNotFoundError` chiqmaydi va testlar topilib ishga tushadi.


2. **Paketni editable rejimda (pip install -e) yoki pyproject.toml orqali sozlang:** Loyiha tuzilmasi (pyproject.toml / tests/).
Agar loyihada `pyproject.toml` (yoki `setup.py`) bo‘lsa, bog‘liqliklar o‘rnatilgach paketni editable rejimda o‘rnatish `PYTHONPATH` ga bog‘liqlikni kamaytiradi:

```bash
pip install -e backend

```

Agar `pyproject.toml` yo‘q bo‘lsa, `backend/` papkasida `__init__.py` fayllari bor-yo‘qligini tekshiring (namespace paketlar `pytest` da ba’zan import tartibida farq qiladi).
*Verification:* Alohida terminalda `python -c "import app"` (yoki asosiy modulingiz nomi) `ModuleNotFoundError` bermaydi.


3. **Xuddi CI'dagi kabi PYTHONPATH bilan lokalda sinab ko‘ring:** Lokal tekshiruv.
```bash
PYTHONPATH=backend python -m pytest -v

```

*Verification:* Lokalda testlar o‘tgach, o‘sha buyruqni `test.yml` ga ko‘chirib `push` qiling va `Backend (pytest)` job'i yashil bo‘lishini tekshiring.
Importlar qanday yozilganiga qarab `PYTHONPATH` ni repozitoriy ildiziga (`"."`) yoki `backend` papkasiga (`"backend"`) berish kerak — chunki Python import yo‘li aynan o‘sha katalogdan boshlab hisoblanadi.

### Qaysi `PYTHONPATH` qachon to‘g‘ri keladi?

* **Agar importlar `from backend.app...` (yoki `import backend.app...`) ko‘rinishida yozilgan bo‘lsa:**
`PYTHONPATH=.` (repozitoriy ildizi) ishlating.
* *Sababi:* Python `backend` papkasini paket sifatida ko‘rishi uchun uning ota katalogi (`"."`) `sys.path` da bo‘lishi kerak.


* **Agar importlar `from app...` (yoki `import app...`) ko‘rinishida yozilgan bo‘lsa:**
`PYTHONPATH=backend` (yoki `PYTHONPATH=backend:.` agar repo ildizidagi boshqa fayllarga ham murojaat bo‘lsa) ishlating.
* *Sababi:* `app` katalogi `backend/` ichida joylashgani uchun `PYTHONPATH` ga `backend` berilganda `from app...` to‘g‘ridan-to‘g‘ri topiladi.



---

### `test.yml` da qanday yoziladi?

#### 1. Importlar `backend.app...` bo‘lsa (`PYTHONPATH=.`)

```yaml
      - name: Run pytest
        shell: bash
        run: |
          set -euo pipefail
          PYTHONPATH=. python -m pytest

```

#### 2. Importlar `app...` bo‘lsa (`PYTHONPATH=backend`)

```yaml
      - name: Run pytest
        shell: bash
        run: |
          set -euo pipefail
          PYTHONPATH=backend python -m pytest

```

*(Agar testlar ichida bir qismida `from app...`, boshqa qismida repozitoriy ildizidagi modul ishlatilsa, `PYTHONPATH=backend:. python -m pytest` qilib ikkalasini ham qamrab olish mumkin.)*

### Tekshirish

1. Test fayllaridagi bitta import qatoriga qarang: `from backend.app...` bo‘lsa `PYTHONPATH=.`, `from app...` bo‘lsa `PYTHONPATH=backend` qo‘ying.
2. `test.yml` ni push qilib, **Actions** tabidagi `Backend (pytest)` job'ida `ModuleNotFoundError` chiqmayotganini va testlar o‘tayotganini tekshiring.
3. `.github/workflows/test.yml` faylidagi `pytest` buyrug‘iga papka yoki fayl yo‘lini argument qilib bersangiz, faqat o‘sha testlar ishga tushadi.

### 1. Faqat ma’lum papkadagi testlarni ishga tushirish

Masalan, faqat `backend/tests/unit` papkasidagi testlarni ishga tushirish uchun:

```yaml
      - name: Run pytest on specific folder
        shell: bash
        run: |
          set -euo pipefail
          PYTHONPATH=backend python -m pytest backend/tests/unit

```

### 2. Faqat bitta fayldagi testlarni ishga tushirish

Masalan, faqat `backend/tests/test_auth.py` faylini ishga tushirish uchun:

```yaml
      - name: Run pytest on single file
        shell: bash
        run: |
          set -euo pipefail
          PYTHONPATH=backend python -m pytest backend/tests/test_auth.py

```

*(Agar bitta fayl ichidagi aniq bitta test funksiyasini ham tanlamoqchi bo‘lsangiz, `backend/tests/test_auth.py::test_login_success` ko‘rinishida ko‘rsatish mumkin.)*

### Tekshirish

1. Yo‘l (`backend/tests/...`) repo ildiziga nisbatan to‘g‘ri yozilganini va `PYTHONPATH` avvalgi import usuliga (`backend` yoki `.`) mos kelishini tekshiring.
2. `test.yml` ni push qilib, **Actions** tabidagi `Backend (pytest)` logida faqat ko‘rsatilgan papka yoki fayldagi testlar yuritilayotganini ko‘ring.
