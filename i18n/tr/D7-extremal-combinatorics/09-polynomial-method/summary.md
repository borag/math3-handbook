---
title: Özet
source: content/D7-extremal-combinatorics/09-polynomial-method/summary.md
source_hash: "4d27e61f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Cap kümesi, $\mathbb{F}_3^n$ içinde doğru içermeyen bir kümedir. $n \le 6$ için en büyük $c(n)$ büyüklükleri $2, 4, 9, 20, 45, 112$'dir. İlk dördünü ispatladık (@prop:capm-small-caps, @prop:capm-twenty, @exr:capm-dimension-four).
- En yüksek dereceli bir tek terimlisinin katsayısı sıfırdan farklı olan bir polinom, kenarları üslerden büyük olan hiçbir ızgaranın tamamında 0 olmaz (@thm:capm-nullstellensatz). Bu katsayı, ızgaradaki değerlerin ağırlıklı bir toplamıdır.
- $\mathbb{R}^n$ içindeki hiperdüzlemler küpün yalnız bir köşesi dışında bütün köşelerini örtüyorsa, bu hiperdüzlemlerin sayısı en az $n$'dir (@thm:capm-cube-cover).
- $\mathbb{F}_p$ üzerinde sabit terimi olmayan ve derecelerinin toplamı değişken sayısından küçük olan polinomların 0 olmayan bir ortak sıfırı vardır (@thm:capm-chevalley). Bu yüzden ortalama derecesi 4'ün üstünde ve en büyük derecesi en çok 5 olan bir çizgenin 3-düzenli bir alt çizgesi vardır (@thm:capm-regular-subgraph).
- $A \times A \times A$ kümesinin tam olarak köşegeni üzerinde sıfırdan farklı olan bir fonksiyonun dilim rankı $\lvert A \rvert$'dır (@lem:capm-diagonal). Düşük dereceli bir polinom az sayıda dilimin toplamıdır (@lem:capm-low-degree).
- Bu yüzden her $A \subseteq \mathbb{F}_3^n$ cap kümesi için $\lvert A \rvert \le 3M(n) \le 3 \cdot 2.7552^n$ olur (@thm:capm-ellenberg-gijswijt).
- $[n]$ kümesinin alt kümelerinden oluşan ve üç taç yapraklı bir ayçiçeği içermeyen bir ailenin en çok $3(n+1) \big( \frac{3}{2^{2/3}} \big)^n$ üyesi vardır (@thm:capm-naslund-sawin). Taban $1.8898\ldots$ sayısıdır.
- Cap kümelerinin çarpımları da cap kümesidir (@prop:capm-product). Bu yüzden $c(n)^{1/n}$ oranlarının bir $\gamma$ limiti vardır ve $c(n) \le \gamma^n \le 2.7552^n$ olur (@cor:capm-limit). Çarpımların bir birleşimi $\gamma \ge 2.2099$ verir (@ex:capm-dimension-150). Yayımlanmış en iyi alt sınır $2.2202$'dir.
- Aynı üst sınır üç renkli listeler için de geçerlidir (@prop:capm-three-colors) ve orada $2.7551\ldots$ tabanı doğru tabandır (@rem:capm-sharp). Bu yüzden cap kümeleri için daha iyi bir sınır yeni bir fikir gerektirir.
- Simetri kullanan bir arama, 1 ile 3 arasındaki boyutlarda en büyük cap kümelerini bulur (@alg:capm-search).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c(n)$ | $\mathbb{F}_3^n$ içindeki bir cap kümesinin en büyük nokta sayısı | @sec:capm-opening |
| $w_S(a)$ | sonlu $S$ kümesinin $a$ noktasının ağırlığı | @sec:capm-nullstellensatz |
| $F^A$ | $A$'dan $F$'ye bütün fonksiyonların vektör uzayı | @sec:capm-slice-rank |
| $T(x, y, z)$ | doğruları ya da ayçiçeklerini gören polinom | @sec:capm-cap-sets |
| $\lvert \alpha \rvert$ | $\alpha_1, \dots, \alpha_n$ üslerinin toplamı | @sec:capm-cap-sets |
| $M(n)$ | üsleri en çok 2 ve derecesi en çok $\frac{2n}{3}$ olan tek terimlilerin sayısı | @sec:capm-cap-sets |
| $\gamma$ | $c(n)^{1/n}$ oranlarının limiti | @sec:capm-constructions |
| $\mathcal{B}$ | 112 noktalı cap kümesi için $[6]$ içindeki on tane üçlü | @sec:capm-constructions |
| $\theta$ | $u^{-2/3}(1 + u + u^2)$ ifadesinin en küçük değeri olan $2.75510\ldots$ | @sec:capm-limits |
