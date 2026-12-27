---
title: En iyi üs
source: content/T8-diophantine-approximation/08-roth/01-drot-opening.md
source_hash: "30ad895f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sqrt[3]2 = 1.259921\ldots$ sayısının sürekli kesri $[1; 3, 1, 5, 1, 1, 4, 1, 1, 8, 1, 14, 1, 10, 2, \dots]$ ile başlar. $q \geq 2$ olan bir $p/q$ kesri için $\lvert\sqrt[3]2 - p/q\rvert = q^{-e}$ eşitliğini sağlayan $e$ sayısına kesrin *üssü* deriz.

::: example ex:drot-convergents (İkinin küpkökünün ilk üsleri)
$\frac43$, $\frac54$, $\frac{29}{23}$, $\frac{34}{27}$ ve $\frac{63}{50}$ yakınsayanlarının üsleri $2.3772\ldots$, $3.3276\ldots$, $2.2199\ldots$, $2.2211\ldots$ ve $2.4147\ldots$ sayılarıdır. Daha sonra üsler $2$'ye yaklaşır. $q_{12} = 76\,504$ olan yakınsayanın üssü $2.2155\ldots$, $q_{34} = 57\,348\,453\,460\,122\,131$ olanınki ise $2.1627\ldots$ olur, çünkü sonraki kısmi bölüm $a_{35} = 534$'tür.
:::

@thm:cfr-error gereğince $\xi$'nin $n \geq 1$ olan bir yakınsayanı $\lvert\xi - p_n/q_n\rvert < 1/(q_nq_{n+1}) < 1/(a_{n+1}q_n^2)$ eşitsizliğini sağlar. Demek ki üssü $2$'nin üstündedir ve sonraki kısmi bölüm $q_n$ ile karşılaştırıldığında büyükse üs de büyüktür. $\frac54$ kesrinin $3.33$ üssü, $q_2 = 4$ iken $a_3 = 5$ olmasından gelir.

@fig:drot-convergents, üsleri Bölüm 7'nin $3$ derecesi için verdiği teoremlerle karşılaştırır (@ex:dsie-five-exponents).

## Roth teoremi

Rastgele seçilen bir sayı da böyle davranır. $\nu > 2$ olsun. Verilen bir $q$ ve en az bir $p$ için $\lvert\xi - p/q\rvert < q^{-\nu}$ koşulunu sağlayan $\xi \in [0, 1]$ sayılarının ölçüsü en çok $2(q + 1)q^{-\nu}$ olur. Bütün $q \geq Q$ üzerinden toplam, $Q \to \infty$ iken $0$'a gider. Bu yüzden böyle sonsuz çoklukta kesri olan $\xi$ sayılarının ölçüsü $0$'dır. @prop:cfr-dirichlet ile birlikte, hemen her gerçek sayının irrasyonellik üssü $2$'dir (@def:dcfr-irrationality-exponent). Roth, her cebirsel irrasyonel sayının da irrasyonellik üssünün bu olduğunu ispatladı [@roth1955].

