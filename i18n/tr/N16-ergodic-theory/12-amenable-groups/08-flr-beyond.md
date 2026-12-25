---
title: Tek dönüşümün ötesi
source: content/N16-ergodic-theory/12-amenable-groups/08-flr-beyond.md
source_hash: "0f7316a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $\mathbb{Z}^2$'nin karıştırıcı olan bir etkisini görüyoruz; bununla birlikte, birbirinden uzak üç küme bağımlı kalabilir. Rokhlin 1949'da bunun tek bir dönüşüm için olup olamayacağını sordu ve soru 2006'da hâlâ çözülmemişti [@delarue2006b].

## Ledrappier'nin etkisi

$\mathbb{Z}^2$'nin her noktasını, her küçük üçgenin toplamı çift sayı olacak biçimde $0$ ya da $1$ ile boyayın: $X$, bütün $i, j$ için $x_{i,j} + x_{i+1,j} + x_{i,j+1}$'in çift sayı olduğu $x \in \{0, 1\}^{\mathbb{Z}^2}$'lerin kümesidir (@fig:flr-ledrappier). Bir üçgenin iki biti üçüncüsünü verir. $j + 1$ satırı $j$ satırından çıkar, dolayısıyla $i \in \mathbb{Z}$ olan $x_{i,0}$ bitleri yukarıdaki bütün satırları belirler. $j + 1$ satırını biliyorsak tek bir $x_{0,j}$ biti, sağa ve sola doğru, bütün $j$ satırını verir. Demek ki $j < 0$ olan $x_{0,j}$ bitleri aşağıdaki satırları belirler. Bu $x_{i,0}$ ve $x_{0,j}$ bitleri *serbest* bitlerdir: bunların her seçimi $X$'in tam olarak bir noktasını verir. $\mu$, $X$ üzerinde, serbest bitleri bağımsız ve hilesiz yapan olasılık olsun. $(T_ux)_v = x_{u+v}$ kaydırmaları $X$'i kendi üzerine gönderir.

Şimdi bitlerin toplamlarını cebire çeviriyoruz. $\mathbb{F}_2$, elemanları $0$ ve $1$ olan cisim, $\mathbb{F}_2(a)$ da tek bir $a$ değişkenindeki rasyonel fonksiyonların cismi olsun. $u = (i, j)$ yerinin değerini $p_u = a^i(1 + a)^j$ olarak alıyoruz. Sonlu bir $S \subset \mathbb{Z}^2$ için $p_S \in \mathbb{F}_2(a)$, $u \in S$ olan $p_u$'ların toplamı, $\varphi_S(x)$ de $u \in S$ olan $x_u$'ların $2$ modülünde toplamı olsun. Başlangıç noktasındaki küçük üçgen için toplam $1 + a + (1 + a) = 0$'dır.

::: lemma lem:flr-ledrappier-sums (Bitlerin toplamları)
$p_S = 0$ ise $X$ üzerinde $\varphi_S = 0$'dır. $p_S \ne 0$ ise $\varphi_S$, $0$ ve $1$ değerlerinin her birini $\frac12$ olasılıkla alır.
:::

::: proof
Her $x_u$ biti, sonlu sayıda serbest bitin $2$ modülünde toplamıdır. Bunu $x_{i,j} + x_{i+1,j} + x_{i,j+1} = 0$ kuralını tekrar tekrar kullanarak buluruz. Değerler aynı kuralı, $p_{i,j} + p_{i+1,j} + p_{i,j+1} = 0$'ı sağlar. Demek ki $X$ üzerinde $\varphi_S = \varphi_W$ ve $p_S = p_W$ olan, serbest yerlerden oluşan sonlu bir $W$ kümesi vardır.

Serbest yerlerin değerleri $i \in \mathbb{Z}$ için $a^i$ ve $j < 0$ için $(1 + a)^j$'dir. Bunlardan bir ya da daha çok (sonlu sayıda) farklı değerin hiçbir toplamı $0$ değildir. $j < 0$ olan bir $(1 + a)^j$ kuvveti geçiyorsa toplamın $a = 1$'de bir kutbu vardır. Geçmiyorsa toplam, $a$'nın farklı kuvvetlerinin toplamıdır. Demek ki $p_W = 0$, ancak ve ancak $W$ boşsa doğrudur. Bu durumda $\varphi_W = 0$'dır. $W$ boş değilse $\varphi_W$, bağımsız hilesiz bitlerin $2$ modülünde toplamıdır, dolayısıyla hilesiz bir bittir.
:::

