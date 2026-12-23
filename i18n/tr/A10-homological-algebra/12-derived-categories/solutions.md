---
title: "Çözümler"
source: content/A10-homological-algebra/12-derived-categories/solutions.md
source_hash: "6d0cde2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dcat-opening
1. Birinci toplam teriminin $P \to P' = P \oplus (\mathbb{Z} \xrightarrow{1} \mathbb{Z})$ içermesi. Bileşkelerden biri $1_P$'dir. Öteki, $1_{P'}$'den, büzülebilir olan ikinci toplam terimine izdüşüm kadar farklıdır.
2. Bir morfizma, $2$ ile bileşkesi $0$ olan bir $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$ homomorfizmasıdır. Bunlardan iki tane vardır: $0$ ve içerme. $I^{-1} = 0$ olduğundan hiçbir homotopi olanaklı değildir. Dolayısıyla $\mathsf{K}(\mathsf{Ab})$'de iki morfizma vardır.
3. $X \to 0$ morfizması bir kuazi izomorfizmadır, dolayısıyla $F(X) \cong F(0) = 0$ olur.
:::

::: answer chk:dcat-definition
1. $0 \to A \to B \to B/f(A) \to 0$ için @thm:dcat-triangulated gereğince $B/f(A)$ koçekirdeği.
2. Her zaman. $\tau^{\ge n+1}X$ kompleksinin kohomolojisi yalnızca $\geq n + 1$ derecelerinde, $(\tau^{\le n}X)[1]$'inki ise yalnızca $\leq n - 1$ derecelerindedir.
3. Vektör uzaylarının asiklik bir kompleksi büzülebilirdir, dolayısıyla $\mathcal{N}$, $\mathsf{K}(\mathcal{A})$'nın sıfır nesnelerinden oluşur. Bir kuazi izomorfizmanın konisi büzülebilirdir, dolayısıyla o zaten $\mathsf{K}(\mathcal{A})$'da bir izomorfizmadır. Demek ki $\mathsf{K}(\mathcal{A})$ kendi yerelleştirmesidir.
:::

::: answer chk:dcat-ext
1. Yeterince injektif ya da projektif nesne varsa grup $\operatorname{Ext}^{-1}(A, B) = 0$'dır. Genel durumda @thm:dcat-embedding ispatı işler: bir çatıdaki $W$ yerine $\tau^{\le 0}W$ koyun. Ondan, yalnızca $1$ derecesinde bir terimi olan $B[-1]$'e bir morfizma $0$'dır.
2. $0$ morfizması, çünkü parçalanan bir genişleme için $c(\xi) = 0$'dır.
3. $\operatorname{Ext}^1(\mathbb{Z}/6, \mathbb{Z}) \cong \mathbb{Z}/6$'dır. $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$ genişlemesi bir üretece karşılık gelir, çünkü ortadaki grubun burulması yoktur.
:::

::: answer chk:dcat-injectives
1. Madde 2. $I$ ve $J$ kompleksleri $\mathsf{D}^+(\mathcal{A})$'da izomorftur, çünkü ikisi de nesneye izomorftur. Funktör tam sadıktır, dolayısıyla $\mathsf{K}(\mathcal{A})$'da izomorfturlar.
2. @lem:resl-acyclic-maps lemmasında. Homotopi derece derece kurulur ve $I$'nın en düşük teriminin altından başlanır.
3. Hayır. $H^0(\mathbb{Q}/\mathbb{Z}) = \mathbb{Q}/\mathbb{Z}$ grubu sonlu üreteçli değildir.
:::

::: answer chk:dcat-unbounded
1. Evet. Vektör uzaylarının asiklik bir $N$ kompleksi büzülebilirdir, dolayısıyla her $P \to N$ morfizması $0$'a homotoptur.
2. $x = (x_n)$ sıfırdan farklı olsun ve $n$, $x_n \neq 0$ olan en küçük indis olsun. $(1 - i)(x)$'in $n$'deki bileşeni $x_n \neq 0$'dır.
3. Birim morfizma, K-projektif $P$ kompleksinden asiklik $P$ kompleksine bir morfizmadır. Dolayısıyla $0$'a homotoptur.
:::

::: answer chk:dcat-hereditary
1. @thm:dcat-hereditary gereğince hepsi.
2. @eq:dcat-hereditary-hom gereğince, mertebesi $8$ olan $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2)^2 \times \operatorname{Ext}^1(\mathbb{Z}/2, \mathbb{Z}/2)$'dir. Son çarpan $\operatorname{Ext}^1(H^1(X), H^0(X))$'tir.
3. İki. $e(X)$ sınıfı, mertebesi $2$ olan bir gruptadır ve $X$ onunla izomorfizma farkıyla belirlenir, çünkü $X[1]$, $e(X)$'in konisidir. İki durum, toplam ile @ex:dcat-z4-complex içindeki komplekstir.
:::

