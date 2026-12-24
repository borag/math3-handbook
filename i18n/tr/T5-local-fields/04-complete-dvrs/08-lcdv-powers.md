---
title: "Kuvvetlerin indeksi"
source: content/T5-local-fields/04-complete-dvrs/08-lcdv-powers.md
source_hash: "25941b18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T2, $\mathbb{Q}_p^\times$'in kareler modülünde, tek sayı olan $p$ için $4$, $p = 2$ için $8$ elemanı olduğunu gösterdi (@prop:padl-squares). $K^\times$'in yapısıyla, her $m$ için $m$-inci kuvvetler modülündeki sınıfları sayabiliriz. $\mu_m(K)$, $x^m = 1$ olan bütün $x \in K$'lerin grubu olsun. $\lvert x \rvert_K = q^{-v_K(x)}$ [[normalized-absolute-value|normalleştirilmiş mutlak değerini]] kullanıyoruz.

::: theorem thm:lcdv-power-index ($m$-inci kuvvetlerin indeksi) {lean="none: the proof needs the structure of the units of a local field, which this library has not stated yet"}
$K$ bir yerel cisim ve $m \geq 1$, $K$'nin karakteristiğine bölünmeyen bir tam sayı olsun. O zaman şu geçerlidir:
$$ [K^\times : K^{\times m}] = \frac{m \cdot \lvert \mu_m(K) \rvert}{\lvert m \rvert_K} , \qquad [U_K : U_K^m] = \frac{\lvert \mu_m(K) \rvert}{\lvert m \rvert_K} . $$ {#eq:lcdv-power-index}
Burada $U_K^m$, birimlerin $m$-inci kuvvetlerinin grubudur. $K$'nin karakteristiği $p$ ise ve $p$, $m$'yi bölüyorsa $K^{\times m}$'nin indeksi sonsuzdur.
:::

::: proof
Toplamsal yazılan bir $A$ değişmeli grubu için $m$ ile çarpmanın çekirdeği $A[m]$ ve görüntüsü $mA$ olsun. $A[m]$ ve $A/mA$ sonluysa $h(A) = \lvert A/mA \rvert/\lvert A[m] \rvert$ koyun. Bir çarpım için $h(A \times B) = h(A)h(B)$'dir. Üç değer gerekir.

- $h(\mathbb{Z}) = m$'dir, çünkü $\mathbb{Z}$'nin burulması yoktur.
- $A$ sonluysa $h(A) = 1$'dir, çünkü $\lvert mA \rvert = \lvert A \rvert/\lvert A[m] \rvert$'dir.
- $h(\mathbb{Z}_p) = p^{v_p(m)}$'dir, çünkü $m\mathbb{Z}_p = p^{v_p(m)}\mathbb{Z}_p$'dir.

**Karakteristik 0.** @thm:lcdv-units-zero gereğince $U_K$ grubu, sonlu bir grup ile $\mathbb{Z}_p^d$'nin çarpımıdır. Demek ki $h(U_K) = p^{dv_p(m)}$ ve $h(K^\times) = m\,h(U_K)$ olur. @prop:lcdv-over-qp gereğince $d = e_Kf$'dir. Demek ki şu geçerlidir:
$$ \lvert m \rvert_K^{-1} = q^{v_K(m)} = p^{f \cdot e_Kv_p(m)} = p^{dv_p(m)} = h(U_K) . $$
$K^\times[m]$ grubu, $U_K$'nin içinde olan $\mu_m(K)$'dir. Bu, iki formülü de verir.

**Karakteristik $p$, $p \nmid m$ ile.** Şimdi $U_K$, sonlu $\mu_{q - 1}$ grubu ile bir $\mathbb{Z}_p$-modül olan $U_K^{(1)}$'in çarpımıdır. $m$ tam sayısı $\mathbb{Z}_p$'de bir birimdir, dolayısıyla $u \mapsto u^m$, $U_K^{(1)}$ üzerinde birebir örtendir. Demek ki $h(U_K) = 1$ ve $\lvert m \rvert_K = 1$'dir.

**Karakteristik $p$, $p \mid m$ ile.** O zaman $K^{\times m} \subseteq K^{\times p}$'dir. $K$ cismi @thm:lcdv-equal-characteristic gereğince $\mathbb{F}_q((t))$'ye izomorftur, dolayısıyla @thm:lcdv-units-p uygulanır. $U_K^{(1)}$'in $p$-inci kuvvetlere göre bölüm grubu, $\mathbb{Z}_p/p\mathbb{Z}_p$'nin sonsuz sayıda kopyasının bir çarpımıdır. Demek ki $p$-inci kuvvetlerin $U_K^{(1)}$'deki indeksi sonsuzdur. @eq:lcdv-three-parts gereğince $K^\times/K^{\times p}$ grubu da sonsuzdur.
:::

::: corollary cor:lcdv-square-classes (Kare sınıfları) {lean="none: the proof needs the index of the m-th powers, which this library has not stated yet"}
$K$, kalan sınıfı cisminde $q$ eleman bulunan bir yerel cisim olsun.

1. $q$ tek sayıysa $K^\times/K^{\times 2}$'nin $4$ elemanı vardır. Bunlar, $\varepsilon$, $k$'deki sınıfı bir kare olmayan bir birim olmak üzere, $1, \varepsilon, \pi, \varepsilon\pi$'nin sınıflarıdır.
2. $K$, $\mathbb{Q}_2$'nin derecesi $d$ olan bir genişlemesiyse $K^\times/K^{\times 2}$'nin $2^{d + 2}$ elemanı vardır.
3. $K$'nin karakteristiği $2$ ise $K^\times/K^{\times 2}$ sonsuzdur.
:::

::: proof
$\mu_2(K) = \{1, -1\}$'dir ve karakteristik $2$ değilse iki elemanı vardır. $q$ tek sayıysa $\lvert 2 \rvert_K = 1$ ve indeks $4$'tür. Dört eleman, değerlemelerinin $2$ modülündeki değeri ve birimin $k^\times$'teki, kareler modülündeki sınıfı gereğince farklı sınıflardadır. $K$, $\mathbb{Q}_2$'yi içeriyorsa $\lvert 2 \rvert_K^{-1} = 2^d$ ve indeks $2 \cdot 2 \cdot 2^d$'dir. Madde 3, teoremin son iddiasıdır.
:::

::: example ex:lcdv-square-classes-two ($\mathbb{Q}_2$'nin sekiz kare sınıfı)
$\mathbb{Z}_2$'nin bir birimi ancak ve ancak $8$ modülünde $1$ ise bir karedir. Demek ki birimlerin dört sınıfı vardır: $1, 3, 5, 7$'nin sınıfları. Bir $2$ çarpanıyla şunları elde ederiz:
$$ 1, \; 5, \; 3, \; 7, \; 2, \; 10, \; 6, \; 14 . $$
@fig:lcdv-powers birim sınıflarını düzeylere yerleştirir. $3$ ve $7$ sayılarının düzeyi $1$'dir. $5$ sayısının düzeyi $2$'dir ve $1$, düzeyi $3$ ya da daha büyük olan bütün birimleri temsil eder. $5$'in sınıfı özeldir ve Bölüm 6 nedenini söyler: $\mathbb{Q}_2(\sqrt5)$, $\mathbb{Q}_2$'nin kalan sınıfı cismi daha büyük olan biricik kuadratik genişlemesidir.
:::

::: figure fig:lcdv-powers {fig=t5-lcdv-powers width=0.95}
$\mathbb{Q}_2^\times$'in kareler modülündeki sekiz sınıfı. Sütunlar birim kısmının düzeyleri, satırlar değerlemenin paritesidir. $U_K^{(3)} = 1 + 8\mathbb{Z}_2$ birimleri, birimlerin kareleridir.
:::

::: example ex:lcdv-cube-classes ($\mathbb{Q}_3$'te küpler modülünde dokuz sınıf)
Teorem, $m = 3$ ve $K = \mathbb{Q}_3$ için $3 \cdot 1 \cdot 3 = 9$ indeksini verir, çünkü $\mathbb{Q}_3$'ün $1$'den başka üçüncü birim kökü yoktur. $U_K^{(1)} = 1 + 3\mathbb{Z}_3$ grubu, $\mathbb{Z}_3$-modül olarak $4$ tarafından üretilir ve $-1 = (-1)^3$'tür. Demek ki birimler arasındaki küpler, $9$ modülünde $\pm1$ olan birimlerdir. Birim sınıflarının temsilcileri $1, 2, 4$'tür ve bütün sınıflar şunların sınıflarıdır:
$$ 1, 2, 4, \quad 3, 6, 12, \quad 9, 18, 36 . $$
$K = \mathbb{Q}_3(\sqrt{-3})$ için $\mu_3(K)$'nin üç elemanı vardır ve $\lvert 3 \rvert_K = \frac19$'dur, dolayısıyla indeks $3 \cdot 3 \cdot 9 = 81$'dir.
:::

::: corollary cor:lcdv-power-open ($m$-inci kuvvetler ne zaman açıktır) {lean="none: the proof needs the index of the m-th powers, which this library has not stated yet"}
$K$ bir yerel cisim ve $m \geq 1$ olsun. O zaman $K^{\times m}$, ancak ve ancak $K$'nin karakteristiği $m$'yi bölmüyorsa $K^\times$'te açıktır. Bu durumda indeksi sonludur.
:::

::: proof
Karakteristik $m$'yi bölmüyorsa @prop:lhen-powers gereğince $K^{\times m}$ açıktır. Teorem gereğince indeks sonludur. Şimdi $K$'nin karakteristiği $p$ olsun, dolayısıyla $K \cong \mathbb{F}_q((t))$'dir; ayrıca $p$, $m$'yi bölsün. $K^{\times m}$ açık olsaydı bir $U_K^{(n)}$'yi içerirdi. Ama $l \geq n$, $p$ ile aralarında asal olmak üzere, $1 + t^l$ bir $p$-inci kuvvet değildir, çünkü bütün $p$-inci kuvvetler $t^p$'nin serileridir.
:::

Teorem iki yerde geri gelecektir. T6, norm gruplarının büyüklüğünü hesaplamak için indeksi gerektirir. Bölüm 11'de $K$'nin karakteristiği $2$ değildir. O zaman $K^\times/K^{\times 2}$ grubu, $\mathbb{F}_2$ üzerinde boyutu $2$ ya da $d + 2$ olan bir vektör uzayıdır ve Hilbert sembolü onun üzerinde bir bilineer formdur.

::: check chk:lcdv-powers
1. Dördüncü kuvvetlerin $\mathbb{Q}_5^\times$'teki ve $\mathbb{Q}_2^\times$'teki indeksi nedir?
2. Hangi $p$ asalları için $\mathbb{Z}_p$'nin her birimi bir küptür?
3. @ex:lcdv-square-classes-two içindeki sekiz sınıftan hangileri $-1$, $\frac12$ ve $24$'ü içerir?
:::
