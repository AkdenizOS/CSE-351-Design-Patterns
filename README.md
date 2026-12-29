# CSE 351 — Design Patterns

Akdeniz Üniversitesi · Bilgisayar Mühendisliği · 3. Sınıf

**Etkileşimli dersler, simülatörler ve çözümlü çıkmış sınavlar:** [akdenizos.org/lec/cse-351/](https://akdenizos.org/lec/cse-351/)

## Ders planı

| # | Konu | Sınav | Etkileşimli ders | Slaytlar |
|---:|---|---|---|---|
| 1 | OO Temelleri, UML ve Strategy | Vize | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=strategy-pattern) | [00](resources/slides/00-welcome-to-objectville.pdf) · [00](resources/slides/00-uml-diagrams.pdf) · [01](resources/slides/01-strategy-pattern.pdf) |
| 2 | Observer Deseni | Vize | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=observer-pattern) | [02](resources/slides/02-observer-pattern.pdf) |
| 3 | Decorator Deseni | Vize | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=decorator-pattern) | [03](resources/slides/03-decorator-pattern.pdf) |
| 4 | Factory Desenleri ve Dependency Inversion | Vize | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=factory-patterns) | [04](resources/slides/04-factory-patterns.pdf) |
| 5 | Singleton Deseni | Vize | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=singleton-pattern) | [05](resources/slides/05-singleton-pattern.pdf) |
| 6 | Command Deseni | Vize | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=command-pattern) | [06](resources/slides/06-command-pattern.pdf) |
| 7 | Adapter, Facade ve Least Knowledge | Final | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=adapter-and-facade) | [07](resources/slides/07-adapter-and-facade-patterns.pdf) |
| 8 | Template Method ve Hollywood İlkesi | Final | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=template-method) | [08](resources/slides/08-template-method-pattern.pdf) |
| 9 | Iterator ve Composite | Final | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=iterator-and-composite) | [09](resources/slides/09-iterator-and-composite-patterns.pdf) |
| 10 | State Deseni ve Desen Kataloğu | Final | [Dersi aç](https://akdenizos.org/lec/cse-351/?konu=state-and-pattern-catalog) | [10](resources/slides/10-state-pattern.pdf) · [11](resources/slides/11-better-living-with-patterns.pdf) |

- **Soru bankası:** [akdenizos.org/lec/cse-351/?sorular](https://akdenizos.org/lec/cse-351/?sorular)
- **Karışık pratik:** [akdenizos.org/lec/cse-351/?pratik=mixed](https://akdenizos.org/lec/cse-351/?pratik=mixed)
- **Sınav arşivi:** [exams/README.md](exams/README.md)
- **Ders bilgileri ve terimler:** [course-info.md](course-info.md)

## Repo düzeni

```text
README.md        Bu sayfa
course-info.md   Değerlendirme, dönem projesi, ilkeler ve terimler sözlüğü
course.json      Ders sayfasının manifest dosyası
search.json      Otomatik üretilen arama dizini
lessons/         10 etkileşimli ders
exams/           questions.json, soru görselleri (crops/) ve ham sınav arşivi (archive/)
assignments/     Dönem projesi yönergeleri ve örnek projeler
resources/       slides/, books/, code/ (Java örnekleri), notes/, archive/
```

## Java kodları

- [`resources/code/head-first-java/`](resources/code/head-first-java/): kitabın bölüm bölüm örnek kodları
- [`resources/code/design-pattern-exercises/`](resources/code/design-pattern-exercises/): desen alıştırmaları ve küçük projeler
- [`resources/code/pattern-samples/`](resources/code/pattern-samples/) ve [`resources/code/my-examples/`](resources/code/my-examples/): öğrenci örnekleri