::: answer chk:dcat-t-structures
1. Yalnızca $n = 0$ için, çünkü $H^{-n}(X[n]) = H^0(X) \neq 0$'dır.
2. Burulma grupları. Bunlar, kalbin $H^{-1}(X) = 0$ olan nesneleridir.
3. $A \to X \to B$ ve $A' \to X \to B'$ böyle iki üçgen olsun. $\operatorname{Hom}(A, B')$ ve $\operatorname{Hom}(A, B'[-1])$ grupları $0$'dır. Dolayısıyla $\operatorname{Hom}(A, A') \to \operatorname{Hom}(A, X)$, @prop:tria-long-exact gereğince birebir örtendir ve $1_X$ üzerinde yalnız bir $A \to A'$ morfizması vardır. $A$ ile $A'$ yer değiştirdiğinde de aynısı geçerlidir, dolayısıyla $X$ üzerinde $A \cong A'$ olur. O zaman @prop:tria-five gereğince $B \cong B'$ olur.
:::

::: answer chk:dcat-perfect
1. Hayır. Sıfırdan farklı sonsuz sayıda kohomoloji grubu vardır. @thm:dcat-perfect gereğince kompakt da değildir.
2. $\bigoplus_i H^i(X)$'in boyutu sonlu olanlar.
3. $X$'i projektif modüllerin sınırlı bir kompleksi olarak alın. Grup $H^n\operatorname{Hom}^\bullet(X, Y)$'dir ve $\operatorname{Hom}(X^{-n}, Y)$ yalnızca sonlu sayıda $n$ için sıfırdan farklıdır.
:::

## Alıştırmalar

::: solution exr:dcat-vector-spaces
İki kategoride de sıfır nesneleri asiklik komplekslerdir. $\mathsf{D}(k)$'de bu @prop:dcat-roofs önermesidir, $\mathsf{K}(k)$'de ise vektör uzaylarının asiklik bir kompleksi büzülebilir olduğu için geçerlidir. $\operatorname{Hom}(k, k[n]) = \operatorname{Ext}_k^n(k, k)$ grubu $n = 0$ için $k$, aksi durumda $0$'dır.
:::

::: solution exr:dcat-order-three
$\operatorname{Ext}^n(\mathbb{Z}/3, \mathbb{Z}/3)$'tür, dolayısıyla $n = 0$ ve $n = 1$ için mertebesi $3$'tür, aksi durumda $0$'dır. $P$, $-1$ ve $0$ derecelerindeki $\mathbb{Z} \xrightarrow{3} \mathbb{Z}$ olsun. $n = 1$ için elemanlar $\mathbb{Z}/3 \leftarrow P \to \mathbb{Z}/3[1]$ çatılarıdır; burada ikinci ok, $c \in \mathbb{Z}/3$ olmak üzere, $-1$ derecesinde $x \mapsto cx$'tir. $c = 0$ için koni $(\mathbb{Z}/3 \oplus \mathbb{Z}/3)[1]$'dir. $c = \pm 1$ için çatı, parçalanmayan bir genişlemenin morfizmasıdır, dolayısıyla ortadaki grup $\mathbb{Z}/9$'dur. Koni $\mathbb{Z}/9[1]$'dir.
:::

