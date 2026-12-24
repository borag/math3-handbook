---
title: Talagrand'ın dışbükey uzaklık eşitsizliği
source: content/P8-high-dimensional-probability/04-convex-distance/index.md
source_hash: "8ae48586"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$200$ satırı ve $200$ sütunu olan bir matrisin $40\,000$ elemanı vardır. Her elemanı hilesiz bir madenî para atarak $1$ ya da $-1$ olarak seçin. Matrisin operatör normu $200$ kadar büyük olabilir. $1000$ denemede bu norm her zaman $26.9$ ile $28.8$ arasında kaldı. @fig:tcd-norms bu değerleri ve daha küçük üç boyut için elde edilen değerleri gösteriyor.

::: figure fig:tcd-norms {fig=p8-tcd-norms width=1.0 panels=4}
İşaretlerden oluşan rastgele $n \times n$ matrislerin operatör normlarının histogramları: $n = 25$, $50$, $100$ ve $200$ için, her $n$ için $1000$ matrisle. Her panelin genişliği aynıdır: $4$ birim. Ortancalar (düşey doğrular) $9.19$, $13.43$, $19.39$ ve $27.79$, standart sapmalar ise $0.34$, $0.35$, $0.34$ ve $0.31$ değerindedir.
:::

Bir elemanı değiştirmek normu en çok $2$ değiştirir. Sınırlı farklar eşitsizliği yalnızca bu olguyu kullanır ve $200$ mertebesinde dalgalanmalara izin verir. Bu yüzden burada neredeyse hiçbir şey söylemez. Ama norm aynı zamanda dışbükeydir ve Öklid uzaklığına göre elemanların bir Lipschitz fonksiyonudur.

Bu bölüm, bir çarpım uzayında bir noktanın bir kümeye uzaklığını dışbükeyliği gören bir biçimde ölçer. Bu uzaklık için bir eşitsizlik, bütün çarpımlar için ve boyut içermeden geçerlidir. Bu eşitsizlik, rastgele bir matrisin normu için ve $N$ rastgele noktadan geçen en kısa turun uzunluğu için sabit genişlikte pencereler verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir noktanın sonlu bir kümeye dışbükey uzaklığını, küçük kümeler için elle, daha büyük kümeler için bir algoritmayla hesaplamak;
- Talagrand eşitsizliğini koordinat sayısı üzerinden tümevarımla ispatlamak;
- bağımsız sınırlı değişkenlerin dışbükey bir Lipschitz fonksiyonunun, her boyutta, ortancasının yakınında kaldığını ispatlamak;
- bir fonksiyonun değerini sertifikalayan ağırlıklar bulmak ve bunları fonksiyonun kuyrukları için bir sınıra dönüştürmek;
- bunu rastgele matrislerin normlarına, artan alt dizilere ve en kısa turlara uygulamak;
- yöntemin neyi vermediğini söylemek.

## Ön koşullar

Bölüm 3: @lem:cms-median-mean, @prop:cms-cube, @thm:cms-gauss. P1: @sec:rv-quantiles, @thm:markov-inequality, @thm:union-bound, @thm:hoeffding, @thm:clt. P3: @exr:mart-mcdiarmid. A1: @thm:norm-sigma, @thm:spectral-real. N3: @thm:cpt-heine-borel, @thm:cpt-sequential-equivalence. N6: @thm:lsp-holder, @thm:fub-tonelli, @thm:rmk-regular, @thm:lsp-projection. N7: @thm:hahn-norming.

Bu bölümde $S_1, \ldots, S_n$, $\mathbb{R}^d$ uzayının boş olmayan kapalı alt kümeleridir ve $S = S_1 \times \cdots \times S_n$ olur. $X = (X_1, \ldots, X_n)$ rastgele noktasının koordinatları bağımsızdır ve $X_i$, değerlerini $S_i$ içinde alır. $\mathbb{P}(A)$ yazımını $\mathbb{P}(X \in A)$ için kullanırız. Bölüm 3'teki gibi, $\lvert x - y \rvert$ Öklid uzaklığıdır, $d_H(x, y)$ ise $x$ ile $y$'nin farklı olduğu koordinatların sayısıdır ve $Mf$, $f(X)$'in bir [[median|ortanca]]sıdır. $\mathbf{1}_{x_i \ne y_i}$ sayısı, $x_i \ne y_i$ ise $1$, değilse $0$ olur.

Programlar `examples/P8/convexdist/` klasöründedir.
