---
title: 2-izojeni ile iniş
source: content/T4-elliptic-curves/05-two-descent/05-tdsc-isogeny.md
source_hash: "7902978c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam 2-iniş, mertebesi 2 olan üç noktanın da rasyonel olmasını ister. Birçok eğrinin yalnızca bir tane böyle noktası vardır. Örneğin $p$ asal olmak üzere $y^2 = x^3 + px$ böyledir. @sec:mord-weak bu tür eğrileri bir dönüşüm ikilisiyle ele alır ve bu kısım o ispatı bir hesaba çevirir. Yöntemin adı **2-izojeni ile iniş**tir (descent by 2-isogeny).

## İki dönüşüm

Mertebesi 2 olan rasyonel noktayı $T = (0, 0)$ noktasına taşıyın. Böylece
$$ E : y^2 = x^3 + ax^2 + bx , \qquad a, b \in \mathbb{Z} , \quad b(a^2 - 4b) \neq 0 . $$
@prop:mord-two-isogeny, $E$ eğrisini $\bar{E} : y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$ eğrisiyle eşleştirir. $\Gamma = E(\mathbb{Q})$ ve $\bar{\Gamma} = \bar{E}(\mathbb{Q})$ yazın. @prop:mord-alpha-hom, $\Gamma$ grubundan kare sınıflarına giden $\alpha$ dönüşümünü tanımlar. Bu dönüşüm $O$ noktasını 1'e, $T$ noktasını $b$'ye, diğer her $(x, y)$ noktasını $x$'e gönderir; her değer kareler modülünde alınır. Aynı tarif $\bar{E}$ üzerinde $\bar{\alpha}$ dönüşümünü verir ve $\bar{\alpha}(\bar{T}) = a^2 - 4b$ olur.

