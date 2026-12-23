---
title: "Çözümler"
source: content/A10-homological-algebra/06-group-cohomology/solutions.md
source_hash: "d3121037"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:grco-opening
1. Aşikâr etki için $\{a : sa = a\} = \mathbb{Z}/3$'tür ve $b + sb = 2b$ bunun tamamını verir. Tersini alma için yalnızca $0$ sabit kalır. Demek ki iki $T^2(A)$ grubu da $0$'dır ve her etki için tek bir grup vardır: $C_6$ ve $S_3$.
2. Aşikâr etki için $T^2 = \mathbb{Z}/2\mathbb{Z}$'dir. $0$'ın sınıfı $\mathbb{Z} \times C_2$'yi, $1$'in sınıfı ise $A = 2\mathbb{Z}$ ile $\mathbb{Z}$'yi verir. $s = -1$ için yalnızca $0$ sabit kalır ve bir tek grup vardır: sonsuz dihedral grup.
3. Etki tersini almadır, dolayısıyla bütün $b$ için $b + sb = 0$'dır ve bütün $bu$ elemanlarının karesi aynıdır.
:::

::: answer chk:grco-definition
1. $\mathbb{Z}[G]^G$'nin bir elemanının bütün $g$'lerdeki katsayısı aynıdır. Sonlu $G$ için değişmezler $\mathbb{Z} \cdot \sum_g g$'dir, sonsuz $G$ için $0$'dır. Kodeğişmezler iki durumda da $\mathbb{Z}[G]/I_G = \mathbb{Z}$'dir.
2. $0 = f(gg^{-1}) = f(g) + gf(g^{-1})$'den $f(g^{-1}) = -g^{-1}f(g)$ elde ederiz. Ayrıca $f(g^2) = f(g) + gf(g)$'dir.
3. $(dc)(g, h) = gc - c + c = gc$.
:::

::: answer chk:grco-cyclic
1. $H_0 = \mathbb{Z}/2$'dir. $N = 0$ ve $s - 1 = -2$ olduğundan, derecesi tek sayı olan gruplar $A^G/NA = 0$, derecesi çift sayı olanlar $\mathbb{Z}/2$'dir.
2. Burada $N = 1 + \zeta_3 + \zeta_3^2 = 0$ ve $A^G = 0$'dır. Demek ki derecesi çift sayı olan gruplar $0$'dır. Derecesi tek sayı olanlar $A/(\zeta_3 - 1)A$'dır ve bunun $3$ elemanı vardır, çünkü $\zeta_3 - 1$'in normu $3$'tür.
3. Sonlu $n > 1$ mertebeli bir eleman bir $C_n$ alt grubu üretir. @eq:grco-free çözülümü $\mathbb{Z}[C_n]$ üzerinde de serbest modüllerden oluşur, dolayısıyla $H^2(C_n, \mathbb{Z})$, $0$ olurdu. Ama bu grup $\mathbb{Z}/n$'dir.
:::

::: answer chk:grco-h1
1. $G \to A$ homomorfizmalarının sayısı kadar. Bunlardan ikisi yalnızca eşit olduklarında eşleniktir, çünkü esas çaprazlanmış homomorfizmalar $0$'dır.
2. Çaprazlanmış bir homomorfizma, $a + sa = 0$ olan $a = f(s)$ ile verilir, dolayısıyla $a = (x, -x)$'tir. $3$ tümleyen vardır. @cor:grco-annihilate gereğince bunlar bir tek sınıf oluşturur, çünkü $2$, $A$ üzerinde tersinirdir.
3. Bu, $\mathbb{Z}$'nin $\mathbb{R}$ üzerindeki aşikâr etkisi için $f(n) = n$'nin sınıfıdır. Bütün esas çaprazlanmış homomorfizmalar $0$'dır. Öteki dilde, bir ötelemenin sabit noktası yoktur.
:::

::: answer chk:grco-h2
1. @prop:grco-cyclic-extensions gereğince bu, $A^G/NA = \mathbb{F}_2/0$'dır. İki genişleme $C_2 \times C_2$ ve $C_4$'tür.
2. $n$ ile aralarında asal olan $a$ tam sayılarının sınıfları. $E = \mathbb{Z}$, çekirdeği $n\mathbb{Z}$ olmak üzere alınsın ve $s$, $k$'nin görüntüsü olsun. O zaman $s$'nin üzerindeki bir $u$ elemanı, $n$ modülünde $k$'dir. Demek ki $u^n$, $nk$'dir; bu, çekirdeğin üretecinin $\pm k$ katıdır. Burada $k$, $n$ ile aralarında asal olan her tam sayı olabilir.
3. $\mathbb{Z}/2$'nin tek otomorfizması $1$'dir ve mertebeler aralarında asaldır. Demek ki $E \cong \mathbb{Z}/2 \times C_3 \cong C_6$'dır.
:::

