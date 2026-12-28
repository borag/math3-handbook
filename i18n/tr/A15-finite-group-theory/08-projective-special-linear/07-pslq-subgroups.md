---
title: "Boyut ikide alt gruplar"
source: content/A15-finite-group-theory/08-projective-special-linear/07-pslq-subgroups.md
source_hash: "23bf7a8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Projektif doğru üzerindeki sabit noktaların sayısı, $\mathrm{PSL}_2(q)$ grubunun elemanlarını üç türe ayırır. Bu basit gözlem bütün grubun bir resmini verir.

::: theorem thm:pslq-partition (Üç tür alt grup) {lean="none: not in Mathlib"}
$G = \mathrm{PSL}_2(q)$ olsun, $q$, $p$ asalının bir kuvveti olsun ve $d = \gcd(2, q - 1)$ olsun. Şu alt grupları ele alalım:

1. $x \in X$ noktaları için $q + 1$ tane $U_x$ Sylow $p$-alt grubu. Bunlar $\mathbb{F}_q$'nun toplamsal grubuna izomorftur. $U_x$'in 1'den farklı elemanları $x$'i sabit bırakır ve başka hiçbir noktayı sabit bırakmaz.
2. iki noktanın $q(q + 1)/2$ tane $G_{x,y}$ sabitleyeni. Bunlar, mertebesi $(q - 1)/d$ olan devirli gruplardır. 1'den farklı elemanları $x$'i ve $y$'yi sabit bırakır ve başka hiçbir noktayı sabit bırakmaz.
3. mertebesi $(q + 1)/d$ olan $q(q - 1)/2$ tane devirli grup. Bunların 1'den farklı elemanlarının sabit noktası yoktur.

$G$'nin 1'den farklı her elemanı bu alt grupların tam olarak birindedir.
:::

$q = 2$ ve $q = 3$ için 2. maddedeki grupların hepsi aşikârdır ve sayıları $\{x, y\}$ ikililerini sayar.

::: proof
*İspatın planı.* Sabit noktası olan bir elemanın sabit noktası, sabitleyenini bildiğimiz $\infty$'a taşınabilir. $\mathbb{F}_q$'da özdeğeri olmayan bir matris $q^2$ elemanlı bir cisim üretir ve bu cisim devirli grubu verir.

$1 \ne g \in G$, $M \in \mathrm{SL}_2(q)$'nun görüntüsü olsun. $g$'nin sabit noktaları, $M$'nin özvektörlerinin gerdiği doğrulardır. $M$ skaler olmadığından bunlardan en çok iki tane vardır.

*Bir sabit nokta.* $G$ geçişli olduğundan bu noktanın $\infty$ olduğunu varsayabiliriz. @eq:pslq-stabilizers gereğince $g(x) = sx + b$'dir. $s \ne 1$ ise $b/(1 - s)$ ikinci bir sabit noktadır. Demek ki $b \ne 0$ ile $g(x) = x + b$'dir. Tersine, bu dönüşümler yalnızca $\infty$'u sabit bırakır. 1 ile birlikte, mertebesi $q$ olan $U_\infty$ grubunu oluştururlar. Bu, @eq:pslq-root-group içindeki $A_\infty$ grubunun görüntüsüdür. Bir Sylow $p$-alt grubudur, çünkü $q$, $p$'nin $|G| = q(q^2 - 1)/d$'yi bölen en büyük kuvvetidir. Öteki noktalar için eşlenikleri alın.

*İki sabit nokta.* $G$, 2 kat geçişli olduğundan bu noktaların $0$ ve $\infty$ olduğunu varsayabiliriz. $G_{0,\infty}$ sabitleyeni, $s \in S$ olan $x \mapsto sx$ dönüşümlerinden oluşur ve mertebesi $(q - 1)/d$ olan devirli bir gruptur. $s \ne 1$ için üçüncü bir sabit nokta yoktur.

