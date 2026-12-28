---
title: Hesaplama
source: content/C7-combinatorial-optimization/04-flows-cuts/09-fcut-computing.md
source_hash: "d353ed05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değeri 3 olan bir akış ile kapasitesi 3 olan bir kesim birbirini ispatlar. `examples/C7/flows` paketi böyle ikililer döndürür ve küçük fonksiyonlar bunları kontrol eder: en büyük değer için bir akış ile bir kesimi, en küçük maliyet için bir akış ile fiyatları. Bütün sayılar tam sayıdır.

| problem | sertifika | adımlar |
| --- | --- | --- |
| en büyük akış, itme ve yeniden etiketleme | bir kesim | $O(n^2 m)$ |
| değeri $k$ olan en ucuz akış | fiyatlar | $O(k(n^2 + m))$, tam sayı veriler |
| en ucuz akış, en küçük ortalamalar | fiyatlar | $O(n^2 m^3 \log n)$ |
| Gomory-Hu ağacı | $n - 1$ akış | $n - 1$ akış |
| global en küçük kesim | bir köşeden $n - 1$ akış, ama bu algoritma onları yapmaz | $O(n^3)$ |

Son satır için testler, küçük rastgele çizgelerin bütün kesimlerinin bir listesiyle karşılaştırma yapar.

## İtme ve yeniden etiketleme ile Dinitz

Sınırlar gerçek çalışmalarla karşılaştırıldığında nasıldır? Bir programın artık ağın bir yayına kaç kez baktığını sayıyoruz. *Rastgele ağlarda* her köşeden beş yay çıkar. *Izgaraların* $k$ satırı ve $k$ sütunu, sağa, yukarı ve aşağı yayları vardır ve ilk sütundan sonuncuya götürürler. Kapasiteler 1'den 100'e kadar rastgeledir. Her sayı on ağ üzerinden toplamdır.

| ağ | köşe | Dinitz | ilk giren ilk çıkar | en yüksek | en yüksek, gedikler |
| --- | --- | --- | --- | --- | --- |
| rastgele | 102 | 75977 | 436741 | 430644 | 58131 |
| rastgele | 198 | 161733 | 6726362 | 6698917 | 160709 |
| rastgele | 402 | 322881 | 18597587 | 18520774 | 360385 |
| ızgara | 102 | 110415 | 202561 | 178181 | 35310 |
| ızgara | 198 | 277203 | 1493563 | 1607523 | 122957 |
| ızgara | 402 | 933259 | 3992700 | 4155252 | 256831 |

Bütün sayılar $n^2 m$'nin çok altındadır. Gedik kuralı olmadan itme ve yeniden etiketleme, en yüksek köşe için sınırı daha iyi olduğu hâlde, Dinitz'e her yerde yenilir. $t$'ye ulaşamayan su $n$ yüksekliğine adım adım tırmanır. Gedik kuralıyla ızgaralarda kazanır ve rastgele ağlarda ikisi yaklaşık olarak eşittir. *En kötü durum için bir sınır, sizin verilerinizde hangi programın daha hızlı olduğunu söylemez.* En yüksek köşenin aranması sayılmamıştır.

## Bir ağaç ve birçok çalışma

En çok dokuz köşeli 100 rastgele çizgede testler, her çifti ve kesimlerin ağacının her ayrıtını bütün kesimlerin listesiyle karşılaştırır.

Daraltma için haritada 100 000 çalışma yaptık. D, F, G çevresindeki en iyi kesim 27 518 kez, yani çalışmaların $\%27.5$'inde çıktı. @thm:fcut-karger teoreminin sınırı $1/28$, yani $\%3.6$'dır. Sekiz köşeli döngüde @ex:fcut-cycle-cuts gereğince sınır kesindir. Orada sabit bir kesim 3519 kez çıktı ve $100\,000/28$ yaklaşık 3571'dir.

## Neredeyse doğrusal zaman

Bu bölümün bütün sınırları $n^2 m$ gibi çarpımlardır ve girdinin büyüklüğünün çok üstündedir. 2022'de Chen, Kyng, Liu, Peng, Probst Gutenberg ve Sachdeva, bir en büyük akışı, ayrıca bir en küçük maliyetli akışı, $m^{1 + o(1)}$ adımda kesin olarak bulan bir algoritma verdi [@chen2022; @chen2025]. Talepler, maliyetler ve kapasiteler, ağın büyüklüğünde bir polinomla sınırlı tam sayılar olmalıdır ve algoritma rastgele seçimler kullanır. Rastgele seçimsiz bir sürüm 2023'te geldi [@vandenbrand2023]. Bunu ifade ediyoruz ve hiçbir yerde kullanmıyoruz. @sec:fcut-mean-cycle kısmındaki gibi, akış birçok iyi döngüden kurulur ve bir veri yapısı her birini ortalama $m^{o(1)}$ adımda bulur.

::: check chk:fcut-computing
1. Bir program maliyetli bir akış döndürüyor, ama fiyat döndürmüyor. Test için fiyatları nasıl bulabilirsiniz ve bunun maliyeti nedir?
2. 402 köşeli ızgarada Dinitz, en yüksek köşeyle ve gediklerle çalışan itme ve yeniden etiketlemenin kaç katı kadar yaya bakar?
3. Bir denetleyici, bir en büyük akışı kabul etmek için hangi iki sayıyı karşılaştırmalıdır?
:::
