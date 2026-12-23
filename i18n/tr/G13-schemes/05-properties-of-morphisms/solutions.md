---
title: "Çözümler"
source: content/G13-schemes/05-properties-of-morphisms/solutions.md
source_hash: "b52b87f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mph-opening
1. Birinci durumda $(a, b)$ üzerindeki lif $a \ne 0$ için tek bir nokta, $a = 0$ ve $b \ne 0$ için boş, orijin üzerinde ise bir doğrudur. Demek ki görüntü yine $D(u) \cup V(u, v)$'dir. İkinci durumda $xy = a$ ve $xy^2 = b$ olsun, dolayısıyla $b = ay$'dir. $a \ne 0$ için $y = b/a$ elde ederiz ve $xy = a$, $y \ne 0$ gerektirir, dolayısıyla $b \ne 0$'dır. $a = 0$ için $b = 0$ elde ederiz. Görüntü $D(uv) \cup V(u, v)$'dir.
2. $x$ için $p$ değer ve $(p + 1)/2$ kare vardır, dolayısıyla $p(p + 1)/2$ ikili vardır. Şemaların morfizması örtendir: her $P$ noktası üzerinde lif $\operatorname{Spec}\kappa(P)[y]/(y^2 - b)$'dir ve bu halka $0$ değildir.
3. $6x^2 - 2x = 2x(3x - 1)$'dir. Lif her zaman $x = 0$ noktasını içerir. Demek ki morfizma örtendir. $2$ üzerinde lif bütün bir doğru, $3$ üzerinde tek bir nokta, bütün öteki noktalar üzerinde ise iki noktadır.
4. Hayır. Görüntü $\{(0), (2)\}$'dir. Metindeki gibi, $(0)$'ı içeren yerel kapalı bir küme sonsuzdur.
:::

::: answer chk:mph-permanence
1. $f$ ve $g$ birebir ise $g \circ f$ de öyledir. $S$'nin bir açık örtüsü için, $X$'in, aynı $s$ görüntüsüne sahip iki noktasının ikisi de $s$'yi içeren her $V_i$ için $f^{-1}(V_i)$'dedir. Demek ki birebirlik $V_i$'ler üzerinde test edilebilir. $g \circ f$'nin $s$ üzerindeki lifi, $f$'nin $g^{-1}(s)$'nin noktaları üzerindeki liflerinin birleşimidir. Demek ki sonlu lifler korunur.
2. Afin değildir. $\operatorname{Spec}\mathbb{Z}$'nin ters görüntüsü $\mathbb{P}^1_{\mathbb{Z}}$'dir ve @prop:schm-projective-functions gereğince bu şema afin değildir. Kuazi kompakttır, çünkü ters görüntünün iki afin açık kümeyle bir örtüsü vardır.
3. $Y$ şeması $V_i$ afin açık kümelerinin sonlu bir birleşimidir. Demek ki $X$, $f^{-1}(V_i)$ afin kümelerinin sonlu birleşimidir ve bunlar kuazi kompakttır.
4. Hayır. Doğrunun kendisi tek bir afin açık kümedir. Ters görüntüsü iki orijinli doğrudur ve bu, @ex:schm-two-origins gereğince afin değildir.
:::

::: answer chk:mph-finite-type
1. $\mathbb{Z}[1/10]$, $1/10$ ile, $\mathbb{Z}[\sqrt{2}]$ ise $\sqrt{2}$ ile üretilir. $\mathbb{Z}_{(5)}$ halkası sonlu tipli değildir, çünkü sonlu sayıda elemanın paydalarında yalnızca sonlu sayıda asal vardır. $\mathbb{F}_2(t)$ halkası sonsuz bir cisimdir ve bir halka olarak sonlu üreteçli olan bir cisim sonludur (@prop:nlst-z-residue). Demek ki sonlu tipli değildir.
2. Bir açık daldırmadır, dolayısıyla yerel olarak sonlu sunumludur. Kuazi kompakt değildir, dolayısıyla sonlu tipli değildir.
3. $B = \mathbb{Z}[x]/(6x - 3)$ olsun. $Z = \operatorname{Spec}\mathbb{Z}$ için $B \otimes \mathbb{Q} = \mathbb{Q}$'dur. $6$ tersinir yapıldıktan sonra cebir, $e = 0$ ile, $\mathbb{Z}[1/6]$'nın kendisidir. Demek ki $W = D(6)$ görüntüdedir. Geriye $(2)$ ve $(3)$ noktaları kalır. $Z = \{(2)\}$ için halka $\mathbb{F}_2[x]/(1) = 0$'dır, dolayısıyla bu nokta görüntüde değildir. $Z = \{(3)\}$ için $e = 1$ ile $\mathbb{F}_3[x]$'tir, dolayısıyla bu nokta görüntüdedir. Görüntü $D(2)$'dir.
4. Böyle bir küme yoktur. $C$ inşa edilebilir olsun. Jenerik noktayı içeriyorsa boş olmayan bir $U$ açık kümesini içerir. O zaman tümleyeni kapalı noktaların sonlu bir kümesidir ve $C$ açıktır. Jenerik noktayı içermiyorsa tümleyeni onu içerir ve aynı akıl yürütme gereğince $C$ kapalıdır.
:::

::: answer chk:mph-finite
1. Birinci morfizma, her lifinde en çok bir noktayla, kuazi sonludur. Sonlu değildir, çünkü görüntüsü kapalı değildir. İkincisi bir kapalı daldırmadır. Demek ki sonludur ve kuazi sonludur da.
2. $k[\varepsilon]$ halkasının $k$ üzerindeki tabanı $1, \varepsilon$'dur ve yalnız bir asal ideali vardır. Demek ki morfizma sonlu ve birebir örtendir. Bir izomorfizma değildir, çünkü $k \to k[\varepsilon]$ örten değildir.
3. $n \ge 1$ için sonludur: $1, t, \dots, t^{n - 1}$, $k[t]$'nin $k[t^n]$ üzerindeki bir tabanıdır. Demek ki her lifin en çok $n$ noktası vardır. $n = 0$ için morfizma sabittir ve sonsuz bir lifi vardır, dolayısıyla sonlu değildir.
4. Evet. Sonlu bir morfizma sonlu tiplidir ve @prop:mph-finite-type-permanence önermesinin 4. maddesi uygulanır.
:::