::: solution exr:dcat-resolution
Ters, $Q(1_P)Q(\varepsilon)^{-1}$'dir, yani $A \xleftarrow{\varepsilon} P \xrightarrow{1} P$ çatısıdır. Bu $Q(g)$ ise, $g\colon A \to P^0$ olmak üzere, @thm:dcat-embedding gereğince $\varepsilon g = 1_A$ olur. Dolayısıyla $A$, $P^0$'ın bir direkt toplam terimidir ve projektiftir. Tersine, $A$ projektif ise $P^0 \to A$'nın bir $g$ kesiti vardır ve $Q(\varepsilon)Q(g) = 1$ olur. Demek ki koşul, $A$'nın projektif olmasıdır.
:::

::: solution exr:dcat-truncation
Burada $0$ derecesinde $\tau^{\le 0}X = \ker f$ ve $1$ derecesinde $\tau^{\ge 1}X = \operatorname{coker} f$'dir. Üçgen şudur:
$$ \ker f \to X \to (\operatorname{coker} f)[-1] \to (\ker f)[1] . $$
$f$ mono ise $X \cong (\operatorname{coker} f)[-1]$'dir. $f$ epi ise $X \cong \ker f$'dir.
:::

::: solution exr:dcat-semisimple
$0 \to Z^i \to X^i \to B^{i+1} \to 0$ ve $0 \to B^i \to Z^i \to H^i \to 0$ dizileri parçalanır. Dolayısıyla $X^i \cong B^i \oplus H^i \oplus B^{i+1}$'dir ve $d$, $X^i$'nin son toplam teriminden $X^{i+1}$'in ilk toplam terimine birim dönüşümdür. Demek ki $X$, $\bigoplus_i H^i[-i]$ ile toplamı büzülebilir olan $B^{i+1} \xrightarrow{1} B^{i+1}$ komplekslerinin direkt toplamıdır. Bu, birinci ifadedir. Özel olarak her asiklik kompleks büzülebilirdir, dolayısıyla $\mathsf{D}(\mathcal{A}) = \mathsf{K}(\mathcal{A})$'dır. Diferansiyelleri sıfır olan kompleksler arasında $0$'dan başka homotopi yoktur. Dolayısıyla $\bigoplus A^i[-i] \to \bigoplus B^i[-i]$ morfizmaları $A^i \to B^i$ morfizmalarının aileleridir.
:::

::: solution exr:dcat-invisible
$x$, $k$ üzerinde $0$ olarak etki etsin, $K$, $-1$ ve $0$ derecelerindeki $k[x] \xrightarrow{x} k[x]$ kompleksi, $\varepsilon\colon K \to k$ de çözülüm olsun. $g$, $-1$ derecesinde $k[x] \to k$ izdüşümü olmak üzere, $k \xleftarrow{\varepsilon} K \xrightarrow{g} k[1]$ çatısı $\operatorname{Ext}^1(k, k) = k$'nin bir üretecidir. Dolayısıyla $0$ değildir. Kohomolojide $0$'dır, çünkü $k$ ve $k[1]$'in kohomolojileri farklı derecelerdedir. İşaret farkıyla $k[x]/(x^2)$ genişlemesinin sınıfıdır, dolayısıyla konisi $k[x]/(x^2)[1]$'dir.
:::

::: solution exr:dcat-k-projective-lift
$\operatorname{Hom}_{\mathsf{K}(R)}(P, X) \to \operatorname{Hom}_{\mathsf{K}(R)}(P, Y)$ ve $\operatorname{Hom}_{\mathsf{D}(R)}(P, X) \to \operatorname{Hom}_{\mathsf{D}(R)}(P, Y)$ dönüşümlü karede düşey dönüşümler @prop:dcat-hom gereğince birebir örtendir. $Q(s)$ bir izomorfizma olduğundan alttaki dönüşüm birebir örtendir. Dolayısıyla üstteki de birebir örtendir. Tersine, $P$ bu özelliği taşısın ve $N$ asiklik olsun. $N \to 0$ morfizması bir kuazi izomorfizmadır, dolayısıyla $\operatorname{Hom}_{\mathsf{K}(R)}(P, N) = 0$ olur. Aynısı bütün $N[n]$'ler için geçerlidir, dolayısıyla $\operatorname{Hom}^\bullet(P, N)$ asikliktir.
:::