::: answer chk:grco-subgroups
1. $\mathbb{Z}^2$, bütün $C_2 \to \mathbb{Z}$ fonksiyonlarının modülüdür, dolayısıyla $\operatorname{Coind}_1^{C_2}\mathbb{Z}$'dir. Demek ki $H^0 = \mathbb{Z}$'dir ve öteki grupların hepsi $0$'dır.
2. $\mathbb{Z}$ üzerinde $[G : H]$ ile çarpma.
3. @cor:grco-sylow gereğince mertebesi $2$ olan bir alt grup, çünkü $2$, $A$'yı sıfırlar.
:::

::: answer chk:grco-cup
1. $A = B = \mathbb{Z}$ ve $p = q = 1$ için @prop:grco-cup-rules önermesinin 4. maddesi gereğince $x \cup x = -(x \cup x)$'tir.
2. Örtendir, ama genel olarak birebir değildir. $A = \mathbb{Z}$ için bu, $\mathbb{Z} \to \mathbb{Z}/n$'dir. Çekirdek $NA$'dır.
3. Bu, sürekli $\widehat{\mathbb{Z}} \to \mathbb{Z}/n$ homomorfizmalarının grubudur. Her biri $1$'deki değeriyle verilir, dolayısıyla grup $\mathbb{Z}/n$'dir.
:::

::: answer chk:grco-galois
1. $(3 + 4i)/5 = (2 + i)^2/((2 + i)(2 - i)) = (2 + i)/(2 - i)$'dir. Demek ki $c = 2 - i$ bir cevaptır.
2. $b = \sum f(\tau)\tau(c)$ toplamı $L^\times$'in bir elemanıdır, ama $c$ bir birim kök olduğunda da bir birim kök olması gerekmez.
3. Birinci durumda $G_k = 1$'dir. İkinci durumda $G_k$'nin mertebesi $\mathbb{F}_p$ üzerinde tersinir olan $2$'dir ve @cor:grco-annihilate uygulanır.
:::

::: answer chk:grco-brauer
1. $f(\sigma^{-1}, \sigma)^{-1} u_{\sigma^{-1}}$, çünkü $u_{\sigma^{-1}}u_\sigma = f(\sigma^{-1}, \sigma)$'dır. Sonlu boyutlu bir cebirde bir sol ters aynı zamanda bir sağ terstir.
2. $p = 5$ için evet, çünkü $5 = N(2 + i)$'dir. $p = 3$ için hayır: $3$ iki rasyonel karenin toplamıysa, ortak böleni olmayan tam sayılarla $3c^2 = a^2 + b^2$'dir. $-1$, $3$ modülünde bir kare olmadığından $3$ asalı $a$'yı ve $b$'yi böler, o zaman $c$'yi de böler.
3. $1$, $2$, $3$ ve $6$, çünkü $6$, $H^2(G, L^\times)$'i sıfırlar. 6 sayısı bunlardan hangilerinin ortaya çıktığını söylemez.
:::

## Alıştırmalar

::: solution exr:grco-order-five
@ex:grco-cyclic gereğince $n = 0, \dots, 4$ için $H^n(C_5, \mathbb{Z})$, $\mathbb{Z}, 0, \mathbb{Z}/5, 0, \mathbb{Z}/5$'tir ve $H_n(C_5, \mathbb{Z})$, $\mathbb{Z}, \mathbb{Z}/5, 0, \mathbb{Z}/5, 0$'dır. $5$, $\mathbb{Q}$ üzerinde tersinir olduğundan $H^0(C_5, \mathbb{Q}) = \mathbb{Q}$'dur ve öteki gruplar $0$'dır.
:::

::: solution exr:grco-degree-one
$H^1(G, \mathbb{Z}) = \operatorname{Hom}(G, \mathbb{Z})$'dir ve sonlu mertebeli bir eleman $0$'a gider. Aynı argüman, sonlu mertebeli elemanların ürettiği her grup için, örneğin sonsuz dihedral grup için işler.
:::