Bu dönüşümlerle ilgili üç olgu hesabı taşır. İkisi de homomorfizmadır (@prop:mord-alpha-hom). $\alpha$ dönüşümünün her değeri, $b$ sayısının pozitif ya da negatif karesiz bir $d$ bölenidir (@prop:mord-alpha-image). $r$, $E$ eğrisinin rankı ise @prop:mord-index-formula şunu verir:
$$ 2^r = \frac{|\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|}{4} . $$ {#eq:tdsc-isogeny-index}
$\alpha = d$ olan ve $x = dM^2/e^2$ en sade biçimde yazılmış olan bir nokta (@lem:mord-shape), @eq:mord-quartic dördüncü dereceden denkleminin bir çözümünü verir:
$$ N^2 = dM^4 + aM^2e^2 + \frac{b}{d}e^4 , \qquad \gcd(M, e) = 1 , \quad M \neq 0 , $$ {#eq:tdsc-quartic}
ve böyle her çözüm bir noktayı geri verir. O hâlde $O$ ve $T$ noktalarının 1 ve $b$ sınıflarından farklı bir $d$ sınıfı, ancak ve ancak @eq:tdsc-quartic denkleminin tam sayı çözümü varsa $\alpha$ dönüşümünün görüntüsündedir. 1 ve $b$ sınıfları her zaman görüntüdedir.

Bu dördüncü dereceden denklem $C_{d_1, d_2}$ örtüsünün rolünü oynar ve @sec:tdsc-local kısmındaki testler ona olduğu gibi uygulanır. Bir arama çözümleri bulur, gerçek ya da $p$-adik bir test ise çözüm olmadığını ispatlar. Biri $\alpha$ için, biri $\bar{\alpha}$ için iki aday listesi vardır ama her biri $k$ asal için en çok $2^{k+1}$ sınıf içerir. Tam 2-iniş ikililerle çalışır, bu yüzden listesi yaklaşık olarak bunun karesi kadardır.

## $y^2 = x^3 + 3x$ eğrisi

Burada $a = 0$ ve $b = 3$ olduğundan $\alpha$ için adaylar $\pm 1$ ve $\pm 3$'tür. $d < 0$ için $dM^4 + (3/d)e^4$ ifadesinin iki terimi de negatiftir, bu yüzden @eq:tdsc-quartic denkleminin gerçek çözümü yoktur. Görüntü $\{1, 3\}$ kümesidir ve $3 = \alpha(T)$.

Eş eğri $\bar{E} : y^2 = x^3 - 12x$ eğrisidir ve adayları $\pm 1$, $\pm 2$, $\pm 3$, $\pm 6$'dır. İki değer hemen bulunur. Önce $\bar{\alpha}(\bar{T}) = -12$ olur ve bu, kareler modülünde $-3$'tür. Sonra $(-2, 4)$ noktası $\bar{E}$ üzerindedir, çünkü $-8 + 24 = 16$, ve $\bar{\alpha}(-2, 4) = -2$ olur. Demek ki $\bar{\alpha}$ görüntüsü $\{1, -2, -3, 6\}$ grubunu içerir.

Öbür yan küme $\{2, -1, 3, -6\}$ kümesidir ve $d = 2$ değerini elemek yeter. Dördüncü dereceden denklem $N^2 = 2M^4 - 6e^4$ olur. 3, $M$ sayısını bölmüyorsa $N^2 \equiv 2M^4 \equiv 2 \pmod 3$ olur ve 2, mod 3'te kare değildir. 3, $M$ sayısını bölüyorsa 3, $N$ sayısını da böler. Bu durumda 9, $6e^4$ sayısını böler ve 3, $e$ sayısını böler. Bu, $\gcd(M, e) = 1$ ile çelişir. Böylece $\bar{\alpha}$ görüntüsü 4 elemanlıdır ve @eq:tdsc-isogeny-index eşitliği $2^r = 2 \cdot 4/4$ verir, yani $r = 1$. $(1, 2)$ noktasının mertebesi sonsuzdur, çünkü $2(1, 2) = (1/4, -7/8)$ tam sayı koordinatlı değildir ve @thm:tors-nagell-lutz uygulanır. @fig:tdsc-isogeny-maps iki aday listesini de gösterir.

::: figure fig:tdsc-isogeny-maps {fig=t4-tdsc-isogeny-maps width=0.95}
$E : y^2 = x^3 + 3x$ ve $\bar{E} : y^2 = x^3 - 12x$ üzerinde 2-izojeni ile iniş. $\alpha$ dönüşümü $\pm 1$, $\pm 3$ içinden 1 ve 3 sınıflarına ulaşır. $\bar{\alpha}$ dönüşümü sekiz sınıf içinden 1, $-2$, $-3$ ve 6 sınıflarına ulaşır. Diğer sınıflar gerçek testte ya da 3 ile yapılan testte elenir, bu yüzden $2^r = 2 \cdot 4/4$.
:::

## Yeniden kongrüent sayı 6

$E_6 : y^2 = x^3 - 36x$ eğrisinde $a = 0$ ve $b = -36$ olduğundan $\alpha$ için adaylar $\pm 1$, $\pm 2$, $\pm 3$, $\pm 6$'dır. Sekizinin hepsine ulaşılır:
$$ \alpha(T) = -36 \equiv -1 , \quad \alpha(-3, 9) = -3 , \quad \alpha(-2, 8) = -2 , \quad \alpha(12, 36) = 3 , $$
ve bunlar bütün grubu üretir. Eş eğri $\bar{E} : y^2 = x^3 + 144x$ eğrisidir ve $\bar{\alpha}(\bar{T}) = 144 \equiv 1$.

$\bar{\alpha}$ için adaylar aynı sekiz sınıftır ve 1 dışındakilerin hepsi elenir. $d < 0$ için $dM^4 + (144/d)e^4$ dördüncü dereceden ifadesi negatiftir. $d = 3$ için denklem $N^2 = 3M^4 + 48e^4$ olur, bu yüzden $N = 3N'$ ve $3N'^2 = M^4 + 16e^4$ olur. Dördüncü kuvvetler mod 3'te 0 ya da 1'dir, bu yüzden $M^4 + e^4 \equiv 0 \pmod 3$ olması, 3'ün hem $M$ hem $e$ sayısını bölmesini gerektirir. $d = 6$ durumu da aynıdır, $N^2 = 6M^4 + 24e^4$ ile.

$d = 2$ için denklem $N^2 = 2M^4 + 72e^4$ olur ve 2'nin kuvvetlerini izleriz.

- $N = 2N_1$ çifttir, bu yüzden $2N_1^2 = M^4 + 36e^4$ olur ve $M$ çifttir.
- $M = 2M_1$ ile $N_1^2 = 8M_1^4 + 18e^4$ elde ederiz ve $\gcd(M, e) = 1$ olduğundan $e$ tek sayıdır.
- O zaman $N_1$ çifttir, $N_1 = 2N_2$, ve $2N_2^2 = 4M_1^4 + 9e^4$ olur. Sağ taraf tek sayıdır, bu bir çelişkidir.

Böylece $\bar{\alpha}$ dönüşümünün görüntüsü $\{1\}$ olur ve $2^r = 8 \cdot 1/4 = 2$ bulunur. Bu, @prop:tdsc-n6 içindeki gibi yine $r = 1$ demektir. İzojeni yolu 16 sınıfı test etti; tam inişte ise 64 ikili vardı.

## Silverman ve Tate'in ailesi

Silverman ve Tate bu inişi, $p$ asal olmak üzere $y^2 = x^3 + px$ eğrisi üzerinde yürütür [@silvermantate2015, Bölüm 3]. $b = 3$ durumundaki gerçek testin aynısı $\alpha(\Gamma) = \{1, p\}$ sonucunu verir. Eş eğri $y^2 = x^3 - 4px$ eğrisidir ve $\bar{\alpha}$ görüntüsü $\pm 1$, $\pm 2$, $\pm p$, $\pm 2p$ sekiz sınıfı arasındadır. Böylece
$$ 2^r \leq \frac{2 \cdot 8}{4} = 4 , \qquad r \leq 2 . $$
$p$ üzerindeki denklikler bunu daha da daraltır. Silverman ve Tate, $p \equiv 7$ ya da $11 \pmod{16}$ ise rankın 0 olduğunu, $p \equiv 3$, 5, 13 ya da $15 \pmod{16}$ ise en çok 1 olduğunu gösterir. $p = 3$ ve $p = 5$ örnekleri, $(1, 2)$ ve $(1/4, 9/8)$ noktalarıyla bu sınıra ulaşır.

$p \equiv 1$ ya da $9 \pmod{16}$ için yerel testler sekiz sınıfı da bırakabilir ve o zaman sınır 2'dir. $p = 73$ için sekizi de görüntüdedir: 1 ve $-73$ sınıfları $\bar{O}$ ve $\bar{T}$ noktalarından gelir, diğer altı sınıfın dördüncü dereceden denklemlerini ise bir arama çözer. Böylece rank 2'dir. $p = 17$ için $\infty$, 2 ve 17 ile yapılan testler de sekizi bırakır. Ama $M, e < 60$ ile yapılan bir arama, 1 ve $-17$ dışındaki altı sınıfın hiçbirinin denklemini çözmez. Böyle bir boşluk, sınırın ötesindeki bir noktadan gelebilir ya da $\mathbb{R}$ ve her $\mathbb{Q}_\ell$ üzerinde noktaları olan ama $\mathbb{Q}$ üzerinde hiç noktası olmayan bir dördüncü dereceden denklemden gelebilir. İkinci türü @sec:tdsc-selmer adlandırır.

::: check chk:tdsc-isogeny
1. $y^2 = x^3 + 5x$ eğrisinde, eş eğri üzerinde $\bar{\alpha}(\bar{T})$ değerini hesaplayın.
2. $y^2 = x^3 + 7x$ eğrisinde $\alpha$ için adaylardan hangileri gerçek testte elenir?
3. $\alpha$ görüntüsü $\{1, b\}$ ve $\bar{\alpha}$ görüntüsü $\{1, a^2 - 4b\}$ ise ve iki sınıf da aşikâr değilse rank kaçtır?
:::
