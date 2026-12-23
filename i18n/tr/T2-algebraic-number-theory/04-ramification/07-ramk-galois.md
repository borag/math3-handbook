---
title: "Galois genişlemeleri"
source: content/T2-algebraic-number-theory/04-ramification/07-ramk-galois.md
source_hash: "c7a5b5a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuadratik bir cisimde $p$'nin üstündeki bütün asalların $e$'si aynı ve $f$'si aynıdır. $\mathbb{Q}(\sqrt[3]{2})$'de bu, $p = 5$ için bozulur. Aradaki fark, kuadratik bir cismin $\mathbb{Q}$ üzerinde Galois olmasıdır. Bir Galois genişlemesinde grup, $p$'nin üstündeki asalları birbirine taşır ve bunlardan birini yerinde tutan alt grup $e$ ve $f$ sayılarını içerir.

## Grup asalları permüte eder

$L/K$, sayı cisimlerinin, grubu $G$ olan bir Galois genişlemesi olsun. $\sigma \in G$ için $\sigma(\mathcal{O}_L) = \mathcal{O}_L$'dir, çünkü $\sigma$, $\mathbb{Z}$ üzerindeki monik polinomları korur. $\mathfrak{P}$, $L$'nin $\mathfrak{p}$'nin üstündeki bir asalı ise $\sigma\mathfrak{P}$ de öyledir, çünkü $\sigma$, $\mathfrak{p}$'nin elemanlarını sabit bırakır.