::: solution exr:grco-permutation
$\mathbb{Z}[X]_G$'de bir yörüngenin noktaları eşit olur ve başka bir bağıntı yoktur. Demek ki bu, yörüngelerin kümesi üzerindeki serbest Abel grubudur. Bir $\sum n_x x$ elemanı, $n$ yörüngeler üzerinde sabit olduğunda değişmezdir ve $n_x$'lerin yalnızca sonlu sayıda olanı $0$ değildir. Demek ki $\mathbb{Z}[X]^G$, sonlu yörüngelerin toplamları üzerinde serbesttir.
:::

::: solution exr:grco-one-value
1. Tümevarımla $f(s^k) = (1 + s + \cdots + s^{k-1})a$'dır. $k = n$ için bu $f(1) = 0$'dır, dolayısıyla $Na = 0$'dır.
2. $k \geq 1$ için $f(s^k)$'yi formülle tanımlayın. $k$ yerine $k + n$ konursa toplam $s^kNa = 0$ kadar artar, dolayısıyla $f$, $C_n$ üzerinde iyi tanımlıdır. $k + l$ için toplam, $k$ için toplam artı $l$ için toplamın $s^k$ katıdır; bu, @eq:grco-crossed eşitliğidir.
:::

::: solution exr:grco-four-group
1. $u(v)$, $u(0) = 1$ olmak üzere $f$'nin kesiti olsun. O zaman $u(v)^2 = f(v, v)$'dir. Öteki kaldırma, @ex:grco-q8 örneğinin gösterimiyle, $u(v)$'nin $-1$ katıdır ve karesi aynıdır, çünkü $\mathbb{F}_2$ merkezîdir ve mertebesi $2$'dir. Demek ki $q$ yalnızca genişlemeye bağlıdır.
2. $q = 0$ ise $E$'nin her elemanının karesi $1$'dir. Demek ki $E$ değişmelidir ve $\mathbb{F}_2$ üzerinde bir vektör uzayıdır ve genişleme parçalanır. $f \mapsto q$ dönüşümü toplamsaldır, dolayısıyla sınıflar üzerinde birebirdir. @ex:grco-q8 örneğinin koordinatlarındaki $xx'$, $yy'$ ve $yx'$ kozincirleri koçevrimdir, çünkü çift doğrusaldırlar ve etki aşikârdır. $q = x^2$, $y^2$ ve $xy$ verirler. Bunların toplamları, $q(0) = 0$ olan sekiz fonksiyondur: $(1, 0)$, $(0, 1)$ ve $(1, 1)$'deki değerler $\alpha$, $\beta$ ve $\alpha + \beta + \gamma$'dır.
3. $q$ fonksiyonu, $v \neq 0$ olan üç elemanın $k$ tanesinde $1$ değerini alır ve o zaman $E$'nin mertebesi $4$ olan $2k$ elemanı vardır. $k = 0$ için bu $C_2^3$ (bir sınıf), $k = 1$ için $D_4$ (üç sınıf), $k = 2$ için $C_4 \times C_2$ (üç sınıf) ve $k = 3$ için $Q_8$'dir (bir sınıf).
:::

::: solution exr:grco-automorphisms
1. $g = \pi(x)$ ve $h = \pi(y)$ olsun. O zaman $\alpha_f(xy) = f(g) \cdot gf(h) \cdot xy = f(g) \cdot xf(h)x^{-1} \cdot xy = \alpha_f(x)\alpha_f(y)$'dir. $f(1) = 0$ olduğundan $A$ üzerinde birimdir. Tersi $\alpha_{-f}$'dir. Tersine, $\alpha$ böyle bir otomorfizma olsun. O zaman $\alpha(x)x^{-1} \in A$'dır ve $a \in A$ için $\alpha(ax)(ax)^{-1} = a\alpha(x)x^{-1}a^{-1} = \alpha(x)x^{-1}$'dir. Demek ki bir $f$ fonksiyonu için $\alpha(x)x^{-1} = f(\pi(x))$'tir ve birinci hesap $f$'nin çaprazlanmış olduğunu gösterir.
2. $axa^{-1} = a \cdot xa^{-1}x^{-1} \cdot x = (a - \pi(x)a)x$'tir. Demek ki bunlar, $f$'si esas olan $\alpha_f$'lerdir.
3. $A = \mathbb{Z}/4$ dönmelerin grubu olsun. $N = 0$ olduğundan her $a = f(s)$ çaprazlanmış bir homomorfizma verir ve bu, ancak ve ancak $a$ çift sayıysa esastır. Demek ki $r \mapsto r$, $s \mapsto rs$ istenen türden bir otomorfizmadır.
:::

