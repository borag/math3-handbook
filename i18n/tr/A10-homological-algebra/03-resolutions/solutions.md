---
title: "Çözümler"
source: content/A10-homological-algebra/03-resolutions/solutions.md
source_hash: "a719c0c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:resl-opening
1. Her terim $\mathbb{Z}/2$, her dönüşüm $0$ olur. Demek ki kohomoloji her $n \leq 0$ derecesinde $\mathbb{Z}/2$'dir.
2. $d_3(a, b) = (-(1 + g)a,\ 2a + (1 - g)b)$'dir. $d_2d_3(a, b)$'nin birinci bileşeni $(1 - g)(1 + g)a = 0$'dır. İkincisi $-2(1 + g)a + (1 + g)(2a + (1 - g)b) = 0$'dır.
3. $\mathbb{Z}^3 \to \mathbb{Z}/2$'nin çekirdeğinin $\mathbb{Z}^3$'teki indeksi $2$'dir, dolayısıyla rankı $3$ olan serbest bir gruptur. Ranklar $3$ ve $3$'tür.
:::

::: answer chk:resl-objects
1. Evet. $0$'dan çıkan ve $0$'a giden morfizmalar $0$'dır ve her zaman kaldırılır ve genişletilir.
2. $0$ derecesinde uzayın kendisi; uzunluğu $0$'dır.
3. $f$ episi parçalanır, dolayısıyla $P \cong \ker f \oplus M$'dir ve projektif bir nesnenin bir direkt toplam terimi projektiftir.
:::

::: answer chk:resl-comparison
1. İspat $P_n$'nin projektif olduğunu, @lem:resl-lift lemmasını uyguladığı her seferde, $\varphi_n$ için ve $s_n$ için kullanır. $Q$'nun satırının tamlığı lemmanın öteki varsayımıdır: $0$'a giden bir eleman soldan gelir.
2. $n$ çift sayı ise $s_n = 1$, $n$ tek sayı ise $s_n = 0$ alın. O zaman $s_{-1} = 0$ ile, bütün $n \geq 0$ için $ds_n + s_{n-1}d = 2(s_n + s_{n-1}) = 2$ olur.
3. $\varepsilon(a, b) = a$ ile $\mathbb{Z} \to \mathbb{Z}^2$, $b \mapsto (0, b)$ alın. O zaman $\varepsilon$ bir homotopi denkliğidir. Tersi $a \mapsto (a, 0)$'dır ve homotopi $s_0(a, b) = b$'dir.
:::

::: answer chk:resl-horseshoe
1. $P''$ kompleksi $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$'dir. $\lambda(1) = 1$ alın. O zaman $\lambda d''(1) = 2 = i(1)$'dir, dolayısıyla $\mu(1) = 1$ ve $\theta_1 = -1$ olur. Sonuç, $\varepsilon(a, c) = 2a + c$ ile, $\mathbb{Z} \to \mathbb{Z}^2$, $c \mapsto (-c, 2c)$'dir.
2. $\lambda c = (0, \varepsilon''c)$ ve $\theta = 0$ alın.
3. @cor:resl-unique: ikisi homotopi denktir.
:::

::: answer chk:resl-enough-injectives
1. Bir nokta üzerindeki bir demet bir değişmeli gruptur ve teorem her değişmeli grubun bölünebilir bir grubun içine gömüldüğünü söyler. İspat bu olguyu kullanır.
2. $W = \{0\}$ kümesi, $0$'ın ikinci bir noktası olmayan bir komşuluğudur, dolayısıyla bir $w$ yoktur. $\pi_W = 0$ iddiası geçersiz olur.
3. $(0 \to \mathbb{Z})$'yi $1_\ast\mathbb{Q}$'nun içine gömün. Bölüm demeti $(\mathbb{Q} \to \mathbb{Q}/\mathbb{Z})$'dir. Onu, $S$ üzerinde $q \mapsto (q, q + \mathbb{Z})$ ile $0_\ast\mathbb{Q} \times 1_\ast(\mathbb{Q}/\mathbb{Z})$'nin içine gömün. Sonraki bölüm demeti, $(q, r) \mapsto q + \mathbb{Z} - r$ üzerinden, $0_\ast(\mathbb{Q}/\mathbb{Z})$'dir. Demek ki $1_\ast\mathbb{Q} \to 0_\ast\mathbb{Q} \times 1_\ast(\mathbb{Q}/\mathbb{Z}) \to 0_\ast(\mathbb{Q}/\mathbb{Z})$ bir injektif çözülümdür.
:::

