# Лаб 15 — Git workflow, PR review, CI

- **Овог нэр:** Ө.Манлайбаяр
- **Оюутны код:** B222270080
- **GitHub:** manlaibayar1230
- **Хувилбар:** ганцаарчилсан (хамтрагчгүй, Required approvals = 0; review-г AI туслахын тусламжтай хийсэн — `review-ai.md`)

```text
openjdk version "17.0.21.0.2" 2026-10-22 LTS
OpenJDK Runtime Environment Microsoft-15779939 (build 17.0.21.0.2+1-LTS)
OpenJDK 64-Bit Server VM Microsoft-15779939 (build 17.0.21.0.2+1-LTS, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: C:\tools\apache-maven-3.9.9
Java version: 17.0.21.0.2, vendor: Microsoft, runtime: C:\Program Files\Microsoft\jdk-17.0.21.21-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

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

Ruleset `protect-main` (Settings → Rules → Rulesets), Target: default branch (`main`), Enforcement: **Active**:

| Тохиргоо | Утга |
|----------|------|
| Require a pull request before merging | ✅ (Required approvals: 0 — ганцаараа) |
| Require status checks to pass | ✅ `build` |
| Require branches to be up to date before merging | ✅ |
| Block force pushes | ✅ |
| Restrict deletions | ✅ |
| Bypass list | хоосон |

main руу шууд push хийхэд татгалзсан гаралт (`results/direct-push-rejected.txt`):

```text
error: GH013: Repository rule violations found for refs/heads/main.
- Changes must be made through a pull request.
- Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2-3: PR #1 — multiply, divide

PR: https://github.com/manlaibayar1230/lab15-sqat/pull/1 (squash and merge, CI ногоон)

Review-г `review-checklist.md`-ийн 6 чиглэлээр AI туслахаар (Claude) хийлгэж, 4 олдворыг Files changed дээр тухайн мөрөнд inline сэтгэгдэл болгон бичсэн. Олдвор бүрт thread дотор хариулсан; зассан 2 олдвор `97a3b6a` commit-оор PR-д нэмэгдсэн.

| # | Олдвор (мөр) | Checklist-ийн чиглэл | Авторын хариу |
|---|--------------|----------------------|---------------|
| 1 | `multiply(Integer.MAX_VALUE, 2)` чимээгүй overflow болж `-2` буцаана (`Calculator.java:23`) | 1. Зөв байдал (BVA) | **Зассан** — `Math.multiplyExact`, `multiplyOverflowThrows` тест |
| 2 | `divide(Integer.MIN_VALUE, -1)` нь `Integer.MIN_VALUE` буцаана (`Calculator.java:35`) | 1. Зөв байдал (BVA) | **Зассан** — тодорхой шалгалт + `ArithmeticException`, `divideMinValueByMinusOneThrows` тест (JDK 17-д `Math.divideExact` байхгүй) |
| 3 | Нэг тестэд хоёр `assertEquals` (`CalculatorTest.java:45`) | 2. Тестүүд | **Няцаасан** — нэг эквивалент ангийн хоёр тал; JUnit мөрөөр нь заана, худал дохио |
| 4 | Алдааны мессеж хоёр газар хатуу бичигдсэн (`CalculatorTest.java:75`) | 3. Уншигдах байдал | **Няцаасан** — тестэд үгчлэн бичих нь мессежийн санамсаргүй өөрчлөлтийг барина; шаардлагагүй public тогтмол нэмэхгүй |

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

PR: https://github.com/manlaibayar1230/lab15-sqat/pull/2 (merge commit-оор merge хийсэн тул 3 commit нь main-ийн түүхэнд ч үлдсэн)

