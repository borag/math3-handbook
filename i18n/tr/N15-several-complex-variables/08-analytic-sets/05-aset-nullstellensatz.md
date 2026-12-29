---
title: "Sıfırlar teoremi"
source: content/N15-several-complex-variables/08-analytic-sets/05-aset-nullstellensatz.md
source_hash: "8380e87f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f_1, \dots, f_m$'nin ortak sıfırları üzerinde hangi filizler sıfırdır? Bütün $\sum g_if_i$ bileşimleri öyledir. Bir $f^N$ kuvveti böyle bir bileşimse $f$ de orada sıfırdır. Gerçek fonksiyonlar için başkaları da vardır. $x^2 + y^2$ polinomunun tek gerçek sıfırı $0$'dır ve $x$ orada sıfırdır, ama $x$'in hiçbir kuvveti $x^2 + y^2$'nin bir katı değildir. Karmaşık sayılar üzerinde başkaları yoktur.

::: theorem thm:aset-nullstellensatz (Rückert Nullstellensatz'ı) {lean="none: the version for polynomials is MvPolynomial.vanishingIdeal_zeroLocus_eq_radical in Mathlib"}
Her $I \subseteq \mathcal{O}_n$ ideali için $\mathcal{I}(\mathcal{V}(I)) = \sqrt{I}$'dır.
:::

Bu, **Rückert Nullstellensatz'ı**dır (Rückert's Nullstellensatz). Almanca sözcük sıfırlar teoremi demektir. Bir asal ideal için iş önceki kısımda yapılmıştır.

