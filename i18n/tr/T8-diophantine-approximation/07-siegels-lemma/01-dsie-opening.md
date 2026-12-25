---
title: Liouville'den Roth'a
source: content/T8-diophantine-approximation/07-siegels-lemma/01-dsie-opening.md
source_hash: "ae7ccd3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac54$, $\frac{63}{50}$ ve $\frac{635}{504}$ kesirleri $\sqrt[3]{2} = 1.259921\ldots$ sayısına yakındır. Hatayı paydanın bir kuvvetiyle karşılaştırırız. $p/q$ kesrinin *üssü*, $\lvert\sqrt[3]{2} - p/q\rvert = q^{-\tau}$ eşitliğini sağlayan $\tau$ sayısıdır.

| Kesir | Hata | Üs |
| --- | --- | --- |
| $5/4$ | $9.921 \cdot 10^{-3}$ | $3.328$ |
| $63/50$ | $7.895 \cdot 10^{-5}$ | $2.415$ |
| $635/504$ | $4.150 \cdot 10^{-7}$ | $2.362$ |

Her irrasyonel sayının, üssü $2$'nin üstünde olan sonsuz çoklukta kesri vardır (@prop:cfr-dirichlet). Üs $2$'nin ne kadar üstünde kalabilir?

## Bir soru ve beş cevap

