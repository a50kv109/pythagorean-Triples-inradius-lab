# Лаборатория классификации пифагоровых троек по вписанному радиусу

**Репозиторий:** `a50kv109/pythagorean-Triples-inradius-lab` · **Версия:** `1.2.0` · **Лицензия:** *Ожидает решения (требуется подтверждение автора)*

*Точная математическая исследовательская лаборатория для вычисления, классификации и структурного анализа целочисленных пифагоровых треугольников, сгруппированных по радиусу их вписанной окружности.*

---

## 1. Обзор и исследовательская задача

**Лаборатория классификации пифагоровых троек по вписанному радиусу** (`pythagorean-Triples-inradius-lab`) — строгая среда на React, TypeScript и Vite для изучения теоретико-числовой и геометрической структуры пифагоровых троек ($a^2 + b^2 = c^2, a, b, c \in \mathbb{N}, 0 < a < b < c$), классифицируемых по радиусу вписанной окружности $r$:

$$r = \frac{a + b - c}{2}$$

Вместо простого перебора треугольников лаборатория реализует точную иерархическую классификационную архитектуру на основе вписанного радиуса $r$, объединяя разложение на простые множители, теорию делителей, гиперболическую параметризацию и геометрические инварианты.

---

## 2. Основные математические основания

### 2.1 Гиперболическое факторизационное тождество
Любой целочисленный прямоугольный треугольник с вписанным радиусом $r$ удовлетворяет фундаментальному гиперболическому соотношению (Clarke, 2005; Omland, 2017; Sporn, 2021):

$$(a - 2r)(b - 2r) = 2r^2 \quad \Longleftrightarrow \quad x \cdot y = 2r^2$$

где переменные сдвига равны:
$$x = a - 2r = c - b, \qquad y = b - 2r = c - a$$

Полный канонический класс троек для заданного $r$, обозначаемый как $C(r)$, находится в взаимно однозначном соответствии с множеством пар делителей $(x, y)$ числа $2r^2$, удовлетворяющих каноническим границам:
$$1 \le x < \sqrt{2}\,r < y \le 2r^2$$

Тройки восстанавливаются детерминированно:
$$a = 2r + x, \qquad b = 2r + y, \qquad c = 2r + x + y$$

### 2.2 Арифметические счётчики (Robbins, 2006; Omland, 2017)
Для канонического разложения радиуса $r = 2^{e_0} \prod_{i=1}^{s} p_i^{e_i}$:
- **Число примитивных троек ($T(r)$):** $T(r) = 2^{\omega^*(r)} = 2^s$, где $\omega^*(r)$ — число различных нечётных простых делителей $r$.
- **Полное число троек ($N(r)$):** $N(r) = \frac{\tau(2r^2)}{2} = (e_0 + 1)\prod_{i=1}^{s}(2e_i + 1) = \sum_{k \mid r} T\!\left(\frac{r}{k}\right)$.

---

## 3. Архитектура и реализованные модули

### 3.1 M1 — Точное вычислительное ядро (`src/core/exact/`)
- Чистая арифметика на нативных `BigInt`, строгий парсер целых чисел (`parseIntegerBigInt`), точный НОД (`gcdBigInt`), точные квадратные корни по методу Ньютона (`isqrtBigInt`) и нормализованные несократимые рациональные числа (`ExactRational`).
- Плавающая точка (`Math.*`, `Number()`, `parseFloat`) полностью запрещена.

### 3.2 M2 — Теоретико-числовой движок (`src/core/factorization/`)
- Каноническая факторизация (`factorizeBigInt`) с пробным делением по колесу, детерминированным алгоритмом Pollard-Brent и трёхуровневой сертификацией простоты (`PROVEN_PRIME`, `PROBABLE_PRIME`, `UNFACTORED_COMPOSITE`) на базе границы Sorenson & Webster (2015) $\approx 3.317 \times 10^{24}$.
- Генерация делителей, построение пар гиперболы ($xy = 2r^2$) и расчёт арифметических счётчиков ($\omega^*(r), \tau(r), T(r), N(r)$).

### 3.3 M3 — Движок классификации (`src/core/classification/`)
- Детерминированная реконструкция канонических пифагоровых троек $a < b < c$ по $(r, x, y)$, восстановление примитивных евклидовых параметров $(m, n, u, v)$, выделение масштаба $k = \gcd(a, b, c)$ и разбиение на $k$-подклассы $C(r) = \bigsqcup_{k \mid r} C_k(r)$ с каноническими ID (`CL-R{r}-D{2r}`, `PT-R{r}-K{k}-X{x}`, `PT-R{r/k}-K1-X{x/k}`).