::: solution exr:dcat-perfect-groups
@thm:dcat-hereditary gereğince $X \cong \mathbb{Z} \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/4[-3]$'tür. Her toplam teriminin çözülümünü alın. Kompleksin $-1$ derecesinde $\mathbb{Z}$, $0$ derecesinde $\mathbb{Z}^2$, $2$ derecesinde $\mathbb{Z}$ ve $3$ derecesinde $\mathbb{Z}$ vardır. Diferansiyeller $1 \mapsto (0, 6)$ ve $1 \mapsto 4$'tür.

Şimdi $X$ ve $X[n]$ için @eq:dcat-hereditary-hom kullanın. $n = 3$ için yalnızca $\operatorname{Hom}(H^0(X), H^3(X)) = \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/6, \mathbb{Z}/4) \cong \mathbb{Z}/4 \oplus \mathbb{Z}/2$ vardır. $n = 4$ için yalnızca $\operatorname{Ext}^1(H^0(X), H^3(X)) = \operatorname{Ext}^1(\mathbb{Z}/6, \mathbb{Z}/4) \cong \mathbb{Z}/2$ vardır.
:::

::: solution exr:dcat-projectives
$\mathsf{K}^-(\operatorname{Proj}\mathcal{A})$, projektif nesnelerin üstten sınırlı komplekslerinin kategorisi olsun. Bu kategorideki $P$ ve her $X$ için $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, X) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(P, X)$ dönüşümü birebir örtendir ve $\mathsf{K}^-(\operatorname{Proj}\mathcal{A}) \to \mathsf{D}^-(\mathcal{A})$ üçgenlenmiş kategorilerin bir denkliğidir. Birinci ifade, @cor:resl-complex-projective sonucunun 2. maddesiyle @prop:dcat-hom önermesidir. İkincisi için $i > m$ olduğunda $H^i(X) = 0$ olsun. O zaman $\tau^{\le m}X \to X$ bir kuazi izomorfizmadır ve sonucun 1. maddesi gereğince bir $P \to \tau^{\le m}X$ kuazi izomorfizması vardır. @thm:dcat-injectives, $\mathcal{A}^{\mathrm{op}}$'a da uygulanabilir.
:::

::: solution exr:dcat-extension-sign
$P$, $-1$ ve $0$ derecelerindeki $\mathbb{Z} \xrightarrow{n} \mathbb{Z}$ olsun. @thm:dcat-ext ispatında $\lambda = 1$'dir ve $ik = \lambda d$, $nk = n$ olduğunu söyler, dolayısıyla $k = 1$'dir. Sol çatı, $-1$ derecesinde $k = 1$ olan $\mathbb{Z}/n \xleftarrow{\varepsilon} P \xrightarrow{k} \mathbb{Z}[1]$'dir.

$I$, $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ olsun. $\mu i = \eta$ olan $\mu\colon \mathbb{Z} \to \mathbb{Q}$ dönüşümü $\mu(e) = e/n$'dir. Dolayısıyla $g\colon \mathbb{Z}/n \to \mathbb{Q}/\mathbb{Z}$, $g(1) = 1/n$'dir ve sağ çatı $\mathbb{Z}/n \xrightarrow{g} I[1] \leftarrow \mathbb{Z}[1]$'dir. İki yazımda da $c(\xi) = -h$'dir. Bu, $-k$'nin sınıfıdır ve aynı zamanda $-g$'nin sınıfıdır.
:::

