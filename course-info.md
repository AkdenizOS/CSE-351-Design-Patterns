# CSE 351 — Design Patterns · Ders Bilgileri

- **Üniversite / Bölüm:** Akdeniz Üniversitesi · Bilgisayar Mühendisliği (3. sınıf)
- **Öğretim üyesi:** Alper Bilge, PhD
- **Ders saati:** Çarşamba 13:30–17:30, Amfi 3
- **Etkileşimli ders sayfası:** [akdenizos.org/lec/cse-351/](https://akdenizos.org/lec/cse-351/)

Bilgiler [ders tanıtım slaytından](resources/slides/00-course-info.pdf) alınmıştır; saat ve derslik döneme göre değişebilir.

## Değerlendirme

| Bileşen | Ağırlık |
|---|---:|
| Vize | %30 |
| Ödevler ve quizler (dönem projesi ve habersiz quizler dahil) | %30 |
| Final | %40 |

## Dönem projesi (2025 yönergesi)

3 kişilik gruplar, en az 3 tasarım deseni. Teslim: kod + dokümantasyon ve en fazla 10 dakikalık YouTube videosu.

| Ölçüt | Puan |
|---|---:|
| Desenlerin projeye entegrasyonu | 30 |
| Sunum | 30 |
| İşlevsellik | 20 |
| Dokümantasyon | 10 |
| Kod kalitesi | 10 |

Yönergeler: [2025](assignments/term-project/term-project-2025.pdf) · [2021](assignments/term-project/term-project-2021.pdf)

## Müfredat

| # | Konu | Slayt | Ders | Sınav |
|---:|---|---|---|---|
| 1 | OO Temelleri, UML ve Strategy | 00–01 | `strategy-pattern` | Vize |
| 2 | Observer Deseni | 02 | `observer-pattern` | Vize |
| 3 | Decorator Deseni | 03 | `decorator-pattern` | Vize |
| 4 | Factory Desenleri ve Dependency Inversion | 04 | `factory-patterns` | Vize |
| 5 | Singleton Deseni | 05 | `singleton-pattern` | Vize |
| 6 | Command Deseni | 06 | `command-pattern` | Vize |
| 7 | Adapter, Facade ve Least Knowledge | 07 | `adapter-and-facade` | Final |
| 8 | Template Method ve Hollywood İlkesi | 08 | `template-method` | Final |
| 9 | Iterator ve Composite | 09 | `iterator-and-composite` | Final |
| 10 | State Deseni ve Desen Kataloğu | 10–11 | `state-and-pattern-catalog` | Final |

Vize kapsamı 2023 vizesinin konularına göre verilmiştir. Final tüm konuları kapsar.

## Kaynak kitaplar

1. *Head First Design Patterns*: [`resources/books/head-first-design-patterns.pdf`](resources/books/head-first-design-patterns.pdf)
2. Gamma, Helm, Johnson, Vlissides (GoF), *Design Patterns: Elements of Reusable Object-Oriented Software*
3. *Java Design Patterns: A Tutorial*

## Tasarım ilkeleri

| İlke | Bir cümleyle | Örnek desen |
|---|---|---|
| Encapsulate what varies | Değişeni sabit kalandan ayır | Strategy |
| Favor composition over inheritance | HAS-A çoğu zaman IS-A’dan esnektir | Strategy, Decorator |
| Program to an interface, not an implementation | Üst tipe bağlan | Strategy, Factory |
| Strive for loosely coupled designs | Nesneler birbirini az bilsin | Observer |
| Open-Closed | Genişletmeye açık, değiştirmeye kapalı | Decorator |
| Dependency Inversion | Soyutlamalara bağlan | Factory Method |
| Least Knowledge (Law of Demeter) | Yalnız yakın arkadaşlarınla konuş | Facade |
| Hollywood | Sen arama, biz ararız | Template Method |
| Single Responsibility | Değişmek için tek neden | Iterator |

## Terimler sözlüğü

| Terim | Kısa anlamı |
|---|---|
| **Supertype** | Üst tip; arayüz ya da (soyut) sınıf |
| **Delegation** | İşi tutulan başka bir nesneye devretmek |
| **Coupling / Cohesion** | Sınıflar arası bağımlılık / sınıf içi amaç birliği |
| **Receiver / Invoker** | İşi yapan nesne / komutu tetikleyen nesne |
| **Adaptee / Target** | Uyarlanan sınıf / istemcinin beklediği arayüz |
| **Hook** | Alt sınıfın isterse ezdiği, varsayılan gövdeli metot |
| **Aggregate** | Elemanları tutan koleksiyon nesnesi |
| **Transparency** | Yaprak ile bileşime aynı biçimde davranabilme |
| **Null object** | Null yerine kullanılan, hiçbir şey yapmayan nesne |
| **Forces** | Bir problemin hedefi ve kısıtları |
| **Anti-pattern** | Bir problemden kötü bir çözüme gidişin tarifi |
| **Refactoring** | Davranışı değiştirmeden kod düzenini iyileştirmek |