::: proposition prop:flr-ledrappier (Ledrappier)
$X$ üzerindeki $T_u$ kaydırmaları, $\mathbb{Z}^2$'nin $\mu$'yü koruyan bir etkisidir ve etki karıştırıcıdır. $A = \{ x \in X : x_{0,0} = 0 \}$ ve bütün $n \ge 0$ için
$$ \mu \big( A \cap T_{(2^n, 0)}^{-1}A \cap T_{(0, 2^n)}^{-1}A \big) = \frac14 , \qquad \text{ama} \qquad \mu(A)^3 = \frac18 . $$ {#eq:flr-quarter}
Demek ki etki *3. mertebeden karıştırıcı* değildir: bunun için, $u$, $v$ ve $u - v$ her sonlu kümeyi terk ederken, $A \cap T_u^{-1}B \cap T_v^{-1}C$'nin ölçüsünün bütün kümeler için $\mu(A)\mu(B)\mu(C)$'ye yakınsaması gerekirdi.
:::

::: proof
*Birkaç yerdeki bitler.* $u_1, \dots, u_m$, boş olmayan her $S$ alt kümesi için $p_S \ne 0$ olan yerler olsun. $x_{u_1}, \dots, x_{u_m}$ bitlerinin bağımsız ve hilesiz olduğunu iddia ediyoruz. $e \in \{0, 1\}^m$ olsun. $x_{u_k} = e_k$'nin gösterge fonksiyonu $\frac12(1 + (-1)^{x_{u_k} + e_k})$'dir. Bu $m$ fonksiyonu çarpar ve integral alırız. Lemma gereğince boş olmayan bir alt kümesi olan bütün terimler $0$ verir ve geriye $2^{-m}$ kalır. Bu, iddianın kendisidir.

*Kaydırmalar $\mu$'yü korur.* $w_1, \dots, w_m$ serbest yerler ve $u = (i, j)$ olsun. Bunların boş olmayan bir $S$ kümesi için $S + u$ kümesinin değeri $a^i(1 + a)^jp_S \ne 0$'dır. Demek ki $T_ux$'in serbest yerlerdeki bitleri, yani $x$'in $w_k + u$ yerlerindeki bitleri, yine bağımsız ve hilesizdir. Serbest bitler noktayı belirler, dolayısıyla $T_ux$'in dağılımı $\mu$'dür.

*Karıştırma.* $\chi_S = (-1)^{\varphi_S}$ olsun. Lemma gereğince $\int \chi_S \, d\mu$, $p_S = 0$ için $1$, $p_S \ne 0$ için $0$'dır. Sonlu $S$ ve $S'$ kümelerini ve $u = (i, j)$'yi alalım. $\chi_S \cdot \chi_{S'} \circ T_u$ fonksiyonu $(-1)^{\varphi_S + \varphi_{S' + u}}$'dur, dolayısıyla integrali $p_S = a^i(1 + a)^j p_{S'}$ ise $1$, yoksa $0$'dır. $p_S$ ya da $p_{S'}$ $0$ ise integral bütün $u$'lar için $\int \chi_S \, d\mu \int \chi_{S'} \, d\mu$'dür. İkisi de $0$ değilse bu denklemin en çok bir $(i, j)$ çözümü vardır, çünkü $a^i(1 + a)^j = 1$ yalnızca $i = j = 0$ için doğrudur. Demek ki biri dışında bütün $u$'lar için integral $0 = \int \chi_S \, d\mu \int \chi_{S'} \, d\mu$'dür. Sonlu sayıda bite bağlı kümelerin gösterge fonksiyonları $\chi_S$ fonksiyonlarının doğrusal bileşimleridir. @lem:wmx-pi-dense ile, @prop:flr-bernoulli ispatındaki gibi, @eq:flr-mixing koşulunu bütün kümeler için elde ederiz.

*Üç küme.* $\mathbb{F}_2(a)$'da $(1 + a)^2 = 1 + a^2$ ve dolayısıyla $(1 + a)^{2^n} = 1 + a^{2^n}$'dir. Böylece $(0, 0)$, $(2^n, 0)$ ve $(0, 2^n)$ yerlerinin değerleri $1$, $a^{2^n}$ ve $1 + a^{2^n}$'dir ve toplamları $0$'dır. Lemma gereğince
$$ x_{0,0} + x_{2^n,0} + x_{0,2^n} \text{ çift sayıdır, şu noktaların her biri için: } x \in X . $$ {#eq:flr-big-triangle}
Demek ki @eq:flr-quarter içindeki küme $x_{0,0} = 0$ ve $x_{2^n,0} = 0$ ile verilir. $1$, $a^{2^n}$ ve $1 + a^{2^n}$ $0$ olmadığından bu iki bit bağımsız ve hilesizdir. Ölçü $\frac14$'tür.
:::

::: figure fig:flr-ledrappier {fig=n16-flr-ledrappier width=0.7}
Ledrappier sisteminin bir noktasında, kenarı $64$ olan bir kare. $1$ olan bitler koyudur. Kenarı $16$ olan üçgenin köşelerinde toplam çift sayıdır; kenarı $2^n$ olan bu biçimdeki her üçgen için de, her yerde, böyledir.
:::

Ledrappier bu etkiyi 1978'de buldu [@ledrappier1978]. $x$'in $n \times n$'lik bir karesi, $n^2$ bitinden $2n - 1$ tanesiyle belirlenir (@exr:flr-ledrappier-patterns). Demek ki nokta başına neredeyse hiç bilgi taşımaz.

## İspatsız dört teorem

Bu ciltteki hiçbir ispat bu sonuçları kullanmaz. Birincisi, değişmeli dönüşümler için tekrarlamadan çıkar (@exr:fmr-commuting).

::: theorem thm:flr-szemeredi-zd (Furstenberg ve Katznelson, ispatsız)
$E \subseteq \mathbb{Z}^d$ olsun ve bir $\delta > 0$ için, $N$'si istenildiği kadar büyük olan ve $E$'nin en az $\delta N^d$ noktasını içeren $c + [0, N)^d$ küpleri bulunduğunu varsayalım. O zaman her sonlu $V \subset \mathbb{Z}^d$ için öyle $c \in \mathbb{Z}^d$ ve $n \ge 1$ vardır ki bütün $v \in V$ için $c + nv \in E$'dir [@furstenbergkatznelson1978].
:::

$X$'in sonlu bir $\xi$ bölüntüsü ve sonlu bir $F \subseteq \Gamma$ için $\xi^F$, $g \in F$ olan $T_g^{-1}\xi$ bölüntülerinin ortak incelmesi olsun. $\Gamma = \mathbb{Z}$ ve $F = [0, n)$ için bu, Bölüm 8'deki $\xi_0^{n-1}$'dir.

::: theorem thm:flr-entropy (Ornstein ve Weiss, ispatsız)
$\Gamma$ sonsuz, sayılabilir, amenabl bir grup olsun.

1. Bir olasılık ölçüsünü koruyan her etki ve her sonlu $\xi$ bölüntüsü için $h(\xi) = \lim_n \frac{1}{\lvert F_n \rvert} H(\xi^{F_n})$ limiti her Følner dizisi için vardır. Diziye bağlı değildir [@ornsteinweiss1987].
2. Entropileri aynı olan, $H(p) = H(q)$, iki sonlu $p$ ve $q$ dağılımı alın. $\Gamma$'nın, dağılımları $p$ ve $q$ olan bağımsız boyamaları üzerindeki kaydırmalar izomorftur [@ornsteinweiss1987].
:::

Böyle bir $\Gamma$ için, tek dönüşümde olduğu gibi (@prop:kse-invariant), bir çarpanın entropisi sistemin entropisinden büyük olamaz. Serbest grup için ise iki hilesiz renkli kaydırmanın, dört hilesiz renkli kaydırma olan bir çarpanı vardır [@ornsteinweiss1987].

Bowen daha büyük bir sınıf için bir entropi buldu. Sayılabilir bir gruba, her sonlu $K \subseteq \Gamma$ ve $\varepsilon > 0$ için sonlu, boş olmayan bir $D$ kümesi ve $g \in \Gamma$ için $D$'nin $\sigma_g$ permütasyonları aşağıdaki gibi bulunabiliyorsa *sofik* denir. En az $(1 - \varepsilon)\lvert D \rvert$ tane $v \in D$ noktası, bütün $g, h \in K$ için $\sigma_g\sigma_hv = \sigma_{gh}v$'yi ve $K$'deki bütün $g \ne h$ için $\sigma_gv \ne \sigma_hv$'yi sağlar. Amenabl gruplar ve serbest gruplar sofiktir.

::: theorem thm:flr-sofic (Bowen, ispatsız)
$\Gamma$ sayılabilir sofik bir grup olsun ve $p$ ile $q$ iki sonlu dağılım olsun. $\Gamma$'nın, dağılımları $p$ ve $q$ olan bağımsız boyamaları üzerindeki kaydırmalar izomorfsa $H(p) = H(q)$'dur [@bowenl2010, Teorem 1.1].
:::

Demek ki serbest grup için iki ve dört hilesiz renkli kaydırmalar izomorf değildir.

Son teorem yalnızca yörüngeleri tutar.

::: theorem thm:flr-orbits (Dye, Ornstein ve Weiss, ispatsız)
$\Gamma$ ve $\Lambda$ sonsuz, sayılabilir, amenabl gruplar olsun. Her biri, atomu olmayan bir standart uzay üzerinde ergodik olarak etki etsin ve onun olasılık ölçüsünü korusun. Ayrıca hemen hemen hiçbir noktanın, $g \ne 1$ olan bir $T_g$ altında sabit kalmadığını varsayalım. O zaman iki ölçü uzayının, sıfır ölçülü kümeler farkıyla, $\Gamma$'nın hemen hemen her yörüngesini $\Lambda$'nın bir yörüngesi üzerine gönderen bir izomorfizması vardır [@dye1959; @ornsteinweiss1980].
:::

Demek ki irrasyonel bir dönmenin ve bir Bernoulli kaydırmasının yörüngeleri aynı görünür.

::: check chk:flr-beyond
1. $X$'in bir noktasının $j = 1$ satırını ve $j = 2$ satırını $j = 0$ satırından hesaplayın. Hangi üç bit @eq:flr-big-triangle ifadesinin $n = 1$ durumunu gösterir?
2. $2^n$ yerine $3$ koyarsak @eq:flr-quarter içindeki kümenin ölçüsü yine $\frac14$ olur mu?
:::
