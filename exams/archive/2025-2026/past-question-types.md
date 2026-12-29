# Geçmiş Yıllarda Sorulan Sınav Soruları

### 1. Tasarım Prensipleri ve Patern İlişkisi (Diyagram & Açıklama)
Hoca, bir patern verip onun desteklediği prensipleri sorabilir veya tam tersini yapabilir.
*   **Soru:** Iterator Pattern tarafından desteklenen iki kuvvetli tasarım prensibi vardır (Single Responsibility & Loose Coupling).
    *   Iterator Pattern'in **UML diyagramını** çizin.
    *   Bu paternin bahsi geçen iki prensibi **nasıl desteklediğini** açıklayın.
*   **Soru:** Bir tasarım prensibi verip (örn. **Open-Closed Principle**), bunu kullanan bir patern söyleyin (örn. **Strategy Pattern**) ve **nasıl kullandığını** açıklayın.
    *   *Puanlama:* Paterni bilmek 1 puan, açıklaması 3 puan.

### 2. Tanımlar ve Kısa Cevaplar
Bu bölümde kavramsal bilgiler test ediliyor.
*   **Soru:** "Design Pattern" (Tasarım Örüntüsü) nedir?
    *   *Beklenen Cevap:* "Solution to a recurring problem in a context." (Sadece "Solution" demek yeterli değil).
*   **Soru:** Patern katalogları nasıl bölümlenir (partition edilir)?
    *   *Beklenen Cevap:* Object/Class ayrımı ve Creational / Behavioral / Structural kategorileri.
*   **Soru:** Aşağıdaki kavramları kısaca açıklayın:
    *   **Refactoring** nedir?
    *   **Anti-pattern** nedir?
*   **Soru:** **Matching (Eşleştirme):** Patern tanımları verilip yanına isimlerinin yazılması (veya tam tersi).

### 3. Karşılaştırma Soruları
Benzer paternlerin veya kavramların farkları soruluyor.
*   **Soru:** **Adapter**, **Decorator** ve **Facade** paternleri birbirine ne açılardan benzer, ne açılardan farklıdır?
*   **Soru:** **Strategy** ve **State** paternleri arasındaki ilişkiyi açıklayın.
*   **Soru:** Ne zaman **Interface**, ne zaman **Abstract Class** kullanılır?
    *   *İpucu:* Ortak metod implementasyonu varsa *Abstract Class*; tüm alt sınıflar metodları farklı implemente edecekse *Interface*.

### 4. Kod Analizi ve SOLID Prensipleri
Hoca sıfırdan uzun kod yazdırmıyor ancak verilen kod üzerinde analiz veya boşluk doldurma istiyor.
*   **Soru (Liskov Substitution Principle):** Verilen bir kod parçası (örn. bir `Car` sınıfı) üzerinden belirli noktalarda prensibin ihlal edilip edilmediğinin sorulması.
    *   *Cevaplama:* "İhlal edilmiyor" demek yeterli; ancak "Ediliyor" ise nedenini açıklamak gerekir.
*   **Soru (Singleton):** Verilen bir sınıfı **Singleton**'a dönüştürün veya `getInstance` metodunun içini doldurun.
    *   *Ek:* Bu metodu **senkronize** etmeniz gerekirse nasıl yaparsınız? (Performans sorunu yoksa *method synchronization*, performans ve kaynak sorunu varsa *Double-Check Locking*).
*   **Soru (Command):** `execute` ve `undo` metodlarını yazın. `redo` işlemi nasıl yapılır?
*   **Genel:** Verilen bir kodun hatasını bulma veya boşluk doldurma.

### 5. Senaryo Bazlı Tasarım Soruları
Bir durum anlatılıp uygun paternlerin seçilmesi isteniyor.

*   **Örnek Senaryo (Recommender System):**
    *   *Senaryo:* Müşterilerin film beğenilerini tahmin eden bir sistem tasarlanacak. Sistem şunları yapmalı:
        1.  Müşteriler arası benzerliği hesapla (Farklı metrikler olabilir).
        2.  En benzer kullanıcıları bul.
        3.  Bir tahmin (prediction) sun (Algoritma adımları belli).
    *   **Soru:** Hangi patern(leri) kullanırsınız ve neden?
    *   **Beklenen Cevap:**
        *   Benzerlik hesaplama algoritmaları değişebileceği için: **Strategy Pattern**.
        *   Algoritmanın iskeleti (benzerleri bul -> ortalamasını al -> sun) sabit ama içi değişebileceği için: **Template Method Pattern**.

---

### Sınav İçin Genel İpuçları
*   **Kod Yazma:** Sıfırdan patern kodu yazdırılmaz, ancak 3-5 satırlık kritik metodlar (Singleton getInstance, Command execute vb.) sorulabilir.
*   **Diyagram:** UML diyagramı çizmeyi bilmek (özellikle ilişkileri göstermek) önemli.
*   **Neden-Sonuç:** Sadece paterni bilmek yetmiyor; "Neden bu paterni seçtin?", "Hangi prensibi sağlıyor?" sorularının cevabı puan getiriyor.