::: answer chk:mph-closed-points
1. $3 = N_1$, $9 = N_1 + 2N_2$ ve $27 = N_1 + 3N_3$'ten $N_1 = 3$, $N_2 = 3$ ve $N_3 = 8$ elde ederiz.
2. Şema indirgenemez bir eğridir, dolayısıyla jenerik nokta dışında bütün noktalar kapalıdır. Kapalı bir noktanın kalan sınıfı cismi $\mathbb{R}$'nin sonlu bir genişlemesidir, dolayısıyla $\mathbb{R}$'dir ya da $\mathbb{C}$'ye izomorftur. Kalan sınıfı cismi $\mathbb{R}$ olan bir nokta, $x^2 + y^2 = -1$'in gerçek bir çözümü olurdu. Demek ki bütün kapalı noktaların kalan sınıfı cisimleri $\mathbb{C}$'ye izomorftur.
3. Kapanış $V(2x - 1)$'dir. $(3, x - 2)$ noktasını içerir, çünkü $2x - 1 = 2(x - 2) + 3$'tür.
4. $(px - 1)$ idealinin bölüm halkası $\mathbb{Z}_{(p)}[1/p] = \mathbb{Q}$'dur, dolayısıyla ideal maksimaldir. $\mathbb{Z}_{(p)}$'deki ters görüntüsü $(0)$'dır. Önerme, bir cisim üzerinde ya da $\mathbb{Z}$ üzerinde yerel olarak sonlu tipli şemaları ele alır; $\mathbb{Z}_{(p)}$ ise ne bir cisimdir ne de $\mathbb{Z}$ üzerinde sonlu tiplidir.
:::

::: answer chk:mph-dimension
1. Boyut $2$'dir. @thm:kpit-polynomial gereğince $\dim\mathbb{Z}[x, y] = 3$'tür ve $(xy - 5)$ sıfırdan farklı bir asal idealdir. Demek ki bölüm halkasındaki bir zincirin en çok $2$ adımı vardır. $(0) \subset (x - 1) \subset (x - 1, 2)$ zincirinin $2$ adımı vardır, çünkü $x - 1$ ile bölüm halkası $\mathbb{Z}$'dir. $p \ne 5$ için ve jenerik nokta için lif $\operatorname{Spec}\kappa[x, x^{-1}]$'dir. $p = 5$ için iki doğrunun birleşimidir. Bütün liflerin boyutu $1$'dir.
2. $x = y = 0$ doğrusu için zincir, doğru, $x = 0$ düzlemi, uzay zinciridir. @prop:mph-dimension önermesinin 3. maddesi gereğince koboyut $3 - 1 = 2$'dir.
3. $P$, koordinatları $(a, b)$ olan bir nokta olsun. $P$ orijin değilse lif üzerinde $z \ne 0$, $x = a/z$ ve $y = b/z$'dir. Demek ki lif, bir noktası çıkarılmış bir doğrudur ve boyutu $1$'dir. Orijin üzerinde lif, $z = 0$ düzlemi ile $x = y = 0$ doğrusunun birleşimidir ve boyutu $2$'dir. Bir noktadaki lif boyutu, tam olarak $z = 0$ düzlemi üzerinde en az $2$'dir.
4. $y$, $Y$'nin, boyutu $\dim Y$ olan bir bileşeninin jenerik noktası ve $x \in X$, $f(x) = y$ olan bir nokta olsun. O zaman $\kappa(y) \subseteq \kappa(x)$'tir. Demek ki $\dim Y = \operatorname{trdeg}_k\kappa(y) \le \operatorname{trdeg}_k\kappa(x) = \dim\overline{\{x\}} \le \dim X$'tir.
:::

::: answer chk:mph-spreading
1. $2x$ türevi ile $x^2 - 5$'in $p$ modülünde ortak bir sıfırı tam olarak $p = 2$ ve $p = 5$ için vardır. Bunlar tabloda çift katlı noktası olan iki asaldır.
2. Şema $\operatorname{Spec}\mathbb{Z}[1/3]$, jenerik lifi de $\operatorname{Spec}\mathbb{Q}$'dur. $D(3)$ üzerinde morfizma bir izomorfizmadır. $(3)$ noktası görüntüde değildir, dolayısıyla böyle en büyük $V$, $D(3)$'tür.
3. $2$ ve $3$ dışında bütün asallar üzerinde. Orada $6$ tersinirdir ve $\mathbb{F}_p$ üzerindeki morfizma $D(x)$'in doğruya içermesidir. $2$ ve $3$ üzerinde denklem $xy = 0$'dır ve $x = 0$ üzerindeki lif bir doğrudur.
4. Bu doğrudur. $X$ şeması, $B_i \otimes \mathbb{Q} = 0$ olan $\operatorname{Spec} B_i$ afin açık kümelerinin sonlu bir birleşimidir. Demek ki bir $m_i \ge 1$ tam sayısı $B_i$'de $0$'dır. $m_i$'lerin $m$ çarpımı için her $B_i$ bir $\mathbb{Z}/m$-cebiridir, dolayısıyla $X \to \operatorname{Spec}\mathbb{Z}$, $\operatorname{Spec}\mathbb{Z}/m$ üzerinden çarpanlanır. @prop:mph-finite-type-permanence önermesinin 3. maddesi gereğince $\operatorname{Spec}\mathbb{Z}/m$'ye giden morfizma sonlu tiplidir.
:::