### 3.4 M4 — Структурные фасеты (`src/core/facets/`)
Реализованы поверх M1–M3 без дублирования факторизации, генерации делителей или классификации троек:
- **M4-S1 (`spornFacet.ts` — `SpornFacet`):** масштабно-инвариантные координаты Спорна ($\tilde{x} = x/r$, $\tilde{y} = y/r$), базовый радиус луча $r_0 = r/k$, чётность (`X0_ODD` / `X0_EVEN`), целочисленный классификатор 4 зон (`Z0_ROOT`, `Z1_A1`, `Z3_A3`, `Z2_A2`) и точные рациональные параметры формы (`tanHalfA`, `tanHalfB`, `sinA`, `cosA`, `tanA`, `formT`, `asymQ`, `normS`, `normP = P/r = 2 * normS`), проверяемые `SF-INV-01..06`.
- **M4-S2 (`berggrenFacet.ts` — `BerggrenFacet`):** операторы дерева Берггрена (`stepA1`, `stepA2`, `stepA3`), однозначный спуск к родителю по зоне Спорна (`stepParent`, `requireBerggrenParent`), двусторонняя адресация `canonWord` ↔ `rawWord` (`canonWordToRawWord`, `rawWordToCanonWord`, `applyCanonWord`, `applyRawWord`), наследование примитивного предка для масштабированных троек (`appliesToPrimitiveAncestor = (k > 1n)`) и инварианты `BF-INV-01..06`.
- **M4-S3 (`classProfileFacet.ts` — `ClassProfileFacet`):** агрегированный профиль класса (`buildClassProfileFacet`, `verifyClassProfileInvariants`), связывающий M3, S1 и S2 строгой биекцией 1-к-1 по `tripleId`, строго разделяющий `allTriples` ($N(r)$) и `primitiveTriples` ($T(r)$), вычисляющий точные средние сбалансированным попарным суммированием в `ExactRational`, гистограммы зон, сжатие гипотенузы $c_{\min} < 5r$, глубины примитивного дерева и инварианты `CPF-INV-01..12`.

### 3.5 M5-S1, M5-S2 и M5-S3 — `ClassPassport`, `EuclidAdapter`, `ClassMatrix` и `RangeCatalog` (`src/core/passports/` — `ACCEPTED (Frozen Baseline)`)
Собирает детерминированные математические паспорта классов (`CL-R{r}-D{2r}`), многопризнаковые матрицы троек (`PT-R{r}-K{k}-X{x}`) и каталоги диапазонов поверх готовых выходов M1–M4 без повторного пересчёта факторизации, классификации, фасетов или профиля класса (`Q1 = CLOSED`: M5 наследует `asymQ = (b - a)/(a + b)` из замороженного `M4-S1` без переопределения):
- **`EuclidAdapter` (`euclidAdapter.ts`):** `resolveEuclideanParameters` считывает `triple.euclideanParams` из M3 (с fallback на `recoverEuclideanParameters` при их отсутствии) и проверяет точное соответствие параметров Евклида исходным примитивным сдвигам $\{x_0, y_0\} = \{v^2, 2u^2\}$.
- **`ClassPassport` (`classPassport.ts`):** `buildClassPassport` и `verifyClassPassportInvariants` реализуют инварианты `CP-INV-01..08` (включая усиление `CP-INV-07` со строгой проверкой `isSortedByX === false`), строго проверяют сортировку `classification.allTriples` по возрастанию `x` для `COMPLETE`-паспортов, разделяют вычислительную полноту (`status`, `isComplete`) и математическую сертификацию M2 (`certificationStatus`), а при `INCOMPLETE` сохраняют частичные данные M2 (`profile = null`, `subclassSpectrum = []`, `expectedMatrixSummary.rowCount = null`).
- **`ClassMatrix` (`classMatrix.ts`):** `buildFullClassMatrix` и `createLazyClassMatrix` формируют неизменяемый каркас `CORE`/`INDEX` (проверка уникальности и детерминированная сортировка поверхностной копии по возрастанию `x` без мутации входного `classification.allTriples`, `rowIdx = 0n..N-1n`) с пятью ленивыми кэшируемыми группами (`ARITH`, `EUCLID`, `GEOM` с $p = 3r+x+y = c+r$, `SPORN`, `BERGGREN`), инвариантами `CM-INV-01..08`, строгим паритетом `Full === Lazy` (`verifyFullLazyMatrixParity`) и совместной проверкой `verifyPassportMatrixAlignment`. Неполные входы M3 отклоняются через `IncompleteClassificationError`.
- **`RangeCatalog` и barrel-экспорт (`rangeCatalog.ts`, `index.ts`):** `buildRangeCatalog` и `verifyRangeCatalogInvariants` последовательно агрегируют иммутабельные `ClassPassportResult` на $[r_{\text{from}}, r_{\text{to}}]$ (без жадной сборки `ClassMatrix`), проверяют `RC-INV-01..06` (включая рекурсивный deep-freeze), поддерживают `'PRESERVE_AND_CONTINUE'` и `'FAIL_FAST'`, сохраняют `rangeTotalTriplesCount = null` при наличии `INCOMPLETE`-классов и локализуют типы/ошибки M5-S3 в `rangeCatalog.ts` по решению `D1` с экспортом через `src/core/passports/index.ts`. *(Примечание: `factorizationOptions` управляют внешним вызовом M2; замороженный M3 выполняет `1 + τ(r)` внутренних вызовов M2 с параметрами по умолчанию.)*
- **Оставшийся и исключённый объём M5:** `TRANSVERSAL` (`commonLegPrimA`, `commonHypPrimC`) **отложен**; `Price tree` не входит в архитектуру проекта.