*Sabit nokta yok.* $M$'nin $m$ karakteristik polinomunun $\mathbb{F}_q$'da kökü yoktur ve derecesi 2'dir. Demek ki indirgenemezdir ve $K = \{a + bM : a, b \in \mathbb{F}_q\} \cong \mathbb{F}_q[x]/(m)$, $2 \times 2$ matrislerin halkasının içinde $q^2$ elemanlı bir cisimdir. Her $k \in K$ için $\det k = k^{q+1}$ olduğunu öne sürüyoruz. $k$, $a$ skaleri ise $\det k = a^2 = a^{q+1}$'dir. Değilse her $\lambda \in \mathbb{F}_q$ için $k - \lambda \ne 0$'ın $K$'de bir tersi vardır. Demek ki $k$'nin $\mathbb{F}_q$'da özdeğeri yoktur ve karakteristik polinomu indirgenemezdir. Bu polinomun $K$'de $k$ kökü vardır. $y \mapsto y^q$ dönüşümü, $K$'nin, $\mathbb{F}_q$'nun elemanlarını sabit bırakan bir otomorfizmasıdır, dolayısıyla $k^q$ da bir köktür. $k$'den farklıdır, çünkü $y^q - y$'nin $q$ kökü skalerlerdir. Determinant iki kökün çarpımıdır.

Demek ki $K \cap \mathrm{SL}_2(q) = \{k \in K : k^{q+1} = 1\}$'dir. Bu, mertebesi $q^2 - 1$ olan devirli $K^\times$ grubunun bir alt grubudur ve $q + 1$ elemanı vardır. $\lambda^2 = 1$ olan $d$ tane $\lambda$ skalerini içerir. $G$'deki $C_K$ görüntüsü, mertebesi $(q + 1)/d$ olan devirli bir gruptur ve $g \in C_K$'dir. $k \in K$ bir skaler değilse $\mathbb{F}_q$'da özdeğeri olmadığını gördük, dolayısıyla görüntüsünün sabit noktası yoktur. Bu durumda ayrıca $K = \{a + bk\}$'dir, dolayısıyla $k$'nin görüntüsü $K$'yi belirler. Böylece sabit noktası olmayan her eleman tam olarak bir $C_K$ grubundadır.

