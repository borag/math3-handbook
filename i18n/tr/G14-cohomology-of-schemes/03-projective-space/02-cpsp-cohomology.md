---
title: "$\\mathcal{O}(m)$'nin grupları"
source: content/G14-cohomology-of-schemes/03-projective-space/02-cpsp-cohomology.md
source_hash: "15779067"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üsler ve kümeler

$A$ bir halka, $n \geq 1$, $S = A[x_0, \dots, x_n]$ ve $P = \mathbb{P}^n_A$ olsun. $\mathfrak{U}$ standart örtüsü, $i = 0, \dots, n$ olmak üzere $U_i = D_+(x_i)$ kümelerinden oluşur. Boş olmayan bir $I \subseteq \{0, \dots, n\}$ kümesi için $U_I$, $i \in I$ olan $U_i$'lerin kesişimi, $x_I$ ise $i \in I$ olan $x_i$'lerin çarpımı olsun. $U_I$ kümesi afindir. @def:qcoh-graded ve @lem:qcoh-graded-pieces gereğince $\mathcal{O}(m)$'nin $U_I$ üzerindeki kesitleri, $S_{x_I}$'nın derecesi $m$ olan elemanlarıdır ve daha küçük bir $U_J$'ye kısıtlama $S_{x_I} \subseteq S_{x_J}$ kapsamasıdır.

