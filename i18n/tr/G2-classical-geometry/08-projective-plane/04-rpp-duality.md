---
title: Dualite
source: content/G2-classical-geometry/08-projective-plane/04-rpp-duality.md
source_hash: "24af82ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1 ve P2 aksiyomları yalnızca “nokta” ve “doğru” sözcüklerinde birbirinden ayrılır. Bu simetri, projektif düzlemler hakkındaki her teoremi ikinci bir teoreme dönüştürür.

::: definition def:rpp-dual-plane (Dual düzlem)
$\Pi$ projektif düzleminin duali, noktaları $\Pi$'nin doğruları ve doğruları $\Pi$'nin noktaları olan $\Pi^*$ yapısıdır. $P$ noktası $\Pi$ içinde $\ell$ doğrusu üzerindeyse, $\Pi^*$'nin $\ell$ noktası $\Pi^*$'nin $P$ doğrusu üzerinde yer alır.
:::

::: theorem thm:rpp-duality (Dualite ilkesi)
Bir projektif düzlemin duali bir projektif düzlemdir. Dolayısıyla noktalar, doğrular ve geliş hakkındaki bir önerme P1, P2 ve P3'ten çıkıyorsa, onun dual önermesi de bunlardan çıkar. Dual önerme, nokta ve doğru sözcüklerini, “üzerinde yer alır” ve “içinden geçer” ifadelerini, “doğrusal” ve “noktadaş” sözcüklerini birbiriyle değiştirir.
:::

::: proof
$\Pi^*$ içinde P1 aksiyomu, $\Pi$'nin birbirinden farklı iki doğrusunun tek bir noktada kesiştiğini söyler. Bu, $\Pi$ için P2'dir. Aynı biçimde $\Pi^*$ için P2, $\Pi$ için P1'dir. P3 için, hiçbir üçü bir noktadan geçmeyen $\Pi$'nin dört doğrusuna ihtiyacımız var. $A$, $B$, $C$, $D$, $\Pi$ için P3'ün dört noktası olsun ve $AB$, $BC$, $CD$, $DA$ doğrularını alalım. Bunların herhangi üçü, dört noktadan birinde kesişen iki doğru içerir ve üçüncü doğru bu noktadan geçmez. Örneğin $AB$ ve $BC$ doğruları $B$'de kesişir ve $B$, $CD$ ya da $DA$ üzerinde değildir, çünkü dört noktanın hiçbir üçü doğrusal değildir.

Şimdi $S$, aksiyomlardan ispatlanmış bir önerme olsun. Onun ispatı her projektif düzlemde, özellikle $\Pi^*$ içinde geçerlidir. $\Pi$'nin sözcükleriyle $\Pi^*$ içinde okunduğunda, $\Pi^*$ için $S$ önermesi, $\Pi$ için dual önermedir.
:::

Buna **projektif dualite** (projective duality) denir. Bir teoremin ispatı, dual teoremini de hiçbir ek çaba olmadan ispatlar. Afin düzlemde böyle bir ilke yoktur, çünkü iki noktanın her zaman bir doğrusu vardır, ama iki doğrunun bir noktası olmak zorunda değildir.

::: example ex:rpp-dual-statements (Dual önermeler)
1. P3'ün duali şudur: hiçbir üçü bir noktadan geçmeyen dört doğru vardır.
2. @thm:rpp-counts teoreminde madde 1, her doğrunun $n + 1$ noktası olduğu önermesinin dualidir. Madde 3, madde 2'nin dualidir.
3. Tam dörtgen, hiçbir üçü doğrusal olmayan dört nokta ve bunları ikişer ikişer birleştiren altı doğrudur. Duali tam dörtkenardır: hiçbir üçü noktadaş olmayan dört doğru ve bunların ikişer ikişer kesiştiği altı nokta.
4. “$P$, $Q$, $R$ noktaları bir doğru üzerinde yer alır” önermesinin duali “$p$, $q$, $r$ doğruları bir noktadan geçer” önermesidir.
:::

## $\mathbf{P}^2(F)$'nin duali

Bir cisim üzerindeki düzlemde dual yine aynı düzlemdir. $[x : y : z]$ noktası, $ax + by + cz = 0$ ise $[a : b : c]$ doğrusu üzerinde yer alır. İki üçlünün rolleri değişince bu koşul değişmez. Bu yüzden $[a : b : c]$ noktasını $[a : b : c]$ doğrusuna, $[a : b : c]$ doğrusunu da $[a : b : c]$ noktasına gönderen dönüşüm, $\mathbf{P}^2(F)^*$'dan $\mathbf{P}^2(F)$'ye bir izomorfizmadır. Doğrusal cebir diliyle bir doğru, $F^3$'ün boyutu $2$ olan bir $W$ alt uzayıdır. Bu alt uzay, $F^3$'ün [[dual-space]]ındaki sıfırdan farklı bir elemanın çekirdeğidir ve bu eleman bir skaler farkıyla tektir. Böylece $\mathbf{P}^2(F)$'nin doğruları, dual uzayın projektif uzayının noktalarıdır. @thm:rpp-join-meet bu simetriyi zaten göstermişti: aynı vektörel çarpım hem birleştirme doğrularını hem kesişim noktalarını bulur.

Böylece $\mathbf{P}^2(F)$ içinde noktalar ve doğrular hakkındaki her doğru önermenin duali, önerme aksiyomlardan fazlasını kullansa bile doğrudur. @cor:rpp-dual-desargues ilk uygulamadır.

::: example ex:rpp-dual-fano (Fano düzleminin duali)
$\mathbf{P}^2(\mathbb{F}_2)$ içinde $[a : b : c]$ doğrusu, $a \cdot x = 0$ koşulunu sağlayan $x$'lerin kümesidir. $[1 : 1 : 1]$ doğrusu $110$, $101$ ve $011$ noktalarını içerir; bu, @fig:rpp-fano içindeki çemberdir. Dual olarak, $111$ noktası $[1 : 1 : 0]$, $[1 : 0 : 1]$ ve $[0 : 1 : 1]$ doğrularının üçü üzerinde de yer alır; bunlar üç kenarortaydır.
:::

::: check chk:rpp-duality
1. Şu önermenin dualini yazın: “birbirinden farklı herhangi iki nokta tek bir doğru üzerinde yer alır”.
2. Bir tam dörtkenarın $4$ doğrusu ve $6$ noktası vardır ve her doğru üzerinde $3$ nokta bulunur. Dualinin kaç noktası ve kaç doğrusu vardır, noktalarının her birinden kaç doğru geçer?
3. $\mathbf{P}^2(\mathbb{F}_2)$ içindeki $[1 : 0 : 1]$ doğrusu üzerinde hangi üç nokta vardır?
:::
