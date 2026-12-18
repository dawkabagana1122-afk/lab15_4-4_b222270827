# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Д. Алтанбагана (D. Altanbagana)
- **Оюутны код:** b222270827
- **GitHub:** dawkabagana1122-afk
- **Хувилбар:** ганцаарчилсан (хамтрагчгүй) — review-ийг өөрөө + AI туслахаар хийсэн ([review-ai.md](review-ai.md))

### Орчин (`results/versions.txt`)

```
openjdk version "26.0.1" 2026-04-21
OpenJDK Runtime Environment (build 26.0.1+8-34)
OpenJDK 64-Bit Server VM (build 26.0.1+8-34, mixed mode, sharing)
Apache Maven 3.10.1 (3afd8084b5629f80b97750906a719879ed4cd283)
Maven home: /opt/homebrew/Cellar/maven/3.10.1/libexec
Java version: 27.0.1.1, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/27.0.1.1/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "mac os x", version: "26.7.3", arch: "aarch64", family: "mac"
```

Локал машин дээр JDK 26/27 (Homebrew), CI дээр Temurin JDK 17 (`ci.yml`) ажилласан; хоёр орчинд ижил үр дүн гарсан.

---

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI.

## CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** — кодын хэв маяг (`checkstyle.xml`), зөрчил байвал шууд улаан
2. **Surefire** — нэгжийн тестүүд, нэг ч тест унавал улаан
3. **JaCoCo** — шугамын хамралт **80%-иас доош** бол улаан

## Локал ажиллуулах

```bash
mvn verify
```

## Ажлын урсгал

Шууд `main`-д push хийхгүй! Feature branch -> PR -> review -> CI ногоон -> merge.
Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.

## Review

PR бүрийг `review-checklist.md`-ээр шалгана.

---

# Тайлан

## Хэсэг 1: Хамгаалагдсан main

Репог PUBLIC болгож (private репод үнэгүй эрхээр ruleset ажилладаггүй), `protect-main` нэртэй ruleset үүсгэсэн:

| Тохиргоо | Утга |
|---|---|
| Target | default branch (`main`) |
| Enforcement | Active |
| Require a pull request before merging | ✅, Required approvals = 0 (ганцаараа) |
| Require status checks to pass | ✅ `build` |
| Require branches to be up to date | ✅ |
| Block force pushes | ✅ |
| Restrict deletions | ✅ |
| Bypass list | хоосон |

`main` руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

Тэмдэглэл: PR #1 ruleset идэвхжүүлэхээс өмнө merge хийгдсэн. Түүнээс хойшхи бүх өөрчлөлт (PR #2–#4) зөвхөн PR + ногоон `build`-ээр орсон.

## Хэсэг 2–3: PR #1 ба review

- PR #1 — multiply, divide: https://github.com/dawkabagana1122-afk/lab15_4-4_b222270827/pull/1
- PR #2 — review-ийн засвар + Хэсэг 1-ийн results: https://github.com/dawkabagana1122-afk/lab15_4-4_b222270827/pull/2

PR #1 merge хийгдсэний дараа review-ийн олдворуудыг засахын тулд PR #2 нээсэн; иймээс удирдамжийн «PR #2 (percent)» нь GitHub дээр **PR #3** болсон.

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| PR #1, `Calculator.java:23` — `multiply(Integer.MAX_VALUE, 2)` overflow болж буруу утга чимээгүй буцна | 1. Correctness (BVA) | Зассан — `Math.multiplyExact`, `multiplyOverflowThrows` тест (PR #2) |
| PR #1, `Calculator.java:35` — `divide(Integer.MIN_VALUE, -1)` overflow | 1. Correctness (BVA) | Зассан — гараар шалгаж `ArithmeticException`, `divideMinValueByMinusOneThrows` тест (PR #2) |
| PR #3, `Calculator.java:49` — `b == 0` үед 0 буцаадаг нь `divide`-ийн exception-тэй зөрнө | 1. Correctness / 5. Design | Няцаасан — удирдамж `b == 0 → 0`-ийг шууд тодорхойлсон, Javadoc-д бичсэн; API нэгтгэлийг ирээдүйд |
| PR #3, `CalculatorTest.java:107` — `percentOf(a, a) == 100`, `a > b` хязгаарын тест байхгүй | 2. Tests (BVA) | Зассан — `percentOfSameValueIsHundred`, `percentOfAboveHundred` тест |

