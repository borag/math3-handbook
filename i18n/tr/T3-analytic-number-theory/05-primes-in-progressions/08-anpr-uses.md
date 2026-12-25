---
title: "Kullanımlar"
source: content/T3-analytic-number-theory/05-primes-in-progressions/08-anpr-uses.md
source_hash: "d1b3e7d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-1$, $3$ ve $5$ sayılarından hiçbirinin $p$ modülünde kare olmadığı bir $p$ asalı arayın. İlkleri $7$, $43$, $67$, $103$ ve $127$'dir. Hepsi $\equiv 7$ veya $43 \pmod{60}$'tır. Karşılıklılık, $p$ modülünde kareler üzerine bir soruyu $p$'nin sınıfı üzerine bir soruya çevirir (@fig:anpr-symbols).

## Önceden belirlenmiş semboller

::: proposition prop:anpr-prescribed-symbols (Legendre sembolleri verilmiş asallar)
$\ell_1, \dots, \ell_r$ birbirinden farklı asallar, $\varepsilon_0, \varepsilon_1, \dots, \varepsilon_r$ işaretler ve $Q = 4 \ell_1 \cdots \ell_r$ olsun. Bir $p \nmid Q$ asalı
$$ \Big( \frac{-1}{p} \Big) = \varepsilon_0 , \qquad \Big( \frac{\ell_i}{p} \Big) = \varepsilon_i \quad (1 \le i \le r) $$ {#eq:anpr-symbols}
koşulunu ancak ve ancak $Q$ modülünde belli $\frac{\varphi(Q)}{2^{r + 1}}$ sınıftan birinde ise sağlar ve bu sınıflar $Q$ ile aralarında asaldır. Demek ki böyle sonsuz sayıda asal vardır ve bunların bütün asallardaki payı $\frac{1}{2^{r + 1}}$'e yakınsar.
:::

::: proof
*$-1$ ve $2$'nin sembolleri.* İlk koşul $p \equiv \varepsilon_0 \pmod 4$ demektir. Bu, 4 modülündeki iki tersinir elemandan birinin sınıfıdır. 2, $\ell_i$'lerden biri ise $8 \mid Q$'dur. Ek yasalar (@thm:qres-supplements) gereğince $-1$ ve $2$'nin sembollerinin çifti, $p \equiv 1, 3, 5, 7 \pmod 8$ için sırasıyla $(1, 1)$, $(-1, -1)$, $(1, -1)$ ve $(-1, 1)$'dir. Demek ki iki koşul, 8 modülündeki dört tersinir elemandan tek bir sınıf bırakır.

*Tek sayı olan bir $\ell$'nin sembolü.* Karşılıklılık yasası (@thm:rcp-reciprocity) gereğince
$$ \Big( \frac{\ell}{p} \Big) = \Big( \frac p\ell \Big) (-1)^{\frac{\ell - 1}{2} \cdot \frac{p - 1}{2}} = \Big( \frac p\ell \Big) \varepsilon_0^{(\ell - 1)/2} . $$
Demek ki koşul $\big( \frac p\ell \big)$'ye belli bir değer verir. @prop:qres-half gereğince bu, $\ell$ modülündeki $\ell - 1$ tersinir elemandan $\frac{\ell - 1}{2}$ tanesini bırakır.

*Birlikte.* $Q$ sayısı, $4$ veya $8$ ile tek sayı olan $\ell_i$'lerin çarpımıdır. Çin kalan teoremi (@thm:zn-crt-map) gereğince $Q$ modülündeki tersinir elemanlar, bu çarpanların modüllerindeki tersinir elemanların sistemleridir. $r + 1$ koşulun her biri bunların yarısını tutar. Demek ki $\frac{\varphi(Q)}{2^{r + 1}}$ sınıf kalır. Bu sayı en az 1'dir ve @thm:anpr-dirichlet her sınıfta sonsuz sayıda asal verir. @thm:anpr-prime-number gereğince her sınıfın payı $\frac{1}{\varphi(Q)}$'dur.
:::

::: figure fig:anpr-symbols {fig=t3-anpr-symbols width=0.95}
60 modülündeki 16 tersinir eleman, her biri için bir sütun. Üç satır, sınıftaki asallar için $-1$, $3$ ve $5$'in sembollerini gösterir: $1$ için dolu bir kare, $-1$ için boş bir kare. 8 desenin her biri iki sütunda ortaya çıkar.
:::

7 ve 43 sınıflarında üç boş kare, 1 ve 49 sınıflarında üç dolu kare vardır. Bu son sınıflardaki ilk asal 61'dir ve gerçekten $11^2 \equiv -1$, $8^2 \equiv 3$ ve $26^2 \equiv 5 \pmod{61}$'dir.

## Bütün asalların modüllerinde kareler

10 sayısı 3, 13, 31, 37, 41 ve 43 modüllerinde karedir. Bir sayı her asalın modülünde kare ise kendisi kare olmak zorunda mıdır?

::: corollary cor:anpr-squares (Kareler için yerel bir test)
$n$ bir tam sayı olsun.

1. $n$, en çok sonlu sayıda istisna dışında bütün $p$ asalları için $p$ modülünde kare ise $n$ bir karedir.
2. $n$ kare değilse asalların yarısı için $\big( \frac np \big) = -1$'dir: böyle $p \le x$'lerin sayısının $\pi(x)$'e oranı $\frac12$'ye yakınsar.
:::

::: proof
1\. madde 2. maddeden çıkar ve 0 bir karedir. Bu yüzden $n$, kare olmayan bir tam sayı olsun. $m \ge 1$, birbirinden farklı $\ell_i$ asalları ve $r \ge 0$ ile $n = \pm m^2 \ell_1 \cdots \ell_r$ yazın. $n$ kare olmadığından işaret $-$'dir veya $r \ge 1$'dir.

$p$, $2n$'yi bölmeyen bir asal olsun. $\varepsilon_0$, $-1$'in sembolü, $\varepsilon_i$ de $\ell_i$'nin sembolü olsun. O zaman $\big( \frac np \big)$, $\varepsilon_0, \dots, \varepsilon_r$ işaretlerinden bazılarının çarpımıdır: $i \ge 1$ olan bütün $\varepsilon_i$'lerin ve $n < 0$ ise ayrıca $\varepsilon_0$'ın. Bu çarpımda en az bir işaret ortaya çıkar. Demek ki işaretlerin $2^{r + 1}$ seçiminin tam yarısında çarpım $-1$'dir: ortaya çıkan bir işareti değiştirin, çarpım değişir. @prop:anpr-prescribed-symbols gereğince her seçimin asallarının payı $\frac{1}{2^{r + 1}}$'dir. Çarpımı $-1$ olan $2^r$ seçimin payı birlikte $\frac12$'dir.
:::

::: example ex:anpr-ten (10 sayısı)
Burada $n = 2 \cdot 5$'tir ve $p \equiv \pm 1, \pm 3, \pm 9, \pm 13 \pmod{40}$ için $\big( \frac{10}{p} \big) = 1$'dir. Bunlar, 40 modülündeki 16 tersinir elemanın 8'idir. $10^6$'ya kadar 2 ve 5 dışında $78\,496$ asal vardır ve 10, bunların $39\,223$'ünün modülünde karedir. Yarısı $39\,248$ olurdu.
:::

Polinomların bir çarpımı için sonuç yanlıştır: $(X^2 + 1)(X^2 - 2)(X^2 + 2)$'nin her asalın modülünde bir kökü vardır, ama rasyonel kökü yoktur (@exr:anpr-local-root).

## Daha büyük bir teorem

Tam sayı katsayılı herhangi bir $f$ polinomunu alın ve onun hangi $p$ asalları için $p$ modülünde doğrusal çarpanlara ayrıldığını sorun. Sonlu sayıda asalı dışarıda bırakın. O zaman $X^2 - n$ için cevap $p$'nin $4n$ modülündeki sınıfına bağlıdır, ama $X^3 - 2$ için hiçbir modül buna karar vermez. Chebotarev teoremi soruyu her $f$ için cevaplar; $X^q - 1$ için bu asallar, $p \equiv 1 \pmod q$ olanlardır. A5 cildi onu ispatsız ifade eder.

::: check chk:anpr-uses
1. $\big( \frac{-1}{p} \big) = 1$, $\big( \frac 2p \big) = -1$ ve $\big( \frac 3p \big) = -1$ olan en küçük $p$ asalını bulun.
2. $-3$, asalların hangi payı için $p$ modülünde karedir? Bunlar hangi sınıflardır?
3. @cor:anpr-squares sonucunun 2. maddesi neden yalnızca @thm:anpr-dirichlet teoremini değil, @thm:anpr-prime-number teoremini gerektirir?
:::