::: solution exr:grco-finite
$C^n(G, A)$ grubu, $A$'nın $\lvert G \rvert^n$ kopyasının bir çarpımıdır, dolayısıyla sonlu üreteçlidir; alt grupları ve onların bölüm grupları da öyledir. Demek ki $H^n(G, A)$ sonlu üreteçli bir değişmeli gruptur. $n \geq 1$ için onu $\lvert G \rvert$ sıfırlar (@cor:grco-annihilate), dolayısıyla sonludur.
:::

::: solution exr:grco-inner
1. $\Phi\colon F_n \to A$, $f$'nin $G$-doğrusal dönüşümü olsun. $[x_1 | \cdots | x_n]$ demetinin sağdan $g^{-1}$ ile çarpımı $g^{-1}[gx_1g^{-1} | \cdots | gx_ng^{-1}]$'dir. Demek ki $f^g$'nin dönüşümü $c \mapsto \Phi(cg^{-1})$'dir. $c \mapsto cg^{-1}$ dönüşümü, $\mathbb{Z}$'nin birim dönüşümü üzerinde, $G$-modüllerinin komplekslerinin bir $F \to F$ morfizmasıdır. Demek ki birim dönüşüme homotoptur (@thm:resl-comparison).
2. Şimdi $f^g = g^{-1}f$'dir, dolayısıyla $g^{-1}$, $H^n(G, A)$ üzerinde birim dönüşüm olarak etki eder ve $g$ de öyle. Ama $g$ aynı zamanda $m$ olarak etki eder.
3. $-1$ matrisi merkezdedir ve $m = -1$ ile etki eder. Demek ki $2$, grubu sıfırlar. $3$ de onu sıfırlar, çünkü $3$, modülü sıfırlar. Demek ki grup $0$'dır.
:::

::: solution exr:grco-normalized
1. $g_i = g_{i+1}$ olsun. $d(g_0, \dots, g_n)$'de $g_i$'siz ve $g_{i+1}$'siz terimler eşittir ve işaretleri zıttır. Öteki terimlerin hepsinde iki eşit komşu hâlâ vardır. Demek ki $dD_n \subseteq D_{n-1}$'dir. @thm:grco-bar ispatındaki $h$ homotopisi $D_n$'yi $D_{n+1}$'e gönderir, dolayısıyla $F/D$ üzerinde etki eder ve $F/D \to \mathbb{Z}$ yine büzülebilirdir. $F_n/D_n$ modülü, bütün $g_i \neq 1$ olan $[g_1 | \cdots | g_n]$'ler üzerinde serbesttir.
2. Normalleştirilmiş bir kozincir bir $F_n/D_n \to A$ homomorfizmasıdır, dolayısıyla bu kozincirler @eq:grco-resolution gereğince $H^n(G, A)$'yı hesaplar. $F \to F/D$ bölüm dönüşümü, $\mathbb{Z}$'nin birim dönüşümü üzerinde iki serbest çözülüm arasında bir morfizmadır, dolayısıyla bir homotopi denkliğidir. Demek ki normalleştirilmiş kozincirlerin içermesi kohomoloji üzerinde bir izomorfizmadır.
:::

::: solution exr:grco-rational
1. Birinci iddia @cor:grco-annihilate sonucudur, ikincisi ise $0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$ dizisinin uzun tam dizisidir.
2. $H^2(G, \mathbb{Z}) \cong \operatorname{Hom}(G, \mathbb{Q}/\mathbb{Z}) = \operatorname{Hom}(G^{\mathrm{ab}}, \mathbb{Q}/\mathbb{Z})$'dir. Mertebesi $n$ olan devirli bir grup için bunun $n$ elemanı vardır ve sonlu bir değişmeli grup devirli grupların bir çarpımıdır. $S_3$ için en büyük değişmeli bölüm grubu $C_2$'dir, dolayısıyla $H^2(S_3, \mathbb{Z}) = \mathbb{Z}/2$'dir.
:::