AI review-ийн бүрэн гаралт, олдвор бүрийн шийдвэр: [review-ai.md](review-ai.md).

## Хэсэг 4: PR #3 — улаан CI-г зориуд үзэх

PR #3 — percentOf: https://github.com/dawkabagana1122-afk/lab15_4-4_b222270827/pull/3

| Commit | CI | Гол мөр | Файл |
|---|---|---|---|
| `feat: percent (deliberately bad)` | 🔴 Checkstyle | `You have 6 Checkstyle violations.` | `results/pr2-1-checkstyle.txt` |
| `style: percentOf-ийн нэр, {} хаалт…` | 🔴 JaCoCo | `lines covered ratio is 0.75, but expected minimum is 0.80` | `results/pr2-2-coverage.txt` |
| `test: percentOf-ийн тестүүд…` | 🟢 | `Tests run: 17` · `All coverage checks have been met.` | — |
| `test: percentOf-ийн хязгаарын утгууд…` (review) | 🟢 | `Tests run: 19` · `All coverage checks have been met.` | `results/pr2-3-green.txt` |

1-р commit-ийн Checkstyle зөрчлүүд:

```
Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
```

2-р commit-ийн JaCoCo:

```
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
```

Хамралт удирдамжийн 0.70 биш 0.75 гарсан нь PR #2-оор `divide`-д overflow-ийн шалгалтын 2 мөр (тестлэгдсэн) нэмэгдсэнтэй холбоотой: 9 хамрагдсан / 12 мөр = 0.75.

**Яагаад эхний логт JaCoCo гараагүй вэ?** `pom.xml`-д Checkstyle-ийн `check` нь `validate` үе шатанд, JaCoCo-гийн `check` нь `verify` үе шатанд холбогдсон. Maven-ий lifecycle нь `validate → compile → test → package → verify` дарааллаар явдаг бөгөөд аль нэг үе шат унавал дараагийнх нь огт ажиллахгүй. Checkstyle хамгийн эхний `validate` дээр BUILD FAILURE өгсөн тул тест ч, JaCoCo ч ажиллаагүй — хаалгуудыг нэг нэгээр нь л харах боломжтой.

## Дүгнэлт

Review-гээр CI барьж чадахгүй зүйлийг олсон: `multiply`, `divide`-ийн `int` overflow нь Checkstyle-д зөв, тестүүд ногоон, хамралт 100% байхад ч буруу хариу чимээгүй буцааж байсан — хязгаарын утгын (BVA) талаар хүн эсвэл AI асуулт тавьсны дараа л илэрсэн. Эсрэгээр CI хүний анзаарахгүй жижиг зүйлсийг механикаар, алдаагүй барьсан: 6 хэв маягийн зөрчил, тестгүй 3 мөрийг хэн ч гараар тоолохгүйгээр merge-ийг түгжсэн. Хамралт өндөр байх нь зөв тест гэсэн үг биш гэдэг нь PR #1-ээс тод харагдсан. AI review хурдан эхний шүүлтүүр болсон ч 5 олдвороос 2 нь худал дохио байсан тул олдвор бүрийг өөрөө шүүх шаардлагатай байв. PR бүр 1–2 файл, 100 хүрэхгүй мөр байсан тул review хэдхэн минутад дуусч, улаан CI-ийн шалтгаан ч шууд ойлгомжтой байсан нь Лекц 15-ын «жижиг PR, түргэн эргэлт» зарчмыг батлав. Хамгаалагдсан main нь «түр зуур шууд push хийчихье» гэсэн уруу таталтыг бүрэн хаадаг тул курсын төслүүддээ ruleset + CI-г эхнээс нь тохируулж хэрэглэнэ.
