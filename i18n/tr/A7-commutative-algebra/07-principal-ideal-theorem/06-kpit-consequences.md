---
title: "Sonuçlar"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/06-kpit-consequences.md
source_hash: "581ac362"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek türlü çarpanlama için bir test

Bir tek türlü çarpanlama bölgesinde sıfırdan farklı bir $\mathfrak{p}$ asalı indirgenemez bir $p$ elemanı içerir ve $(p)$, $\mathfrak{p}$'nin içinde bir asaldır. $\mathfrak{p}$'nin yüksekliği $1$ ise $(p) = \mathfrak{p}$ olur. Esas ideal teoremi, Noether bölgeleri için karşıtı verir.

::: proposition prop:kpit-ufd (Yüksekliği bir olan asallarla tek türlü çarpanlama)
Bir $A$ Noether bölgesi, ancak ve ancak $A$ içinde yüksekliği $1$ olan her asal esas ideal ise bir tek türlü çarpanlama bölgesidir.
:::

::: lean prop:kpit-ufd
:::

İspat @exr:kpit-ufd alıştırmasıdır. Karşıt için, alıştırmanın gösterdiği gibi, bir Noether bölgesinin sıfırdan farklı ve tersinir olmayan her elemanı indirgenemez elemanların bir çarpımıdır. Öyleyse $a$ indirgenemez ve $\mathfrak{p}$, $(a)$ üzerinde minimal olan bir asal olsun. O zaman @prop:kpit-principal-prime gereğince $\mathfrak{p}$'nin yüksekliği $1$'dir, dolayısıyla $\mathfrak{p} = (p)$ olur. Şimdi $p$, $a$'yı böler ve $a$ indirgenemezdir, dolayısıyla $(a) = (p)$ asaldır. A4, @prop:ufd-prime-criterion ispatı bitirir.

::: example ex:kpit-cone-not-ufd (Koni faktöriyel değildir)
$A = k[x, y, z, w]/(xw - yz)$, @ex:kpit-quadric-cone örneğindeki halka ve $\mathfrak{m} = (x, y, z, w)$ olsun. $A$'nın $\mathfrak{p} = (x, y)$ asalının yüksekliği $1$'dir. Bu asal esas ideal değildir. $xw - yz$ bağıntısının derecesi $2$'dir, dolayısıyla $A$ içinde derecesi $1$ olan formlar, tabanı $x, y, z, w$ olan bir uzay oluşturur. $\mathfrak{p}$ içindekiler, $x$ ile $y$'nin gerdiği düzlemi oluşturur, $\mathfrak{m}\mathfrak{p}$'nin ise derecesi $2$'den küçük, sıfırdan farklı elemanı yoktur. Demek ki $\mathfrak{p}/\mathfrak{m}\mathfrak{p}$'nin $k$ üzerindeki boyutu en az $2$'dir ve $\mathfrak{p}$ iki üretece ihtiyaç duyar. Simetri gereğince $(x, z)$ de esas ideal değildir. @prop:kpit-ufd gereğince $A$ bir tek türlü çarpanlama bölgesi değildir. Gerçekten de $x \cdot w = y \cdot z$ olur.
:::

## Bir polinom halkasının boyutu

Bir $A$ halkasının bir $\mathfrak{p}$ asalı için, katsayıları $\mathfrak{p}$ içinde olan polinomların $\mathfrak{p}[x] = \mathfrak{p} A[x]$ ideali asaldır, çünkü $A[x]/\mathfrak{p}[x] \cong (A/\mathfrak{p})[x]$ bir tamlık bölgesidir. $A$'ya daraltılmışı $\mathfrak{p}$'dir.

::: theorem thm:kpit-polynomial (Bir polinom halkasının boyutu)
Bir $A$ Noether halkası için $\dim A[x] = \dim A + 1$ olur.
:::

::: proof
*Alt sınır.* $A$'nın bir $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r$ asallar zinciri, $A[x]$ içinde
$$ \mathfrak{p}_0[x] \subsetneq \dots \subsetneq \mathfrak{p}_r[x] \subsetneq \mathfrak{p}_r[x] + (x) $$
zincirini verir. Son ideal asaldır, çünkü bölüm halkası $A/\mathfrak{p}_r$'dir. Demek ki $\dim A[x] \ge \dim A + 1$ olur. Bu kısım her halka için geçerlidir.