::: theorem thm:drot-roth (Roth) {lean="none: Mathlib has Liouville.transcendental and LiouvilleWith, but no theorem beyond Liouville's"}
$\alpha$ rasyonel olmayan bir gerçek cebirsel sayı ve $\varepsilon > 0$ olsun. O zaman $p$ ve $q \geq 1$ tam sayı olmak üzere yalnızca sonlu çoklukta $p/q$ kesri şu eşitsizliği sağlar:
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac1{q^{2+\varepsilon}} . $$ {#eq:drot-roth}
:::

Bu teoreme **yaklaşım üzerine Roth teoremi** (Roth's theorem on approximation) denir. Burada “sonlu çoklukta kesir”, sonlu çoklukta rasyonel sayı demektir. Sonlu çoklukta $(p, q)$ ikilisi demek de aynı şeydir. $kp'/kq'$ kesri @eq:drot-roth eşitsizliğini sağlıyorsa en sade biçimdeki $p'/q'$ de sağlar ve sabit tutulan bir $p'/q'$ için $\lvert\alpha - p'/q'\rvert < (kq')^{-2-\varepsilon}$ eşitsizliği büyük $k$ değerlerinde sağlanmaz.

$2$ üssü olabilecek en iyi üstür, çünkü her irrasyonel $\xi$ için $\lvert\xi - p/q\rvert < q^{-2}$ koşulunu sağlayan sonsuz çoklukta kesir vardır (@prop:cfr-dirichlet). Demek ki Roth teoremi $\mu(\alpha) = 2$ olduğunu söyler ve $\varepsilon$ kaldırılamaz (@exr:drot-epsilon-zero). Karesel bir sayı için Liouville eşitsizliği daha güçlüdür (@exr:drot-quadratic).

$\alpha$'nın kısmi bölümleri için teorem şunu söyler: her $\varepsilon > 0$ için, yeterince büyük bütün $n$ değerlerinde $a_{n+1} \leq q_n^\varepsilon$ olur ($\mu(\alpha) = 2$ ile @thm:dcfr-exponent).

::: remark rem:drot-bounded (Sınırlı kısmi bölümler)
Karesel bir irrasyonelin sürekli kesri periyodiktir (@thm:cfr-lagrange-periodic), bu yüzden kısmi bölümleri sınırlıdır. Derecesi en az $3$ olan bir gerçek cebirsel sayı için bu soruyu hiç kimse karara bağlamamıştır. 2026-12-24 tarihinde, bildiğimiz hakemli literatürde, böyle sayılardan hiçbirinin kısmi bölümlerinin sınırlı olduğu bilinmemektedir, hiçbirinin kısmi bölümlerinin sınırsız olduğu da bilinmemektedir. @exr:drot-almost-all alıştırmasının ilk önermesi ve Bölüm 11 gereğince hemen her gerçek sayının kısmi bölümleri sınırsızdır.
:::

## Cebirsel tam sayılar

$\alpha$ bir cebirsel tam sayı ise ispat daha basittir. $f(x) = a_nx^n + \dots + a_0$, $\alpha$'nın $\mathbb{Z}[x]$ içindeki ilkel minimal polinomu ve $a = a_n \geq 1$ olsun. O zaman $a\alpha$ şu polinomun bir köküdür:
$$ a^{n-1}f\Bigl(\frac xa\Bigr) = x^n + a_{n-1}x^{n-1} + a_{n-2}a\,x^{n-2} + \dots + a_0a^{n-1} , $$
bu polinom monik, tam sayı katsayılı ve indirgenemezdir. Demek ki $a\alpha$, derecesi $n$ olan bir cebirsel tam sayıdır.

::: lemma lem:drot-integer (Cebirsel tam sayılara indirgeme) {lean="none: for this chapter only"}
@thm:drot-roth, derecesi en az $2$ olan bütün gerçek cebirsel tam sayılar için doğruysa bütün gerçek cebirsel irrasyonel sayılar için de doğrudur.
:::

::: proof
$\alpha$ ve $a$ yukarıdaki gibi olsun ve en az bir $\varepsilon > 0$ için @eq:drot-roth eşitsizliğinin sonsuz çoklukta $p/q$ çözümü olduğunu varsayalım. Bunların her biri için şu geçerlidir:
$$ \left\lvert a\alpha - \frac{ap}q\right\rvert < \frac a{q^{2+\varepsilon}} \leq \frac1{q^{2+\varepsilon/2}} \qquad\text{şu koşulla: } q^{\varepsilon/2} \geq a . $$
Yalnızca sonlu çoklukta çözüm $q < a^{2/\varepsilon}$ koşulunu sağlar, çünkü her $q$ için uzunluğu $2q^{-2}$ olan bir açık aralıkta en çok iki $p/q$ kesri bulunur. Demek ki sonsuz çoklukta $ap/q$ rasyonel sayısı, $\varepsilon$ yerine $\frac\varepsilon2$ alındığında, $a\alpha$ cebirsel tam sayısı için @eq:drot-roth eşitsizliğini sağlar. Farklı $p/q$ sayıları farklı $ap/q$ sayıları verir. Bu, $a\alpha$ için teoremle çelişir.
:::

Buradan Kısım 8.7'ye kadar $\alpha$, derecesi $n \geq 2$ olan bir gerçek cebirsel tam sayı, $f \in \mathbb{Z}[x]$ de onun monik minimal polinomudur.

## Plan

İspatın dört adımı vardır ve @fig:drot-plan bunları seçimlerin sırasıyla gösterir.

1. *Bir polinom.* Katsayıları küçük ve $(\alpha, \dots, \alpha)$ noktasındaki indeksi büyük olan bir $P \in \mathbb{Z}[x_1, \dots, x_m]$ kurun (Kısım 8.2-8.4).
2. *Küçük değerler.* $m$ iyi kesirde de $P$'nin indeksi büyüktür, çünkü sıfırdan farklı bir değer, paydasının izin verdiğinden daha küçük olurdu (Kısım 8.5).
3. *Roth lemması.* Dereceleri hızla azalıyorsa, tam sayı katsayılı bir polinomun büyük paydalı bir noktadaki indeksi büyük olamaz (Kısım 8.6).
4. *Seçimler.* $m$'yi, kesirleri ve dereceleri, adım 2 ile adım 3 birbiriyle çelişecek şekilde seçin (Kısım 8.7).

::: figure fig:drot-plan {fig=t8-drot-plan width=0.95}
İspatın planı. Seçimler soldan sağa ilerler: $\varepsilon$ ve $n$ derecesi $m$'yi belirler, sonra kesirler gelir, en son da dereceler gelir. İndeks için iki sınır sağda buluşur.
:::

Adım 3, Roth'un yeni fikridir. Thue ve Siegel iki değişken kullandı; orada adım 3'ün işini bir determinant yapar (@lem:dsie-nonvanishing).

::: check chk:drot-opening
1. $\sqrt[3]2$ sayısının $\frac{29}{23}$ yakınsayanının üssünü iki ondalık basamağa kadar bulun ve onu kabaca $2 + \log a_4/\log q_3$ sınırıyla karşılaştırın.
2. $\alpha = \frac{\sqrt2}3$ için @lem:drot-integer içindeki $a$ sayısını ve $a\alpha$'nın monik minimal polinomunu bulun.
3. @thm:drot-roth, $q^{2+\varepsilon}\lvert\alpha - p/q\rvert < 10$ koşulunu sağlayan kesirler hakkında bir şey söyler mi?
:::