::: solution exr:grco-coprime
$m = [E : N]$ olsun. $m$ mertebeli bir alt grup $N$ ile yalnızca $1$'de kesişir, dolayısıyla bir tümleyendir.

1. $M = N_E(P) \neq E$ olsun. $E = NM$ olduğundan, mertebesi $m$ olan $M/(M \cap N) \cong E/N$ izomorfizması vardır. Tümevarım gereğince $M \cap N$'nin $M$'de bir tümleyeni vardır. Onun mertebesi $m$'dir.
2. $N = 1$ ise $E$'yi alın. Değilse $P \neq 1$, $N$'nin bir Sylow alt grubu ve $Z$ onun merkezi olsun. O zaman $Z \neq 1$'dir, çünkü $P$ bir $p$-gruptur. $Z$, $E$'de normaldir, çünkü $x \in E$ ile eşleme $P$'yi $P$'ye ve dolayısıyla $Z$'yi $Z$'ye gönderir. Tümevarım gereğince $N/Z$'nin $E/Z$'de bir $K/Z$ tümleyeni vardır ve $K$'nin mertebesi $\lvert Z \rvert m$'dir. @thm:grco-schur-zassenhaus gereğince $Z$ değişmeli grubunun $K$'de bir tümleyeni vardır. Onun mertebesi $m$'dir.
3. $N \neq 1$ olsun ve $A$, $N$'nin türetilmiş serisindeki $\neq 1$ olan son alt grup olsun. $A$ değişmelidir ve $E$'de normaldir. $H$ ve $H'$, $N$'nin tümleyenleri olsun. O zaman $HA/A$ ve $H'A/A$, $N/A$'nın $E/A$'daki tümleyenleridir. Tümevarım gereğince bunlar eşleniktir, dolayısıyla bir eşlemeden sonra $HA = H'A$'dır. Bu grupta $H$ ve $H'$, $A$'nın tümleyenleridir, dolayısıyla @thm:grco-schur-zassenhaus gereğince eşleniktir.

$N$ çözülebilir değilse, Feit ve Thompson'ın teoremi gereğince $\lvert N \rvert$ çift sayıdır. Demek ki $m$ tek sayıdır ve $E/N$ çözülebilirdir. Bu durumda da, başka bir tümevarımla, tümleyenler eşleniktir.
:::

::: solution exr:grco-periodic
1. @thm:grco-shapiro gereğince $H^n(H, B) \cong H^n(G, \operatorname{Coind}_H^GB) \cong H^{n+d}(G, \operatorname{Coind}_H^GB) \cong H^{n+d}(H, B)$'dir.
2. $P$ ve $P'$, iki çarpan için @eq:grco-periodic çözülümü olsun. $\mathbb{Z}$ üzerindeki $P \otimes P'$ kompleksi, $\mathbb{Z}[C_p] \otimes \mathbb{Z}[C_p] = \mathbb{Z}[C_p \times C_p]$ üzerinde serbest modüllerden oluşur ve, @prop:grco-cup-rules önermesinin 4. maddesindeki gibi, $\mathbb{Z} \otimes \mathbb{Z} = \mathbb{Z}$'nin bir çözülümüdür. $n$ derecesinde $P_i \otimes P'_{n-i}$'lerin toplamıdır, dolayısıyla rankı $n + 1$ olan serbest bir modüldür. $\mathbb{F}_p$'ye giden homomorfizmalar üzerinde $s - 1$ ve $N$ elemanları $0$ ve $p = 0$ olarak etki eder. Demek ki bütün diferansiyeller $0$'dır ve boyut $n + 1$'dir.
3. Periyodik kohomolojisi olan bir grup için $\dim H^n(G, \mathbb{F}_p)$ sayıları sonlu sayıda değer alır. Bunlar @exr:grco-finite gereğince sonludur. Madde 1 gereğince bu, alt grupları için de geçerlidir, dolayısıyla $C_p \times C_p$ onlardan biri değildir. Mertebesi $8$ olan gruplar arasında yalnızca $C_8$ ve $Q_8$'in $C_2 \times C_2$ alt grubu yoktur.
:::

