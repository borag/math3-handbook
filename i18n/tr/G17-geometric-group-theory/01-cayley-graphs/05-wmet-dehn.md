---
title: Bir bağıntının alanı
source: content/G17-geometric-group-theory/01-cayley-graphs/05-wmet-dehn.md
source_hash: "ff926709"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}^2$'de $x^n y^n x^{-n} y^{-n}$ kelimesi $1$'i adlandırır. Bu kelimenin ilmeği, kenarı $n$ olan bir karenin sınırıdır. Bu bağıntıyı $xy = yx$ bağıntısından ispatlamak için kareyi birim karelerle doldurursunuz: bağıntı sözcüğünün her kullanımı için bir kare. Kaç kareye ihtiyacınız var?

## Alan

Bu kısımda $\langle S \mid R \rangle$, $G$'nin sonlu bir sunumudur ve $M$, bir bağıntı sözcüğünün en büyük uzunluğudur.

::: definition def:wmet-area (Bir kelimenin alanı)
$w$, $S$ üzerinde bir kelime olsun ve $G$'de $w = 1$ olsun. Bu $w$ için **kelimenin alanı** (area of a word), $\operatorname{Area}(w)$ ile gösterilir ve aşağıdaki eşitliği sağlayan $u_i \in F(S)$, $r_i \in R$ ve $\varepsilon_i = \pm 1$ değerlerinin var olduğu en küçük $N$ sayısıdır:
$$ w = \prod_{i=1}^{N} u_i r_i^{\varepsilon_i} u_i^{-1} \quad \text{şu grupta: } F(S) . $$ {#eq:wmet-area}
:::

Böyle bir çarpım vardır, çünkü $w \in \langle\langle R \rangle\rangle$. Tanım gereği $w$, $w^{-1}$ ve $uwu^{-1}$ kelimelerinin alanı aynıdır ve $\operatorname{Area}(vw) \le \operatorname{Area}(v) + \operatorname{Area}(w)$. Resimlerle söylersek, $u r u^{-1}$ bir çubuğun ucundaki bir disktir. Bunların bir çarpımında çubuklar birbirinin üzerine katlanır ve diskler $w$'nin ilmeğini doldurur (@fig:wmet-area).

::: figure fig:wmet-area {fig=g17-wmet-area width=0.95}
$\mathbb{Z}^2$'nin Cayley çizgesinde $x^3 y^3 x^{-3} y^{-3}$ kelimesinin ilmeği; ayrıtlar $g$'den sağa doğru $gx$'e ve yukarı doğru $gy$'ye gider. (a) İlmeği dokuz kare doldurur. Sayılar, @prop:wmet-area-square ispatındaki çarpımın sırasını verir. Kalın yol, $3$ numaralı karenin çubuğu olan $u_3 = x^2y^2$'dir. (b) $1$ numaralı kareyi çıkarırsanız geriye kalan $x^2 y x y^2 x^{-3} y^{-3}$ ilmeğini sekiz kare doldurur.
:::

::: proposition prop:wmet-area-square (Bir karenin alanı)
$\mathbb{Z}^2$'nin $\langle x, y \mid [x, y] \rangle$ sunumunda $x^n y^n x^{-n} y^{-n}$ kelimesinin alanı her $n \ge 1$ için $n^2$'dir.
:::

::: proof
Üst sınır için, her grupta geçerli olan ve $n$ üzerinde tümevarımla elde edilen iki özdeşlik kullanırız:
$$ [x^n, h] = \prod_{i=1}^{n} x^{n-i} [x, h] x^{-(n-i)} , \qquad [x, y^n] = \prod_{j=1}^{n} y^{j-1} [x, y] y^{-(j-1)} . $$ {#eq:wmet-commutator-powers}
$h = y^n$ alınırsa bu özdeşlikler $[x^n, y^n]$'yi $[x, y]$'nin $n^2$ eşleniğinin çarpımı olarak yazar.

Alt sınır için $E_{ij}$, $(i, j)$ yerindeki elemanı $1$, diğer elemanları $0$ olan $3 \times 3$ matris olsun. $X = I + E_{12}$, $Y = I + E_{23}$ ve $Z = I + E_{13}$ olsun. O zaman $Z^m = I + mE_{13}$ olur ve $Z$, $X$ ve $Y$ ile değişmelidir. Çarpımları açın: $X^nY^n = Z^{n^2} Y^nX^n$, dolayısıyla $[X^n, Y^n] = Z^{n^2}$ ve $[X, Y] = Z$. $\varphi \colon F(\{x, y\}) \to \mathrm{GL}(3, \mathbb{Z})$ homomorfizması $x$'i $X$'e, $y$'yi $Y$'ye göndersin. Bu homomorfizma $[x, y]^{\pm 1}$'in her eşleniğini $Z^{\pm 1}$'e gönderir. Buna göre böyle $N$ eşleniğin bir çarpımı, $|m| \le N$ olan bir $Z^m$'ye gider. $[x^n, y^n]$ kelimesi $Z^{n^2}$'ye gider, dolayısıyla $N \ge n^2$.
:::

Demek ki $x^3y^3x^{-3}y^{-3}$ kelimesinin alanı $9$'dur. Alt sınır, bağıntı sözcüğünün $1$ olmadığı ama merkezde olduğu daha büyük bir gruptan gelir. @sec:wmet-gallery bu grubu inceler.

## Dehn fonksiyonu

::: definition def:wmet-dehn-function (Dehn fonksiyonu)
Sunumun **Dehn fonksiyonu** (Dehn function) şu $\delta$ fonksiyonudur: $\delta(n)$, $S$ üzerinde $\ell(w) \le n$ olan ve $G$'de $w = 1$ olan bir $w$ kelimesinin en büyük alanıdır.

$f, g \colon \mathbb{N} \to [0, \infty)$ fonksiyonları için $f \preceq g$ yazmamızın koşulu şudur: öyle bir $C \ge 1$ tam sayısı vardır ki bütün $n$ için $f(n) \le C g(Cn + C) + Cn + C$ olur.
:::

Maksimum, sonlu sayıda kelime üzerinden alınır. $\preceq$ bağıntısındaki doğrusal terim gereklidir. $\langle a \mid \varnothing \rangle$ ve $\langle a, b \mid b \rangle$ sunumlarının her ikisi de $\mathbb{Z}$'yi verir. Birincisinde $\delta = 0$'dır. İkincisinde $b^n$ kelimesinin alanı $n$'dir, çünkü $b$ harflerini sayan ve $\mathbb{Z}$'ye giden homomorfizma $b^{\pm 1}$'in her eşleniğini $\pm 1$'e gönderir.

::: proposition prop:wmet-dehn-invariant (Alanın büyümesi gruba aittir)
$\delta$ ve $\delta'$, aynı grubun iki sonlu sunumu olan $\langle S \mid R \rangle$ ve $\langle T \mid Q \rangle$ sunumlarının Dehn fonksiyonları olsun. O zaman $\delta \preceq \delta'$ ve $\delta' \preceq \delta$ olur.
:::

::: proof
Simetri gereği $\delta \preceq \delta'$ olduğunu göstermek yeter. @prop:wmet-fp-generators ispatındaki gibi, $G$'nin adlandırılan elemanını koruyan $\alpha \colon F(S) \to F(T)$ ve $\beta \colon F(T) \to F(S)$ homomorfizmalarını alın. $L$, bir $\alpha(s)$ kelimesinin en büyük uzunluğu olsun. $q \in Q$ olmak üzere $\beta(q)$ kelimeleri ve $s \in S$ olmak üzere $s^{-1}\beta(\alpha(s))$ kelimeleri $G$'de $1$'i adlandırır. $A$, bunların alanlarının en büyüğü olsun.

$w = x_1 \cdots x_n$, $S$ üzerinde $G$'de $w = 1$ olan bir kelime olsun. O zaman $\alpha(w)$'nin uzunluğu en çok $Ln$'dir, dolayısıyla bu kelime $q^{\pm 1}$ elemanlarının en çok $\delta'(Ln)$ eşleniğinin çarpımıdır. $\beta$'yı uygulayın: $\beta(\alpha(w))$ kelimesinin alanı en çok $A \delta'(Ln)$'dir. Şimdi onu $w$ ile karşılaştırın. $\beta(\alpha(x_i)) = x_ic_i$ olur; burada alan kuralları gereği $c_i$'nin alanı en çok $A$'dır. $x_1c_1x_2c_2 \cdots x_nc_n$ çarpımında $c_i$'leri sola taşıyın. Her biri bir eşleniğe dönüşür, dolayısıyla $\operatorname{Area}(c_i') \le A$ olmak üzere $\beta(\alpha(w)) = c_1' \cdots c_n' w$ olur. Buradan $\operatorname{Area}(w) \le A \delta'(Ln) + An$ çıkar. $\delta'$ azalmayan olduğundan, ihtiyacımız olan sabit $C = \max(A, L, 1)$'dir.
:::

$\mathbb{Z}^2$'nin Dehn fonksiyonu $n^2$ gibi büyür. @prop:wmet-area-square gereğince $\delta(4n) \ge n^2$. Öte yandan $1$'i adlandıran $n$ uzunluğunda bir kelime, komşu harflerin en çok $n^2$ kez yer değiştirmesiyle sıralanabilir ve her yer değiştirme bir bağıntı sözcüğüne mal olur. Bölüm 4, hiperbolik grupların doğrusal bir Dehn fonksiyonu olduğunu gösterir ve karşıtını ifade eder.

## Kelime problemi

Alanı bir algoritmaya dönüştürmek için @eq:wmet-area eşitliğindeki $u_i$ çubuklarının uzunluğu için bir sınıra ihtiyacımız var.

::: lemma lem:wmet-sticks (Kısa çubuklar)
$G$'de $w = 1$, $\ell(w) = n$ ve $\operatorname{Area}(w) = N \ge 1$ olsun. O zaman $w$, @eq:wmet-area eşitliğindeki gibi, $N$ çarpanlı ve her $i$ için $\ell(u_i) \le 2n + 3MN$ olan bir çarpımdır.
:::

::: proof
$w$'nin indirgenmiş olduğunu varsayabiliriz. $N$ çarpanlı bir çarpım alın ve onu düzlemde çizin. Her $i$ için bir $o$ noktasından başlayan ve $u_i$ okunan bir çubuk çizin; çubuğun ucuna da $r_i^{\varepsilon_i}$ okunan ve bir yüzü sınırlayan bir ilmek çizin. Bütün şeklin çevresini dolanan yol, çarpımı okur. Bu kelime indirgenmiş değilse, dış tarafta art arda gelen iki ayrıtta $x$ ve $x^{-1}$ okunur. Birincisi $a$'dan $b$'ye, ikincisi $b$'den $c$'ye gitsin. $c \ne a$ ise onları düzlemde birbirinin üzerine katlayın. $c = a$ ise bu ayrıtlar şeklin bir parçasını sınırlar ya da iki kez geçilen aynı ayrıttır; bu parçayı kesip atarız. Her iki durumda da dış kelime $xx^{-1}$ çiftini kaybeder ve hiçbir yüz eklenmez. Sonlu sayıda adımdan sonra dış kelime indirgenmiş olur, dolayısıyla $w$'dir.

Şimdi her ayrıt bir yüzün üzerinde ya da dış taraftadır, dolayısıyla en çok $E = MN + n$ ayrıt vardır. Şekli parçalarına ayırırız. Bir yüz varsa, bir yüzün bir $x$ ayrıtı dış taraftadır. Dış kelime $pxq$ olsun ve yüzün sınırı, $x$'in başlangıcından okunduğunda $xv$ olsun. O zaman $F(S)$'de $pxq = p(xv)p^{-1} \cdot pv^{-1}q$ olur. $x$ ayrıtını ve yüzü silin. Geriye kalan şekil bağlantılıdır, bir yüzü eksiktir ve dış kelimesi $pv^{-1}q$'dur. Hiç yüz kalmadığında şekil bir ağaçtır ve dış kelimesi $F(S)$'de $1$'dir. Demek ki $w$, en çok $N$ tane $p(xv)p^{-1}$ eşleniğinin çarpımıdır. $p$ kelimesi dış taraf boyunca ilerler ve dış taraf her ayrıttan en çok iki kez geçer, dolayısıyla $\ell(p) \le 2E$. $xv$ kelimesi, başka bir başlangıç noktasından okunan bir bağıntı sözcüğü ya da onun tersidir. Bu, $p$'yi en çok $M$ harf değiştirir ve $2E + M \le 2n + 3MN$ olur. Çarpan sayısı $N$'dir, çünkü alan $N$'dir.
:::

Bir algoritma $n$'den $f(n)$'yi buluyorsa $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonuna *hesaplanabilir* denir.

::: theorem thm:wmet-word-problem (Kelime problemi ve Dehn fonksiyonu)
$\langle S \mid R \rangle$, Dehn fonksiyonu $\delta$ olan sonlu bir sunum olsun. $\langle S \mid R \rangle$ sunumunun kelime problemi, ancak ve ancak bütün $n$ için $\delta(n) \le f(n)$ olan hesaplanabilir bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu varsa çözülebilirdir.
:::

::: proof
$f$'nin var olduğunu varsayalım ve $w$, uzunluğu $n$ olan bir kelime olsun. @eq:wmet-area eşitliğindeki gibi, en çok $f(n)$ çarpanlı ve $\ell(u_i) \le 2n + 3Mf(n)$ olan bütün çarpımları listeleyin. Liste sonludur. @lem:wmet-sticks gereğince $G$'de $w = 1$ ise liste $w$'nin indirgenmiş biçimini içerir, aksi hâlde içermez.

Şimdi bir algoritmanın kelime problemini çözdüğünü varsayalım. Verilen bir $n$ için, uzunluğu en çok $n$ olan ve $G$'de $1$ olan bütün kelimeleri bulmak üzere bu algoritmayı kullanın. Bunların her biri için @eq:wmet-area eşitliğindeki gibi bütün çarpımları, belirlenmiş bir sırayla, kelime ortaya çıkana kadar listeleyin. $f(n)$, bulunan çarpımlardaki en büyük çarpan sayısı olsun. O zaman $f$ hesaplanabilirdir ve $\delta(n) \le f(n)$ olur.
:::

Novikov ve Boone teoremi gereğince, kelime problemi çözülemez olan bir sonlu sunum vardır (@thm:pres-novikov-boone, A3'te ispatsız olarak ifade edilmiştir). $\delta$ bu sunumun Dehn fonksiyonu olsun ve $f$ hesaplanabilir bir fonksiyon olsun. O zaman sonsuz sayıda $n$ için $\delta(n) > f(n)$ olur. Aksi hâlde $f$'yi sonlu sayıda yerde değiştirmek $\delta$ için hesaplanabilir bir sınır verirdi. Demek ki uzunluğun hiçbir hesaplanabilir fonksiyonu, bir kelimenin $1$ olduğunu ispatlayan bağıntı sözcüklerinin sayısını sınırlamaz.

::: check chk:wmet-dehn
1. $x^2 y x^{-2} y^{-1}$ kelimesinin $\langle x, y \mid [x, y] \rangle$ sunumundaki alanı nedir?
2. $\langle a \mid a^3 \rangle$ sunumunda $a^{3k}$'nin alanı nedir?
3. Bir sunumun Dehn fonksiyonu bütün $n$ için $\delta(n) \le 5n + 3$ eşitsizliğini sağlıyor. Bu sunumun kelime problemi çözülebilir mi?
:::