Demek ki bütün kesitler, $a \in \mathbb{Z}^{n+1}$ ve derecesi $|a| = a_0 + \dots + a_n = m$ olan $x^a = x_0^{a_0} \cdots x_n^{a_n}$ tek terimlilerinin birleşimleridir. Şu küme, üssü negatif olan yerlerin kümesi olsun:
$$ N(a) = \{ j : a_j < 0 \} $$ {#eq:cpsp-negative}
$x^a$ tek terimlisi ancak ve ancak $N(a) \subseteq I$ ise $U_I$ üzerinde bir kesittir. Čech kompleksinin diferansiyeli kısıtlamaları toplar ve çıkarır, dolayısıyla tek terimliyi değiştirmez. Bu yüzden
$$ \check{C}^\bullet(\mathfrak{U}, \mathcal{O}(m)) = \bigoplus_{|a| = m} C_{N(a)}^\bullet \cdot x^a , $$ {#eq:cpsp-split}
burada $C_N^p$, $N$'yi içeren $p + 1$ elemanlı $I$ kümeleri üzerindeki serbest $A$-modülüdür. $C_N^\bullet$ kompleksi $N$'ye bağlıdır, $a$'ya bağlı değildir.

$n = 1$ için üç tür $N$ kümesi vardır (@fig:cpsp-exponents).

::: figure fig:cpsp-exponents {fig=g14-cpsp-exponents width=0.85}
$\mathbb{P}^1$ için $(a_0, a_1) \in \mathbb{Z}^2$ üsleri, $m = 2$ ve $m = -4$ için $a_0 + a_1 = m$ doğrularıyla birlikte. Sağ üst bölgede $N$ boştur ve tek terimliler global kesitlerdir. Sol alt bölgede $N = \{0, 1\}$'dir ve tek terimliler $H^1$'i verir. Öteki iki bölgede $N$'nin bir elemanı vardır ve tek terimliler hiçbir şey vermez.
:::

$n = 2$ için dört tür $N$ kümesi vardır ve onları @ex:cech-three-pieces örneğinden biliyoruz. @fig:cpsp-simplex, $I \supseteq N$ kümelerini bir üçgenin yüzleri olarak çizer.

::: figure fig:cpsp-simplex {fig=g14-cpsp-simplex width=0.95}
$n = 2$ için $N$'yi içeren kümeler, bir üçgenin köşeleri, kenarları ve içi olarak. Renkli yüzler $N$'yi içerir. Her üçgenin altında $C_N^0 \to C_N^1 \to C_N^2$'nin rankları vardır. $N = \{0\}$ ve $N = \{0, 1\}$ için kompleks tamdır. $N = \varnothing$ için $0$ derecesinde bir sınıf, $N = \{0, 1, 2\}$ için $2$ derecesinde bir sınıf vardır.
:::

$N$ ne boş ne de kümenin tamamı ise $N$'nin dışında bir $j$ yeri vardır. $N$'yi içeren yüzler çiftler hâlinde gelir: $j$'yi içermeyen bir $I$ kümesi ve ona $j$ eklenince elde edilen küme. Bu eşleme, aşağıdaki ispattaki homotopidir.

## Teorem

İleride bir modülde katsayılara ihtiyacımız olacak. $M$ bir $A$-modülü ve $\pi : P \to \operatorname{Spec} A$ yapı morfizması olsun. $\mathcal{O}(m) \otimes_{\mathcal{O}_P} \pi^\ast\widetilde{M}$ için $\mathcal{O}(m) \otimes_A M$ yazarız. Bu demet kuazi koherenttir ve bir $U$ afin açık kümesi üzerindeki kesitleri $\Gamma(U, \mathcal{O}(m)) \otimes_A M$'dir. Bir $\varphi : M \to M'$ homomorfizması için $1 \otimes \varphi$ morfizması vardır. Her $u \in M$ bir $A \to M$ homomorfizması ve böylece $H^i(P, \mathcal{O}(m)) \to H^i(P, \mathcal{O}(m) \otimes_A M)$ dönüşümlerini verir. Bunlar birlikte şu dönüşümdür:
$$ H^i(P, \mathcal{O}(m)) \otimes_A M \to H^i(P, \mathcal{O}(m) \otimes_A M) . $$ {#eq:cpsp-coefficients}

Sonraki teorem, burgu demetlerinde değerli **projektif uzayın kohomolojisi**ni (cohomology of projective space) verir.

::: theorem thm:cpsp-cohomology (Burgu demetlerinin kohomolojisi) {lean="none: the statement uses the cohomology of the twisting sheaves on projective space, which this library has not stated yet"}
$A$ bir halka, $n \geq 1$, $m \in \mathbb{Z}$ ve $M$ bir $A$-modülü olsun. $S = A[x_0, \dots, x_n]$ ve $P = \mathbb{P}^n_A$ olsun.

1. $m < 0$ için $S_m = 0$ olmak üzere, $S_m \otimes_A M \to H^0(P, \mathcal{O}(m) \otimes_A M)$ dönüşümü bir izomorfizmadır.
2. Bütün $i \neq 0, n$ için $H^i(P, \mathcal{O}(m) \otimes_A M) = 0$'dır.
3. $H^n(P, \mathcal{O}(m))$ bir serbest $A$-modülüdür. $U_0 \cap \dots \cap U_n$ üzerindeki, $|a| = m$ ve bütün $j$'ler için $a_j \leq -1$ olan $x^a$ kozincirlerinin sınıfları bir taban oluşturur. En az bir $a_j \geq 0$ olan bir tek terimlinin sınıfı $0$'dır.
4. @eq:cpsp-coefficients dönüşümü bütün $i$'ler için bir izomorfizmadır.
5. $A \to B$ bir halka homomorfizması olsun. Sınıfların geri çekmesi, bütün $i$'ler için $H^i(\mathbb{P}^n_A, \mathcal{O}(m)) \otimes_A B \to H^i(\mathbb{P}^n_B, \mathcal{O}(m))$ izomorfizmalarını verir. Bunlar $x^a \otimes b$'yi $b\,x^a$'ya gönderir.
:::

İspatın dört adımı vardır:

- $M$'de katsayılı Čech kompleksini $a$ üsleri üzerinden bir direkt toplam olarak yazmak;
- $N \neq \{0, \dots, n\}$ için $j \notin N$ seçmek ve $j$ indisini araya koyan bir $h$ homotopisi tanımlamak;
- $C_N^\bullet \otimes_A M$'nin kohomolojisini üç durumda okumak: $N$ boş, $N$ kümenin tamamı ve ötekilerin hepsi;
- $A$, $M$ ve $B$ için sonuçları tek terimli tek terimli karşılaştırmak.

::: proof
*Adım 1.* $P$ şeması ayrılmıştır, $U_i$ kümeleri afindir ve demet kuazi koherenttir. Demek ki $\check{C}^\bullet(\mathfrak{U}, \mathcal{O}(m) \otimes_A M)$ kohomolojiyi hesaplar (@thm:cech-compare). Her $p$ derecesinde sonlu sayıda $I$ kümesi vardır. Demek ki kompleks $\check{C}^\bullet(\mathfrak{U}, \mathcal{O}(m)) \otimes_A M$'dir ve @eq:cpsp-split gereğince, $C_N^\bullet(M) = C_N^\bullet \otimes_A M$ olmak üzere $C_{N(a)}^\bullet(M)\,x^a$ komplekslerinin direkt toplamıdır. Kohomoloji, komplekslerin direkt toplamlarıyla değişmelidir.

*Adım 2.* Bir $c \in C_N^p(M)$ kozincirini alterne bir fonksiyon olarak yazarız: her indis dizisi için $c_{i_0 \dots i_p} \in M$'dir ve iki indis eşitse ya da $N \not\subseteq \{i_0, \dots, i_p\}$ ise $c_{i_0 \dots i_p} = 0$'dır (@prop:cech-alternating). $N \neq \{0, \dots, n\}$ olsun ve $j \notin N$ seçin. $p \geq 1$ için şunu koyun:
$$ (hc)_{i_0 \dots i_{p-1}} = c_{j i_0 \dots i_{p-1}} . $$ {#eq:cpsp-homotopy}
Bu alternedir. $C_N^{p-1}(M)$'nin bir elemanıdır: $N$'nin bir elemanı $i_0, \dots, i_{p-1}$'de eksikse, $j$ olmadığından $j, i_0, \dots, i_{p-1}$'de de eksiktir. $p \geq 1$ için hesaplarız:
$$ (hdc)_{i_0 \dots i_p} = (dc)_{j i_0 \dots i_p} = c_{i_0 \dots i_p} - \sum_{k=0}^{p} (-1)^k c_{j i_0 \dots \widehat{i_k} \dots i_p} = c_{i_0 \dots i_p} - (dhc)_{i_0 \dots i_p} . $$
Demek ki bütün $p \geq 1$ derecelerinde $dh + hd = 1$'dir ve derecesi $p \geq 1$ olan her $c$ koçevrimi $d(hc)$ kosınırıdır. $p = 0$ için $(hdc)_i = (dc)_{ji} = c_i - c_j$'dir.

*Adım 3.* $N$ ne boş ne de kümenin tamamı ise, $N \not\subseteq \{j\}$ olduğundan, her $c \in C_N^0(M)$ için $c_j = 0$'dır. Demek ki $0$ derecesinde $hd = 1$'dir ve $C_N^\bullet(M)$ tamdır. $N = \varnothing$ ise kohomoloji $p \geq 1$ derecelerinde $0$'dır. $0$ derecesindeki koçevrimler, bütün $i$'ler için $c_i = c_j$ olan ailelerdir, dolayısıyla $H^0 = M$'dir. $N$ kümenin tamamı ise $N$'yi yalnızca $I = \{0, \dots, n\}$ içerir. O zaman kompleks $n$ derecesinde $M$, öteki bütün derecelerde $0$'dır.

Bu, 2. maddeyi verir. 1. maddeyi de verir, çünkü $N(a) = \varnothing$ ve $|a| = m$ olan üsler $S_m$'nin tek terimlileridir. $M = A$ için 3. maddeyi verir.

*Adım 4.* Hem $H^0$ hem de $H^n$'de @eq:cpsp-coefficients dönüşümü, $A x^a \otimes_A M \to M x^a$ birim dönüşümlerinin direkt toplamıdır. Öteki bütün derecelerde iki taraf da $0$'dır. Bu, 4. maddedir. 5. maddede $U_i$'nin $\mathbb{P}^n_B$'deki ters görüntüsü, oradaki standart $U_i$ kümesidir. Kozincirlerin geri çekmesi $x^a$'yı $x^a$'ya gönderir ve $\kappa$ karşılaştırma dönüşümleriyle değişmelidir (Kısım 2.7, @eq:cech-pullback). Demek ki $\check{C}^\bullet(\mathfrak{U}, \mathcal{O}(m)) \otimes_A B$, $B$ üzerindeki Čech kompleksidir ve $M = B$ için 4. madde iddiayı verir.
:::

Teorem ne $A$ ne de $M$ üzerine bir varsayım ister. Başka demetler için, $M$ düz değilse, $M$ ile böyle bir formül geçerli olmayabilir (@ex:cech-not-flat). Burada bütün $M$'ler için geçerlidir, çünkü kompleks, ya bir homotopiyle tam olan ya da tek bir derecede tek bir terimi olan parçaların toplamıdır.

$n = 0$ için “boş” ve “tamamı” kümeleri farklı derecelerde değildir. $\mathbb{P}^0_A$ şeması $\operatorname{Spec} A$'dır, $U_0$'dır ve $H^0(\mathbb{P}^0_A, \mathcal{O}(m)) = A x_0^m$, her $m$ için rankı $1$ olan bir serbest modüldür. Öteki bütün gruplar $0$'dır.

## Sayılar

::: corollary cor:cpsp-numbers (Ranklar ve Euler karakteristiği) {lean="none: the statement uses the cohomology of the twisting sheaves on projective space, which this library has not stated yet"}
$n \geq 1$, $k$ bir cisim ve $h^i = h^i(\mathbb{P}^n_k, \mathcal{O}(m))$ olsun.

1. $m \geq 0$ için $h^0 = \binom{m+n}{n}$, $m < 0$ için $h^0 = 0$'dır.
2. $m \leq -n - 1$ için $h^n = \binom{-m-1}{n}$, $m > -n - 1$ için $h^n = 0$'dır.
3. Her $m \in \mathbb{Z}$ için $\chi(\mathcal{O}(m)) = \sum_i (-1)^i h^i$ *Euler karakteristiği* şudur:
$$ \chi(\mathcal{O}(m)) = \frac{(m + n)(m + n - 1) \cdots (m + 1)}{n!} . $$ {#eq:cpsp-euler}
:::

::: proof
$n + 1$ değişkenli, derecesi $m \geq 0$ olan tek terimliler, $m + n$ yer arasından $n$ yerin seçimlerine karşılık gelir: seçilen yerler üsleri birbirinden ayırır. Bu, 1. maddedir. 2. maddede $b_j = -1 - a_j$ koyun. O zaman $b_j \geq 0$ ve $\sum b_j = -m - n - 1$'dir, dolayısıyla 1. madde gereğince üslerin sayısı $\binom{-m-1}{n}$'dir.

3\. maddede üç durum vardır. $m \geq 0$ için sağ taraf $\binom{m+n}{n} = h^0$'dır. $-n \leq m \leq -1$ için bir çarpan $0$'dır ve bütün gruplar $0$'dır. $m \leq -n - 1$ için $n$ çarpanın hepsi negatiftir ve çarpım $(-1)^n (-m-1)(-m-2) \cdots (-m-n)$'dir. Demek ki sağ taraf $(-1)^n \binom{-m-1}{n} = (-1)^n h^n$'dir.
:::

@eq:cpsp-euler polinomu için, $m$ negatif olduğunda da $\binom{m+n}{n}$ yazarız. $-n \leq m \leq -1$ için $\mathcal{O}(m)$ demetinin hiç kohomolojisi yoktur. Bu $n$ değer birçok ispatın yürümesini sağlar; örneğin Kısım 3.6'daki, vektör demetlerinin parçalanmasının ispatının.

::: example ex:cpsp-plane (Projektif düzlem)
$\mathbb{P}^2$ için bütün $h^1(\mathcal{O}(m))$ sayıları $0$'dır, dolayısıyla $\chi = h^0 + h^2$'dir. Bu, bölümün başındaki tablodur; $m \geq 0$ için $h^0$'ı, $m < 0$ için $h^2$'yi gösterir. Öteki sayı $0$'dır.

$m = -5$ için $-a$ üsleri, $5$'i belirli bir sırada üç pozitif sayının toplamı olarak yazmanın yollarıdır. $3 + 1 + 1$'in üç, $2 + 2 + 1$'in üç sıralanışı vardır. Demek ki $H^2(\mathbb{P}^2_A, \mathcal{O}(-5))$'in tabanı şudur:
$$ \frac{1}{x_0^3x_1x_2} , \quad \frac{1}{x_0x_1^3x_2} , \quad \frac{1}{x_0x_1x_2^3} , \quad \frac{1}{x_0^2x_1^2x_2} , \quad \frac{1}{x_0^2x_1x_2^2} , \quad \frac{1}{x_0x_1^2x_2^2} . $$ {#eq:cpsp-minus-five}
:::

::: example ex:cpsp-class (Bir sınıf ve indirgemesi)
$A = \mathbb{Z}$ olsun ve $\alpha \in H^2(\mathbb{P}^2_{\mathbb{Z}}, \mathcal{O}(-5))$, $\frac{(x_0 + x_1)^2}{x_0^2x_1^2x_2^3}$'ün sınıfı olsun. Açarız:
$$ \frac{(x_0 + x_1)^2}{x_0^2x_1^2x_2^3} = \frac{1}{x_1^2x_2^3} + \frac{2}{x_0x_1x_2^3} + \frac{1}{x_0^2x_2^3} . $$
Birinci ve üçüncü tek terimlinin bir üssü $0$'dır, dolayısıyla sınıfları $0$'dır. Bu yüzden $\alpha = 2 \cdot \bigl[\frac{1}{x_0x_1x_2^3}\bigr]$'tür. $\mathbb{Z}$ üzerinde $0$ değildir ve $\mathbb{F}_2$ üzerindeki görüntüsü $0$'dır. Teoremin 5. maddesi başka hiçbir şey olmadığını söyler: $\mathbb{F}_p$ üzerindeki sınıf, koordinatları $p$ modülünde alınmış olarak, $\mathbb{Z}$ üzerindeki sınıftır.
:::

::: example ex:cpsp-hyperplane (Bir hiperdüzlem ve bağlantı dönüşümü)
$n \geq 2$ ve $H = V_+(x_n)$ olsun; bu, $x_0, \dots, x_{n-1}$ koordinatlarıyla $\mathbb{P}^{n-1}_A$'dır. $x_n$ ile çarpma şu tam diziyi verir:
$$ 0 \to \mathcal{O}(m - 1) \xrightarrow{\ x_n\ } \mathcal{O}(m) \to \mathcal{O}_H(m) \to 0 , $$ {#eq:cpsp-hyperplane}
burada $\mathcal{O}_H(m)$, $H$'nin $\mathcal{O}(m)$ demetidir. $H^n$ üzerinde $x_n$ ile çarpma $x^a$'yı $x^ax_n$'ye gönderir. Bu, ancak ve ancak $a_n = -1$ ise $0$'dır. Demek ki çekirdeğin tabanı $\frac{x'^{b}}{x_n}$'dir; burada $x'^b$, $x_0, \dots, x_{n-1}$'in, $|b| = m$ olan ve bütün üsleri en çok $-1$ olan bir tek terimlisidir. Uzun tam dizi gereğince bu çekirdek, şu birebir dönüşümün görüntüsüdür:
$$ \delta : H^{n-1}(H, \mathcal{O}_H(m)) \to H^n(P, \mathcal{O}(m - 1)) , \qquad x'^b \mapsto \pm\frac{x'^b}{x_n} . $$
Son formül için $U_0 \cap \dots \cap U_{n-1}$ üzerindeki $x'^b$ kozincirini $P$'ye kaldırırız. Derecesi $n - 1$ olan bir kozincir olarak bu küme üzerinde $x'^b$, öteki bütün kümeler üzerinde $0$'dır. Kosınırı, $U_0 \cap \dots \cap U_n$ üzerinde $(-1)^nx'^b$'dir ve onu $x_n$'ye böleriz. Demek ki işaret $(-1)^n$'dir. Sayılarla bu, $m \leq -n$ için $\binom{-m}{n} - \binom{-m-1}{n} = \binom{-m-1}{n-1}$ demektir.
:::

::: check chk:cpsp-cohomology

1. $H^3(\mathbb{P}^3, \mathcal{O}(-6))$'nın tabanında kaç tek terimli vardır? Onları yazın.
2. İspatın 2. adımında $n = 2$, $N = \{0\}$ ve $j = 2$ olsun. Bir $(c_{01}, c_{02})$ kozinciri ve bir $c_{012}$ kozinciri için $h$'yi yazın. $1$ derecesinde $dh + hd = 1$ eşitliğini kontrol edin.
3. $H^2(\mathbb{P}^2_{\mathbb{Z}}, \mathcal{O}(-4) \otimes_{\mathbb{Z}} \mathbb{Z}/6)$ nedir?
4. Hangi $m$'ler için $\chi(\mathbb{P}^3, \mathcal{O}(m)) = -1$'dir?
:::