::: solution exr:grco-gaussian
1. @cor:grco-cyclic-algebra gereğince grup $\mathbb{Q}^\times/N(\mathbb{Q}(i)^\times)$'tir ve $N(a + bi) = a^2 + b^2$'dir. Bütün kareler normdur. Demek ki grup $\mathbb{F}_2$ üzerinde bir vektör uzayıdır ve onu $-1$ ile asallar üretir. $2 = 1 + 1$ asalı bir normdur; her $p \equiv 1 \pmod 4$ da öyledir (@thm:ufd-two-squares). Şimdi, farklı $p_j \equiv 3 \pmod 4$ asallarıyla $x = \pm p_1 \cdots p_r$ bir norm olsun. O zaman $x > 0$'dır. $r \geq 1$ olduğunu varsayın ve tam sayılarla $xc^2 = a^2 + b^2$ yazın. @thm:ufd-gaussian-primes gereğince $p_1$, $\mathbb{Z}[i]$'nin bir asal elemanıdır ve $a + bi$ ile $a - bi$'yi aynı kuvvetle böler. Demek ki $p_1$, $a^2 + b^2$'yi çift sayı olan bir kuvvetle böler, ama $xc^2$'yi tek sayı olan bir kuvvetle böler. Bu bir çelişkidir. Demek ki sınıflar bağımsızdır.
2. $i^2 = -1$, $u^2 = 3$ ve $iu = -ui$ ile, $3$'ün devirli cebiri. Sınıfı $0$ değildir ve matris cebiri olmayan $2$ dereceli bir cebir, Wedderburn teoremi gereğince bir bölme cebiridir. Öteki cebirin sınıfı $-1$'in sınıfıdır ve bu farklı bir sınıftır.
:::

::: solution exr:grco-koszul
1. $\mathbb{Z} = \langle s \rangle$ için $P$, @thm:grco-free teoremindeki $0 \to \mathbb{Z}[s^{\pm 1}] \xrightarrow{s - 1} \mathbb{Z}[s^{\pm 1}]$ çözülümü, $P'$ de $t$ için olanı olsun. @exr:grco-periodic alıştırmasındaki gibi $P \otimes P'$, $\mathbb{Z}$'nin $\mathbb{Z}[G]$ üzerinde, rankları $1$, $2$, $1$ olan bir serbest çözülümüdür. Bir tensör çarpımının işaretleriyle dönüşümler verilenlerdir: $e_s \otimes e_t$, $(s - 1)e_t - (t - 1)e_s$'ye gider.
2. $\operatorname{Hom}_G(-, \mathbb{Z})$ üzerinde bütün dönüşümler $0$'dır. Demek ki gruplar $0$, $1$, $2$ derecelerinde $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$'dir ve bunların üstünde $0$'dır.
3. $f$ fonksiyonu çift doğrusaldır, dolayısıyla bir koçevrimdir. $K$, 1. maddenin kompleksi olsun. $e_s \mapsto [s]$, $e_t \mapsto [t]$ ve $e_s \otimes e_t \mapsto [s | t] - [t | s]$ dönüşümleri, $\mathbb{Z}$'nin birim dönüşümü üzerinde bir $K \to F$ morfizmasının parçasıdır, çünkü @eq:grco-bar gereğince $d([s | t] - [t | s]) = (s - 1)[t] - (t - 1)[s]$'dir. Bu bir homotopi denkliğidir, dolayısıyla $H^2(G, \mathbb{Z}) \to \mathbb{Z}$ izomorfizması $f \mapsto f(s, t) - f(t, s)$'dir. Bizim $f$'miz için bu $1 - 0 = 1$'dir. $E_{mf}$'de $x$ ve $y$, $(0, s)$ ve $(0, t)$ kaldırmaları, $z$ de $(1, 1)$ olsun. O zaman $z$ merkezîdir ve $xy = z^myx$'tir. $m = 0$ için grup $\mathbb{Z}^3$'tür, $m = \pm 1$ için ise köşegeni üzerinde $1$, altında $0$ bulunan $3$ boyutlu tam sayı matrislerinin grubudur.
:::

