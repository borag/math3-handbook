---
title: Özet
source: content/D12-algorithms/01-ram-amortized/summary.md
source_hash: "1cd30470"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kelime RAM, $w \geq \log_2 n$ bitlik kelimelerden oluşan bir belleğe sahiptir. Okuma, yazma, aritmetik işlemler, karşılaştırmalar ve atlamaların her biri bir adım maliyetindedir (@def:amz-word-ram). Büyük sayılar bit modelinde sayılır. Sabit çarpanlar modelin ayrıntılarına bağlıdır, bu yüzden maliyetler $O$, $\Omega$ ve $\Theta$ ile belirtilir.
- Bir döngü, değişmez başlangıçta doğruysa, her geçişten sonra korunuyorsa ve sonunda sonucu veriyorsa doğrudur. Bir döngü varyantı, yani bir doğal sayı, her geçişte azalıyorsa döngü durur (@def:amz-variant). Öklid algoritması en çok $2 \lfloor \log_2 b \rfloor + 2$ geçiş yapar (@prop:amz-euclid-variant) ve bayrak algoritması üç rengi $n$ geçişte sıralar (@alg:amz-dutch-flag). Özyinelemeli algoritmalar güçlü tümevarımla ispatlanır.
- En kötü durum maliyeti, belirli bir büyüklükteki girdiler üzerinde en büyük maliyettir (@def:amz-worst-case). Ortalama durum maliyeti ise bu girdiler üzerindeki bir dağılıma göre alınan ortalamadır (@def:amz-average-case).
- İntegraller, monoton fonksiyonların toplamlarını iki taraftan sınırlar (@prop:amz-sum-integral). Bunlar $\ln(n+1) \le H_n \le 1 + \ln n$ ve $\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$ sonuçlarını verir (@prop:amz-log-factorial). İndirgeme bağıntıları bir tahminle ve değişmeyen bir sabitle yapılan tümevarımla çözülür.
- Amortize maliyetler her işlem dizisinin toplam maliyetini sınırlar (@def:amz-amortized-cost). Toplu analiz toplamı doğrudan sınırlar: ikili bir sayacın $n$ kez artırılması $2n - s(n)$ bit çevirir (@thm:amz-counter) ve ikiye katlanan bir diziye $n$ kez ekleme yapmak $3n$ adımdan az tutar (@thm:amz-dynamic-array).
- Muhasebe yöntemi kredileri veri üzerinde saklar ve onları en az 0 tutar. Her ekleme için üç kredi, ikiye katlanan diziyi öder. İki yığıttan yapılmış bir kuyruğun maliyeti, $e$ kez kuyruğa ekleme ve $d$ kez kuyruktan çıkarma için en çok $3e + d$'dir (@prop:amz-two-stack-queue).
- Potansiyel yöntemi, $\Phi(D_0) = 0$ olan bir $\Phi \geq 0$ fonksiyonunu ve $c_i + \Phi(D_i) - \Phi(D_{i-1})$ amortize maliyetini kullanır (@def:amz-potential, @thm:amz-potential-method). $\Phi = \max(2n - c, c/2 - n)$ ile, dolunca ikiye katlanan ve doluluk dörtte birin altına inince yarıya inen bir dizinin her işlemi en çok 3 adıma mal olur (@prop:amz-shrinking-array).
- Beklenen maliyetler rastgele bir girdiden ya da algoritmanın rastgele seçimlerinden gelir. Rastgele bir permütasyonda ortalama $H_n$ rekor vardır (@thm:amz-records). Bu yüzden rastgele sıralı işe alım probleminde, her girdi için ortalama $H_n$ kez işe alım yapılır.
- Lean'de bir maliyet, algoritmanın yanına yazılan bir fonksiyondur. Öklid algoritmasının sonlanması onun varyantıdır, sayacın çevirmeleri `decide` ile kontrol edilir ve `Nat.log` ile `Nat.clog`, $\log_2$'nin taban ve tavan değeridir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Phi(D)$ | bir $D$ veri yapısının potansiyeli; en az 0 olan ve başlangıç durumu için 0 olan bir sayı | @sec:amz-potential |