::: answer chk:resl-complexes
1. $u$ bir kuazi izomorfizma olduğundan $I$ de asikliktir. @lem:resl-acyclic-maps gereğince $I$'nin birim morfizması $0$'a homotoptur, dolayısıyla $I$ büzülebilirdir.
2. Tümevarımın başlangıcında: küçük bütün $i$'ler için $s^i = 0$ uygundur.
3. $\eta\colon M \to I$ ve $\eta'\colon M \to I'$ için $\mathsf{K}(\mathcal{A})$'da $g\eta = \eta'$ olan tek bir $g$ sınıfı ve $g'\eta' = \eta$ olan tek bir $g'$ sınıfı vardır. O zaman $g'g\eta = \eta$'dır, dolayısıyla biriciklik gereğince $g'g = 1$ ve aynı biçimde $gg' = 1$ olur. $M \to I'$ morfizmaları arasındaki bir homotopi $I'^{-1} = 0$'a gider, dolayısıyla $g\eta = \eta'$ morfizmaların bir eşitliğidir.
:::

::: answer chk:resl-length
1. $\mathbb{Z}$ üzerinde $1$'dir: $\mathbb{Z} \xrightarrow{6} \mathbb{Z}$ çözülümünün uzunluğu $1$'dir ve $\mathbb{Z}/6$ projektif değildir. $\mathbb{Z}/6$ üzerinde modül serbesttir, dolayısıyla $0$'dır.
2. $2$'dir. $K$'nin bir çözülümü ve ardından $P$, $M$'nin bir çözülümüdür ve $K$'nin $\Omega_n$'si $M$'nin $\Omega_{n+1}$'idir. Demek ki $n \geq 0$ için, ancak ve ancak $\operatorname{pd} M \leq n + 1$ ise $\operatorname{pd} K \leq n$'dir.
3. $v$, $P_n$'nin bir taban elemanı olsun. O zaman $sv \neq 0$ ve $d_n(sv) = s\,d_n(v) \in s\mathfrak{m}P_{n-1} = 0$'dır. $1 \leq \operatorname{pd} M = n < \infty$ ise $\Omega_n$ çekirdeği sonlu üreteçli ve projektiftir, dolayısıyla serbesttir (@prop:jrad-local-free). Demek ki $M$'nin sonlu ranklı serbest modüllerle, uzunluğu $n$ olan bir çözülümü vardır ve @prop:resl-minimal-free gereğince $P_{n+1} = 0$'dır. O zaman $d_n$ birebirdir, dolayısıyla $P_n = 0$'dır. Buradan $\operatorname{pd} M \leq n - 1$ çıkar ve bu bir çelişkidir.
:::

::: answer chk:resl-hulls
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$'tür ve zarf $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}(3^\infty)$'dur. Bu bölünebilirdir. Sıfırdan farklı her elemanın, mertebesi $2$ ya da $3$ olan bir katı vardır ve mertebesi bunlar olan bütün elemanlar $\mathbb{Z}/12$'dedir.
2. Evet. Bölünebilirdir ve sıfırdan farklı her elemanın, mertebesi bir $p$ asalı olan bir katı vardır. $\mathbb{Q}/\mathbb{Z}$'de mertebesi $p$ olan elemanlar, mertebesi $p$ olan alt grubun içindedir.
3. Hayır. $\sqrt2\,\mathbb{Z}$ alt grubu $0$ değildir ve $\mathbb{Z}$ ile kesişimi $0$'dır.
:::

## Alıştırmalar

::: solution exr:resl-z6-z36
Bütün dönüşümler $6$ ile çarpma olmak üzere, her derecede $\mathbb{Z}/36$ alın. $\mathbb{Z}/36$ üzerinde $6$'nın çekirdeği $6\mathbb{Z}/36$'dır ve görüntüsü de odur. Birinci dönüşümün koçekirdeği $\mathbb{Z}/6$'dır. $- \otimes \mathbb{Z}/6$'dan sonra bütün dönüşümler $0$, bütün terimler $\mathbb{Z}/6$'dır. Demek ki kohomoloji her $-n$ derecesinde $\mathbb{Z}/6 \neq 0$'dır ve @prop:resl-invariant gereğince hiçbir projektif çözülüm sonlu değildir.
:::