::: solution exr:grco-dimension-one
1. Birinci değişkende $0 \to I_G \to \mathbb{Z}[G] \to \mathbb{Z} \to 0$ ile dereceleri kaydırın: $n \geq 1$ için $H^{n+1}(G, A) = \operatorname{Ext}^{n+1}(\mathbb{Z}, A) \cong \operatorname{Ext}^n(I_G, A)$'dır. Demek ki koşul, bütün $n \geq 1$ ve bütün $A$ için $\operatorname{Ext}^n(I_G, A) = 0$ olduğunu, yani $I_G$'nin projektif olduğunu söyler.
2. Bir $H$ alt grubu için @thm:grco-shapiro teoremini kullanın. $n > 1$ olan sonlu devirli bir $C_n$ alt grubu için $H^2(C_n, \mathbb{Z}) \neq 0$'dır.
3. Stallings'in ana adımı uçlar üzerine bir teoremdir. Sonlu üreteçli bir grubun birden çok ucu olsun ve $1$ dışında sonlu mertebeli elemanı olmasın. O zaman grup ya sonsuz devirlidir ya da $\neq 1$ olan iki grubun serbest çarpımıdır. Raporunuz, değerleri $\mathbb{F}_2[G]$'de olan kohomolojinin uçları nasıl saydığını ve boyut üzerindeki koşulun neden birden çok uç verdiğini söylemelidir. Üreteçlerin sayısı iki çarpanda da düşer ve bu bir tümevarımı bitirir.
:::

::: solution exr:grco-quillen
1. @ex:grco-cyclic gereğince bütün grupların boyutu $1$'dir. $x$, $x(s) = 1$ olan koçevrim olsun. $x \cup x$ koçevriminin $(s, s)$'deki değeri $1$'dir, dolayısıyla bu, @eq:grco-carry içindeki $c_1$'dir ve sınıfı $0$ değildir. Aslında $x \cup x$, $t$'nin $H^2(C_2, \mathbb{F}_2)$'deki $\bar t$ görüntüsüdür: @prop:grco-cyclic-ring gereğince $\bar t$, iki elemanı olan bu grubu üretir. Demek ki $x^2$ ile çarpma $\geq 1$ derecelerinde, ayrıca $0$ derecesinde bir izomorfizmadır. Demek ki bütün $x^n$'ler $0$'dan farklıdır.
2. @eq:grco-periodic çözülümünün $r$ kopyasının tensör çarpımında, $n$ derecesinde, toplamı $n$ olan her $(i_1, \dots, i_r)$ için rankı $1$ olan tek bir serbest modül vardır ve, @exr:grco-periodic alıştırmasındaki gibi, bütün diferansiyeller $0$ olur. Bu dizilerin sayısı $\binom{n + r - 1}{r - 1}$'dir.
3. En büyük $r$, $Q_8$ için $1$, $D_4$ için $2$'dir. Bu, @exr:grco-compute-eight ile uyuşur: $D_4$ için boyutlar $1$ dereceli bir polinom gibi büyür, $Q_8$ için olanlar sınırlı kalır. Raporunuz, $H^\ast(C_p^r, \mathbb{F}_p)$'lerin ailesinin, eşleme ve içermeyle uyumlu olan her sınıfının, bir $p^k$ kuvvetinden sonra, hangi anlamda $G$'den geldiğini söylemelidir.
:::

::: solution exr:grco-compute-eight
`TestOrderEight` testi bu boyutları yazdırır.

| $G$ | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ |
| --- | --- | --- | --- | --- |
| $C_8$ | 1 | 1 | 1 | 1 |
| $C_4 \times C_2$ | 1 | 2 | 3 | 4 |
| $C_2^3$ | 1 | 3 | 6 | 10 |
| $D_4$ | 1 | 2 | 3 | 4 |
| $Q_8$ | 1 | 2 | 2 | 1 |

$1$ derecesinde grup $\operatorname{Hom}(G, \mathbb{F}_2)$'dir ve boyutu, $G^{\mathrm{ab}}$'deki, mertebesi çift sayı olan çarpanların sayısıdır: $C_8$, $C_4 \times C_2$, $C_2^3$, $C_2^2$ ve $C_2^2$. $C_4 \times C_2$ ve $D_4$ gruplarının boyutları aynıdır, dolayısıyla bu sayılar bazı grupları birbirinden ayırmaz.
:::

::: solution exr:grco-lean-hilbert
Varsayım ve iddia, `IsMulCocycle₁` ve `IsMulCoboundary₁`'in tanımlarıdır.

```lean
import Mathlib

example {K L : Type*} [Field K] [Field L] [Algebra K L]
    [FiniteDimensional K L] (f : Gal(L/K) → Lˣ)
    (hf : ∀ g h, f (g * h) = g • f h * f g) :
    ∃ b : Lˣ, ∀ g, g • b / b = f g :=
  groupCohomology.isMulCoboundary₁_of_isMulCocycle₁_of_aut_to_units f hf
```
:::