### 3.6 Историческая геометрия (`src/math/`, `src/components/`, `src/canonical/`)
- Первоначальная **Лаборатория четырёх кругов** (внешние квадраты $Q_a, Q_b, Q_c$, инциркл $K_i$, описанная окружность Фалеса $K_o$, разбиение инцентром и спектральный анализ) сохранена в репозитории как историческая и визуальная справочная подсистема.

---

## 4. Дорожная карта и статус реализации

| Веха | Статус | Описание |
| :--- | :--- | :--- |
| **Фаза 1 — Рабочее пространство** | Завершено | React UI, навигация, панели, локализация. |
| **M1 — Точное вычислительное ядро** | Завершено и аудировано (заморожено) | Автономная арифметика `BigInt` и `ExactRational`. |
| **M2 — Теоретико-числовой движок** | Завершено и стабилизировано (заморожено) | Факторизация, сертификация простоты, делители, пары гиперболы и счётчики. |
| **M3 — Движок классификации** | Завершено и проверено (заморожено) | Построитель классов $C(r)$ и подклассов $C_k(r)$. |
| **M4 — Структурные фасеты** | **ЗАВЕРШЕНО (заморожено)** | `M4-S1 SpornFacet` (Принят), `M4-S2 BerggrenFacet` (Принят), `M4-S3 ClassProfileFacet` (Принят). |
| **M5-S1 — ClassPassport и EuclidAdapter** | **ACCEPTED (Frozen Baseline)** | `src/core/passports/` (`types.ts`, `errors.ts`, `euclidAdapter.ts`, `classPassport.ts`), `CP-INV-01..08`, `classPassportM5S1.test.ts`. |
| **M5-S2 — ClassMatrix (`Full` и `Lazy`)** | **ACCEPTED (Frozen Baseline)** | `src/core/passports/classMatrix.ts`, 5 ленивых групп (`ARITH`, `EUCLID`, `GEOM`, `SPORN`, `BERGGREN`), `CM-INV-01..08`, `classMatrixM5S2.test.ts`. |
| **M5-S3 — RangeCatalog и barrel-экспорт** | **ACCEPTED (Frozen Baseline)** | `src/core/passports/rangeCatalog.ts`, `index.ts`, `RC-INV-01..06`, `rangeCatalogM5S3.test.ts`. |
| **TransversalFacet *(опц.)*** | Отложено | Опциональный пост-Q4 `TransversalFacet` (`commonLegPrimA`, `commonHypPrimC`). *(`Price tree` не входит в архитектуру.)* |
| **M6 — Независимый верификатор** | Запланировано | Автоматический верификатор проверок `CHK-01..12`. |
| **M7 — Геометрическая проекция** | Запланировано | SVG-проекция и визуальный адаптер. |
| **M8 — Экспорт и аналитика** | Запланировано | Экспорт JSON/CSV и отчёты. |

