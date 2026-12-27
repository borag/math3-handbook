---
title: "Ayrık değerleme halkalarının bir genişlemesinin diferenti"
source: content/T5-local-fields/08-different-discriminant/02-ldif-different.md
source_hash: "0a161d7f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L/K$, $K$ tam cisminin sonlu ayrılabilir bir genişlemesi olsun. $\mathcal{O}_L$'nin bir elemanının izi $\mathcal{O}_K$'dedir, çünkü bütün eşleniklerin değerlemesi aynıdır (@cor:lext-conjugates). @eq:ramk-dual içindeki gibi, $L$'nin bu özelliği güçlü bir biçimde taşıyan bütün elemanlarını soruyoruz:
$$ \mathcal{O}_L^\vee = \{x \in L : \operatorname{Tr}_{L/K}(xy) \in \mathcal{O}_K \text{, şunların her biri için: } y \in \mathcal{O}_L\} . $$ {#eq:ldif-dual}
Bu, $\mathcal{O}_L$'nin iz formuna göre dualidir. $\mathcal{O}_L$'yi içerir ve $\mathcal{O}_L$ ile çarpma altında kapalıdır. Ayrılabilir bir genişlemenin iz formu dejenere değildir (A7, @lem:intx-trace-form). Demek ki dualin elemanlarının bir ortak paydası vardır; @lem:ramk-dual lemmasının ispatı bunu hiç değişmeden verir. O hâlde dual, $\mathcal{O}_L$'nin bir kesirli idealidir ve bir ayrık değerleme halkasında bu şu demektir:
$$ \mathcal{O}_L^\vee = \Pi^{-d}\mathcal{O}_L \quad \text{bir tam sayı ile: } d \geq 0 . $$ {#eq:ldif-exponent}

::: definition def:ldif-different (Diferent ve diskriminant)
1. $L/K$ için **genişlemenin diferenti** (different of an extension) $\mathfrak{D}_{L/K} = (\mathcal{O}_L^\vee)^{-1} = \Pi^d\mathcal{O}_L$ idealidir. Onun $d$ üssü için $d(L/K)$ yazıyoruz.
2. $w_1, \dots, w_n$, $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerinde bir tabanı olsun. $L/K$ için **genişlemenin diskriminantı** (discriminant of an extension), $\mathcal{O}_K$'nin, $\det(\operatorname{Tr}_{L/K}(w_iw_j))$'nin ürettiği $\mathfrak{d}_{L/K}$ idealidir.
:::

::: lean def:ldif-different
:::

Başka bir taban, determinantı $\mathcal{O}_K$'nin bir biriminin karesiyle değiştirir. Demek ki diskriminant tabana bağlı değildir. Üstelik determinantın, $K^\times$'de birimlerin kareleri modülünde bir sınıfı vardır ve bu, idealden daha incedir. Bize yalnızca ideal gerekir. Diferent $L$'de, diskriminant $K$'de yaşar.

::: example ex:ldif-two-fields (İki kuadratik cisim)
$L = \mathbb{Q}_2(\sqrt3)$ olsun. O zaman @ex:lrmg-quadratic-two gereğince $\mathcal{O}_L = \mathbb{Z}_2[\sqrt3]$'tür ve $1, \sqrt3$ bir tabandır. İzler matrisi, elemanları $2$ ve $6$ olan köşegen matristir. Demek ki $\mathfrak{d}_{L/\mathbb{Q}_2} = 4\mathbb{Z}_2$'dir. $x + y\sqrt3$ sayısı ancak ve ancak $2x$ ve $6y$, $\mathbb{Z}_2$'de ise dualdedir. Demek ki dual $\frac12\mathcal{O}_L$'dir. $v_L(2) = 2$ olduğundan $d(L/\mathbb{Q}_2) = 2$'dir.

$1, \sqrt2$ tabanıyla $L = \mathbb{Q}_2(\sqrt2)$ olsun. Matrisin elemanları $2$ ve $4$'tür, dolayısıyla $\mathfrak{d}_{L/\mathbb{Q}_2} = 8\mathbb{Z}_2$'dir. Şimdi $x + y\sqrt2$ ancak ve ancak $2x$ ve $4y$, $\mathbb{Z}_2$'de ise dualdedir. $\frac12$ ve $\frac14\sqrt2$ sayılarının değerlemeleri $-2$ ve $4 \cdot (-1) + 1 = -3$'tür. Demek ki dual $\Pi^{-3}\mathcal{O}_L$'dir ve $d(L/\mathbb{Q}_2) = 3$'tür. @fig:ldif-dual düzeyleri gösterir.
:::

::: figure fig:ldif-dual {fig=t5-ldif-dual width=0.95}
$L = \mathbb{Q}_2(\sqrt2)$ için $\mathcal{O}_L$'nin duali. Üst satırda, her düzeyde bir $2^i$ ya da $2^i\sqrt2$ elemanıyla $v_L$'nin düzeyleri vardır. Dual $-3$ düzeyinde başlar. Oklar, alt satırın her düzeyindeki en büyük izin değerlemesine gider. $\geq -3$ olan bir düzeyden gelen hiçbir izin değerlemesi negatif değildir.
:::

Resim $d$ üssünden fazlasını gösterir: her idealin izini verir. Sıradaki önermede bu olgu ve iki başka olgu vardır.

::: proposition prop:ldif-rules (Diferent için kurallar) {lean="none: this library has stated only the rule for the different in a tower"}
1. $v_K(\mathfrak{d}_{L/K}) = f \cdot d(L/K)$'dir. Demek ki $\mathfrak{d}_{L/K}$, $\mathfrak{D}_{L/K}$'nin elemanlarının normlarının ürettiği idealdir.
2. $M/L$ sonlu ayrılabilir bir genişleme olsun. O zaman
$$ d(M/K) = d(M/L) + e(M/L)\,d(L/K) , $$ {#eq:ldif-tower}
yani $\mathfrak{D}_{M/K} = \mathfrak{D}_{M/L} \cdot \mathfrak{D}_{L/K}\mathcal{O}_M$'dir. Diskriminantlar için
$$ \mathfrak{d}_{M/K} = \mathfrak{d}_{L/K}^{\,[M : L]} \cdot N_{L/K}(\mathfrak{d}_{M/L}) . $$ {#eq:ldif-tower-disc}
3. Her $m$ tam sayısı için $\operatorname{Tr}_{L/K}(\Pi^m\mathcal{O}_L) = \pi^r\mathcal{O}_K$'dir; burada $r = \bigl\lfloor \frac{m + d(L/K)}e \bigr\rfloor$'dir.
:::

::: proof
*Madde 1.* $w_1, \dots, w_n$, $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerinde bir tabanı ve $w_1^\vee, \dots, w_n^\vee$, $L$'nin iz formu için dual tabanı olsun. @thm:ramk-different-norm ispatındaki gibi $w_j^\vee$'ler $\mathcal{O}_L^\vee$'nin $\mathcal{O}_K$ üzerinde bir tabanıdır ve $w_i = \sum_j \operatorname{Tr}(w_iw_j)w_j^\vee$'dir. Demek ki izler matrisi, $\mathcal{O}_L^\vee$'yi $\mathcal{O}_L$ üzerine gönderen $K$-doğrusal bir $L \to L$ dönüşümüne aittir. $\Pi^d$ ile çarpma bu türden başka bir dönüşümdür. İki dönüşüm, $\mathcal{O}_K$-modülü olarak $\mathcal{O}_L$'nin bir otomorfizması farkıyla aynıdır ve bu otomorfizmanın determinantı bir birimdir. Demek ki $\det(\operatorname{Tr}(w_iw_j))$'nin değerlemesi $N_{L/K}(\Pi^d)$'ninkiyle aynıdır. Bu, @thm:lext-ef teoreminin 3. maddesi gereğince $f \cdot d$'dir.

*Madde 2.* $x \in M$ olsun. $\operatorname{Tr}_{M/L}(x\mathcal{O}_M)$ kümesi $\mathcal{O}_L$ ile çarpma altında kapalıdır. Demek ki dualin tanımı gereğince $\operatorname{Tr}_{L/K}$ onu ancak ve ancak bu küme $\mathcal{O}_L^\vee = \Pi^{-d(L/K)}\mathcal{O}_L$'nin içinde ise $\mathcal{O}_K$'nin içine gönderir. $M/K$'nin izi $\operatorname{Tr}_{L/K} \circ \operatorname{Tr}_{M/L}$'dir. O hâlde
$$ x \in \mathcal{O}_M^\vee \text{, şunun için: } M/K \iff \operatorname{Tr}_{M/L}\bigl( \Pi^{d(L/K)}x\,\mathcal{O}_M \bigr) \subseteq \mathcal{O}_L \iff v_M(\Pi^{d(L/K)}x) \geq -d(M/L) . $$
$v_M(\Pi) = e(M/L)$ olduğundan bu, $v_M(x) \geq -d(M/L) - e(M/L)d(L/K)$ olduğunu söyler ve @eq:ldif-tower bundan çıkar. Diskriminantlar için $f(M/K) = f(M/L)f(L/K)$ ile çarpın ve $e(M/L)f(M/L) = [M : L]$ ile birlikte 1. maddeyi üç genişleme için kullanın.

*Madde 3.* $T = \operatorname{Tr}_{L/K}(\Pi^m\mathcal{O}_L)$ kümesi $\mathcal{O}_K$ ile çarpma altında kapalıdır. $0$ değildir, çünkü iz formu dejenere değildir, ve bir $\pi^r\mathcal{O}_K$'nin içindedir. Bir $r$ tam sayısı için $T \subseteq \pi^r\mathcal{O}_K$ ancak ve ancak $\operatorname{Tr}_{L/K}(\pi^{-r}\Pi^m\mathcal{O}_L) \subseteq \mathcal{O}_K$ ise, dolayısıyla ancak ve ancak $m - er \geq -d(L/K)$ ise geçerlidir. Bu türden en büyük $r$, $\lfloor \frac{m + d(L/K)}e \rfloor$'dir ve bu $r$ için $T = \pi^r\mathcal{O}_K$'dir.
:::

::: example ex:ldif-traces (Düzeylerin izleri)
$L = \mathbb{Q}_2(\sqrt2)$ için $e = 2$ ve $d = 3$'tür. Demek ki $\lfloor \frac32 \rfloor = 1$ olduğundan $\operatorname{Tr}(\mathcal{O}_L) = 2\mathbb{Z}_2$ ve $\operatorname{Tr}(\Pi\mathcal{O}_L) = 4\mathbb{Z}_2$'dir. Gerçekten $\operatorname{Tr}(x + y\sqrt2) = 2x$'tir ve $\sqrt2$, $x + y\sqrt2$'yi bölüyorsa $x$ çift sayıdır.

$L = \mathbb{Q}_2(\sqrt3)$ için $d = 2$'dir. $\mathcal{O}_L$'nin ve $\Pi\mathcal{O}_L$'nin izlerinin ikisi de $2\mathbb{Z}_2$'dir. $1 + \sqrt3$ elemanının değerlemesi $1$ ve izi $2$'dir.
:::

::: pitfall pit:ldif-inseparable (Ayrılmaz genişlemelerin diferenti yoktur)
$L/K$'nin ayrılabilir olduğu varsayımı gereklidir. $K = \mathbb{F}_p((t))$ ve $L = K(\sqrt[p]t)$ olsun. $L$'nin her elemanının izi $0$'dır, dolayısıyla @eq:ldif-dual içindeki küme $L$'nin tamamıdır. Bu bir kesirli ideal değildir.

Koşul $L/K$ üzerinedir, $\ell/k$ üzerine değildir. $0$ karakteristikli cisimlerin bir genişlemesi her zaman ayrılabilirdir. $\ell/k$ ayrılabilir olmasa da bunun bir diferenti vardır. Ama o zaman sonraki kısımların bazı formülleri geçersizdir.
:::

::: check chk:ldif-different
1. $L = \mathbb{Q}_2(\sqrt5)$ için $\mathfrak{D}_{L/K}$ ve $\mathfrak{d}_{L/K}$'yi $1, \frac{1 + \sqrt5}2$ tabanından hesaplayın.
2. $M = \mathbb{Q}_2(\sqrt5, \sqrt3)$ olsun. $d(M/\mathbb{Q}_2)$'yi $\mathbb{Q}_2(\sqrt5)$ ile kuleden bulun. $\sqrt3 - 1$'in $M$'nin de bir yerel üreteci olduğunu kullanın.
3. $\operatorname{Tr}_{L/K}(\mathcal{O}_L) = \mathcal{O}_K$ ve $d(L/K) \geq e$ olan bir $L/K$ genişlemesi var mıdır?
:::