::: solution exr:dcat-not-abelian
Abel kategorisi olduğunu varsayalım. O zaman $2\colon \mathbb{Z} \to \mathbb{Z}$, bir $p\colon \mathbb{Z} \to J$ episinin ve bir $j\colon J \to \mathbb{Z}$ monosunun bileşkesidir. Üçgenlenmiş bir kategoride $j$'nin, @prop:tria-mono-splits gereğince, bir $r$ sol tersi vardır. Dual akıl yürütme $p$'nin bir $s$ sağ tersini verir. Dolayısıyla $jr$, $\operatorname{End}(\mathbb{Z}) = \mathbb{Z}$'nin bir idempotentidir ve $0$ ya da $1$'dir. $0$ ise $j = jrj = 0$ ve $2 = 0$ olur, bu ise yanlıştır. Dolayısıyla $jr = 1$'dir ve $j$ bir izomorfizmadır. Aynı biçimde $sp = 1$'dir ve $p$ bir izomorfizmadır. O zaman $2 = jp$, $\mathbb{Z}$'nin bir izomorfizmasıdır, bu ise yanlıştır.
:::

::: solution exr:dcat-one-variable
1. $R$ halkası bir esas ideal bölgesidir. @thm:dcat-hereditary gereğince nesne $\bigoplus_i H^i[-i]$'dir ve her sonlu üreteçli modül devirli modüllerin sonlu bir direkt toplamıdır. Serbest toplam terimleri, $f = 0$ ile $R/(f)$'dir.
2. Birinci modülün $R \xrightarrow{x^a} R$ çözülümüyle, $x^a$'nın $R/(x^b)$ üzerindeki çekirdeğini ve koçekirdeğini elde ederiz. İkisinin de boyutu $\min(a, b)$'dir. Dolayısıyla $n = 0$ ve $n = 1$ için boyut $\min(a, b)$'dir ve öteki bütün $n$'ler için grup $0$'dır.
3. $0$ morfizması için koni $k[1] \oplus R/(x^2)[1]$'dir. Sıfırdan farklı bir morfizma, parçalanmayan bir $0 \to R/(x^2) \to E \to k \to 0$ genişlemesine karşılık gelir. $E$ modülünü $1 \in k$'nin bir $u$ ters görüntüsü üretir, çünkü $xu$, $R/(x^2)$'yi üretir. Aksi durumda $u$, $xu = 0$ olacak biçimde değiştirilebilirdi. Dolayısıyla $E \cong R/(x^3)$'tür ve koni $R/(x^3)[1]$'dir.
:::

::: solution exr:dcat-standard
*Özellik 1.* $X$ birinci sınıfta, $Y$ ikinci sınıfta olsun. $Y$ yerine $\tau^{\ge 1}Y$ koyabiliriz, dolayısıyla $i < 1$ için $Y^i = 0$'dır. $X \leftarrow W \to Y$ bir çatı olsun. O zaman $i > 0$ için $H^i(W) = 0$'dır, dolayısıyla $\tau^{\le 0}W \to W$ bir kuazi izomorfizmadır ve $W$ yerine $\tau^{\le 0}W$ koyabiliriz. Şimdi $W$ ve $Y$'nin, terimlerinin sıfırdan farklı olduğu ortak bir derecesi yoktur, dolayısıyla $W \to Y$, $0$'dır.

*Özellik 2.* $H^i(X[1]) = H^{i+1}(X)$ ve $H^i(Y[-1]) = H^{i-1}(Y)$'dir, dolayısıyla $X[1]$'in $-1$ derecesinin yukarısında, $Y[-1]$'in ise $2$ derecesinin aşağısında kohomolojisi yoktur. İkisi de kendi sınıfında kalır.

*Özellik 3.* Bu, $n = 0$ için @eq:dcat-truncation üçgenidir.
:::

::: solution exr:dcat-tilt
*Özellik 1.* $X$ ve $Y$ iki sınıfta olsun. Bir önceki çözümdeki gibi, $i < 0$ için $Y^i = 0$ olsun ve çatı, $i > 0$ için $W^i = 0$ olan $X \leftarrow W \to Y$ olsun. Bir $W \to Y$ morfizmasının yalnızca $W^0 \to Y^0$ bileşeni vardır. Bu bileşen $B^0(W)$ üzerinde $0$'dır ve değerleri $Z^0(Y) = H^0(Y)$'dedir. Dolayısıyla $H^0(W) \cong H^0(X)$'ten $H^0(Y)$'ye bir homomorfizmayla verilir. Birinci grup bir burulma grubudur, ikincisi burulmasızdır, dolayısıyla homomorfizma $0$'dır.

