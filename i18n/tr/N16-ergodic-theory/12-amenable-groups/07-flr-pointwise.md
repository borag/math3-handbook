---
title: Noktasal teorem
source: content/N16-ergodic-theory/12-amenable-groups/07-flr-pointwise.md
source_hash: "87d68ab4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Noktasal teoremi $Q_n = [0, n)^d$ küpleri için ispatlıyoruz. Sonra $\mathbb{Z}$'nin, teoremin yanlış olduğu bir Følner dizisini görüyoruz.

## Küpler üzerinde en büyük ortalama

Bölüm 3'teki ispat tam sayıların sırasını kullandı. $\mathbb{Z}^d$'de Vitali'nin örtü fikrini (@thm:ldiff-vitali-lemma) kullanırız: birçok küp arasından, en büyüğünden aşağıya doğru, ayrık olanları seçeriz (@fig:flr-vitali).

::: lemma lem:flr-corners (Ağır küplerin köşeleri)
$a : \mathbb{Z}^d \to [0, \infty)$ sonlu bir kümenin dışında $0$ olsun ve $\lambda > 0$ olsun. $E$, bir $n \ge 1$ için $\sum_{u \in v + Q_n} a(u) > \lambda n^d$ olan $v \in \mathbb{Z}^d$'lerin kümesi olsun. O zaman
$$ \lvert E \rvert \le \frac{2^d}{\lambda} \sum_{u \in \mathbb{Z}^d} a(u) . $$ {#eq:flr-corners}
:::

::: proof
$v \in E$ için böyle bir $n$ seçin ve ona $n(v)$ deyin. $v + Q_{n(v)}$ küpü *ağırdır*. $n(v)^d < \frac1\lambda \sum_u a(u)$'dur ve ağır bir küp, $a \ne 0$ olan sonlu kümeyle kesişir. Demek ki $E$ sonludur.

Kenarı en büyük olan bir ağır küp seçin. Onunla kesişen bütün ağır küpleri çıkarın. Kalanlardan yine kenarı en büyük olan bir küp seçin ve hiç küp kalmayıncaya kadar sürdürün. Seçilen $v_1 + Q_{n_1}, \dots, v_k + Q_{n_k}$ küpleri ayrıktır.

$v \in E$ olsun. Küpü, $n_i \ge n(v)$ olan, seçilmiş bir $v_i + Q_{n_i}$ küpüyle kesişir. Ortak bir nokta, $u \in Q_{n(v)}$ ve $u' \in Q_{n_i}$ olmak üzere $v + u = v_i + u'$'dür. Demek ki $v - v_i = u' - u$'nun bütün koordinatları $(-n_i, n_i)$'dedir. Bunlar $(2n_i - 1)^d \le 2^dn_i^d$ noktadır. Demek ki $\lvert E \rvert \le 2^d \sum_i n_i^d$'dir. $\lambda n_i^d$ ise $a$'nın $v_i + Q_{n_i}$ üzerindeki toplamından küçüktür. Seçilen küpler ayrıktır, dolayısıyla bu toplamların toplamı en çok $\sum_u a(u)$'dur.
:::

::: figure fig:flr-vitali {fig=n16-flr-vitali width=0.95 panels=2}
$30$ kare için Vitali'nin seçimi. Solda: seçilen kareler koyudur. Bunlar ayrıktır ve öbür her kare, en az kendisi kadar büyük olan bir seçilmiş kareyle kesişir. Sağda: seçilen karelerin üç katları bütün kareleri örter.
:::

Ağır küpler, seçilenlerin üç katlarının içindedir. Bu, küplerin birleşimi için $3^d$ çarpanını verir. Köşeleri için $2^d$ yeterlidir.

::: proposition prop:flr-maximal (En büyük ortalama için zayıf sınır)
$\mathbb{Z}^d$, $(X, \mathcal{B}, \mu)$ üzerinde etki etsin ve $\mu$'yü korusun. $f \in L^1(\mu)$ ve $\lambda > 0$ için
$$ \mu \Big\{ \sup_{n \ge 1} A_{Q_n}\lvert f \rvert > \lambda \Big\} \le \frac{2^d}{\lambda} \lVert f \rVert_1 . $$ {#eq:flr-maximal}
:::

::: proof
$f \ge 0$ alabiliriz. $R \ge 1$ için $E_R$, bir $n \le R$ için $A_{Q_n}f(x) > \lambda$ olan $x$'lerin kümesi olsun. $x$ ve $N$'yi sabit tutalım; $u \in Q_{N+R}$ için $a(u) = f(T_ux)$ ve öbür bütün $u$'lar için $a(u) = 0$ olsun. $T_vx \in E_R$ olan bir $v \in Q_N$ alalım. O zaman bir $n \le R$ için $f(T_{v+u}x)$'in $u \in Q_n$ üzerinden toplamı $\lambda n^d$'den büyüktür. $v + u$ noktaları $Q_{N+R}$'dedir, dolayısıyla $v$, @lem:flr-corners içindeki $E$ kümesindedir. Demek ki bu $v$'lerin sayısı en çok, $f(T_ux)$'in $u \in Q_{N+R}$ üzerinden toplamının $\frac{2^d}{\lambda}$ katıdır. $x$ üzerinden integral alırız. Her $T_u$, $\mu$'yü korur, dolayısıyla $N^d \mu(E_R) \le \frac{2^d}{\lambda} (N + R)^d \lVert f \rVert_1$'dir. $N^d$'ye bölün ve önce $N \to \infty$, sonra $R \to \infty$ alın.
:::

::: theorem thm:flr-pointwise ($\mathbb{Z}^d$ için noktasal ergodik teorem)
$\mathbb{Z}^d$, $(X, \mathcal{B}, \mu)$ olasılık uzayı üzerinde etki etsin ve $\mu$'yü korusun; $f \in L^1(\mu)$ olsun. O zaman hemen her yerde ve $L^1(\mu)$'de $A_{Q_n}f \to \mathbb{E}[f \mid \mathcal{I}_{\mathbb{Z}^d}]$'dir.
:::

::: proof
Küpler bir Følner dizisidir (@ex:flr-cubes), dolayısıyla $L^1$'deki yakınsama @thm:flr-mean-ergodic teoremidir. $P$, $\mathcal{I}_{\mathbb{Z}^d}$'ye göre koşullu beklenen değer olsun.

*Yoğun bir küme.* Değişmez bir $f$ için ispatlanacak bir şey yoktur. Sınırlı bir $u$ fonksiyonuyla $f = V_hu - u$ için, her noktada $\lvert A_{Q_n}f \rvert \le \sup \lvert u \rvert \cdot \lvert (h + Q_n) \triangle Q_n \rvert / n^d \to 0$'dır ve @lem:flr-invariant gereğince $Pf = 0$'dır. $D$, bütün bu fonksiyonların germesi olsun. @thm:flr-mean-ergodic ispatı gereğince, $L^2$'nin değişmez fonksiyonları ve $u \in L^2$ ile $V_hu - u$ fonksiyonları $L^2$'nin yoğun bir alt uzayını gerer. Bir $u \in L^2$ fonksiyonu, sınırlı fonksiyonların $L^2$'de bir limitidir. Demek ki $D$, $L^2$'de ve $L^1$'de de yoğundur.

*Bütün fonksiyonlar.* $f \in L^1$ ve $\varepsilon > 0$ olsun ve $\lVert f - g \rVert_1 < \varepsilon$ olan bir $g \in D$ seçelim. Hemen her yerde
$$ \limsup_{n \to \infty} \lvert A_{Q_n}f - Pf \rvert \le \sup_{n \ge 1} A_{Q_n}\lvert f - g \rvert + \lvert P(f - g) \rvert . $$ {#eq:flr-limsup}
$\lambda > 0$ olsun. @prop:flr-maximal gereğince sağdaki birinci terim yalnızca ölçüsü en çok $2^d\varepsilon / \lambda$ olan bir kümede $\lambda$'dan büyüktür. İkinci terim için $\varepsilon / \lambda$ böyle bir sınırdır, çünkü $\lVert P(f - g) \rVert_1 \le \varepsilon$'dur. Demek ki sol taraf, ölçüsü en çok $(2^d + 1)\varepsilon / \lambda$ olan bir kümede $2\lambda$'dan büyüktür. Bu her $\varepsilon$ için doğrudur, dolayısıyla her $\lambda = 1, \frac12, \frac13, \dots$ için ölçü $0$'dır.
:::

## Fazla hızlı bir dizi

::: proposition prop:flr-bad-sequence (Limiti olmayan aralıklar)
$n \ge 1$ için $l_n = \lfloor \log_2 n \rfloor + 1$ olsun. Uzunlukları bunlar olan aralıkları art arda koyun: $c_1 = 0$, $c_{n+1} = c_n + l_n$ ve $F_n = [c_n, c_n + l_n)$. O zaman $(F_n)$, $\mathbb{Z}$'nin bir Følner dizisidir. Hilesiz paraların ölçüsüyle $\{0, 1\}^{\mathbb{Z}}$ üzerindeki kaydırma ve $f(x) = x_0$ için, hemen hemen her $x$ şunu sağlar:
$$ \limsup_{n \to \infty} A_{F_n}f(x) = 1 , \qquad \liminf_{n \to \infty} A_{F_n}f(x) = 0 . $$ {#eq:flr-bad}
:::

::: proof
$1$ adımı $F_n$'nin iki noktasını değiştirir ve $\frac{2}{l_n} \to 0$'dır. Demek ki @lem:flr-generators gereğince $(F_n)$ bir Følner dizisidir.

$A_{F_n}f(x)$ ortalaması, $u \in F_n$ olan $x_u$ sembollerinin ortalamasıdır. Hepsi $1$ ise ortalama $1$'dir. Bu $E_n$ olayının ölçüsü $2^{-l_n}$'dir. $l_n \le \log_2 n + 1$ olduğundan $2^{-l_n} \ge \frac{1}{2n}$'dir ve bu sayıların toplamı sonsuzdur. Aralıklar ayrıktır, dolayısıyla $E_n$ olayları bağımsızdır. Borel ve Cantelli'nin ikinci lemması (@thm:borel-cantelli-second) gereğince hemen hemen her $x$ sonsuz sayıda $E_n$'dedir. Aynısı, bütün sembollerin $0$ olması olayları için de doğrudur. Bütün ortalamalar $[0, 1]$'dedir, dolayısıyla @eq:flr-bad çıkar.
:::

Büyük $n$ için, @thm:flr-mean-ergodic gereğince, çoğu $x$'te ortalama $\frac12$'ye yakındır. Ama hemen hemen her $x$ tekrar tekrar bir istisna olur (@fig:flr-bad).

::: figure fig:flr-bad {fig=n16-flr-bad width=0.95 panels=2}
Solda: @prop:flr-bad-sequence içindeki ilk $F_n$ aralıkları, her $n$ için bir satır. Sağda: $200\,000$ hilesiz para atışından oluşan, hesaplanmış bir $x$ dizisi için, $n \le 15\,454$ ile $A_{F_n}f(x)$ ortalamaları. Büyük noktalar $1$ ve $0$ değerlerini gösterir; bunlar son kez $n = 4053$ ve $n = 14\,717$'de görülür.
:::

## Ilımlı diziler

$Q_n$ küpleri bunu dışlar. $k < n$ olmak üzere $u \in Q_n$ ve $v \in Q_k$ noktalarının $u - v$ farklarının hepsi $(-n, n)^d$'dedir ve bunlar $2^d\lvert Q_n \rvert$'den az noktadır.

::: definition def:flr-tempered (Ilımlı dizi)
Bir $(F_n)_{n \ge 1}$ Følner dizisi için, aşağıdakini sağlayan bir $C$ varsa bu diziye **ılımlı Følner dizisi** (tempered Følner sequence) denir:
$$ \Big\lvert \bigcup_{k<n} F_k^{-1}F_n \Big\rvert \le C \lvert F_n \rvert \qquad \text{şu değerlerin her biri için: } n \ge 2 . $$ {#eq:flr-tempered}
:::

@prop:flr-bad-sequence içindeki aralıklar için, arada boşluk olmadığından, birleşim $1$'den $c_n$'ye kadar bütün tam sayıları içerir. Burada $c_n \ge n - 1$'dir, ama $\lvert F_n \rvert \le \log_2 n + 1$'dir. Demek ki bu dizi ılımlı değildir.

::: theorem thm:flr-lindenstrauss (Lindenstrauss, ispatsız)
$(F_n)$, sayılabilir $\Gamma$ grubunun ılımlı bir Følner dizisi olsun ve $\Gamma$, $(X, \mathcal{B}, \mu)$ olasılık uzayı üzerinde etki etsin ve $\mu$'yü korusun. O zaman her $f \in L^1(\mu)$ için hemen her yerde $A_{F_n}f \to \mathbb{E}[f \mid \mathcal{I}_\Gamma]$'dır [@lindenstrauss2001].
:::

Her Følner dizisinin ılımlı bir alt dizisi vardır (@exr:flr-tempered-subsequence). Demek ki her sayılabilir amenabl grubun, noktasal teoremin bütün etkilerinde doğru olduğu bir dizisi vardır. Buradaki hiçbir ispat @thm:flr-lindenstrauss teoremine dayanmaz (@exr:flr-lindenstrauss alıştırmasına bakın).

::: check chk:flr-pointwise
1. @lem:flr-corners içinde $d = 1$, $a(0) = 1$ ve $u \ne 0$ için $a(u) = 0$ olsun. Küçük bir $\varepsilon > 0$ ile $\lambda = \frac1k - \varepsilon$ için $E$'yi bulun. @eq:flr-corners eşitsizliğinin iki tarafını karşılaştırın.
2. @prop:flr-bad-sequence içinde $\lfloor \log_2 n \rfloor + 1$ yerine $l_n = n$ olsun. $f$'nin ortalamalarının hemen her yerde $\frac12$'ye yakınsadığını ispatlayın. Bu dizi ılımlı mıdır?
:::