*Şu grupların sayısı:* $C_K$. Bu, sabit noktası olmayan elemanların sayısının $(q + 1)/d - 1$'e bölümüdür. $q + 1 > d$ olduğundan bu bölen 0 değildir. Sabit noktası olmayan elemanların sayısı şudur:
$$
\frac{q(q^2 - 1)}{d} - 1 - (q + 1)(q - 1) - \frac{q(q + 1)}{2}\Bigl(\frac{q - 1}{d} - 1\Bigr) = \frac{q(q - 1)}{2}\Bigl(\frac{q + 1}{d} - 1\Bigr) .
$$ {#eq:pslq-no-fixed}
Demek ki $q(q - 1)/2$ tane $C_K$ grubu vardır.
:::

::: example ex:pslq-partition-seven (Mertebesi 168 olan gruba yeniden bakış)
$q = 7$ için mertebesi 7 olan 8 grup, mertebesi 3 olan 28 grup ve mertebesi 4 olan 21 devirli grup vardır. 1'den farklı elemanlar şöyle sayılır:
$$
8 \cdot 6 + 28 \cdot 2 + 21 \cdot 3 = 48 + 56 + 63 = 167 .
$$
Mertebesi 4 olan her devirli grupta mertebesi 2 olan bir ve mertebesi 4 olan iki eleman vardır. Demek ki mertebesi 2 olan 21, mertebesi 4 olan 42 eleman vardır. Bunlar @ex:pslq-gl3 içindeki $\mathrm{GL}_3(2)$ grubunun sayılarıdır. $q = 8$ için $9 \cdot 7 + 36 \cdot 6 + 28 \cdot 8 = 503$ elde ederiz.
:::

@fig:pslq-partition bu sayımı gösterir.

::: figure fig:pslq-partition {fig=a15-pslq-partition width=0.95}
$\mathrm{PSL}_2(7)$'nin 1'den farklı 167 elemanı. Her hücre, bölüntünün bir alt grubudur ve her nokta bir elemandır. Soldan sağa: projektif doğru üzerinde bir sabit noktası olan, iki sabit noktası olan ve hiç sabit noktası olmayan elemanlar. Son türde daha koyu noktalar, mertebesi 2 olan elemanlardır.
:::

## Bütün alt gruplar

Bu bölüntü ve dikkatli bir sayımla bütün alt gruplar bulunabilir. Sonucu yalnızca ifade ediyoruz. İspat Huppert'in ve Dickson'ın kitaplarındadır.

::: theorem thm:pslq-dickson (Dickson, yalnızca ifade) {lean="none: not in Mathlib"}
$q = p^f$ ve $d = \gcd(2, q - 1)$ olsun. $\mathrm{PSL}_2(q)$ grubunun her alt grubu şu gruplardan birine izomorftur ve bunların her biri ortaya çıkar:

1. mertebesi en çok $q$ olan elemanter değişmeli bir $p$-grubu;
2. $z$, $(q - 1)/d$'yi ya da $(q + 1)/d$'yi bölmek üzere, mertebesi $z$ olan bir devirli grup;
3. 2\. maddedeki gibi bir $z \ge 2$ ile mertebesi $2z$ olan bir dihedral grup;
4. $p > 2$ ise ya da $f$ çift sayı ise $A_4$; $16$, $q^2 - 1$'i bölüyorsa $S_4$; $p = 5$ ise ya da $5$, $q^2 - 1$'i bölüyorsa $A_5$;
5. $s^t = 1$ ve $b \in W$ olan $x \mapsto sx + b$ dönüşümlerinin grubu. Burada $1 \le m \le f$'dir ve $t$, $p^m - 1$'i ve $(q - 1)/d$'yi böler. $W \subseteq \mathbb{F}_q$ kümesi, mertebesi $p^m$ olan ve bütün bu $s$'ler için $sW = W$ koşulunu sağlayan bir toplamsal alt gruptur;
6. $m$, $f$'yi bölüyorsa $\mathrm{PSL}_2(p^m)$ ve $2m$, $f$'yi bölüyorsa $\mathrm{PGL}_2(p^m)$.
:::

Teorem [@huppert1967, Hauptsatz II.8.27] kaynağında ve daha eski bir dille [@dickson1901, § 260] kaynağındadır. Bu kitapta ispatlanmaz ve buradaki hiçbir ispat onu kullanmaz. $q = 7$ için liste, bütün alt grupları elle bulduğumuz @exr:pslq-subgroups-seven alıştırmasıyla uyuşur.

## Galois'nın bir teoremi

$\mathrm{PSL}_2(p)$ grubu $p + 1$ nokta üzerinde etki eder, dolayısıyla indeksi $p + 1$ olan alt grupları vardır. İndeks daha küçük olabilir mi? Galois cevabı 1832'de biliyordu. Onu, düellosundan önceki akşam Chevalier'ye yazdığı mektupta, ispatsız olarak bildirdi [@galois1846].

::: theorem thm:pslq-galois (Galois) {lean="none: not in Mathlib"}
$p \ge 5$ bir asal ve $G = \mathrm{PSL}_2(p)$ olsun.

1. $G$'nin $G$'den farklı her alt grubunun indeksi en az $p$'dir.
2. $G$'nin indeksi $p$ olan bir alt grubu ancak ve ancak $p = 5$, $7$ ya da $11$ ise vardır.
:::

::: proof
*İspatın planı.* Madde 1, faktöriyeller üzerine bir gözlemdir. Madde 2 için projektif doğruyu, indeksi $p$ olan bir $H$ alt grubunun 1'den farklı her elemanının iki sabit noktası olduğu daha büyük bir cisme genişletiyoruz. Sonra sabit noktaları, bir kürenin sonlu dönme gruplarındaki gibi sayıyoruz.

*Madde 1.* $H$'nin indeksi $k > 1$ olsun. O zaman $G$, $H$'nin $k$ yan kümesi üzerinde etki eder (@prop:act-coset-action). @thm:pslq-simple gereğince $G$ basit olduğundan etki sadıktır. Demek ki $|G|$, $k!$'yi böler. $p$, $|G|$'yi böldüğünden $k \ge p$ elde ederiz.

*Madde 2, üç grup.* $p = 5$ için $G \cong A_5$ grubu, indeksi 5 olan $A_4$'ü içerir. $p = 7$ için $G \cong \mathrm{GL}_3(2)$ grubu sıfırdan farklı 7 vektör üzerinde geçişlidir ve bir vektörün sabitleyeninin indeksi 7'dir. $p = 11$ için bkz. @ex:pslq-eleven.

*Madde 2, iki sabit nokta.* Şimdi $H$, indeksi $p$ olan bir alt grup olsun. Mertebesi $N = (p^2 - 1)/2$'dir ve bu sayı $p$'ye bölünmez. $Y$, $L = \mathbb{F}_{p^2}$ cismi üzerindeki projektif doğru olsun. $Y$, $X$'i içerir ve matrislerin elemanları $\mathbb{F}_p \subset L$'de olduğundan $G$, $Y$ üzerinde etki eder. $1 \ne h \in H$ olsun. $p$, $h$'nin mertebesini bölmediğinden @thm:pslq-partition, $h$'nin $X$'te iki sabit noktası olduğunu ya da hiç olmadığını söyler. Birinci durumda bunlar $h$'nin $Y$'deki bütün sabit noktalarıdır, çünkü skaler olmayan bir matrisin en çok iki sabit noktası vardır. İkinci durumda matrisin karakteristik polinomu $\mathbb{F}_p$ üzerinde indirgenemezdir. O teoremin ispatı gereğince $p^2$ elemanlı bir cisimde iki farklı kökü vardır. Demek ki $H$'deki her $h \ne 1$'in $Y$'de tam olarak iki sabit noktası vardır.

*Madde 2, küçük sabitleyenler.* Her $y \in Y$ için $|H_y| \le (p + 1)/2$ olduğunu gösteriyoruz. $y \in X$ ise $H_y \cap U_y = 1$'dir, çünkü $p$, $|H|$'yi bölmez. Demek ki $|H_y| \le |G_y : U_y| = (p - 1)/2$'dir. $y \notin X$ ise $y$'yi $v \in L^2$ gersin. $y$'yi sabit bırakan bir $M \in \mathrm{SL}_2(p)$ matrisi için $\lambda(M) \in L$ olmak üzere $Mv = \lambda(M)v$ olsun. Bütün koordinatların $p$. kuvvetini alırsak $M\bar{v} = \lambda(M)^p\bar{v}$ elde ederiz. $y \notin X$ olduğundan $v$ ve $\bar{v}$ vektörleri doğrusal bağımsızdır. Demek ki $\lambda$ birebir bir homomorfizmadır ve $1 = \det M = \lambda(M)^{p+1}$'dir. Böylece $y$'yi en çok $p + 1$ matris sabit bırakır. Bunlar $1$ ve $-1$'i içerir, dolayısıyla $|G_y| \le (p + 1)/2$ olur.

*Madde 2, sayım.* $O_1, \dots, O_r$, $Y$'nin, $H$'deki en az bir $h \ne 1$'in sabit bıraktığı noktalarının kümesi üzerinde $H$'nin yörüngeleri olsun. $e_i \ge 2$, $O_i$'deki bir noktanın sabitleyeninin mertebesi olsun; o zaman $|O_i| = N/e_i$'dir. $1 \ne h \in H$ ve $hy = y$ olan $(h, y)$ ikililerini iki yolla sayıyoruz: $2(N - 1) = \sum_i (N/e_i)(e_i - 1)$. Demek ki
$$
2 - \frac{2}{N} = \sum_{i=1}^{r}\Bigl(1 - \frac{1}{e_i}\Bigr) .
$$ {#eq:pslq-two-fixed}
Burada $N \ge 12$'dir, dolayısıyla sol yan 1'den büyük ve 2'den küçüktür. Sağdaki her terim en az $1/2$'dir ve 1'den küçüktür. Demek ki $r = 2$ ya da $r = 3$'tür.

$r = 2$ ise $e_i \le N$ olmak üzere $2/N = 1/e_1 + 1/e_2$'dir. Demek ki $e_1 = e_2 = N$'dir. Ama $e_i \le (p + 1)/2 < N$'dir; bu bir çelişkidir.

$r = 3$ ise $e_1 \le e_2 \le e_3$ olsun. Şimdi $1/e_1 + 1/e_2 + 1/e_3 = 1 + 2/N > 1$'dir, dolayısıyla $e_1 = 2$ ve $e_2 \le 3$'tür. $e_2 = 2$ için $N = 2e_3 \le p + 1$ elde ederiz, ama $N = (p + 1)(p - 1)/2 \ge 2(p + 1)$'dir. Demek ki $e_2 = 3$ ve $1/e_3 = 1/6 + 2/N$'dir. Böylece $e_3 = 3, 4, 5$ ve $N = 12, 24, 60$'tır. O zaman $p^2 = 2N + 1 = 25, 49, 121$ ve $p = 5, 7, 11$ olur.
:::

Demek ki $p > 11$ için, $G$'den farklı bir alt grubun en küçük indeksi $p + 1$'dir. $p = 11$ için hâlâ bir alt grup bulmamız gerekir.

::: example ex:pslq-eleven (İndeksi on bir olan bir alt grup)
$H$'yi, $G = \mathrm{PSL}_2(11)$'de şu iki matrisin görüntüleri üretsin:
$$
R = \begin{pmatrix} 5 & 0 \\ 0 & 9 \end{pmatrix}, \qquad M = \begin{pmatrix} 1 & -2 \\ 1 & -1 \end{pmatrix}
$$
yani $H$'yi $r(x) = 3x$ ve $t(x) = (x - 2)/(x - 1)$ üretsin. $t = (\infty\,1)(0\,2)(3\,6)(4\,8)(5\,9)(7\,10)$'dur. $r$'nin yörüngeleri $\{\infty\}$, $\{0\}$, sıfırdan farklı karelerin $S = \{1, 3, 4, 5, 9\}$ kümesi ve öteki sayıların $\{2, 6, 7, 8, 10\}$ kümesidir. Demek ki $H$, 12 nokta üzerinde geçişlidir.

Şimdi 12 nokta üzerinde bir çizge kurun. $\infty$'u sıfırdan farklı karelerle, $0$'ı kare olmayan sayılarla birleştirin. Ayrıca sıfırdan farklı her $x$ karesini $5x, 6x, 8x, 9x$ ile, kare olmayan her $x$ sayısını da $2x, 5x, 7x, 9x$ ile birleştirin. Her noktanın beş komşusu vardır. Bu, bir yirmiyüzlünün köşelerinin ve ayrıtlarının çizgesidir. $r$ dönüşümü çizgeyi korur. $t$ de korur: örneğin $\infty$'un $1, 3, 4, 5, 9$ komşuları $\infty, 6, 8, 9, 5$'e gider ve bunlar $1$'in komşularıdır. Bu bölümün bir testi 30 ayrıtın hepsini kontrol eder.

$H_\infty$'un bir elemanı $\infty$'un komşularını kendi aralarında permüte eder. $\infty$'dan farklı olup $\infty$'un komşusu olmayan ve onunla ortak komşusu bulunmayan tek nokta $0$'dır. Demek ki $H_\infty$, $0$'ı sabit bırakır. @eq:pslq-stabilizers gereğince $G_{0,\infty}$'un mertebesi 5'tir, dolayısıyla $|H_\infty| = 5$ ve $|H| = 12 \cdot 5 = 60$'tır. $H$'nin indeksi $660/60 = 11$'dir.

$H$'nin hangi grup olduğunu da görürüz. $R^2M$ matrisinin izi $-1$'dir, dolayısıyla $r^2t$'nin mertebesi 3'tür. Değişmeli $H/H'$ grubunda $r^2t$'nin görüntüsünün mertebesi 3'ü ve 10'u böler, dolayısıyla 1'dir. O zaman $r^2$ ile $t$'nin görüntüleri, ters alma farkıyla eşittir ve mertebeleri sırasıyla 5'i ve 2'yi böler. Demek ki ikisi de 1'dir ve $H$ mükemmeldir. $H$'nin bir maksimal normal alt gruba göre bölüm grubu, mertebesi en çok 60 olan, değişmeli olmayan bir basit gruptur. @thm:tnsf-below-168 gereğince bu, 60 elemanlı $A_5$'tir. Demek ki normal alt grup 1'dir ve $H \cong A_5$'tir.
:::

::: check chk:pslq-subgroups
1. $\mathrm{PSL}_2(9)$'un mertebesi 5 olan kaç devirli grubu vardır? Bunlar hangi türdendir?
2. Galois teoremi $p = 2$ ve $p = 3$'ü dışarıda bırakır. Bu grupların indeksi $p$ olan bir alt grubu var mıdır?
3. @eq:pslq-two-fixed içinde $r = 2$ için verilen ispat, $H$'nin indeksinin $p$ olduğunu nerede kullanır?
:::