*Özellik 2.* $X$, $\mathcal{T}^{\le 0}$'da ise $i > -1$ için $H^i(X[1]) = 0$'dır. $Y$, $\mathcal{T}^{\ge 1}$'de ise $i < 1$ için $H^i(Y[-1]) = 0$'dır. İki durumda da $0$ derecesindeki grup $0$'dır.

*Özellik 3.* İpucundaki $A^i$'ler bir alt kompleks oluşturur, çünkü $A^0$, $B^0(X)$'i içerir. $i < 0$ için $H^i(A) = H^i(X)$, $H^0(A) = tH^0(X)$ ve $i > 0$ için $H^i(A) = 0$'dır. Dolayısıyla $A$, $\mathcal{T}^{\le 0}$'dadır. $0 \to A \to X \to X/A \to 0$'ın uzun tam dizisinde $H^i(A) \to H^i(X)$ dönüşümü $i < 0$ için bir izomorfizma, $i = 0$ için monodur. Dolayısıyla $i < 0$ için $H^i(X/A) = 0$'dır ve $H^0(X/A) = H^0(X)/tH^0(X)$ burulmasızdır. Dolayısıyla $X/A$, $\mathcal{T}^{\ge 1}$'dedir.

*Kalp.* $Y$, $\mathcal{T}^{\ge 1}$'de olmak üzere bir $X = Y[1]$ nesnesi için, $i < -1$ olduğunda $H^i(X) = 0$'dır ve $H^{-1}(X)$ burulmasızdır. $\mathcal{T}^{\le 0}$'ın koşullarıyla birlikte bu, önermedeki betimlemedir.
:::

::: solution exr:dcat-reconstruction
1. İki $S$ ve $S'$ Serre funktörü için, $B$'de ve $A$'da doğal olarak, $\operatorname{Hom}(B, SA) \cong \operatorname{Hom}(A, B)^\ast \cong \operatorname{Hom}(B, S'A)$'dır. Yoneda lemması gereğince $S \cong S'$ olur. $\Phi\colon \mathcal{T} \to \mathcal{T}'$, $k$-doğrusal bir denklik olsun. O zaman $\operatorname{Hom}(\Phi B, \Phi SA) \cong \operatorname{Hom}(A, B)^\ast \cong \operatorname{Hom}(\Phi A, \Phi B)^\ast \cong \operatorname{Hom}(\Phi B, S'\Phi A)$'dır ve her nesne bir $\Phi B$'ye izomorftur. Dolayısıyla $\Phi S \cong S'\Phi$ olur.
2. $\operatorname{Hom}(P, P)$ bir cisim ise $P$'nin $0$ ve $1$ dışında idempotenti yoktur, dolayısıyla $P$ sıfırdan farklı iki nesnenin direkt toplamı değildir. @exr:dcat-one-variable gereğince $P$, $k[x]/(f)$ modüllerinin kaydırmalarının bir toplamıdır. Çin kalan teoremi gereğince bunların her biri $k[x]/(p^m)$ modüllerinin bir toplamıdır. Dolayısıyla $p$ indirgenemez ve $m \geq 1$ olmak üzere $P \cong k[x]/(p^m)[n]$'dir. Endomorfizma halkası $k[x]/(p^m)$'dir ve bu, ancak ve ancak $m = 1$ ise bir cisimdir.
3. Bu madde bir projedir. $n$ boyutlu bir varyetenin bir $x$ noktası, $SP \cong P[n]$ olan, $i < 0$ için $\operatorname{Hom}(P, P[i]) = 0$ olan ve $\operatorname{Hom}(P, P)$'si bir cisim olan bir $P$ gökdelen demeti verir. Bu koşullar yalnızca $S$'yi ve kaydırmayı kullanır. Kanonik ya da antikanonik sınıf ample ise, kaydırma farkıyla, başka hiçbir nesne bunları sağlamaz. Bir eliptik eğri üzerinde kanonik sınıf aşikârdır, dolayısıyla $S$, $1$ kadar kaydırmadır. O zaman her doğru demeti de koşulları sağlar.
:::