::: proof
*Asal idealler.* $I = \mathfrak{p}$ asal ve $d = \dim \mathcal{O}_n/\mathfrak{p}$ olsun. İfade doğrusal koordinatlara bağlı değildir. $d = n$ için $\mathfrak{p} = 0$'dır ve $0$ yakınında sıfır olan bir filiz $0$'dır. $d < n$ olsun ve @lem:aset-coordinates lemmasının koordinatlarını alın. $f$, $\mathcal{V}(\mathfrak{p})$ üzerinde sıfır olsun. Derecesi $k$'den küçük ve $\delta f - G(z_{d + 1}) \in \mathfrak{p}$ olan bir $G \in \mathcal{O}_d[t]$ polinomu vardır. $0$ yakınında ve $\delta(z') \ne 0$ olan $z'$ için, @thm:aset-parametrization gereğince, kümenin $z'$ üzerinde $k$ noktası vardır ve bunların $z_{d + 1}$ koordinatları birbirinden farklıdır. $G(z', \cdot)$ polinomu bu $k$ sayıda sıfırdır, dolayısıyla $0$'dır. O hâlde $G = 0$ ve $\delta f \in \mathfrak{p}$'dir. $\delta \notin \mathfrak{p}$ olduğundan $f \in \mathfrak{p}$ elde ederiz.

*Bütün idealler.* $I = \mathcal{O}_n$ için $\mathcal{V}(I)$ filizi boştur ve iki taraf da $\mathcal{O}_n$'dir. $I \ne \mathcal{O}_n$ olsun. Halka bir Noether halkasıdır, dolayısıyla @prop:pdec-minimal-exists gereğince $I$, primer ideallerin sonlu bir kesişimidir. Bunların radikalleri asaldır, dolayısıyla $\mathfrak{p}_i$ asal idealleriyle $\sqrt{I} = \mathfrak{p}_1 \cap \dots \cap \mathfrak{p}_r$'dir. @lem:aset-dictionary gereğince
$$ \mathcal{I}(\mathcal{V}(I)) = \mathcal{I} \Bigl( \bigcup_i \mathcal{V}(\mathfrak{p}_i) \Bigr) = \bigcap_i \mathcal{I}(\mathcal{V}(\mathfrak{p}_i)) = \bigcap_i \mathfrak{p}_i = \sqrt{I} . $$
:::

::: corollary cor:aset-primes (Filizler ve radikal idealler) {lean="none: rests on thm:aset-nullstellensatz"}
1. $A_x \mapsto \mathcal{I}(A_x)$ ve $I \mapsto \mathcal{V}(I)$ dönüşümleri, $x$'teki analitik küme filizleri ile $\mathcal{O}_{n, x}$'in $I = \sqrt{I}$ olan $I$ idealleri arasında birbirinin tersi olan birebir eşlemelerdir. İndirgenemez filizler asal ideallere aittir.
2. $f_1, \dots, f_m$ ve $f$, $0$ yakınında holomorf olsun ve $f$, $f_i$'lerin $0$ yakınındaki her ortak sıfırında sıfır olsun. O zaman bir $N$ ve holomorf $g_i$'ler için $0$ yakınında $f^N = \sum_i g_if_i$'dir.
3. $f_1, \dots, f_m \in \mathfrak{m}_n$ olsun. $0$ yakınındaki tek ortak sıfırları ancak ve ancak $I = (f_1, \dots, f_m)$ ideali $\mathfrak{m}_n$'nin bir kuvvetini içeriyorsa, yani ancak ve ancak $\dim_{\mathbb{C}} \mathcal{O}_n/I < \infty$ ise $0$'dır.
:::

::: proof
1. Bu, @thm:aset-nullstellensatz, @lem:aset-dictionary ve @prop:aset-components gereğince çıkar.
2. Bu, $I = (f_1, \dots, f_m)$ için teoremin fonksiyonlar için yazılmış biçimidir.
3. $\mathcal{V}(I) = \{0\}$ ise her koordinatın bir $z_j^N$ kuvveti $I$'dadır. Demek ki $I$, derecesi en az $nN$ olan her tek terimliyi içerir ve $\mathfrak{m}_n^{nN} \subseteq I$'dır. O zaman öteki sonlu sayıda tek terimli $\mathcal{O}_n/I$'yı gerer. Tersine, $\dim_{\mathbb{C}} \mathcal{O}_n/I$ sonlu olsun. $z_j$'nin kuvvetleri $I$ modülünde bir doğrusal bağıntı sağlar. Bağıntıyı, en küçük kuvveti ile tersinir bir elemanın çarpımı olarak yazar, tersinir elemana böler ve bir $N$ için $z_j^N \in I$ elde ederiz. Demek ki bütün koordinatlar $\mathcal{V}(I)$ üzerinde sıfırdır.
:::

1\. madde gereğince @sec:aset-parametrization kısmının sonuçları, $\mathfrak{p} = \mathcal{I}(A_x)$ ile, her indirgenemez $A_x$ filizi için geçerlidir. Bundan sonra @thm:aset-parametrization teoremini, $0$'ın yerinde $x$ noktasıyla, bu biçimde kullanırız.

::: example ex:aset-power (Hangi kuvvet?)
$I = (w^2 - z^3, zw) \subseteq \mathcal{O}_2$ olsun. Ortak bir sıfır için $z = 0$ ya da $w = 0$'dır, o zaman ikisi de $0$'dır. Demek ki $z$'nin ve $w$'nin kuvvetleri $I$'dadır. Şunları buluruz:
$$ z^4 = w \cdot zw - z(w^2 - z^3) , \qquad w^3 = w(w^2 - z^3) + z^2 \cdot zw . $$ {#eq:aset-power}
$w^2 = z^3$ olduğundan her filiz $I$ modülünde $1, z, z^2, z^3, w$'nin bir bileşimidir. Demek ki $\mathcal{O}_2/I$'nın boyutu en çok 5'tir. Boyut tam 5'tir. $I$'nın bir elemanı $a(w^2 - z^3) + b \, zw$'dir. Onun $1$, $z$, $z^2$ ve $w$ katsayıları $0$'dır, $w^2$ ile $z^3$ katsayılarının toplamı da $0$'dır. Bir $c_0 + c_1z + c_2z^2 + c_3z^3 + c_4w$ bileşimi $I$'daysa bütün $c_i$'ler $0$'dır. Özellikle $z^3 \notin I$'dır, dolayısıyla $z$ için en küçük üs $N = 4$'tür.

5 sayısının eğriler için bir anlamı vardır. $z = 0$ doğrusu $(t^2, t^3)$ sivri noktalı eğrisiyle 2. mertebeden, $w = 0$ doğrusu ise 3. mertebeden buluşur ve $2 + 3 = 5$'tir.
:::

::: check chk:aset-nullstellensatz
1. $I = (z^2, zw)$ olsun. $\mathcal{V}(I)$'yı ve $\sqrt{I}$'yı bulun. $\mathfrak{m}_2^N \subseteq I$ olan bir $N$ var mıdır?
2. $f \in \mathcal{O}_n$, indirgenemez bir $p$ filizinin sıfırları üzerinde sıfır olsun. @cor:aset-primes sonucunun 2. maddesinde hangi $N$ yeter?
:::