| Commit | CI | Унасан хаалга | Локал лог |
|--------|----|---------------|-----------|
| `7adcead` feat: percent (deliberately bad) | ❌ [run](https://github.com/manlaibayar1230/lab15-sqat/actions/runs/50011380971) | Checkstyle | `results/pr2-1-checkstyle.txt` |
| `15fa773` style: fix percentOf naming, braces and operator spacing | ❌ [run](https://github.com/manlaibayar1230/lab15-sqat/actions/runs/50011500008) | JaCoCo | `results/pr2-2-coverage.txt` |
| `87ac7ab` test: cover percentOf including b == 0 branch | ✅ [run](https://github.com/manlaibayar1230/lab15-sqat/actions/runs/50011646598) | — | `results/pr2-3-green.txt` |

**1-р commit — Checkstyle (6 зөрчил):**

```text
Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations.
```

**2-р commit — JaCoCo:**

```text
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Заавар дээр 0.70 гэж байсан ч PR #1-ийн review-гийн дараа overflow-ын шалгалт, тестүүд (бүрэн хамрагдсан мөрүүд) нэмэгдсэн тул хувь 0.75 гарсан — хаалга ямар ч байсан унасан.

**3-р commit — ногоон:** `You have 0 Checkstyle violations.`, `Tests run: 15, Failures: 0`, `All coverage checks have been met.`, `BUILD SUCCESS`.

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий lifecycle нь үе шатуудыг дарааллаар нь (validate → compile → test → package → verify) гүйцэтгэдэг бөгөөд аль нэг үе шат унавал дараагийнх нь огт ажиллахгүй. `pom.xml`-д Checkstyle-ийн `check` goal нь `validate` үе шатанд, JaCoCo-гийн `report`/`check` нь `verify` үе шатанд холбогдсон. Тиймээс 1-р commit дээр build хамгийн эхний `validate` дээр зогсож, тест ч, хамралт ч ажиллаагүй. Хэв маягийг зассаны дараа л build `test`, `verify` хүртэл явж 3-р хаалга ил гарсан — алдаанууд нэг дор биш, давхарга давхаргаар илэрдэг.

## Дүгнэлт

Review нь CI-ийн огт барьж чадахгүй зүйлийг олсон: `multiply`, `divide`-ийн int overflow нь Checkstyle-ийн дүрэм зөрчөөгүй, тестүүд бүгд ногоон, хамралт 80%-иас дээш байсан ч буруу үр дүн буцаадаг бодит алдаа байв. Мөн `percentOf(5, 0) == 0` нь "0%"-оос ялгагдахгүй гэсэн дизайны асуултыг зөвхөн хүн (эсвэл AI) тавьж чадна — CI зөвхөн тодорхойлолт бичигдсэн эсэхийг биш, зөв эсэхийг мэдэхгүй. Эсрэгээрээ CI нь хүн review дээр амархан алгасдаг механик зүйлсийг — `Percent_Of` нэр, `{}`-гүй if, операторын зай, тестгүй 3 мөрийг — нэг ч алдаагүй, секундын дотор барьж, merge-ийг түгжсэн. Ингэснээр review хийх хүн хэв маяг биш, логик дээр анхаарлаа төвлөрүүлэх боломжтой болдог. PR #1 ~60 мөр, PR #2 ~30 мөр байсан тул review хэдхэн минутад дуусч, засвар push хийгдэхэд CI 10-20 секундэд дахин баталгаажуулсан — "жижиг PR, түргэн эргэлт" зарчим практикт ажиллаж байгааг харлаа. Хамгаалагдсан main нь өөрийгөө ч дүрмээс гаргахгүй (bypass хоосон) тул шууд push хийх уруу таталтыг бүр мөсөн хаадаг. AI-ийн 4 олдвороос 2 нь (50%) худал дохио/хүлээн зөвшөөрөгдөөгүй байсан нь Лекц 15-ын ~25%-иас өндөр, гэхдээ хамгийн чухал 2 олдвор нь бодит байсан тул олдвор бүрийг шүүж шийдвэр гаргах хүний оролцоо зайлшгүй. Энэ процессыг (feature branch → PR → review → ногоон CI → merge) курсын төслүүддээ, ялангуяа багаар ажиллахдаа заавал хэрэглэнэ.