::: solution exr:dcat-generators
1. $\operatorname{Hom}(R, X[n]) = H^n(X)$'tir. Bu grupların hepsi $0$ ise $X$ asikliktir, dolayısıyla $X \cong 0$ olur.
2. Sonlu üreteçli projektif bir modül, bir $R^n$'nin direkt toplam terimidir. Dolayısıyla böyle modüllerin kaydırmalarının sonlu bir toplamı $\langle R \rangle_1$'dedir. $X$, $\mathsf{D}^b(\mathsf{mod}_R)$'de olsun. @thm:dcat-hereditary gereğince, $M$ sonlu üreteçli olmak üzere, $M[i]$ modüllerinin sonlu bir toplamıdır. Her $M$'nin, sonlu üreteçli projektif modüllerle bir $0 \to P_1 \to P_0 \to M \to 0$ çözülümü vardır. Bu, $P_0 \to M \to P_1[1] \to P_0[1]$ üçgenini verir. Bu üçgenlerin kaydırmalarının toplamı, $X$'in $\langle R \rangle_2$'de olduğunu gösterir. Tersine, kohomolojisi sonlu üreteçli olan sınırlı kompleksler $R$'yi içerir ve bütün bu işlemler altında kapalıdır.
3. Bu madde bir projedir. Sonuç, Brown türünde bir teoremdir: pürüzsüz ve has bir varyete üzerinde, sınırlı türetilmiş kategoriden vektör uzaylarına giden, sonlu tipte her kontravaryant kohomolojik funktör temsil edilebilirdir. Burada sonsuz direkt toplam kullanılmaz. Onların yerini güçlü üreteç alır, çünkü her nesneye sınırlı sayıda adımda ulaşılır.
:::

::: solution exr:dcat-two-terms
$\mathbb{Z}/4$ üzerinde satır ve sütun işlemleri her matrisi, elemanları $1$, $2$ ve $0$ olan köşegen bir biçime getirir. Köşegendeki bir $1$ elemanı büzülebilir bir toplam terimi verir. Dolayısıyla $X$, $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$'ün $s$ kopyasının, $\mathbb{Z}/4$'ün $k$ kopyasının ve $\mathbb{Z}/4[-1]$'in $l$ kopyasının toplamıdır. Koşullar $s + k \leq 2$ ve $s + l \leq 2$'dir. Sayılar, $H^0(X)$ ile $H^1(X)$'in ve $2H^0(X)$'in mertebeleriyle belirlenir. $s = 0$ olan $9$, $s = 1$ olan $4$ ve $s = 2$ olan $1$ sınıf vardır. Dolayısıyla $14$ sınıf vardır.

İki rank da $2$ ise büzülebilir parçanın rankları uyuşur, dolayısıyla $k = l$'dir. Geriye $s + k \leq 2$ kalır, bu da $6$ sınıf verir. `examples/A10/dcat` içindeki test, $2 \times 2$ boyutlu $256$ matrisin hepsini dolaşır ve aynı $6$ sınıfı bulur.
:::

::: solution exr:dcat-lean-localization
Mathlib'de ifade, iki yönde de, `DerivedCategory.isIso_Q_map_iff_quasiIso` olarak vardır.

```lean
import Mathlib

open CategoryTheory

universe w v u

example {C : Type u} [Category.{v} C] [Abelian C] [HasDerivedCategory.{w} C]
    {K L : CochainComplex C ℤ} (f : K ⟶ L) [QuasiIso f] :
    IsIso (DerivedCategory.Q.map f) := by
  rw [DerivedCategory.isIso_Q_map_iff_quasiIso]
  infer_instance
```
:::
