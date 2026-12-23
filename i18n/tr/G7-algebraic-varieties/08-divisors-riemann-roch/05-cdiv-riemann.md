---
title: "Riemann teoremi"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/05-cdiv-riemann.md
source_hash: "a2ac5eae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir bölenin eksikliği

@prop:cdiv-bound gereğince $\deg D \ge -1$ ise $l(D)$ en çok $\deg D + 1$'dir. Ne kadar daha küçük olabilir? Şöyle koyarız:
$$ s(D) = \deg D + 1 - l(D) . $$ {#eq:cdiv-defect}
$\deg h = 2m + 1$ ve $\operatorname{char} k \ne 2$ olmak üzere $y^2 = h(x)$ üzerinde @eq:cdiv-hyperelliptic-count, bütün büyük $n$'ler için $s(nO) = m$ verir. $m = 1$ ve $n = 0, 1, 2, 3$ için değerler $0, 1, 1, 1$'dir. Riemann teoremi, her eğri üzerinde eksikliğin, bütün bölenler için birden, sınırlı olduğunu söyler.

::: lemma lem:cdiv-defect (Üç kural) {lean="none: the rules for s(D) = deg D + 1 - l(D) need the finiteness of l(D), which Mathlib does not have for the spaces L(D) of the Lean files"}
1. $s(0) = 0$.
2. $D \sim E$ ise $s(D) = s(E)$'dir.
3. $D \le E$ ise $s(D) \le s(E)$'dir.
:::

::: proof
Kural 1, $l(0) = 1$'dir. Denk bölenlerin derecesi ve $l$ değeri aynıdır. Kural 3 için $D$'den $E$'ye, her seferinde bir nokta ekleyerek gideriz. Her adımda derece $1$ artar, $l$ ise en çok $1$ artar (@lem:cdiv-one-step).
:::

::: theorem thm:cdiv-riemann (Riemann teoremi) {lean="none: Mathlib has no finiteness of l(D) and no bound by the degree, which Riemann's theorem needs"}
$C$ pürüzsüz bir projektif eğri olsun.

1. $l(D) \ge \deg D + 1 - g$ eşitsizliğini $C$ üzerindeki her $D$ böleni için sağlayan en küçük bir $g \ge 0$ tam sayısı vardır.
2. $\deg D \ge N$ olan her $D$ böleni için $l(D) = \deg D + 1 - g$ olacak biçimde bir $N$ tam sayısı vardır.
:::

::: proof
*Adım 1. Tek bir bölen ailesi.* $x \in k(C)$ sabit olmasın ve $n = [k(C) : k(x)]$ olsun. $P$, $x$'in kutuplarının böleni, yani $P = x^*[\infty]$ olsun. Derecesi $n$'dir (@cor:cdiv-degree-zero). $k(C)$'nin $k(x)$ üzerinde bir $w_1, \dots, w_n$ tabanını seçin. $w_j$'nin, $x(p) = a \ne \infty$ olan bir $p$ noktasında kutbu varsa $w_j$'yi $x - a$'nın bir kuvvetiyle çarpar ve bu kutbu kaldırırız. $x - a$ çarpanının kutupları yalnızca $P$'nin noktalarındadır. Sonlu sayıda adımdan sonra her $w_j$'nin kutupları yalnızca $P$'nin noktalarındadır ve $w_j$'ler hâlâ bir tabandır. Demek ki öyle bir $m_0 \ge 0$ vardır ki bütün $j$'ler için $w_j \in L(m_0P)$ olur. $m \ge m_0$ için $L(mP)$ uzayı şu fonksiyonları içerir:
$$ x^iw_j \qquad \text{burada } 0 \le i \le m - m_0 , \ 1 \le j \le n . $$ {#eq:cdiv-riemann-basis}
Bunlar $k$ üzerinde doğrusal bağımsızdır. Demek ki $l(mP) \ge n(m - m_0 + 1)$'dir ve
$$ s(mP) \le nm + 1 - n(m - m_0 + 1) = n(m_0 - 1) + 1 . $$ {#eq:cdiv-riemann-bound}
Sağ taraf $m$'ye bağlı değildir. Ona $c$ deriz. Kural 3 gereğince $s(mP) \le c$ bütün $m \ge 0$ için geçerlidir.

*Adım 2. Bütün bölenler.* $D$ herhangi bir bölen olsun. $h$, $n_p(D) > 0$ ve $x(p) \ne \infty$ olan bütün $p$ noktaları üzerinden $(x - x(p))^{n_p(D)}$ çarpanlarının çarpımı olsun. Böyle bir noktada $\operatorname{ord}_p h \ge n_p(D)$'dir. $x \ne \infty$ olan öteki noktalarda $\operatorname{ord}_p h \ge 0 \ge n_p(D)$'dir. Demek ki $D - \operatorname{div} h$'nin yalnızca $P$'nin noktalarında pozitif katsayıları vardır ve bir $m$ için $D - \operatorname{div} h \le mP$'dir. Kural 2 ve 3 gereğince $s(D) = s(D - \operatorname{div} h) \le s(mP) \le c$'dir.

*Adım 3. $g$ sayısı.* $s(D)$ tam sayıları üstten sınırlıdır, dolayısıyla bir en büyük $g$ değerleri vardır. Kural 1 gereğince $g \ge s(0) = 0$'dır. Bu, 1. maddedeki en küçük sayıdır.

*Adım 4. Eşitlik.* $D_0$, $s(D_0) = g$ olan bir bölen olsun ve $N = \deg D_0 + g$ koyun. $\deg D \ge N$ ise 1. madde $l(D - D_0) \ge \deg D - \deg D_0 + 1 - g \ge 1$ verir. Demek ki sıfırdan farklı bir $f \in L(D - D_0)$ vardır ve $D_0 \le D + \operatorname{div} f$'dir. Kurallar gereğince $g = s(D_0) \le s(D + \operatorname{div} f) = s(D) \le g$'dir. Demek ki $s(D) = g$'dir.
:::

::: definition def:cdiv-genus (Cins)
@thm:cdiv-riemann içindeki $g$ sayısına $C$ **pürüzsüz projektif eğrinin cinsi** (genus of a smooth projective curve) denir. $g(C)$ de yazarız.
:::

::: lean def:cdiv-genus
:::

Demek ki cins, büyük dereceli bölenler için, eğrinin doğruya göre yitirdiği boyutların sayısıdır. $k$ üzerindeki $k(C)$ cismiyle tanımlıdır, çünkü noktalar ve mertebeler öyledir (@prop:cdiv-points). İzomorf eğrilerin cinsi aynıdır. Ne koordinatlar ne de topoloji kullanılır.

## Cinsi hesaplamak

$g$'yi bulmak için, dereceleri sonsuza ıraksayan tek bir $D_n$ bölen dizisi için $l(D_n)$'yi bilmek yeter: teoremin 2. maddesi gereğince bütün büyük $n$'ler için $g = \deg D_n + 1 - l(D_n)$'dir.

::: example ex:cdiv-genus ($y^2 = h(x)$ eğrileri)
1. Doğru üzerinde $n \ge 0$ için $l(n[\infty]) = n + 1$'dir. Demek ki $\mathbb{P}^1$'in cinsi $0$'dır.
2. $\operatorname{char} k \ne 2$ olsun ve $C$, $h$'nin derecesi $2m + 1$ ve bütün kökleri basit olmak üzere, $y^2 = h(x)$'in pürüzsüz modeli olsun. @eq:cdiv-hyperelliptic-count gereğince cinsi $m$'dir. Demek ki $y^2 = x^3 - x$ kübiğinin cinsi $1$'dir. $\operatorname{char} k \ne 2, 5$ ise $y^2 = x^5 - 1$ eğrisinin cinsi $2$'dir. Her $m \ge 0$ sayısı bir eğrinin cinsidir.
:::

@fig:cdiv-ell içinde $l(nO)$ sayılarını iki sınırla karşılaştırıyoruz.

::: figure fig:cdiv-ell {fig=g7-cdiv-ell width=0.95}
Doğru için ve cinsi $1$, $2$ ve $3$ olan $y^2 = h(x)$ için $l(nO)$ sayıları. Üstteki kesikli doğru $n + 1$, alttaki $n + 1 - g$'dir. $n = 2g - 1$'den itibaren noktalar alttaki doğrunun üzerindedir.
:::

$n < g$ ise $n + 1 - g$ alt sınırı pozitif değildir ve hiçbir şey söylemez. Teoremin 2. maddesindeki $N$ sayısı açık olarak verilmemiştir. Kısım 8.7'de $N = 2g - 1$'in her zaman yeterli olduğunu göreceğiz.

::: check chk:cdiv-riemann
1. $D$, cinsi $2$ olan bir eğri üzerinde derecesi $5$ olan bir bölen olsun. @thm:cdiv-riemann ve @prop:cdiv-bound, $l(D)$'nin hangi değerlerine izin verir?
2. Cinsi $g$ olan bir eğri üzerinde $\deg D \ge g$ olan her $D$ böleninin efektif bir bölene doğrusal denk olduğunu gösterin.
3. $\mathbb{C}$ üzerinde $y^2 = x^7 - x$ ve $y^2 = x^5 - x$ eğrileri: fonksiyon cisimleri $\mathbb{C}$ üzerinde izomorf mudur?
:::