$\alpha$, derecesi $n$ olan bir gerçek cebirsel sayı olsun. Hangi $\tau$ değerleri için
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac1{q^\tau} $$ {#eq:dsie-tau}
eşitsizliğinin yalnızca sonlu çoklukta çözümü vardır? Bu bölümde çözüm, $q \geq 1$ olmak üzere en sade biçimdeki bir $p/q$ kesridir. Ortak bir çarpan yalnızca sağ tarafı küçültürdü.

Liouville'in sabitine katsayılar cinsinden ihtiyacımız var, bu yüzden @thm:aclo-liouville için verilen ispatı tekrarlıyoruz. Tam sayı katsayılı bir $P$ polinomu için $H(P)$, katsayıların mutlak değerlerinin en büyüğü olsun. $\alpha$'nın *$\mathbb{Z}$ üzerindeki minimal polinomu*, $f(\alpha) = 0$ koşulunu sağlayan ve baş katsayısı pozitif olan indirgenemez ilkel $f \in \mathbb{Z}[x]$ polinomudur.

::: proposition prop:dsie-liouville (Sabitiyle birlikte Liouville sınırı) {lean="none: Mathlib has Liouville.exists_pos_real_of_irrational_root, with a constant that is not explicit"}
$\alpha$, derecesi $n \geq 2$ olan bir gerçek cebirsel sayı, $f$ de onun $\mathbb{Z}$ üzerindeki minimal polinomu olsun. O zaman bütün $p$ ve $q \geq 1$ tam sayıları için şu geçerlidir:
$$ \left\lvert\alpha - \frac pq\right\rvert \geq \frac{c(\alpha)}{q^n}, \qquad c(\alpha) = \frac1{n^2H(f)(1 + \lvert\alpha\rvert)^{n-1}} . $$ {#eq:dsie-liouville}
:::

::: proof
$c(\alpha) \leq 1$ olduğundan $\lvert\alpha - p/q\rvert < 1$ olduğunu varsayabiliriz. $f$ polinomu indirgenemezdir ve derecesi en az $2$'dir, bu yüzden $f(p/q) \neq 0$ olur. $q^nf(p/q)$ sayısı bir tam sayıdır, bu yüzden $\lvert f(p/q)\rvert \geq q^{-n}$ olur. Ortalama değer teoremi gereğince, $\alpha$ ile $p/q$ arasındaki bir $t$ sayısı için $\lvert f(p/q)\rvert = \lvert\alpha - p/q\rvert\,\lvert f'(t)\rvert$ olur. Burada $\lvert t\rvert \leq 1 + \lvert\alpha\rvert$ olur ve $f'(t)$'nin $n$ teriminin her biri en çok $nH(f)(1 + \lvert\alpha\rvert)^{n-1}$ kadardır.
:::

$\tau > n$ ise @eq:dsie-tau eşitsizliğinin bir çözümü $q^{\tau - n} < 1/c(\alpha)$ koşulunu sağlar. Demek ki sonlu çoklukta çözüm vardır ve bunları listeleyebiliriz. Sonraki her adım, aynı düşünceyi daha çok kullanarak üssü düşürdü. Aşağıdaki liste, sonlu çoklukta çözüm olması için $\tau$ üzerindeki koşulu verir.

- Liouville 1844 [@liouville1844]: $\tau > n$.
- Thue 1909 [@thue1909]: $\tau > \frac n2 + 1$.
- Siegel 1921 [@siegel1921a]: $\tau > \min_s\bigl(\frac n{s+1} + s\bigr)$; burada $s$, $0 \leq s \leq n - 1$ koşulunu sağlayan tam sayıları tarar.
- Dyson 1947 [@dyson1947] ve Gelfond [@gelfond1960]: $\tau > \sqrt{2n}$.
- Roth 1955 [@roth1955]: $\tau > 2$.

$n \geq 2$ için Roth'un üssü, Dirichlet teoremi gereğince mümkün olan en iyi üstür. Bu bölüm Thue teoremini, Bölüm 8 ise Roth teoremini ispatlar. @fig:dsie-exponents her derece için beş üssü gösterir.

::: example ex:dsie-five-exponents (3 ve 7 dereceleri)
$n = 3$ için Liouville ve Thue üsleri $3$ ve $\frac52$'dir. Siegel'in minimumu $3$, $\frac32 + 1$ ve $1 + 2$ üzerinden alınır, bu yüzden o da $\frac52$'dir. Diğerleri $\sqrt6 = 2.449\ldots$ ve $2$'dir.

$n = 7$ için Liouville'in üssü $7$, Thue'nun üssü $\frac92$'dir. Siegel'in minimumu $\frac73 + 2 = \frac{13}3 = 4.333\ldots$ olur ve $s = 2$'de alınır. Ardından $\sqrt{14} = 3.741\ldots$ ve $2$ gelir.
:::

## Dereceden küçük bir üs bir denklemi çözer

$\sqrt[3]{2}$ için $3$, $2.9$'a inerse ne kazanırız? $m \neq 0$ bir tam sayı olsun ve şu denklemi sağlayan tam sayıları arayalım:
$$ x^3 - 2y^3 = m . $$ {#eq:dsie-cubic}
$\alpha = \sqrt[3]{2}$ olsun. Sol taraf $(x - \alpha y)(x^2 + \alpha xy + \alpha^2y^2)$ çarpımıdır ve ikinci çarpan en az $\frac34\alpha^2y^2 > y^2$ kadardır. Demek ki $y > 0$ olan bir çözüm şunu sağlar:
$$ \left\lvert\alpha - \frac xy\right\rvert < \frac{\lvert m\rvert}{y^3} . $$ {#eq:dsie-near-asymptote}
Liouville sınırı bunu dışlamaz. Ama $\tau < 3$ olsun. $y^{3 - \tau} \geq \lvert m\rvert$ olur olmaz $x/y$ kesri @eq:dsie-tau eşitsizliğinin bir çözümüdür. Demek ki dereceden küçük her üs, denklemler üzerine bir teorem verir (@exr:dsie-cubic). @fig:dsie-curve eğriyi asimptotunun yakınında gösterir.

::: figure fig:dsie-curve {fig=t8-dsie-curve width=0.85}
$x^3 - 2y^3 = 1$ eğrisi ve kesikli çizilen $x = \sqrt[3]{2}\,y$ asimptotu. İçi dolu noktalar $(1, 0)$ ve $(-1, -1)$ eğrinin üzerindedir. İçi boş $(4, 3)$ ve $(5, 4)$ noktaları eğriye yakındır ve oralarda $x^3 - 2y^3$ ifadesinin değeri $10$ ve $-3$'tür.
:::

## Thue'nun planı

Liouville'in ispatı bir polinomun bir kesirdeki değerini alır. Tek değişkenli daha iyi bir polinom işe yaramaz. $P \in \mathbb{Z}[x]$ polinomunun $\alpha$'da mertebesi $m$ olan bir sıfırı varsa $f^m$, $P$'yi böler. Demek ki $P(p/q)$ yaklaşık $\lvert\alpha - p/q\rvert^m$ kadardır, paydası $q^{\deg P}$'dir ve $\deg P \geq nm$ olur; böylece yine $n$ üssüne döneriz.

Thue iki değişkenli bir $P(x, y)$ polinomu ile iki iyi kesir, $p_1/q_1$ ve $p_2/q_2$, alır. İspat, @sec:dliu-hermite kısmındaki dört adımdan oluşur.

1. *Yardımcı fonksiyon.* Katsayıları küçük tam sayılar olan ve $P(x, \alpha)$'nın $\alpha$'da yüksek mertebeden bir sıfırı olmasını sağlayan bir $P(x, y) = P_0(x) - yP_1(x)$ polinomu.
2. $(\alpha, \alpha)$ yakınındaki $(p_1/q_1, p_2/q_2)$ noktasında *küçüktür*.
3. Orada *sıfır değildir* ya da $x$'e göre düşük mertebeden bir türevi orada sıfır değildir.
4. *Alt sınır.* Paydası bilinen, sıfırdan farklı bir kesir çok küçük değildir.

Böyle bir ispat için kurulan bir polinoma **yardımcı polinom** (auxiliary polynomial) denir. Siegel lemması bu polinomun var olduğunu ispatlar ve katsayılarını sınırlar. Kazanç ikinci değişkenden gelir: $x$'e göre derece $nm$ değil, yaklaşık $\frac n2m$'dir, çünkü $P_0$ ile $P_1$'in birlikte iki kat katsayısı vardır.

@sec:dsie-siegel Siegel lemmasını daha yakından inceler. Thue teoreminin ispatı buna ihtiyaç duymaz; orada @lem:dgsc-siegel yeterlidir.

::: check chk:dsie-opening
1. $\frac{29}{23}$ kesrinin $\sqrt[3]{2}$ için üssünü iki ondalık basamağa kadar hesaplayın.
2. $n = 9$ olsun. Siegel'in minimumunu hangi $s$ verir ve beş üs nedir?
3. Liouville teoremi, $\tau > n$ için @eq:dsie-tau eşitsizliğinin bütün çözümlerinin bir listesini verir. Bu liste için hangi sayıya ihtiyacınız var?
:::
