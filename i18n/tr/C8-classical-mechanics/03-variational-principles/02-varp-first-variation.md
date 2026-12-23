---
title: "Varyasyonlar"
source: content/C8-classical-mechanics/03-variational-principles/02-varp-first-variation.md
source_hash: "12aca439"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ üzerinde bir fonksiyonun yönlere göre türevleri vardır. Bir fonksiyonelin değişkeni bir eğridir ve o zaman bir yön, eğri boyunca bir vektör alanıdır. Bu kısım türevi hesaplar [@arnold1989, §12], [@gelfandfomin1963, Bölüm 1].

## Fonksiyoneller

::: definition def:varp-functional (Bir Lagranjiyenin fonksiyoneli)
$W \subseteq \mathbb{R}^n \times \mathbb{R}^n \times \mathbb{R}$ açık olsun. $L(q, v, t)$, $W$ üzerinde, $L_{q^i}$ ve $L_{v^i}$ kısmi türevleri sürekli olan sürekli bir fonksiyon olsun. Bütün $t$'ler için $(q(t), q'(t), t) \in W$ olan bir $q \colon [a, b] \to \mathbb{R}^n$ $C^1$ eğrisi için şöyle olsun:
$$ S(q) = \int_a^b L(q(t), q'(t), t) \, dt . $$ {#eq:varp-functional}
$S$'ye $L$ Lagranjiyeninin [fonksiyoneli]{.idx}, bu eğrilere de kabul edilebilir eğriler deriz.
:::

::: lean def:varp-functional
:::

$L_q = (L_{q^1}, \dots, L_{q^n})$, $L_v = (L_{v^1}, \dots, L_{v^n})$ ve $L_q \cdot h = \sum_i L_{q^i} h^i$ yazarız. Bölüm 2'deki gibi, $q$ ve $v$, $L$'nin bağımsız değişkenleridir. Önce kısmi türevleri alır, ondan sonra $v = q'(t)$ koyarız.

$W$ kümesi önemlidir. Düzlemdeki bir eğrinin uzunluğu için $L = \lvert v \rvert$'dir. Bu fonksiyon $v = 0$'da türevlenebilir değildir, dolayısıyla $W$, $v \ne 0$ kümesidir ve kabul edilebilir eğriler regüler eğrilerdir. İniş süresi için $W$ ayrıca $y > 0$ koşulunu gerektirir, dolayısıyla boncuğun başlangıcı bu kümenin dışındadır. O noktayı ayrıca ele almamız gerekir.

::: definition def:varp-variation (Uçları sabit varyasyon)
$q \colon [a, b] \to \mathbb{R}^n$ bir $C^1$ eğrisi olsun. $q$'nun bir varyasyonu, $\lvert s \rvert < \varepsilon$ için, $q_0 = q$ olan ve $Q(s, t) = q_s(t)$'nin sürekli $\partial_s Q$, $\partial_t Q$ ve $\partial_s\partial_t Q$ kısmi türevleri bulunan bir $q_s$ eğri ailesidir. Varyasyon alanı $h(t) = \partial_s Q(0, t)$'dir. Bütün $s$'ler için $q_s(a) = q(a)$ ve $q_s(b) = q(b)$ ise buna **uçları sabit varyasyon** (variation with fixed ends) denir. O zaman $h(a) = h(b) = 0$'dır.
:::

::: lean def:varp-variation
:::

@fig:varp-variation içindeki resimde bir varyasyonun eğrilerinin her iki ucu da ortaktır.

::: figure fig:varp-variation {fig=c8-varp-variation width=0.75}
Bir $q$ eğrisi (kalın) ve uçları sabit bir $q_s$ varyasyonu. Oklar, uçlarda sıfır olan $h$ varyasyon alanıdır.
:::

$h(a) = h(b) = 0$ olan her $h$ $C^1$ alanı için $q_s = q + sh$ ailesi böyle bir varyasyondur ve varyasyon alanı $h$'dir. Genel bir aile için @lem:li-differentiate-under şunu verir:
$$ \partial_s Q(s, t) = \partial_s Q(s, a) + \int_a^t \partial_s\partial_\tau Q(s, \tau) \, d\tau , $$ {#eq:varp-mixed}
Dolayısıyla $h$, $C^1$ sınıfındandır ve $h'(t) = \partial_s\partial_t Q(0, t)$'dir.

## Birinci varyasyon

::: theorem thm:varp-first-variation (Birinci varyasyon)
$q_s$, kabul edilebilir bir $q$ eğrisinin, varyasyon alanı $h$ olan ve uçları sabit olmak zorunda olmayan bir varyasyonu olsun. Küçük $\lvert s \rvert$ için $q_s$ eğrileri kabul edilebilirdir, $S(q_s)$, $s = 0$'da türevlenebilirdir ve oradaki türevi şudur:
$$ \delta S(q)[h] = \int_a^b \big( L_q \cdot h + L_v \cdot h' \big) \, dt , $$ {#eq:varp-first-variation}
Burada $L_q$ ve $L_v$, $(q(t), q'(t), t)$'de alınır. $t \mapsto L_v(q(t), q'(t), t)$, $C^1$ sınıfından ise şu eşitlik geçerlidir:
$$ \delta S(q)[h] = \int_a^b \Big( L_q - \frac{d}{dt} L_v \Big) \cdot h \, dt + \big[ L_v \cdot h \big]_a^b . $$ {#eq:varp-first-variation-parts}
:::

::: proof
$a \le t \le b$ için $(q(t), q'(t), t)$ noktalarının kümesi, açık $W$ kümesinin içinde kompakttır. $Q$ ve $\partial_t Q$ sürekli, $[-\varepsilon/2, \varepsilon/2] \times [a, b]$ üzerinde düzgün sürekli olduğundan, $\lvert s \rvert < \varepsilon_1$ için $(q_s(t), q_s'(t), t) \in W$ olacak biçimde bir $\varepsilon_1 > 0$ vardır. Orada $\varphi(s, t) = L(q_s(t), q_s'(t), t)$ fonksiyonu süreklidir. Zincir kuralına göre şu sürekli kısmi türevi vardır:
$$ \partial_s \varphi = L_q \cdot \partial_s Q + L_v \cdot \partial_s\partial_t Q . $$
$t = a + (b - a)\tau$ koyun ve $0 \le \tau \le 1$ üzerinde @lem:li-differentiate-under kullanın. Demek ki $S(q_s)$ türevlenebilirdir ve türevi $\int_a^b \partial_s\varphi \, dt$'dir. $s = 0$'da $\partial_s Q = h$ ve $\partial_s\partial_t Q = h'$'dir; bu, @eq:varp-first-variation eşitliğidir. $L_v$, $q$ boyunca $C^1$ sınıfından olduğunda $L_v \cdot h'$'nün integralini kısmi integrasyonla alın (@thm:integration-by-parts).
:::

::: lean thm:varp-first-variation
:::

Türev, aileye yalnızca $h$ aracılığıyla bağlıdır. $h$'ye göre doğrusaldır ve ona $S$'nin $q$'daki birinci varyasyonu deriz.

::: definition def:varp-stationary (Durağan eğri)
$h(a) = h(b) = 0$ olan her $h$ $C^1$ alanı için $\delta S(q)[h] = 0$ ise, kabul edilebilir bir $q$ eğrisine $S$'nin bir **durağan eğri**si (stationary curve) denir. Buna denk olarak, uçları sabit her varyasyon için $S(q_s)$'nin $s = 0$'daki türevi $0$'dır.
:::

::: lean def:varp-stationary
:::

Daha eski bir ad ekstremaldir. $S(q)$, uçları $q$'nunkiler olan kabul edilebilir eğriler arasında $S$'nin en küçük değeri ise, $S(q_s)$'nin $s = 0$'da bir minimumu vardır ve $q$ durağandır. @sec:varp-hamilton kısmının gösterdiği gibi, karşıtı doğru değildir.

::: example ex:varp-not-stationary (Durağan olmayan düz bir yol)
$S(q) = \frac12\int_0^1 (q'^2 - q^2) \, dt$, $q(t) = t$ ve $h(t) = t(1 - t)$ olsun. @eq:varp-first-variation gereğince $\delta S(q)[h] = \int_0^1 (h' - th) \, dt = -\frac1{12}$'dir. Demek ki $q$ durağan değildir. Tam olarak yazarsak
$$ S(q + sh) = \tfrac13 - \tfrac1{12} s + \tfrac{3}{20} s^2 , $$
ve en küçük değer, $s = \frac{5}{18}$'de, $\frac13 - \frac{5}{432} = 0.321759$'dur. Uçları aynı olan durağan eğri $\sin t/\sin 1$'dir (@sec:varp-hamilton) ve değeri $\frac12\cot 1 = 0.321046$'dır.
:::

::: pitfall pit:varp-regular (Hız vektörünün sıfır olduğu bir noktada uzunluk)
$q$ düzlemde sabit bir eğri olsun ve $h \ne 0$ ve $h(a) = h(b) = 0$ olmak üzere $q_s = q + sh$ olsun. $q_s$'nin uzunluğu $\lvert s \rvert \int_a^b \lvert h' \rvert \, dt$'dir. $q$'nun uzunluğu en küçük olduğu hâlde bunun $s = 0$'da türevi yoktur. @eq:varp-first-variation formülü, eğrinin tamamı boyunca $v \ne 0$ olmasını gerektirir.
:::

## Temel lemma

Durağan bir eğri, birçok $h$ alanı için $\int (L_q - \frac{d}{dt}L_v) \cdot h \, dt = 0$ verir. Sıradaki lemma integrali kaldırır.

::: lemma lem:varp-fundamental (Temel lemma)
$f \colon [a, b] \to \mathbb{R}^n$ sürekli olsun ve $a$ yakınında ve $b$ yakınında sıfır olan her pürüzsüz $h \colon [a, b] \to \mathbb{R}^n$ için $\int_a^b f \cdot h \, dt = 0$ olsun. O zaman $f = 0$'dır.
:::

::: lean lem:varp-fundamental
:::

Fikir, @fig:varp-bump içindeki resimde olduğu gibi, $h$'yi bir noktanın yakınında bir tümsek olarak seçmektir.

::: figure fig:varp-bump {fig=c8-varp-bump width=0.7}
Temel lemmanın ispatı. $f(t_0) > 0$ olan bir $t_0$ noktasının yakınında $f$ fonksiyonu $\frac12 f(t_0)$'ın üstünde kalır. Orada yaşayan pürüzsüz bir $\beta$ tümseği $\int f\beta \, dt$'yi pozitif yapar.
:::

Bu tümsekle yapılan ispat @exr:varp-fundamental alıştırmasıdır. Lemma yalnızca pürüzsüz $h$'leri gerektirir. Demek ki, $L_v$, $q$ boyunca $C^1$ sınıfından ise, uçların yakınında sıfır olan pürüzsüz alanlar için $\delta S(q)[h] = 0$ olduğunda eğri zaten durağandır.

::: check chk:varp-first-variation
1. $S(q) = \int_0^1 q'^2 \, dt$ için $q(t) = t$'de $\delta S(q)[h]$'yi bulun ve $q$'nun durağan olduğunu gösterin.
2. $S(q) = \int_0^1 q \, dt$'nin durağan eğrisi olmadığını gösterin.
3. Her $C^1$ eğrisinin $S(q) = \int_a^b q\,q' \, dt$ için durağan olduğunu iki yolla gösterin.
:::
