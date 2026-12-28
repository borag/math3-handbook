---
title: Testin cevapları
source: content/P5-information-theory/99-back/01-p5-answers.md
source_hash: "45873e2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:p5-are-you-ready kısmındaki testin cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten, önceki bir kitaptaki kısım verilir. Bir soruyu yanlış yaptıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Satırları ve sütunları toplayın. $X$'in dağılımı $(0.5, 0.5)$, $Y$'nin dağılımı $(0.35, 0.35, 0.3)$'tür. $Y = 2$ verildiğinde $X$'in dağılımı $\left(\frac{0.1}{0.35}, \frac{0.25}{0.35}\right) = \left(\frac27, \frac57\right)$'dir. Değişkenler bağımsız değildir, çünkü $0.3 \ne 0.5 \cdot 0.35 = 0.175$'tir. (P1, Kısım 7.2, 7.3 ve 8.1.)
2. Birinci ortalama $\frac12 \cdot 2 + \frac14 \cdot 4 + \frac14 \cdot 4 = 3$, yani harflerin sayısıdır. İkincisi $\frac12 \cdot 1 + \frac14 \cdot 2 + \frac14 \cdot 2 = 1.5$'tir. Yalnızca $X$'in dağılımına ve fonksiyona ihtiyacınız vardır, yeni değişkenin dağılımına değil. (P1, Kısım 4.4.)
3. $\mathbb{E} \ln X = \frac12 \ln 3 \approx 0.549$ ve $\ln \mathbb{E} X = \ln 2 \approx 0.693$'tür. Jensen eşitsizliği gereğince $\ln \mathbb{E} X$ hiçbir zaman küçük olan değildir, çünkü $\ln$ içbükeydir. Ancak ve ancak $X$ bir değeri 1 olasılıkla alıyorsa eşittirler, çünkü $\ln$ kesin içbükeydir. (P1, Kısım 4.7.)
4. Ortalama 100, varyans $1000 \cdot 0.1 \cdot 0.9 = 90$'dır. Chebyshev $\frac{90}{900} = 0.1$, Hoeffding $2 e^{-2 \cdot 900 / 1000} = 2 e^{-1.8} \approx 0.331$ verir. 30 yerine 100 için Chebyshev $0.009$, Hoeffding $2 e^{-20} \approx 4 \cdot 10^{-9}$ verir. Demek ki ikinci sınır yalnızca büyük sapmalar için kazanır. (P1, Kısım 4.6, 5.1 ve 10.3.)
5. Bir birleşimin olasılığı en çok olasılıkların toplamıdır, demek ki en çok $2^{20} \cdot 2^{-30} = 2^{-10} < 0.001$'dir. Olaylar birbirine herhangi bir biçimde bağlı olabilir. (P1, Kısım 1.4.)
6. $\mathbb{E} f(X_1)$'e yakınsarlar; zayıf yasa gereğince olasılıkta, güçlü yasa gereğince 1 olasılıkla. $\mathbb{P}(A_n)$ olasılıklarının toplamı sonludur, demek ki Borel ve Cantelli'nin birinci lemması gereğince olasılık 0'dır. (P1, Kısım 2.5, 10.2 ve 10.4.)
7. $N = k$ verildiğinde turaların ortalama sayısı $\frac{k}{2}$'dir. Kule kuralı gereğince ortalama $\mathbb{E} \frac{N}{2} = \frac{3.5}{2} = 1.75$'tir. (P1, Kısım 8.3.)
8. Süreklilik düzeltmesiyle $\frac{115.5 - 100}{\sqrt{90}} \approx 1.63$'tür. Demek ki olasılık yaklaşık 0.948'dir. Kesin değer 0.947'dir. (P1, Kısım 11.7.)
9. $X + Z$ normaldir, ortalaması 0, varyansı $P + N$'dir. Yoğunluğu $\frac{1}{\sqrt{2 \pi (P + N)}} e^{-x^2 / (2(P + N))}$'dir. Ortalama 0 olduğundan karenin ortalaması $P + N$ varyansıdır. (P1, Kısım 6.3 ve 7.4.)
10. Durağan bir $(a, 1 - a)$ dağılımı için $0.1 a = 0.4 (1 - a)$'dır, demek ki dağılım $(0.8, 0.2)$'dir. Ergodik teorem gereğince zincir zamanın 0.8 parçasında durum 1'dedir ve o zaman 0.1 olasılıkla durum 2'ye geçer. Demek ki oran 0.08'dir. (P1, Kısım 12.6 ve 12.8.)
11. $f''(t) = \frac1t > 0$'dır, demek ki $f$ dışbükeydir. $\frac{\ln t}{1/t}$ için L'Hôpital kuralı gereğince limit 0'dır. $t - 1 - \ln t$ fonksiyonunun türevi $1 - \frac1t$'dir; $t < 1$ için negatif, $t > 1$ için pozitiftir. Demek ki tek minimumu $t = 1$'dedir ve oradaki değeri 0'dır. (N1, Kısım 8.4, 8.6 ve 8.7.)
12. $k \, 2^{-k}$'yi $k$ terimli $2^{-k} + \dots + 2^{-k}$ olarak yazın ve terimleri $j \le k$ ile sayın. Seriyi $k = K$'de durdurun; böylece toplam sonlu olur ve her sıraya izin vardır. Sabit bir $j$ için $k$ üzerinden $j$'den $K$'ye toplam $2^{-(j - 1)} - 2^{-K}$'dir. Bu sayıların $j \le K$ üzerinden toplamı $2 - 2 \cdot 2^{-K} - K \, 2^{-K}$'dir ve bu 2'ye yakınsar. (N1, Kısım 2.6 ve 4.1.)
13. $\Delta$, $\mathbb{R}^3$'te kapalı ve sınırlıdır, demek ki kompakttır ve kompakt bir küme üzerinde sürekli bir fonksiyon en büyük değerine ulaşır. $p_i > 0$ için bu geçerli değildir. $p_1$ fonksiyonunun 1'e istediğiniz kadar yakın değerleri vardır ve hiçbir zaman 1'e ulaşmaz. (N3, Kısım 4.5 ve 5.4.)
14. $g$, $[0, 1]$ üzerinde süreklidir; Soru 11 gereğince 0'da da süreklidir. Bu aralık kompakttır, demek ki $g$ düzgün süreklidir. Bir Lipschitz dönüşümü değildir, çünkü $\frac{g(t) - g(0)}{t} = -\ln t$ ifadesinin 0 yakınında üst sınırı yoktur. (N3, Kısım 5.5.)
15. 18 tane vardır. Biri boştur, 6 tanesinin bir, 9 tanesinin iki, 2 tanesinin üç köşesi vardır. Her biri ayrıtları birer atlayarak alan 2 mükemmel eşleme vardır. Çizge iki parçalıdır, çünkü köşeler döngü boyunca sırayla iki renk alır. (D1, Kısım 9.4, 12.1 ve 13.1.)