---

## 5. Установка, запуск и тестирование

**Требования:** Node.js (v18+) и `npm`.

```bash
npm install
npm run dev       # Запуск Vite dev-сервера на http://localhost:3000
npm run lint      # Проверка типов TypeScript (tsc --noEmit)
npm run build     # Сборка продакшн-бандла в dist/
npm test          # Запуск всех 11 автоматических наборов (геометрия, разбиение инцентром, M1, M2, M3, M4-S1, M4-S2, M4-S3, M5-S1, M5-S2, M5-S3)
```

---

## 6. Политика верификации и документация
- **Точность превыше всего:** Все дискретные модули (`src/core/*`) используют строго `BigInt` и `ExactRational`; `float64` (`Math.*`, `Number()`, `parseFloat`) запрещён.
- **Безопасность простых чисел и полноты:** Доказанная простота никогда не смешивается с вероятностной; неполные классификации (`isComplete === false`) отклоняются в M4 и `M5-S2` `ClassMatrix` (`INCOMPLETE_CLASSIFICATION_RESULT`) и явно фиксируются в `M5-S1` (`status: 'INCOMPLETE'` с сохранением частичных данных M2 и `profile = null`) и `M5-S3` (`RangeCatalog` сохраняет `rangeTotalTriplesCount = null`, либо выбрасывает `IncompleteRangeClassError` в режиме `'FAIL_FAST'`).
- **Контрольные эталоны и фиксация базовой линии M5:** Эталоны M1–M4 проверены на $r=1\dots 30$ ($T=61, N=174$), $r=1\dots 50$ ($110$ уникальных путей дерева Берггрена, $339$ строк матрицы), $r=1\dots 100$ ($T=249, N=855$) и $r=1\dots 120$ ($120$ классов, $N=1098, T=311$). Подфазы `M5-S1`, `M5-S2` и `M5-S3` прошли проверки (11/11 наборов `npm test`, `tsc --noEmit`, `npm run build`, `SCAN_CLEAN`) и независимую приёмку, сформировав **`M5 — ACCEPTED & FROZEN BASELINE`** ([`docs/architecture/M5_FINAL_ACCEPTANCE_AND_FREEZE.md`](docs/architecture/M5_FINAL_ACCEPTANCE_AND_FREEZE.md)). *(Примечание: погрупповая разбивка по $\omega^*$ на $r = 1\dots 120$ сохраняет статус Experimental Verification Target и выводится в тесте диагностически.)*
- **Документация уровня M4–M5:**
  - Архитектура и границы: [`docs/architecture/SYSTEM_ARCHITECTURE.md`](docs/architecture/SYSTEM_ARCHITECTURE.md), [`docs/architecture/MODULE_BOUNDARIES.md`](docs/architecture/MODULE_BOUNDARIES.md)
  - Математическая спецификация и API M4: [`docs/mathematics/M4_MATHEMATICAL_SPECIFICATION.md`](docs/mathematics/M4_MATHEMATICAL_SPECIFICATION.md), [`docs/architecture/M4_API_REFERENCE.md`](docs/architecture/M4_API_REFERENCE.md)
  - Контрольная точка заморозки M5, API и проект S3: [`docs/architecture/M5_FINAL_ACCEPTANCE_AND_FREEZE.md`](docs/architecture/M5_FINAL_ACCEPTANCE_AND_FREEZE.md), [`docs/architecture/M5_API_REFERENCE.md`](docs/architecture/M5_API_REFERENCE.md), [`docs/architecture/M5_S3_RANGE_CATALOG_DESIGN.md`](docs/architecture/M5_S3_RANGE_CATALOG_DESIGN.md), [`M5_IMPLEMENTATION_BLUEPRINT.md`](M5_IMPLEMENTATION_BLUEPRINT.md)
  - Тесты и статус реализации: [`docs/development/IMPLEMENTATION_STATUS.md`](docs/development/IMPLEMENTATION_STATUS.md), [`docs/development/M4_VERIFICATION_AND_TESTS.md`](docs/development/M4_VERIFICATION_AND_TESTS.md), [`M4_STRUCTURAL_FACETS_FINAL.md`](M4_STRUCTURAL_FACETS_FINAL.md)

---

## 7. Лицензия
**Статус лицензии: ОЖИДАЕТ РЕШЕНИЯ**  
*Требуется явное подтверждение автора для выбора open-source лицензии (например, MIT).*