::: solution exr:resl-zn-over-z
$\mathbb{Q}/\mathbb{Z}$ üzerinde $n$'nin çekirdeği $a/n$'lerin sınıflarının kümesidir ve bu, $\mathbb{Z}/n$'nin görüntüsüdür. $\mathbb{Q}/\mathbb{Z}$ bölünebilir olduğundan $n$ dönüşümü örtendir. Bir $\mathbb{Z}/m \to \mathbb{Q}/\mathbb{Z}$ homomorfizması, $mr = 0$ olan bir $r$ elemanıdır, dolayısıyla $\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/m$'dir. Kompleks $\mathbb{Z}/m \xrightarrow{n} \mathbb{Z}/m$ olur. Görüntüsü $g = \gcd(m, n)$ tarafından üretilir, dolayısıyla $m/g$ elemanı vardır. Çekirdek ve koçekirdek $g$ elemanlı devirli gruplardır. Demek ki $H^0 \cong H^1 \cong \mathbb{Z}/\gcd(m, n)$ olur.
:::

::: solution exr:resl-lift-three
Bir kaldırma, $P_0$ ve $P_1$ için, $a \equiv 3 \pmod 4$ ve $4b = a \cdot 4$ olan bir $(a, b)$ tam sayı ikilisidir. Demek ki kaldırmalar $a = 3 + 4t$ olan $(a, a)$ ikilileridir. $a = 3 + 4t$ ve $a' = 3 + 4t'$ için $s_0 = t - t'$ olsun. O zaman $P_0$ üzerinde $ds_0 = 4(t - t') = a - a'$'dür ve $P_1$ üzerinde $s_0d$ aynı sayıdır. Örneğin $3$ ile $-1$'in farkını $1$ homotopisi verir.
:::

::: solution exr:resl-pd-sum
$P$ ve $P'$, $M$ ve $N$'nin projektif çözülümleri olsun. O zaman $P \oplus P'$, $M \oplus N$'nin bir projektif çözülümüdür ve $\Omega_n(P \oplus P') = \Omega_n(P) \oplus \Omega_n(P')$'dür. İki nesnenin bir direkt toplamı ancak ve ancak ikisi de projektif ise projektiftir. @thm:resl-syzygy gereğince, ancak ve ancak $\operatorname{pd} M \leq n$ ve $\operatorname{pd} N \leq n$ ise $\operatorname{pd}(M \oplus N) \leq n$'dir.
:::

