---
title: Özet
source: content/P2-statistics/01-descriptive-statistics/summary.md
source_hash: "1ca78087"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $x_1, \ldots, x_n$ verileri, bilinmeyen bir $F$ dağılım fonksiyonundan alınmış $X_1, \ldots, X_n$ b.a.d. örnekleminin değerleridir (@def:desc-iid-sample). O hâlde verinin her özeti bir rastgele değişkendir.
- Ortalama kare sapmaların toplamını en küçük yapar, ortanca ise mutlak sapmaların toplamını en küçük yapar (@prop:desc-mean-minimizes, @prop:desc-median-minimizes). Kırpılmış ortalama her uçtan $\lfloor \alpha n \rfloor$ değeri çıkarır (@def:desc-trimmed-mean). Tek bir aşırı değer ortalamayı istediğimiz kadar uzağa götürebilir, ama ortancayı ve kırpılmış ortalamayı götüremez.
- Örneklem varyansı $S_n^2$, kare sapmaların toplamını $n - 1$'e böler (@def:desc-sample-variance, @prop:desc-variance-identity). Welford güncellemesi onu, ders kitabı formülünün yol açtığı basamak kaybı olmadan tek geçişte hesaplar (@alg:desc-welford). MAD, değerlerin ortancaya uzaklıklarının ortancasıdır ve normal veri için $1.4826 \cdot \operatorname{MAD}$ değeri $\sigma$'yı kestirir (@def:desc-mad).
- Sıra istatistikleri, sıralanmış örneklemdir (@def:desc-order-statistics). $X_{(k)}$'nın dağılımı bir binom sayımından gelir: en az $k$ değer en çok $x$ ise $X_{(k)} \le x$ olur (@prop:desc-order-statistic-cdf). Düzgün bir örneklem için $X_{(k)}$, $k$ ve $n + 1 - k$ parametreli beta dağılımına sahiptir.
- $p$ mertebesinden örneklem kantili $X_{(\lceil np \rceil)}$ değeridir (@def:desc-sample-quantile). Programlar başka kurallar kullanır; bunlar en çok, komşu iki değer arasındaki aşağı yukarı bir boşluk kadar farklıdır. Kutu grafiği, beş sayı özetini $1.5 (Q_3 - Q_1)$ uzaklığındaki sınırlarla çizer.
- Ampirik dağılım fonksiyonu $F_n$, her değere $\frac1n$ kütle verir (@def:desc-ecdf). $n F_n(x)$ binom dağılımlıdır, bu yüzden $F_n(x)$'in beklenen değeri $F(x)$, varyansı $\frac{F(x)(1 - F(x))}{n}$ olur ve $F_n(x)$, $F(x)$'e hemen hemen kesin yakınsar (@prop:desc-ecdf-moments, @thm:desc-ecdf-pointwise).
- Glivenko-Cantelli teoremi: her $F$ için hemen hemen kesin olarak $D_n = \sup_x \lvert F_n(x) - F(x) \rvert \to 0$ (@thm:desc-glivenko-cantelli). $\mathbb{P}(D_n > \varepsilon) \le 2e^{-2n\varepsilon^2}$ DKW eşitsizliği, $F$'nin tamamını en az $1 - \alpha$ olasılıkla içeren, yarı genişliği $\sqrt{\ln(2/\alpha)/(2n)}$ olan bir bant verir (@thm:desc-dkw).
- Histogram bir yoğunluğu, aralık genişliğiyle artan bir yanlılık ve genişlik küçüldükçe artan bir varyansla kestirir. Çekirdek yoğunluk kestirimi $\hat{f}_h$, genişliği $h$ olan $n$ tümseğin ortalamasıdır ve bir yoğunluktur (@def:desc-kde, @prop:desc-kde-density). En iyi bant genişliği $n^{-1/5}$ gibi küçülür ve Silverman kuralı $0.9 \min(s, \frac{Q_3 - Q_1}{1.34}) \, n^{-1/5}$ sık kullanılan bir ilk seçimdir (@alg:desc-kde).
- Kantil-kantil grafiği, sıralanmış veriyi $p_k = \frac{k - 1/2}{n}$ noktalarında bir model dağılımın kantillerine karşı çizer. Bir doğru, verinin bir konum-ölçek ailesine uyduğunu gösterir; eğriler ise çarpıklığı ve ağır kuyrukları gösterir.
- Değer çiftleri için örneklem kovaryansı ve korelasyon katsayısı $r$ yalnızca doğrusal bir eğilimi ölçer. Anscombe'un dört veri kümesi ve $y = x^2$ parabolü, bir korelasyonun her zaman bir serpilme grafiğiyle birlikte verilmesi gerektiğini gösterir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_n^2$ | ilk $n$ değişkenin, böleni $n - 1$ olan örneklem varyansı | @sec:desc-summaries |
| $\hat{\sigma}_n^2$ | örneklemin böleni $n$ olan varyansı | @sec:desc-summaries |
| $\operatorname{MAD}$ | verinin ortanca mutlak sapması | @sec:desc-summaries |
| $X_{(k)}$ | bir örneklemin $k$-inci sıra istatistiği | @sec:desc-order |
| $F_n$ | bir örneklemin ilk $n$ değerinin ampirik dağılım fonksiyonu | @sec:desc-ecdf |
| $D_n$ | ampirik dağılım fonksiyonu ile gerçek dağılım fonksiyonu arasındaki en büyük uzaklık $\sup_x \lvert F_n(x) - F(x) \rvert$ | @sec:desc-glivenko |
| $\hat{f}_h$ | bant genişliği $h$ olan çekirdek yoğunluk kestirimi | @sec:desc-density |
