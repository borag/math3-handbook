---
title: "Bağlantı: bir yörünge boyunca ortalamalar"
source: content/N23-special-functions-asymptotics-approximation/03-summability/10-smby-link-ergodic.md
source_hash: "9a3a490d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, ergodik teorinin zaman ortalamalarının Cesàro ortalamaları olduğunu ve bu bölümün kapsamalarının onlara ne kattığını gösterir.

## Bir yörünge boyunca ortalamalar {#sec:smby-link-orbit link=N16}

$T$, $X$ üzerindeki bir $\mu$ olasılık ölçüsünü koruyan bir dönüşüm, $f$ de $X$ üzerinde bir fonksiyon olsun. Bir $x$ noktasının yörüngesi $x, Tx, T^2 x, \dots$'tir ve onun boyunca $f(x), f(Tx), f(T^2 x), \dots$ sayılarını görürüz. Bu dizi nadiren yakınsar. $Tx = x + \sqrt2$ (mod 1) dönmesi ve $[0, \frac12)$ üzerinde $f = 1$, $[\frac12, 1)$ üzerinde $f = 0$ olan fonksiyon için dizi sonsuza dek 0 ile 1 arasında sıçrar.

N16'daki zaman ortalamaları şunlardır:
$$ A_N f(x) = \frac1N \sum_{n=0}^{N-1} f(T^n x) . $$
Bu, $s_n = f(T^n x)$ dizisinin $\sigma_{N-1}$ Cesàro ortalamasıdır. Demek ki bir ergodik teorem, bir dizinin $(C, 1)$ toplanabilir olduğunu söyler ve toplamı bulur. Noktasal ergodik teorem (@thm:bkh-birkhoff) bunu her integrallenebilir $f$ ve hemen her $x$ için verir. Toplam, $f$'nin değişmez kümeler üzerindeki koşullu beklenen değeridir ve ergodik bir $T$ için $\int f \, d\mu$ sabitidir. Ortalama ergodik teorem (@thm:bkh-von-neumann) $L^2(\mu)$ uzayı üzerine bir ifadedir: her $f \in L^2(\mu)$ için $f \circ T^n$ fonksiyonlarının Cesàro ortalamaları normda yakınsar.

Bu bölüm ne katar? @thm:smby-cesaro-inclusion ve @thm:smby-cesaro-abel gereğince aynı toplam, aynı $x$ noktaları için başka ortalamalardan da gelir:
$$ \lim_{r \to 1-} (1 - r) \sum_{n=0}^{\infty} r^n f(T^n x) = \lim_{N \to \infty} A_N f(x) \quad \text{şunlar için: hemen her } x . $$ {#eq:smby-discounted}
Sol tarafta gelecek, her adımda bir $r$ çarpanıyla, giderek daha az sayılır. Böyle toplamlar, gelecekteki bir ödemenin bugünkü değeri daha küçük olduğunda ortaya çıkar. Yeni bir ergodik teoreme gerek yoktur, çünkü gerektirme her bir dizi için ayrı ayrı doğrudur.

@thm:smby-steinhaus ise bir sınır koyar. Hiçbir düzenli matris, sıfırlardan ve birlerden oluşan bütün dizileri toplamaz. Demek ki bir ergodik teorem, sıfırlardan ve birlerden oluşan her dizinin bir yörünge olduğu bir sistemin her $x$ noktası için geçerli olamaz. “Hemen her” sözü orada, her düzenli matrisin ortalamaları için, gereklidir.

::: check chk:smby-link-ergodic
1. $T$, $[0, 1)$ üzerinde (mod 1) $\alpha = \frac13$ kadar bir dönme olsun. $[0, \frac12)$ üzerinde $f = 1$, $[\frac12, 1)$ üzerinde $f = 0$ ve $x = 0$ için $\lim A_N f(x)$'i hesaplayın. Bu, $\int f$ midir?
2. $s_n = f(T^n x)$, $(C, 1)$ toplanabilir olsun. $s_{2n}$ dizisi de $(C, 1)$ toplanabilir olmak zorunda mıdır?
:::