*Üst sınır.* $\mathfrak{Q}$, $A[x]$'in bir asalı ve $\mathfrak{p} = \mathfrak{Q} \cap A$ olsun. $\operatorname{ht}(\mathfrak{Q}) \le \operatorname{ht}(\mathfrak{p}) + 1$ olduğunu gösteririz; bu, sınırı verir. $S = A \setminus \mathfrak{p}$ olsun. O zaman $S^{-1}(A[x]) = A_{\mathfrak{p}}[x]$ olur ve $\mathfrak{Q}$, $S$ ile kesişmez. @thm:lclz-prime-correspondence gereğince $S$'de yerelleştirmek, $\mathfrak{Q}$'nun içindeki ve $\mathfrak{p}$'nin içindeki asalları korur, dolayısıyla iki yüksekliği de korur. Demek ki $A$'nın maksimal ideali $\mathfrak{p}$ olan bir yerel halka olduğunu varsayabiliriz. O zaman $k = A/\mathfrak{p}$ bir cisimdir ve @cor:kpit-local-finite gereğince $d = \operatorname{ht}(\mathfrak{p})$ sonludur.

@thm:kpit-converse teoreminin 2. maddesi gereğince, $\mathfrak{p}$'nin $J = (a_1, \dots, a_d)$'yi içeren biricik asal olmasını sağlayan $a_1, \dots, a_d$ vardır. $\mathfrak{q}$, $A[x]$'in $J A[x] \subseteq \mathfrak{q} \subseteq \mathfrak{Q}$ olan bir asalı olsun. O zaman $J \subseteq \mathfrak{q} \cap A \subseteq \mathfrak{p}$, dolayısıyla $\mathfrak{q} \cap A = \mathfrak{p}$ ve $\mathfrak{q} \supseteq \mathfrak{p}[x]$ olur.

$\mathfrak{Q} = \mathfrak{p}[x]$ ise bu, $\mathfrak{Q}$'nun $J A[x]$ üzerinde minimal olduğunu gösterir. $A[x]$ halkası A4, @thm:noeth-hilbert-basis gereğince Noether halkasıdır, dolayısıyla @thm:kpit-height gereğince $\operatorname{ht}(\mathfrak{Q}) \le d$ olur. Aksi hâlde $\mathfrak{Q}/\mathfrak{p}[x]$, $A[x]/\mathfrak{p}[x] \cong k[x]$'in sıfırdan farklı bir asalıdır. Bir $f \in \mathfrak{Q}$'nun sınıfı tarafından üretilir, dolayısıyla $\mathfrak{Q} = \mathfrak{p}[x] + (f)$ olur. Yukarıdaki gibi olan ve $f$'yi içeren bir $\mathfrak{q}$ asalı $\mathfrak{p}[x] + (f) = \mathfrak{Q}$'yu içerir. Demek ki $\mathfrak{Q}$, $(a_1, \dots, a_d, f)$ üzerinde minimaldir ve @thm:kpit-height gereğince $\operatorname{ht}(\mathfrak{Q}) \le d + 1$ olur.
:::

::: lean thm:kpit-polynomial
:::

Tümevarımla $\dim A[x_1, \dots, x_n] = \dim A + n$ olur. Bir cisim için bu, yeniden @cor:nlst-polynomial-dimension sonucunun 1. maddesindeki ilk iddiadır, bu kez aşkınlık dereceleri olmadan. $A = \mathbb{Z}$ için $\dim \mathbb{Z}[x_1, \dots, x_n] = n + 1$ verir; bu, @prop:prsp-dim-zx önermesini genişletir.

::: check chk:kpit-consequences
1. @prop:kpit-ufd önermesini kullanarak bir esas ideal bölgesinin bir tek türlü çarpanlama bölgesi olduğunu gösterin.
2. İspatın alt sınırıyla $\mathbb{Z}[x, y]$ içinde uzunluğu $3$ olan bir zincir bulun.
:::