::: answer chk:mph-normal
1. @prop:intx-quadratic önermesini kullanıyoruz. $4$ modülünde $-3 \equiv 1$ olduğundan $\mathbb{Z}[\sqrt{-3}]$'ün tam kapanışı $(1 + \sqrt{-3})/2$'yi içerir. Demek ki birinci şema normal değildir. $4$ modülünde $-5 \equiv 3$ olduğundan ikincisi normaldir.
2. $t = y/x^2$ olsun. O zaman $t^2 = x$ ve $y = t^5$'tir. Halka $k[t^2, t^5]$, tam kapanışı $k[t]$, normalleştirme ise $t \mapsto (t^2, t^5)$'tir. Orijin üzerindeki lif $\operatorname{Spec} k[t]/(t^2)$, yani tek bir çift katlı noktadır.
3. Orijindeki yerel halkada $x \ne 0$ ve $y \ne 0$ ile $xy = 0$'dır, dolayısıyla bir tamlık bölgesi değildir. Şema indirgenemez değildir, dolayısıyla fonksiyon cismi yoktur. Doğal bir aday, $x = 0$ ve $y = 0$ doğrularının ikisinin ayrık birleşimidir.
4. $\operatorname{Spec}\mathbb{Z}[i]$'dir. $2$ üzerinde tek bir nokta, $(1 + i)$, $3$ üzerinde kalan sınıfı cisminde $9$ eleman olan tek bir nokta, $5$ üzerinde ise $(2 + i)$ ve $(2 - i)$ noktalarının ikisi bulunur.
:::

::: answer chk:mph-computing
1. Gröbner tabanı, $G' = \varnothing$ ve $u$ baş katsayısıyla, $\{xu - 1\}$'dir. Birinci küme $D(u)$'dur. İkinci çağrının ideali $(xu - 1, u) = (1)$'dir ve çağrı hiçbir şey döndürmez. Görüntü $D(u)$'dur.
2. Taban, baş katsayıları $1$ ve $u^2$ olan $\{x - u,\ yu^2 - v\}$'dir. Demek ki birinci küme $D(u^2) = D(u)$'dur.
3. Morfizma, $D(t - 1)$ üzerinde $t \mapsto (t^2 - 1, t^3 - t)$'dir. Tekil noktanın dışında normalleştirme bir izomorfizmadır. Tekil nokta üzerinde $t = 1$ ve $t = -1$ noktalarının ikisi vardır ve geriye yalnızca $-1$ kalır. Demek ki morfizma birebir örtendir. $g = \nu$ ile $\overline{X} = \mathbb{A}^1_k$ alabiliriz.
4. $256 = N_1 + 2N_2 + 4N_4 = 4 + 12 + 4N_4$'tür, dolayısıyla $N_4 = 60$'tır.
:::

## Alıştırmalar

::: solution exr:mph-three-algebras
$\mathbb{Q}$ halkası $\mathbb{Z}$ üzerinde sonlu üreteçli değildir. Demek ki birinci morfizma sonlu tipli değildir, bu yüzden sonlu değildir ve kuazi sonlu değildir.

$\mathbb{Z}[1/2]$ halkası $1/2$ ile üretilir. Morfizma sonlu tiplidir ve her lifinde en çok bir nokta vardır, dolayısıyla kuazi sonludur. $D(2)$ görüntüsü kapalı değildir, dolayısıyla sonlu değildir.

$\mathbb{Z}[x]/(2x)$ halkası $x$ ile üretilir, dolayısıyla üçüncü morfizma sonlu tiplidir. $2$ üzerindeki lif bir doğrudur. Demek ki morfizma kuazi sonlu değildir ve sonlu değildir.
:::

::: solution exr:mph-degree-two
Bunlar derecesi $2$ olan monik indirgenemez polinomlardır. Bir $x^2 + bx + c$ polinomu, $b^2 - 4c = b^2 - c$ diskriminantı $\mathbb{F}_3$'te bir kare olmadığında, yani $2$ olduğunda indirgenemezdir. Bu, $x^2 + 1$, $x^2 + x + 2$ ve $x^2 + 2x + 2$'yi verir. Sıfırlar $(-b \pm i)/2 = b \pm i$'dir, çünkü $\mathbb{F}_3$'te $1/2 = -1$ ve $2 = -1$'dir. Demek ki ikililer $\pm i$, $1 \pm i$ ve $2 \pm i$'dir. Bunlar $\mathbb{F}_9$'un $\mathbb{F}_3$ dışındaki $6$ elemanıdır.
:::

::: solution exr:mph-image-localization
@thm:lclz-prime-correspondence gereğince görüntü, $\mathfrak{p} \cap T = \varnothing$ olan $\mathfrak{p}$ asallarının kümesidir. Örnekte bunlar $(0)$, $(2)$ ve $(5)$'tir. $\operatorname{Spec}\mathbb{Z}$'nin $(0)$'ı içeren yerel kapalı bir alt kümesi boş olmayan bir açık kümedir, dolayısıyla sonsuzdur. Demek ki görüntü inşa edilebilir değildir.
:::

::: solution exr:mph-affine-source
1. @def:mph-affine tanımında $V = Y$ alın. O zaman $X = f^{-1}(Y)$ afindir.
2. İçerme afin ise $U$, 1. madde gereğince afindir. $U$ afin ise içerme afin şemaların bir morfizmasıdır ve böyle bir morfizma afindir.
3. $U \to X$ içermesi 2. madde gereğince afindir. $V$ afin açık kümesinin ters görüntüsü $U \cap V$'dir, dolayısıyla afindir.
:::