::: theorem thm:ramk-transitive (Bir asalın üstündeki asallar eşleniktir)
$L/K$, grubu $G$ olan bir Galois genişlemesi ve $\mathfrak{p}$, $K$'nin bir asalı olsun. $L$'nin $\mathfrak{p}$'nin üstündeki herhangi iki $\mathfrak{P}$ ve $\mathfrak{P}'$ asalı için $\sigma\mathfrak{P} = \mathfrak{P}'$ olan bir $\sigma \in G$ vardır. $\mathfrak{p}$'nin üstündeki bütün asalların $e$ dallanma indeksi aynıdır ve $f$ kalan sınıfı derecesi aynıdır. Sayıları $g$ ise şu geçerlidir:
$$ efg = [L : K] . $$ {#eq:ramk-efg}
:::

::: proof
$\mathfrak{P}'$'nün $\sigma\mathfrak{P}$ asallarından hiçbiri olmadığını varsayalım. Çin kalan teoremi gereğince, $\mathfrak{P}'$ modülünde $x \equiv 0$ ve her $\sigma\mathfrak{P}$ modülünde $x \equiv 1$ olan bir $x \in \mathcal{O}_L$ vardır. $y = \prod_{\sigma \in G}\sigma(x)$ normu $\mathcal{O}_K$'dedir ve $x$'in bir katıdır. Demek ki $y \in \mathfrak{P}' \cap \mathcal{O}_K = \mathfrak{p} \subseteq \mathfrak{P}$ olur. $\mathfrak{P}$ bir asal ideal olduğundan bir $\sigma(x)$, $\mathfrak{P}$'dedir. O zaman $x \in \sigma^{-1}\mathfrak{P}$ olur; bu, $x \equiv 1$ ile çelişir.

Şimdi $\sigma\mathfrak{P} = \mathfrak{P}'$ olsun. $\sigma$'yı $\mathfrak{p}\mathcal{O}_L$'nin ayrılışına uyguluyoruz. $\mathfrak{p}\mathcal{O}_L$ ideali değişmez, dolayısıyla $\mathfrak{P}$ ve $\mathfrak{P}'$'nün üsleri aynıdır. Ayrıca $\sigma$, $\mathcal{O}_K/\mathfrak{p}$'yi sabit bırakan bir $\mathcal{O}_L/\mathfrak{P} \cong \mathcal{O}_L/\mathfrak{P}'$ izomorfizması üretir. Demek ki kalan sınıfı dereceleri eşittir. O zaman @eq:ramk-fundamental, $gef = [L : K]$'dir.
:::

::: lean thm:ramk-transitive
:::

Demek ki $5$'in üstünde $f = 2$ olan bir asalın yanında $f = 1$ olan bir asalın bulunması, $\mathbb{Q}(\sqrt[3]{2})$'nin $\mathbb{Q}$ üzerinde Galois olmadığını ispatlar.

## Ayrışma ve eylemsizlik

::: definition def:ramk-decomposition (Ayrışma grubu ve eylemsizlik grubu)
$L/K$, grubu $G$ olan bir Galois genişlemesi ve $\mathfrak{P}$, $L$'nin $\mathfrak{p}$'nin üstündeki bir asalı olsun. $\mathfrak{P}$'nin **ayrışma grubu** (decomposition group) şudur:
$$ D(\mathfrak{P}) = \{\sigma \in G : \sigma\mathfrak{P} = \mathfrak{P}\} . $$
$\mathfrak{P}$ ile gösterilen **asalın eylemsizlik grubu** (inertia group of a prime) şudur:
$$ I(\mathfrak{P}) = \{\sigma \in G : \sigma(x) \equiv x \pmod{\mathfrak{P}} \text{, şunların her biri için: }x \in \mathcal{O}_L\} . $$
:::

::: lean def:ramk-decomposition
:::

$I(\mathfrak{P})$'nin bir elemanı $\mathfrak{P}$'yi $\mathfrak{P}$'ye gönderir, dolayısıyla $I(\mathfrak{P}) \subseteq D(\mathfrak{P})$ olur. @thm:ramk-transitive gereğince $\mathfrak{P}$'nin yörüngesinin $g$ elemanı vardır, dolayısıyla $\lvert D(\mathfrak{P}) \rvert = \lvert G \rvert/g = ef$ olur. $\tau \in G$ için tanımlar şunu verir:
$$ D(\tau\mathfrak{P}) = \tau D(\mathfrak{P})\tau^{-1} , \qquad I(\tau\mathfrak{P}) = \tau I(\mathfrak{P})\tau^{-1} . $$ {#eq:ramk-conjugate-groups}
Demek ki $\mathfrak{p}$ asalı bu grupları yalnızca eşlenik alma farkıyla belirler. Değişmeli bir genişlemede bunlar yalnızca $\mathfrak{p}$'ye bağlıdır.

$k = \mathcal{O}_K/\mathfrak{p}$ ve $\ell = \mathcal{O}_L/\mathfrak{P}$ olsun. $D(\mathfrak{P})$'nin bir elemanı $\ell$ üzerinde etki eder ve $k$'yi sabit bırakır. Bu, bir $D(\mathfrak{P}) \to \operatorname{Gal}(\ell/k)$ homomorfizmasıdır ve çekirdeği $I(\mathfrak{P})$'dir. Özel olarak $I(\mathfrak{P})$, $D(\mathfrak{P})$'de normaldir. İki grubun sabit cisimleri için $L^D$ ve $L^I$ yazıyoruz.

::: proposition prop:ramk-decomposition (İki grubun yaptığı)
$D = D(\mathfrak{P})$ ve $I = I(\mathfrak{P})$ olsun; $e$ ve $f$, $\mathfrak{P}$'nin $\mathfrak{p}$ üzerindeki sayıları olsun.

1. $D \to \operatorname{Gal}(\ell/k)$ homomorfizması örtendir. Demek ki $\lvert D \rvert = ef$, $\lvert I \rvert = e$'dir ve $D/I$, mertebesi $f$ olan bir devirli gruptur.
2. $\mathfrak{P} \cap L^D$ asalının $\mathfrak{p}$ üzerindeki dallanma indeksi $1$ ve kalan sınıfı derecesi $1$'dir; $\mathfrak{P}$, $L$'nin onun üstündeki biricik asalıdır.
3. $\mathfrak{P} \cap L^D$ asalı $L^I$'da, kalan sınıfı derecesi $f$ olmak üzere atıldır ve $\mathfrak{P} \cap L^I$, $L$'de, dallanma indeksi $e$ olmak üzere tam dallanır.
:::

::: lean prop:ramk-decomposition
:::

İspat, çözümü tam olarak verilen @exr:ramk-decomposition alıştırmasıdır. @fig:ramk-tower sonucu gösterir. $K$'den $L$'ye çıkarken $\mathfrak{P}$ asalı üç sayısını birbiri ardına alır. Önce asalların sayısı, sonra kalan sınıfı derecesi, sonra dallanma gelir.

::: figure fig:ramk-tower {fig=t2-ramk-tower width=0.95}
Solda, $\mathfrak{P}$'nin ayrışma cismi ile eylemsizlik cisminin kulesi, her basamağın $e$ ve $f$'siyle. Sağda, $x^3 - 2$'nin parçalanma cisminde $2$'nin üstündeki asal. Burada $g = 1$, $f = 2$ ve $e = 3$'tür.
:::

::: pitfall pit:ramk-decomposition-field
2\. madde $L^D$'nin yalnız bir asalı üzerinedir, hepsi üzerine değildir. Genel olarak $\mathfrak{p}$, $L^D$'de tam parçalanmaz. Sıradaki örnekte $p = 5$ için $L^D$ bir kübik cisimdir ve $5$ onun içinde, normu $5$ olan bir asal ile normu $25$ olan bir asalın çarpımıdır. $\mathfrak{P} \cap L^D$ asalı birincisidir.
:::

::: example ex:ramk-s3 (x³ − 2'nin parçalanma cismi)
$\theta = \sqrt[3]{2}$, $\omega = \zeta_3$ ve $L = \mathbb{Q}(\theta, \omega)$ olsun. $G$ grubu $S_3$'tür ve A5, @prop:ftgt-s3, $\mathbb{Q}$ ile $L$ arasındaki cisimleri listeler. $e$, $f$ ve $g$'yi $\mathbb{Q}(\theta)$'daki ve $\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$'teki biçimlerden buluyoruz, çünkü $e$ ve $f$ kulelerde çarpımsaldır.

| $p$ | $e$ | $f$ | $g$ | $D$ | $I$ |
| --- | --- | --- | --- | --- | --- |
| 5 | 1 | 2 | 3 | mertebe $2$ | $1$ |
| 7 | 1 | 3 | 2 | $A_3$ | $1$ |
| 31 | 1 | 1 | 6 | $1$ | $1$ |
| 2 | 3 | 2 | 1 | $S_3$ | $A_3$ |
| 3 | 6 | 1 | 1 | $S_3$ | $S_3$ |

- $p = 5$ için $\mathbb{Q}(\theta)$'da $f = 2$ olan bir asal ve $e = f = 1$ olan bir asal vardır. Demek ki $f$ çift sayıdır ve $\lvert D \rvert = ef$ çift sayıdır. $D$, $S_3$ olsaydı $5$'in üstünde yalnızca bir asal olurdu, ama $\mathbb{Q}(\theta)$'da iki tane vardır. Demek ki $\lvert D \rvert = 2$ olur. $L$'nin üç asalının ayrışma grupları, mertebesi $2$ olan üç alt gruptur.
- $p = 7$ için $\mathbb{Q}(\theta)$'da $f = 3$'tür ve $7$, $\mathbb{Q}(\omega)$'da parçalanır, dolayısıyla $3 \mid f$ ve $2 \mid g$ olur.
- $31$ asalı her iki cisimde de tam parçalanır ve $L$ bunların bileşik cismidir. Demek ki $L$'de tam parçalanır (@exr:ramk-composite).
- $p = 2$ için $\mathbb{Q}(\theta)$'da $e = 3$ ve $\mathbb{Q}(\omega)$'da $f = 2$'dir. $p = 3$ için birinci cisimde $e = 3$, ikincide $e = 2$'dir. Demek ki her iki durumda da $6 \mid ef$ olur.
:::

## Alt cisimler

Ayrışma grupları, Galois olmayan cisimlerdeki biçimi de söyler. Bu, kendi Galois kapanışının içindeki bir $E$ cismi için yararlıdır.

::: proposition prop:ramk-split-subfield (Bir alt cisimde tam parçalanma) {lean="none: the criterion for a subfield needs a count of primes by double cosets of the Galois group, which Mathlib does not have"}
$L/K$, grubu $G$ olan bir Galois genişlemesi olsun, $K \subseteq E \subseteq L$ olsun ve $H = \operatorname{Gal}(L/E)$ olsun. $K$'nin bir $\mathfrak{p}$ asalı $E$'de ancak ve ancak $L$'nin $\mathfrak{p}$'nin üstündeki her $\mathfrak{P}$ asalı için $D(\mathfrak{P}) \subseteq H$ ise tam parçalanır. $L$, $E$'nin $K$ üzerindeki Galois kapanışı ise $\mathfrak{p}$, $E$'de ancak ve ancak $L$'de tam parçalanırsa tam parçalanır.
:::

::: proof
$\mathfrak{P}$, $L$'nin $\mathfrak{p}$'nin üstündeki bir asalı ve $\mathfrak{q} = \mathfrak{P} \cap E$ olsun. $\mathfrak{P}$'nin $L/E$'deki ayrışma grubu $D(\mathfrak{P}) \cap H$'dir, dolayısıyla mertebesi $e(\mathfrak{P}/\mathfrak{q})f(\mathfrak{P}/\mathfrak{q})$'dur. @eq:ramk-tower-ef ile şunu elde ederiz:
$$ e(\mathfrak{q}/\mathfrak{p})f(\mathfrak{q}/\mathfrak{p}) = [D(\mathfrak{P}) : D(\mathfrak{P}) \cap H] . $$ {#eq:ramk-subfield}
Bu ancak ve ancak $D(\mathfrak{P}) \subseteq H$ ise $1$'dir. $E$'nin $\mathfrak{p}$'nin üstündeki her asalı $\mathfrak{P} \cap E$ biçimindedir. Bu, birinci iddiayı ispatlar.

@eq:ramk-conjugate-groups gereğince bütün $\mathfrak{P}$'ler için koşul, tek bir $D(\mathfrak{P})$ grubunun her $\tau \in G$ için $\tau H\tau^{-1}$ içinde olduğunu söyler. Bu grupların kesişimi $G$'de normaldir ve sabit cismi, $K$'nin $E$'yi içeren en küçük Galois genişlemesidir. Bu $L$ ise kesişim $1$'dir. Demek ki $D(\mathfrak{P}) = 1$, yani $L$'de $e = f = 1$ olur.
:::

::: check chk:ramk-galois
1. $\mathbb{Q}$'nun bir Galois genişlemesinin derecesi $6$'dır ve $p$ onda dallanır. @eq:ramk-efg eşitliğinin izin verdiği $(e, f, g)$ üçlülerini listeleyin.
2. $L = \mathbb{Q}(i, \sqrt5)$ olsun. $2$'nin üstündeki ve $5$'in üstündeki asallar için $D$ ve $I$'yı bulun.
3. @ex:ramk-s3 örneğinde $p = 7$ için $L^D$ nedir ve $7$ onda nasıl çarpanlarına ayrılır?
:::