::: solution exr:resl-unique
@thm:resl-comparison teoreminin 1. maddesi gereğince $M$'nin birim morfizması $\varphi\colon P \to P'$'ye ve $\psi\colon P' \to P$'ye kaldırılır ve $\varphi$ homotopi farkıyla biriciktir. O zaman $\psi\varphi$ ve $1_P$, ikisi de $1_M$'nin $P$'den $P$'ye kaldırmalarıdır, dolayısıyla homotoptur. Aynı biçimde $\varphi\psi$, $1_{P'}$'ye homotoptur. Demek ki $\varphi$ bir homotopi denkliğidir. İnjektif çözülümler için madde 2'yi kullanın.
:::

::: solution exr:resl-schanuel
$f\colon P \to M$ ve $f'\colon P' \to M$ iki epi ve $W$, $(f, -f')\colon P \oplus P' \to M$'nin çekirdeği olsun. $W$'ye giden bir morfizma, $fx = f'y$ olan bir $(x, y)$ ikilisidir. $W \to P'$ izdüşümü epidir: $f$ epi olduğundan, hedefi $P'$ olan $y$ için, bir örtüden sonra, $fx = f'y$ olan bir $x$ vardır. O zaman $(x, y)$, $y$'nin bir kaldırmasıdır. Çekirdeği $fx = 0$ olan $(x, 0)$ ikililerinden oluşur, dolayısıyla $K$'dir. $P'$ projektif olduğundan $0 \to K \to W \to P' \to 0$ parçalanır ve $W \cong K \oplus P'$ olur. Simetri gereğince $W \cong K' \oplus P$'dir.
:::

::: solution exr:resl-finite-groups
$P \neq 0$ projektif olsun ve $p$, $\lvert P \rvert$'yi bölen bir asal olsun. O zaman $P/pP \neq 0$'dır, dolayısıyla sıfırdan farklı bir $f\colon P \to \mathbb{Z}/p$ dönüşümü vardır. $m \geq 1$ olsun. $\mathbb{Z}/p^m \to \mathbb{Z}/p$ episi, $f$'nin bir $g\colon P \to \mathbb{Z}/p^m$ kaldırmasını verir. $g$'nin görüntüsü $p\mathbb{Z}/p^m$'nin içinde değildir, dolayısıyla bir üreteç içerir ve $g$ örtendir. Demek ki her $m$ için $\lvert P \rvert \geq p^m$'dir. Bu, sonlu bir grup için olanaksızdır.
:::

::: solution exr:resl-product
$p_j\colon I \to I_j$ izdüşümler olsun. Bütün $I_j$'ler injektif, $f\colon A \to B$ mono ve $x\colon A \to I$ olsun. $y_jf = p_jx$ olan $y_j\colon B \to I_j$'ler seçin. $y_j$'ler tek bir $y\colon B \to I$ morfizması oluşturur ve bütün $j$'ler için $p_jyf = p_jx$'tir, dolayısıyla $yf = x$ olur.

Tersine, $I$ injektif olsun. $i_j\colon I_j \to I$'nin bileşenleri $j$'de $1$, başka yerlerde $0$ olsun, dolayısıyla $p_ji_j = 1$'dir. $x\colon A \to I_j$ için $i_jx$'i $y\colon B \to I$'ye genişletin. O zaman $p_jyf = p_ji_jx = x$'tir.
:::

::: solution exr:resl-zn-injective
$\mathbb{Z}/n$'nin her ideali, $n$'nin bir $d$ böleni tarafından üretilir. $f\colon d\mathbb{Z}/n \to \mathbb{Z}/n$ doğrusal ve $y = f(d)$ olsun. O zaman $(n/d)y = f(n) = 0$'dır, dolayısıyla $n$, $(n/d)y$'yi böler ve $d$, $y$'yi böler. $y = de$ ile idealdeki bütün $a$'lar için $f(a) = ae$ elde ederiz ve @thm:injf-baer gereğince $\mathbb{Z}/n$ injektiftir.

$\mathbb{Z}/4$ üzerinde $\mathbb{Z}/2$ modülü injektif değildir, çünkü $\mathbb{Z}/2 \cong 2\mathbb{Z}/4 \subseteq \mathbb{Z}/4$, $\mathbb{Z}/4$ devirli grubunun bir direkt toplam terimi değildir. $\mathbb{Z}/6$ üzerinde injektiftir, çünkü $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$'ün bir direkt toplam terimidir (@exr:resl-product).
:::

::: solution exr:resl-finite-index
$m$ indeks olsun. $a \neq 0$ olan $a \in A$ için $ma \in B$'dir ve $A$ burulmasız olduğundan $ma \neq 0$'dır. Demek ki $A$, $B$'nin bir esas genişlemesidir (@lem:resl-essential). $A$'nın bir $E$ zarfı $A$'nın bir esas genişlemesidir, dolayısıyla $B$'nin de bir esas genişlemesidir ve injektiftir. Demek ki $E$, $B$'nin bir zarfıdır.

$A = \mathbb{Z}/2$ ve $B = 0$ için $A$'nın zarfı $\mathbb{Z}(2^\infty)$, $B$'nin zarfı $0$'dır. $B$'nin sonsuz olduğu bir örnek $A = \mathbb{Z} \oplus \mathbb{Z}/2$ ve $B = \mathbb{Z}$'dir.
:::

::: solution exr:resl-minimal-summand
1. $\alpha = \psi\varphi$ olsun. $L^0 \subseteq I^0$, $M$'nin görüntüsü ve $n \geq 1$ için $L^n \subseteq I^n$, $I^{n-1}$'in görüntüsü olsun. Demek ki $L^n$, $d^n$'nin çekirdeğidir ve $I^n$, $L^n$'nin bir zarfıdır. $\alpha^n$'nin $L^n$ ve $I^n$ üzerinde birebir ve örten olduğunu tümevarımla gösteriyoruz. $L^0$ üzerinde birim dönüşümdür. $n \geq 1$ için $d$ aracılığıyla $L^n \cong I^{n-1}/L^{n-1}$'dir ve $\alpha^{n-1}$, $I^{n-1}$ ve $L^{n-1}$ üzerinde birebir ve örtendir. Demek ki $\alpha^n$, $L^n$ üzerinde birebir ve örtendir. İki durumda da $I^n$, $L^n$'nin bir esas genişlemesi olduğundan $\alpha^n$, $I^n$ üzerinde birebirdir. Görüntüsü injektiftir, dolayısıyla $I^n = \alpha^n(I^n) \oplus X$ olur. Görüntü $L^n$'yi içerir, dolayısıyla $X \cap L^n = 0$ ve $X = 0$'dır.
2. $\varphi\alpha^{-1}\colon I \to J$ morfizması $\psi$'nin bir kesitidir. Demek ki $T = \ker \psi$ ile $J = \varphi(I) \oplus T$'dir ve $\varphi$ birebirdir. $T$'nin terimleri $J^n$'lerin direkt toplam terimleridir, dolayısıyla injektiftir. $J$'nin kohomolojisi $I$'nin ve $T$'nin kohomolojilerinin toplamıdır ve $\varphi$ bir kuazi izomorfizmadır, dolayısıyla $T$ asikliktir. @lem:resl-acyclic-maps gereğince $T$'nin birim morfizması $0$'a homotoptur.
3. $J$ minimal olsun. $M$'nin $J^0$'daki görüntüsü $\varphi(I^0)$'dadır, dolayısıyla $T^0$ ile kesişimi $0$'dır ve $J^0$ onun bir esas genişlemesi olduğundan $T^0 = 0$'dır. $T^{n-1} = 0$ ise $J^{n-1}$'in $J^n$'deki görüntüsü $\varphi(I^n)$'dedir ve aynı nedenle $T^n = 0$'dır. Demek ki $J \cong I$'dir. Uzunluk için, $J$'nin uzunluğu $\operatorname{id} M$ olsun. Onun $I$ toplam terimi daha uzun değildir.
:::

::: solution exr:resl-pid
$I$ injektif olmak üzere $M \subseteq I$ olsun. $R$ üzerinde injektif, bölünebilir demektir (@thm:injf-pid-divisible) ve bölünebilir bir modülün bir bölüm modülü bölünebilirdir. Demek ki $I/M$ injektiftir ve $0 \to M \to I \to I/M \to 0$, uzunluğu en çok $1$ olan bir injektif çözülümdür.

$R$ bir cisim ise her modül injektiftir. $R$ bir cisim değilse yalnızca $M = 0$ hem sonlu üreteçli hem injektiftir. Gerçekten, sonlu üreteçli bir $M \neq 0$, $R$'nin kopyalarının ve $q$'nun $0$ da birim de olmadığı $R/(q)$ modüllerinin bir direkt toplamıdır. Bölünebilir bir modülün bir toplam terimi bölünebilirdir. Ama $q \cdot R/(q) = 0$'dır ve bir $p$ asalı için $pR \neq R$'dir.
:::

::: solution exr:resl-truncated-hull
$R$'nin idealleri $0 \leq i \leq n$ olan $x^iR$'lerdir. $f\colon x^iR \to R$ doğrusal ve $y = f(x^i)$ olsun. O zaman $x^{n-i}y = 0$'dır, dolayısıyla bir $e$ için $y = x^ie$ ve $f(a) = ae$ olur. @thm:injf-baer gereğince $R$ injektiftir. Sıfırdan farklı bir eleman, $u$ bir birim ve $i < n$ olmak üzere $x^iu$'dur ve onun $x^{n-1-i}$ katı $x^{n-1}R$'nin sıfırdan farklı bir elemanıdır. Demek ki $R$, $x^{n-1}R \cong k$'nin bir esas genişlemesidir ve $k$'nin bir zarfıdır.

$n = 1$ için çözülüm $k$'nin kendisidir. $n \geq 2$ için $x$ ile çarpmanın çekirdeği $x^{n-1}R$'dir, dolayısıyla $R/x^{n-1}R \cong xR \subseteq R$'dir. $xR$, $x^{n-1}R$'yi içerdiğinden $R$, $xR$'nin de bir zarfıdır. Sonra $R/xR = k$ yine $x^{n-1}R$ olarak gömülür. Demek ki minimal çözülüm
$$ 0 \to k \to R \xrightarrow{x} R \xrightarrow{x^{n-1}} R \xrightarrow{x} R \xrightarrow{x^{n-1}} \cdots , $$
dizisidir ve $n \geq 2$ için $\operatorname{id} k = \infty$'dur.
:::

::: solution exr:resl-finite-space
$U_x$ kümesi, $x$'i içeren sonlu sayıda açık kümenin kesişimidir, dolayısıyla açıktır ve $\mathcal{F}_x = \mathcal{F}(U_x)$'tir. $U = U_x$ olsun. $\mathbb{Z}_U$'nun $W$ üzerindeki bir $s$ kesiti, $W$ üzerinde, $U$'nun dışında $0$ olan yerel sabit bir fonksiyondur. $W_m = \{s = m\}$ kümeleri açık ve ayrıktır ve $m \neq 0$ için $W_m \subseteq U$'dur. $t \in \mathcal{F}(U)$ için $h(s)$, $m \neq 0$ için $W_m$ üzerinde $mt$, $W_0$ üzerinde $0$ olan, $W$ üzerindeki kesit olsun. Bu, $U$ üzerindeki $1$ kesiti için $h(1) = t$ olan bir $h\colon \mathbb{Z}_U \to \mathcal{F}$ morfizmasıdır. $h(1) = t$ olan her morfizma bu formülle verilir. Demek ki $\operatorname{Hom}(\mathbb{Z}_U, \mathcal{F}) \cong \mathcal{F}(U)$'dur.

$\mathcal{F} \mapsto \mathcal{F}(U_x) = \mathcal{F}_x$ funktörü iki yandan tamdır, dolayısıyla $\mathbb{Z}_{U_x}$ projektiftir. Bir $\mathcal{F}$ demeti için, her $x \in X$ ve her $t \in \mathcal{F}_x$ için $\mathbb{Z}_{U_x}$'in birer kopyasının direkt toplamını alın. Bu projektiftir. $t$ elemanlarının verdiği, $\mathcal{F}$'ye giden morfizması her sap üzerinde örtendir, dolayısıyla epidir.
:::

::: solution exr:resl-finitistic
1. $M$, $\operatorname{pd} M < \infty$ olan sonlu üreteçli bir modül olsun ve sonlu ranklı serbest modüllerle bir $P$ çözülümü alın. $n \geq 1$ olan bir $\Omega_n$ syzygy'si projektiftir ve sonlu üreteçlidir, dolayısıyla serbesttir (@prop:jrad-local-free). @exr:resl-truncated-hull gereğince sonlu ranklı serbest modüller injektiftir. Demek ki $0 \to \Omega_n \to P_{n-1} \to \Omega_{n-1} \to 0$ parçalanır ve $\Omega_{n-1}$ projektiftir. Azalan tümevarımla $M = \Omega_0$ projektiftir.
2. $R$'nin sütunları, boyutu $1$ olan $P_1 = Re_{11}$ ve boyutu $2$ olan $P_2 = Re_{22}$ projektif modülleridir. O zaman $P_1$ basittir, $\operatorname{rad} P_2 \cong P_1$'dir ve $S = P_2/\operatorname{rad} P_2$ ikinci basit modüldür. $M$ sonlu üreteçli olsun. O zaman $M/\operatorname{rad} M$, $P_1$ ve $S$'nin kopyalarının bir toplamıdır. $P$ modülü $P_1$ ve $P_2$'nin kopyalarının bir toplamı olmak üzere, onu $f\colon P \to M$'ye kaldırın. Nakayama lemması gereğince (@thm:jrad-nakayama) örtendir ve çekirdeği $\operatorname{rad} P$'dedir. Bu, basit $P_1$ modülünün kopyalarının bir toplamıdır, dolayısıyla çekirdek de öyledir ve projektiftir. Buradan $\operatorname{pd} M \leq 1$ çıkar. $S$ modülü projektif değildir: öyle olsaydı $P_2 \cong S \oplus P_1$ ve $\operatorname{rad} P_2 = 0$ olurdu. Demek ki $\operatorname{pd} S = 1$'dir.
3. Madde 1'in ispatı kendi üzerinde injektif olan her $R$ için, madde 2'ninki bütün $\operatorname{pd} M$'ler için ortak bir sınırı olan her $R$ için geçerlidir. Ayrıca değişmeli cebirleri, $(\operatorname{rad} R)^3 = 0$ olan cebirleri ve tek terimli cebirleri bulmayı bekleyin. Cummings bu sınıfları listeler ve sorunun genel olarak çözülmemiş olduğunu söyler [@cummings2024]. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı, $\mathbb{C}$ üzerinde, yanıtın hayır olduğu bir cebir verdiğini öne sürüyor [@openai2026v]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu yanıt onu kullanmaz.
:::

::: solution exr:resl-perfect
1. $P$ projektif olmak üzere $f\colon P \to \mathbb{Z}/2$ epi olsun. O zaman $P$, bir serbest Abel grubunun bir alt grubudur. Şimdi $f(3P) = 3f(P) = \mathbb{Z}/2$'dir. $3P = P$ ise $P$'nin her elemanı bir serbest Abel grubunda $3$'ün bütün kuvvetlerine bölünebilir, dolayısıyla $0$'dır. Ama $P \neq 0$'dır. Demek ki $3P \neq P$'dir ve $f$ bir projektif örtü değildir.
2. $M$ bir $R$-modül olsun. $N \subseteq M$ ve $N + xM = M$ ise $x^2 = 0$ olduğundan $M = N + x(N + xM) = N$ olur. $M$'nin, $M/xM$'nin $k$ üzerindeki bir tabanına giden elemanlarını seçin ve $f\colon F \to M$, bunların üzerindeki serbest modülden çıkan dönüşüm olsun. İlk gözlem gereğince $f$ örtendir. $F/xF \to M/xM$ dönüşümü bir izomorfizmadır, dolayısıyla $\ker f \subseteq xF$'dir. $f(X) = M$ ise $X + \ker f = F$'dir, dolayısıyla $X + xF = F$ ve $X = F$ olur.
3. Aranacak karakterizasyonlardan biri radikal iledir: $R/J(R)$ yarı basittir ve $J(R)$'nin elemanlarının sonsuz çarpımları üzerinde bir koşul geçerlidir. Madde 2, $J(R)$'nin bir kuvvetinin $0$ olduğu durumdur. İspatınız aynı adımları izleyebilir.
:::

::: solution exr:resl-ranks
Ranklar $1, 2, 3, 4, 5, 6, 7, 8, 9, 10$'dur, dolayısıyla $-n$ derecesindeki terimin rankı $n + 1$'dir.

İspat için $k = \mathbb{F}_2$ olsun ve $X$, $k$'nin $k[x]/(x^2)$ üzerindeki, bütün terimlerinin rankı $1$ ve bütün dönüşümleri $x$ olan çözülümü olsun. $Y$, $y$ için aynısı olsun. $k$ cismi üzerinde tensör çarpımları iki yandan tamdır. Demek ki $X \otimes_k Y \to k \otimes_k Y$ bir kuazi izomorfizmadır (@cor:chcx-rows-qis) ve $k \otimes_k Y \to k$ de öyledir. $X \otimes_k Y$ kompleksinin terimleri $k[x]/(x^2) \otimes_k k[y]/(y^2) = R$ üzerinde serbesttir ve $-n$ derecesindeki terimi, $i + j = n$ olan $X_i \otimes_k Y_j$'lerin, rankı $n + 1$ olan toplamıdır. Dönüşümlerinin elemanları, işaret farkıyla, $x$, $y$ ve $0$'dır, dolayısıyla minimaldir. @prop:resl-minimal-free gereğince bütün minimal çözülümlerin rankları aynıdır.
:::

::: solution exr:resl-lean
@cor:resl-unique sonucundaki denklik Mathlib'de `ProjectiveResolution.homotopyEquiv` olarak vardır.

```lean
import Mathlib

open CategoryTheory

example {C : Type*} [Category C] [Abelian C] {X : C}
    (P Q : ProjectiveResolution X) :
    Nonempty (HomotopyEquiv P.complex Q.complex) :=
  ⟨ProjectiveResolution.homotopyEquiv P Q⟩
```
:::