::: solution exr:mph-generic-open
$U$ açık ve boş olmayan bir küme olsun. $\eta \notin U$ ise $X \setminus U$ kapalı kümesi $\eta$'nın kapanışını, yani $X$'i içerir. Demek ki $U = \varnothing$'dir; bu bir çelişkidir. $\eta \in f(X')$ ise $f(X')$ boş olmayan her açık kümeyle kesişir, dolayısıyla yoğundur.

Tersi yanlıştır. $k$ bir cisim ve $X'$, $\mathbb{A}^1_k$'nin bütün $x$ kapalı noktaları için $\operatorname{Spec}\kappa(x)$ şemalarının ayrık birleşimi olsun. $X' \to \mathbb{A}^1_k$'nin görüntüsü bütün kapalı noktaların kümesidir. Sonsuzdur, dolayısıyla yoğundur, ama jenerik noktayı içermez.
:::

::: solution exr:mph-closed-immersion-finite
1. $f : X \to Y$ bir kapalı daldırma ve $V = \operatorname{Spec} A$, $Y$'nin bir afin açık kümesi olsun. @cor:fpr-closed-pieces gereğince bir $I$ ideali için $f^{-1}(V) = \operatorname{Spec} A/I$'dır. $A/I$ $A$-modülü $1$ ile üretilir.
2. Bir kapalı daldırma ile sonlu bir morfizmanın bileşkesidir ve sonlu morfizmalar bileşke altında korunur.
3. İçerme sonlu olsaydı $U$ görüntüsü @prop:mph-finite-closed gereğince kapalı olurdu. O zaman $Y$, boş olmayan $U$ ve $Y \setminus U$ açık kümelerinin ayrık birleşimi olurdu.
:::

::: solution exr:mph-bijective
1. $k[t]$ halkası $k[t^2, t^3]$ üzerinde $1$ ve $t$ ile üretilir, dolayısıyla morfizma sonludur. Sivri noktalı eğrinin normalleştirmesidir. $t = y/x$ olduğundan $D(x)$ üzerinde bir izomorfizmadır. $D(x)$'in dışındaki bir nokta için $x = 0$ ve o zaman $y^2 = 0$'dır, dolayısıyla nokta orijindir. Orijin üzerindeki lif $\operatorname{Spec} k[t]/(t^2, t^3)$, yani tek bir noktadır. Demek ki morfizma birebir örtendir. Bir izomorfizma değildir, çünkü $t \notin k[t^2, t^3]$'tür.
2. $k[t]$ halkasının $k[t^p]$ üzerindeki tabanı $1, t, \dots, t^{p - 1}$'dir. $P$, hedefin, kalan sınıfı cismi $\kappa$ ve koordinatı $a \in \kappa$ olan bir noktası olsun. Lif $\operatorname{Spec}\kappa[t]/(t^p - a)$'dır. $b^p = a$ olan bir $b$ elemanı içeren bir genişleme cisminde $t^p - a = (t - b)^p$'dir. Demek ki $t^p - a$'nın $\kappa$ üzerindeki bütün indirgenemez çarpanlarının sıfırı $b$'dir. Hepsi $b$'nin minimal polinomuna eşittir ve lif tek bir noktadır. Morfizma bir izomorfizma değildir, çünkü $t \notin k[t^p]$'dir.
:::

::: solution exr:mph-quasi-compact-base-change
1. $S'$'yü, $T_i$'nin görüntüsü $S$'nin bir $V_i$ afin açık kümesinde olacak biçimde $T_i$ afin açık kümeleriyle örtün. @thm:mph-affine-local teoreminin 1. maddesi gereğince her $T_i$'nin $X_{S'}$'deki ters görüntüsünün kuazi kompakt olması yeter. Bu ters görüntü $f^{-1}(V_i) \times_{V_i} T_i$'dir (@lem:fpr-open). $f^{-1}(V_i)$ kümesi kuazi kompakttır, dolayısıyla $U_1, \dots, U_n$ afin açık kümelerinin sonlu bir birleşimidir. O zaman ters görüntü $U_j \times_{V_i} T_i$ açık kümelerinin birleşimidir. Bunlar @lem:fpr-affine gereğince afindir, dolayısıyla sonlu birleşimleri kuazi kompakttır.
2. *Taban değişimi.* 1. maddedeki gibi ve @thm:mph-affine-local gereğince $S = \operatorname{Spec} A$ ve $S' = \operatorname{Spec} A'$ olduğunu varsayabiliriz. $X$, $U_i$ kümeleriyle bir afin açık örtüsü olan kuazi ayrılmış bir şema olsun. $U_i' = U_i \times_S S'$ kümeleri $X_{S'}$'nün bir afin açık örtüsüdür. $U_i' \cap U_j' = (U_i \cap U_j) \times_S S'$ kesişimi kuazi kompakttır, çünkü $U_i \cap U_j$ afin kümelerin sonlu bir birleşimidir. $X_{S'}$'nün herhangi iki kuazi kompakt açık kümesi $U_i'$'lerin sonlu bir birleşimindedir. Bu sonlu birleşim @lem:schm-qs-test gereğince kuazi ayrılmıştır. Demek ki kesişimleri kuazi kompakttır.

   *Bileşke.* $f : X \to Y$ ve $g : Y \to S$ kuazi ayrılmış ve $V$, $S$'nin bir afin açık kümesi olsun. $U$ ve $U'$, $X$'in, görüntüleri $V$'de olan afin açık kümeleri olsun. $U$ ve $U'$'yü daha küçük afin açık kümelerin sonlu birleşimleri olarak yazabiliriz. Demek ki $g^{-1}(V)$'nin $W$ ve $W'$ afin açık kümeleri için $f(U) \subseteq W$ ve $f(U') \subseteq W'$ olduğunu varsayabiliriz. $g^{-1}(V)$ kuazi ayrılmış olduğundan $W \cap W'$, $N_c$ afin açık kümelerinin sonlu bir birleşimidir. $U \to W$ morfizması afindir, dolayısıyla $U \cap f^{-1}(N_c)$ afindir, $U' \cap f^{-1}(N_c)$ de öyledir. İkisi de $f^{-1}(N_c)$ kuazi ayrılmış şemasındadır, dolayısıyla kesişimleri kuazi kompakttır. $U \cap U'$ kümesi bu kesişimlerin sonlu birleşimidir.
:::

::: solution exr:mph-pairwise-products
$P$, hedefin, $\kappa = \kappa(P)$'deki koordinatları $a, b, c$ olan bir noktası olsun. $\kappa$'nın bir genişleme cisminde $xy = a$, $xz = b$, $yz = c$'nin çözümlerini arıyoruz.

- $abc \ne 0$ ise $x$, bir genişleme cisminde $x^2 = ab/c$'nin bir sıfırı, $y = a/x$ ve $z = b/x$ olsun. O zaman $yz = ab/x^2 = c$'dir. Demek ki $P$ görüntüdedir.
- Tam olarak bir koordinat $0$ ise, örneğin $c = 0$ ise, $xy \ne 0$ ve $xz \ne 0$'dır. Demek ki $yz \ne 0$'dır; bu bir çelişkidir. $P$ görüntüde değildir.
- En az iki koordinat $0$ ise, örneğin $b = c = 0$ ise, $(x, y, z) = (a, 1, 0)$ alın. Demek ki $P$ görüntüdedir ve öteki durumlar benzerdir.

Hedefin $u, v, w$ koordinatları için görüntü $D(uvw) \cup V(u, v) \cup V(u, w) \cup V(v, w)$'dir: üç koordinat düzleminin dışındaki parça ve üç koordinat ekseni.

Yerel kapalı değildir. Yoğundur, dolayısıyla bu biçimdeki yerel kapalı bir küme, @ex:mph-opening örneğindeki gibi, açıktır. Ama $V(w)$ düzleminin jenerik noktası görüntüde değildir ve kapanışı, görüntüde olan orijini içerir. Demek ki tümleyen kapalı değildir.
:::

::: solution exr:mph-integral-not-finite-type
1. $L/\mathbb{Q}$ genişlemesi cebirseldir, dolayısıyla $L$, $\mathbb{Q}$ üzerinde tamdır. $L$ sonlu üreteçli bir $\mathbb{Q}$-cebiri olsaydı @thm:nlst-zariski gereğince $[L : \mathbb{Q}]$ sonlu olurdu. Ama $L$ sonsuz sayıda farklı $\mathbb{Q}(\sqrt{p})$ karesel cismi içerir ve sonlu ayrılabilir bir genişlemenin yalnızca sonlu sayıda ara cismi vardır.
2. $t_n = x^{1/2^n}$ yazın. $R$'nin her elemanı bir $k[t_n]$'dedir ve $t_n$, $T^{2^n} - x$ monik polinomunun bir sıfırıdır. Demek ki $R$, $k[x]$ üzerinde tamdır. Lif, $F = R/xR$'nin spektrumudur. $t_n$'lerin bütün sınıflarıyla üretilen $\mathfrak{m}$ idealinin bölüm halkası $k$'dir ve her $t_n$, $F$'de nilpotenttir. Demek ki $\mathfrak{m}$ biricik asal idealdir ve lif tek bir noktadır.

   $\mathfrak{m}$'nin sonlu üreteçli olduğunu varsayın. $t_n = t_{n + 1}^2$ olduğundan $\mathfrak{m} = (t_n)$ olan bir $n$ vardır. O zaman $R$'de $t_{n + 1} = t_nr + xs$'dir ve büyük bir $N$ için bütün terimler $k[t_N]$'dedir. Orada $t_n$ ve $x$, $t_N$'nin, $t_{n + 1}$'inkinden büyük üslü kuvvetleridir. Demek ki $t_{n + 1}$ tek terimlisi sağ tarafta ortaya çıkmaz; bu bir çelişkidir.
:::

::: solution exr:mph-normal-double-cover
1. $g$, $k(x)$'te bir kare ise kökü $k[x]$ üzerinde tamdır. Demek ki kök $k[x]$'tedir ve bunu dışlamıştık. Bu yüzden $y^2 - g$, $k(x)$ üzerinde indirgenemezdir ve $F = k(x)[y]/(y^2 - g)$, tabanı $1, y$ olan bir cisimdir. $A$ halkasının $k[x]$ üzerindeki tabanı $1, y$'dir, dolayısıyla $F$'nin bir alt halkasıdır. Kesirler cismi $F$'dir.
2. $q$ sabit olmamak üzere $q^2$, $g$'yi bölsün. $y/q$ elemanı $(y/q)^2 = g/q^2 \in k[x]$'i sağlar, dolayısıyla $A$ üzerinde tamdır. $A$'da değildir, çünkü $1/q$ koordinatı $k[x]$'te değildir.

   Şimdi böyle bir $q$ olmadığını varsayın. $u, v \in k(x)$ ile $w = u + vy$, $A$ üzerinde, dolayısıyla $k[x]$ üzerinde tam olsun. O zaman $w' = u - vy$ de, $y \mapsto -y$ otomorfizması gereğince, $k[x]$ üzerinde tamdır. Demek ki $w + w' = 2u$ ve $ww' = u^2 - v^2g$, $k(x)$'in, $k[x]$ üzerinde tam olan elemanlarıdır. Bunlar $k[x]$'tedir. $2 \ne 0$ olduğundan $u \in k[x]$ ve $v^2g \in k[x]$'tir. İndirgenemez bir $q$ polinomu $v$'nin paydasını bölüyorsa $q^2$, $g$'yi böler. Demek ki $v \in k[x]$ ve $w \in A$'dır.
3. $g = x^3$ için $x^2$ karesi $g$'yi böler, dolayısıyla sivri noktalı eğri @prop:mph-normal-affine gereğince normal değildir. Bir tek türlü çarpanlama bölgesi tam kapalıdır (@prop:intx-ufd-normal), dolayısıyla halka böyle bir bölge değildir. Çember için $g = 1 - x^2 = (1 - x)(1 + x)$'tir ve $2 \ne 0$ olduğundan iki çarpan ilişkili değildir. Demek ki çember normaldir.
:::

::: solution exr:mph-count-images
1. $p = 2, 3, 5, 7, 11, 13$ için ikililerin sayıları $3, 6, 18, 38, 102, 146$'dır.
2. $v = x(u + 1)$'dir. $(u - xy, v - x^2y - x)$'e uygulanan algoritma, $\mathbb{Q}$ üzerinde, birleşimi şu olan kümeleri verir:
   $$ D(v(u + 1)) \cup V(u, v) \cup V(u + 1, v) . $$
   Elle: $u + 1 \ne 0$ için $x = v/(u + 1)$'dir. $v \ne 0$ ise $y = u/x$'tir ve tek bir çözüm vardır. $v = 0$ ise $x = 0$'dır, dolayısıyla $u = 0$'dır ve $y$ serbesttir. $u = -1$ için $v = 0$ elde ederiz ve çözümler $xy = -1$ olan ikililerdir. Çözümü olan her durumda, koordinatları $\mathbb{F}_p$'de olan bir çözüm vardır. Bu, her $\mathbb{F}_p$ üzerinde geçerlidir, dolayısıyla parçaların $p$ modülünde indirgenmesi bütün $p$'ler için doğrudur ve ikililer görüntünün $\mathbb{F}_p$-noktalarıdır. Sayıları $(p - 1)^2 + 2 = p^2 - 2p + 3$'tür.
3. Görüntü, $\mathbb{F}_p$ üzerinde $p^2 - p + 1$ noktayla, yine $D(u) \cup V(u, v)$'dir. Tek sayı olan $p$ için programınız $p(p - 1)/2 + 1$ ikili, yani $p = 3, 5, 7, 11, 13$ için $4, 11, 22, 56, 79$ bulur. $u$, $\mathbb{F}_p$'de bir kare değilse $(u, v)$ üzerindeki lif, kalan sınıfı cismi $\mathbb{F}_{p^2}$ olan tek bir noktadır. Değerleri $\mathbb{F}_p$'de olan bir noktası yoktur. Bu, @pit:mph-rational-image tuzağıdır.
:::

::: solution exr:mph-lean
Mathlib'de sonlu bir morfizma tanım gereğince afindir. Öteki yön için, bir $U$ afin açık kümesi üzerindeki halka homomorfizması tam ve sonlu tiplidir, dolayısıyla sonludur. Mathlib'de aynı ifade `IsFinite.iff_isIntegralHom_and_locallyOfFiniteType` adıyla vardır.

```lean
import Mathlib.AlgebraicGeometry.Morphisms.Finite

open AlgebraicGeometry CategoryTheory

theorem isFinite_iff_isIntegralHom {X Y : Scheme} (f : X ⟶ Y) :
    IsFinite f ↔ IsIntegralHom f ∧ LocallyOfFiniteType f := by
  constructor
  · exact fun _ ↦ ⟨inferInstance, inferInstance⟩
  · intro ⟨_, _⟩
    refine ⟨fun U hU ↦ RingHom.finite_iff_isIntegral_and_finiteType.mpr
      ⟨f.isIntegral_app U hU, ?_⟩⟩
    simpa [Scheme.Hom.app_eq_appLE] using f.finiteType_appLE hU (hU.preimage f) le_rfl
```
:::

::: hint exr:mph-normal-not-geometric
2\. madde için, $u, v \in k(y)$ ile $u + vx$, $k[y]$ üzerinde tam olsun. $u^2 - v^2(y^3 + a)$ normuna bakın. $v$'nin bir paydası varsa $y^3 + a$, indirgenemez bir $q$ polinomu için $q^2$ modülünde bir karedir. Türevini alın.
:::

::: solution exr:mph-normal-not-geometric
1. *$k$ üzerinde.* $g = x^p - a$ olsun. $K$ üzerinde $(x - \alpha)^p$'dir. $0 < i < p$ olmak üzere, $g$'nin $k$ üzerinde derecesi $i$ olan monik bir çarpanı $(x - \alpha)^i$ olurdu. Onun $x^{i - 1}$ katsayısı $-i\alpha$'dır, dolayısıyla $\alpha \in k$'dir; bu bir çelişkidir. Demek ki $g$ indirgenemezdir. @exr:mph-normal-double-cover gereğince $X$ şeması normaldir.

   *$K$ üzerinde.* Halka $K[x, y]/(y^2 - (x - \alpha)^p)$'dir. $p$ tek sayı olduğundan $(x - \alpha)^p$ bir kare değildir. Demek ki halka bir tamlık bölgesidir ve $X_K$ bir tamlık şemasıdır. $p \ge 3$ olduğundan $(x - \alpha)^2$ karesi $(x - \alpha)^p$'yi böler ve $X_K$ normal değildir.
2. *$k$ üzerinde.* $h = y^3 + a$ polinomunun derecesi tek sayıdır, dolayısıyla $k(y)$'de bir kare değildir. @exr:mph-normal-double-cover çözümündeki gibi $A = k[x, y]/(x^2 - h)$, $k[y]$ üzerindeki tabanı $1, x$ olan bir tamlık bölgesidir ve bu, kesirler cisminin $k(y)$ üzerindeki bir tabanıdır. $u, v \in k(y)$ ile $w = u + vx$, $k[y]$ üzerinde tam olsun. $2 = 0$ olduğundan $w^2 = u^2 + v^2h$, $k(y)$'nin, $k[y]$ üzerinde tam olan bir elemanıdır, dolayısıyla $k[y]$'dedir. Ortak çarpanı olmayan $u_1, v_1, d \in k[y]$ ile $u = u_1/d$ ve $v = v_1/d$ yazın. İndirgenemez bir $q$'nun $d$'yi böldüğünü varsayın. O zaman $q^2$, $u_1^2 + v_1^2h$'yi böler. $q$, $v_1$'i bölüyorsa $u_1$'i böler; bu bir çelişkidir. Demek ki $v_1$'in $q^2$ modülünde bir tersi vardır ve $r, s \in k[y]$ ile $h = s^2 + q^2r$'dir. Karakteristik $2$'de bir karenin türevi $0$'dır. Demek ki bu denklemin türevi $3y^2 = y^2 = q^2r'$'dür ve $q = y$ alabiliriz. $y = 0$ için $h = s^2 + y^2r$ denklemi $a = s(0)^2$ verir. Bu bir çelişkidir, çünkü $a$, $k$'de bir kare değildir. Demek ki $d$ sabittir ve $w \in A$'dır.

   *$K$ üzerinde.* Denklem $(x + \alpha)^2 = y^3$, yani sivri noktalı bir eğridir. @ex:mph-cusp-node gereğince bir tamlık şemasıdır ve normal değildir.
:::

::: solution exr:mph-specialization
1. $C$ kümesi, $U_i$ açık ve $Z_i$ kapalı olmak üzere boş olmayan $U_i \cap Z_i$ kümelerinin sonlu bir birleşimidir. $Z_i$ uzayının sonlu sayıda indirgenemez bileşeni vardır, dolayısıyla her $Z_i$'nin indirgenemez olduğunu varsayabiliriz. $z_i$ onun jenerik noktası olsun. $Z_i$'nin boş olmayan $U_i \cap Z_i$ açık alt kümesi $z_i$'yi içerir. Demek ki $z_i \in C$ ve $Z_i = \overline{\{z_i\}} \subseteq C$'dir. Bu yüzden $C$, $Z_i$ kapalı kümelerinin sonlu birleşimidir.
2. Kapalı bir küme, noktalarının her birinin kapanışını içerir. Öteki yön için, $f(X)$ @thm:mph-chevalley gereğince inşa edilebilirdir. 1\. maddeyi kullanın.
3. Bütün kapalı noktaların kümesini alın. Her $x$ noktasının $\{x\}$ kapanışını içerir. $k[t]$ polinom halkasında, Euclid'in akıl yürütmesi gereğince, sonsuz sayıda monik indirgenemez polinom vardır. Demek ki küme sonsuzdur ve kapanışı bütün doğrudur. Jenerik nokta eksiktir.
:::

::: solution exr:mph-dimension-closed-point
1. @thm:kpit-polynomial gereğince $\dim\mathbb{Z}_{(p)}[x] = \dim\mathbb{Z}_{(p)} + 1 = 2$'dir. $(px - 1)$ ile bölüm halkası $\mathbb{Z}_{(p)}[1/p] = \mathbb{Q}$, yani bir cisimdir. Demek ki $x_0$ kapalıdır. @prop:kpit-principal-prime gereğince $(px - 1)$ asal idealinin yüksekliği $1$'dir ve bu, yerel halkanın boyutudur.
2. Bölüm halkası $\mathbb{F}_p$ olan $x_1 = (p, x)$'i alın. $(0) \subset (p) \subset (p, x)$ zincirinin iki adımı vardır.
3. Her iki durumda $\dim Z = 0$'dır ve @prop:mph-dimension-local gereğince $\operatorname{codim}(Z, X)$, $1$ ve $2$'dir. $X$ şeması indirgenemezdir, ama bir cisim üzerinde sonlu tipli değildir.
:::

::: solution exr:mph-finitely-many-points
1. $q = p^n$ olsun ve $x$, $\kappa(x)$'te $q$ eleman olan bir kapalı nokta olsun. O zaman $\kappa(x)$'te $p = 0$'dır. Demek ki $x$, $\mathbb{F}_p$ üzerinde sonlu tipli bir şema olan $X_p$ lifindedir ve orada derecesi $n$ olan bir kapalı noktadır. @prop:mph-count gereğince bunlardan sonlu sayıda vardır.
2. @prop:mph-count ispatı gereğince böyle her nokta $X_p(\mathbb{F}_q)$'nun $n$ elemanına aittir ve farklı noktaların elemanları farklıdır. $X_p(\mathbb{F}_q)$'nun bir elemanı $\mathbb{F}_q^m$'de bir vektördür. Demek ki noktaların sayısının $n$ katı en çok $q^m$'dir.
3. $q = p$ için sayı $p$'dir. Demek ki $q = 2, 3, 5, 7$ için $2, 3, 5, 7$'dir. $q = 4, 8$ için $\mathbb{F}_2$ üzerindeki doğrunun $N_2 = 1$ ve $N_3 = 2$ sayılarıdır. $q = 9$ için $\mathbb{F}_3$ üzerindeki doğrunun $N_2 = 3$ sayısıdır.
:::

::: solution exr:mph-ax
1. *Afin durum.* $X = \operatorname{Spec} k[x_1, \dots, x_n]/(g_1, \dots, g_r)$ olsun ve $f$, $x_i \mapsto P_i$ ile verilsin. $g_l(P_1, \dots, P_n) = \sum_m c_{lm}g_m$ olan $c_{lm}$ polinomları vardır. $A$, $g_l$, $P_i$ ve $c_{lm}$'lerin bütün katsayılarıyla üretilen halka olsun. O zaman $X_0 = \operatorname{Spec} A[x_1, \dots, x_n]/(g_1, \dots, g_r)$ ve $x_i \mapsto P_i$ özelliği taşır.

   *Genel durum.* $X$ şeması sonlu sayıda afin şemadan yapıştırılır. Her kesişim, her iki parçada da temel açık küme olan kümelerin sonlu bir birleşimidir ve $f$, afin parçalara giden sonlu sayıda temel açık küme üzerinde verilir. Demek ki $X$ ve $f$, $k$ üzerinde sonlu sayıda polinomla ve bunlar arasındaki sonlu sayıda özdeşlikle betimlenir. Özdeşlikler, yapıştırma dönüşümlerinin birbirinin tersi olduğunu ve koçevrim koşulunu sağladığını söyler. Ayrıca belirli fonksiyonların birim ideali ürettiğini ve $f$'nin parçalarının uyuştuğunu söyler. Polinomların ve özdeşliklerin bütün katsayılarıyla üretilen $A$ halkasını alın. $A$ üzerinde aynı veri $X_0$ ve $f_0$'ı verir. Grothendieck bunu genel olarak [@grothendieck1966] kaynağının Kısım 8'inde yapar.
2. $k$, $\mathbb{F}_p$'nin bir cebirsel kapanışı olsun. $A$ halkası $\mathbb{F}_p$ üzerinde sonlu sayıda cebirsel elemanla üretilir, dolayısıyla sonlu bir $\mathbb{F}_q$ cismidir. $X_0$'ın $k$ değerli bir noktası bir afin açık kümededir ve sonlu sayıda koordinatı vardır. Demek ki $X(k)$, $E_n = X_0(\mathbb{F}_{q^{n!}})$ sonlu kümelerinin birleşimidir ve $E_n \subseteq E_{n + 1}$'dir. $f$ dönüşümü $E_n$'yi $E_n$'ye gönderir ve kapalı noktaların kümesi olan $X(k)$ üzerinde birebirdir. Sonlu bir kümenin kendisine giden birebir bir dönüşümü örtendir. Demek ki $X$'in bütün kapalı noktaları $f(X)$'tedir.

   $f(X)$'in tümleyeni inşa edilebilirdir (@thm:mph-chevalley). Boş değilse boş olmayan yerel kapalı bir küme içerir ve @prop:mph-closed-points gereğince bir kapalı nokta içerir. Bu bir çelişkidir.
3. Buradaki bütün şemalar, Hilbert taban teoremi gereğince Noether olan $A$ üzerinde sonlu tiplidir. Köşegenin görüntüsü @thm:mph-chevalley gereğince $E$'de inşa edilebilirdir, $C$ tümleyeni de öyledir. $\eta$, $\operatorname{Spec} A$'nın jenerik noktası olsun. $C$'nin $\eta$ üzerinde bir $c$ noktası olduğunu varsayın. $E$'nin $k$'ye $E_k$ taban değişimi $X \times_{f, X, f} X$'tir ve $E_k \to E_\eta$, @prop:fpr-points gereğince örtendir. Demek ki $C$'nin $E_k$'deki $C_k$ ters görüntüsü inşa edilebilirdir ve boş değildir. 2. maddedeki gibi $E_k$'nin bir kapalı noktasını içerir. Bu, $f(x) = f(x')$ olan, $X$'in kapalı noktalarının bir $(x, x')$ ikilisidir. $f$ birebir olduğundan $x = x'$'dür. Demek ki ikili $X$'in köşegeninin görüntüsündedir ve $E$'deki görüntüsü $X_0$'ın köşegeninin görüntüsündedir. Bu, $C$'nin seçimiyle çelişir.
4. $D = X_0 \setminus f_0(X_0)$ olsun; bu, inşa edilebilir bir kümedir. $f$, $f_0$'ın taban değişimi olduğundan ve örten olmadığından $f_0$ morfizması $\eta$ üzerinde örten değildir (@exr:fpr-surjective). Demek ki $D$'nin $\eta$ üzerinde bir noktası vardır. $C$ ve $D$'nin $\operatorname{Spec} A$'daki görüntüleri inşa edilebilirdir. Birincisi $\eta$'yı içermez, ikincisi içerir. @cor:mph-generic-image ispatındaki gibi, $\operatorname{Spec} A$'nın, üzerinde $C$'nin boş olduğu ve $D$'nin her lifte bir noktası olduğu, boş olmayan bir $V$ açık kümesi vardır. @prop:mph-closed-points gereğince $V$, $\operatorname{Spec} A$'nın bir $s$ kapalı noktasını içerir ve $\kappa(s)$ sonlu bir cisimdir. $\overline{\kappa}$ onun bir cebirsel kapanışı ve $\bar f : \overline{X} \to \overline{X}$, $f_0$'ın $\overline{\kappa}$'ya taban değişimi olsun.

   $\bar f$ morfizması kapalı noktalar üzerinde birebirdir. Çünkü $\bar f(x) = \bar f(x')$ olsun. $(x, x')$ ikilisi bir $\operatorname{Spec}\overline{\kappa} \to E$ morfizmasıdır ve noktası $s$ üzerindedir. Demek ki bu nokta, bir $z \in X_0$ noktasının köşegen altındaki $e$ görüntüsüdür. $E \to X_0$ izdüşümlerinin ikisinin de köşegenle bileşkesi birim morfizmadır. Demek ki $\kappa(z) \to \kappa(e)$ homomorfizmalarının ikisi de aynı $\kappa(e) \to \kappa(z)$ homomorfizmasının tersidir ve eşittirler. Bu, $x = x'$ demektir. 2\. madde yalnızca dönüşümün kapalı noktalar üzerinde birebir olduğunu kullanır, dolayısıyla $\bar f$ örtendir. Ama $D$'nin $s$ üzerinde bir noktası vardır; bu, $X_0$'ın lifinin, $f_0$'ın görüntüsünde olmayan bir noktasıdır. $\overline{X}$'in onun üzerindeki bir noktası $\bar f$'nin görüntüsünde değildir. Bu bir çelişkidir.

Tersi yanlıştır. Doğrunun $t \mapsto t^2 - t$ morfizması örtendir ve $0$ ile $1$'i $0$'a gönderir.
:::
