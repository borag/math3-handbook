---
title: "Çözümler"
source: content/G13-schemes/10-smooth-morphisms/solutions.md
source_hash: "b7e04105"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smo-opening
1. $f(1 + \varepsilon) = (1 + 4\varepsilon) + (1 + \varepsilon) = 2 + 5\varepsilon$. Demek ki $\mathbb{Z}/6$'da $f'(1) = 5$'tir.
2. Bütün $u$'lar için, çünkü $(a + u\varepsilon)^p = a^p + pa^{p - 1}u\varepsilon = a^p$'dir.
3. $xy$'nin türevleri $y$ ve $x$'tir. $(0, 0)$'da her vektör bir teğet vektördür. $(1, 0)$'da koşul $v = 0$'dır, dolayısıyla teğet vektörler $(u, 0)$'lardır.
4. Hayır. $x^5 - x$'in türevi $5x^4 - 1 = -1$'dir. Türev, $\mathbb{F}_5$ üzerindeki fonksiyona değil, polinoma aittir.
:::

::: answer chk:smo-kaehler
1. $B = A/I$ için bütün $db$'ler $0$'dır, çünkü her $b$, $A$'dan gelir. $B = A[x]/(x^2 - x)$ için bağıntı $(2x - 1)\,dx = 0$'dır. $(2x - 1)^2 = 4(x^2 - x) + 1 = 1$ olduğundan çarpan tersinirdir. Demek ki iki durumda da $\Omega_{B/A} = 0$'dır.
2. $\omega = x\,dy = -y\,dx$ alın. O zaman $x\omega = -xy\,dx = 0$ ve $y\omega = xy\,dy = 0$'dır. $\omega = 0$ ise bir $c \in B$ için $(0, x) = c\,(y, x)$'tir. $cy = 0$'dan $c \in (x)$, $cx = x$'ten $c - 1 \in (y)$ elde ederiz. O zaman $1 \in (x, y)$'dir, bu ise yanlıştır.
3. Çarpım kuralı $d(b^p) = pb^{p - 1}\,db = 0$'ı verir.
4. $y + x = 2x + (y - x)$ olduğundan $\delta(x^2) = y^2 - x^2 = (y - x)(y + x) \equiv 2x\,(y - x)$'tir. Demek ki $d(x^2) = 2x\,dx$'tir.
:::

::: answer chk:smo-sequences
1. $C = \mathbb{Z}[x, y]$ ile dizi $0 \to C\,dx \to C\,dx \oplus C\,dy \to C\,dy \to 0$'dır. Tamdır ve parçalanır.
2. Burada $J/J^2 = k \cdot x$, $C \otimes_B \Omega_{B/A} = k\,dx$ ve $\Omega_{k/k} = 0$'dır. $\beta$ dönüşümü $x$'i $dx$'e gönderir ve bir izomorfizmadır. $s$ dönüşümü $k \to k[x]/(x^2)$ içermesidir.
3. Halkaların bir $\mathbb{F}_p \to \mathbb{Z}/p^2$ homomorfizması $p = 0$'ı $p \neq 0$'a gönderirdi, dolayısıyla böyle bir homomorfizma yoktur. $\beta$ dönüşümü $(p)/(p^2) \cong \mathbb{F}_p$'den $\mathbb{F}_p \otimes \Omega_{\mathbb{Z}/\mathbb{Z}} = 0$'a gider. Teoremin söylediği gibi birebir değildir.
4. $\Omega_{B/k} = B\,dx/(nx^{n - 1}dx)$'tir. $n = 1$ için bu $0$'dır ve $B = k$ üzerinde rankı $1$ olan bir serbest modül değildir. $n \ge 2$ için $x^{n - 1} \neq 0$'dır. Demek ki $\Omega_{B/k}$, ancak ve ancak $k$'de $n = 0$ ise rankı $1$ olan bir serbest modüldür. Bütün durumlarda yanıt şudur: $n$'yi bölen karakteristikler.
:::

::: answer chk:smo-fields
1. Bir taban $dx$'tir ve $y^2 = x^3 - x$, $dy = \frac{3x^2 - 1}{2y}\,dx$'i verir.
2. $\mathbb{F}_p$ için $ds$, $dt$ tabanıyla $2$'dir. $\mathbb{F}_p(s)$ için $dt$ tabanıyla $1$'dir. $\mathbb{F}_p(s^p, t^p)$ için $2$'dir: @eq:smo-first gereğince $\Omega_{K/\mathbb{F}_p}$'nin yalnızca $d(s^p) = 0$ ve $d(t^p) = 0$'a göre bölümünü alırız.
3. $g'(\theta) \neq 0$'ı kullanır. Ayrılabilir olmayan bir $\theta$ için bu $0$'dır ve o zaman $L$'nin bir türetmesinin hiç genişlemesi olmayabilir ya da birden çok genişlemesi olabilir.
:::

::: answer chk:smo-sheaf
1. İki durumda da $0$'dır. Bir açık daldırma için köşegen bir izomorfizmadır ve ideali $0$'dır. Bir kapalı daldırma için, $B'$'nün $B$ bölüm halkası için $\Omega_{B/B'} = 0$'dır.
2. $\theta(dt) = (-x_1/x_0^2, 1/x_0) = x_0^{-2}(-x_1, x_0)$'dır. Demek ki $\Omega_{P/A} \cong \mathcal{O}(-2)$ altında $\theta$ dönüşümü $h \mapsto (-x_1h, x_0h)$'dir. $\theta(ds) = -x_1^{-2}(-x_1, x_0)$ olduğundan aynı formül $U_1$ üzerinde de geçerlidir.
3. $p : X \to Y$ izdüşümü $p^\ast\Omega_{Y/S} \to \Omega_{X/S}$'yi verir. @prop:smo-sheaf-rules önermesinin 1. ve 3. maddeleri gereğince koçekirdek $\Omega_{X/Y} \cong q^\ast\Omega_{Z/S}$'dir.
4. $k$ üzerindeki $(x, y)/(x, y)^2$ vektör uzayıdır; boyutu $2$, tabanı $x$, $y$'dir.
:::

::: answer chk:smo-smooth
1. Ancak ve ancak $2$'nin tersinir olduğu $A$ halkaları için. $2$ tersinir ise $2x$ türevi $B$'de tersinirdir, çünkü $(2x)^2 = 8$'dir. $2$ tersinir değilse $A$'nın bir $\mathfrak{p}$ asalı için $2 \in \mathfrak{p}$'dir. $\mathfrak{p}$ üzerindeki lif, $\kappa$'nın karakteristiği $2$ olmak üzere, $\operatorname{Spec}\kappa[x]/(x^2)$'dir. Boyutu $0$'dır ve $\Omega$'nın rankı $1$'dir. Demek ki $\kappa$ üzerinde pürüzsüz değildir (@thm:smo-regular). Üç halkadan yalnızca $\mathbb{Z}[1/2]$ işler.
2. $\operatorname{Spec} A$ üzerinde $n = 2$ ve $r = 1$ ile $A[x, y]/(xy - 1)$'i alın. $\partial/\partial y = x$ türevi tersinirdir. Göreli boyut $1$'dir.
3. Tam olarak $x \neq 0$ olduğu yerde. $B = k[x][y]/(xy)$ ve $\Omega_{B/k[x]} = B\,dy/(x\,dy)$'dir. $x \neq 0$ için izdüşüm bir açık daldırmadır. $x = 0$ için $\Omega$'nın lifinin boyutu $1$'dir. İzdüşümün $x = 0$ olan bir kapalı noktada pürüzsüz olduğunu varsayın. Bu noktanın yakınında düğüm, $k[x]$ üzerinde $n$ değişkenli $n - 1$ denklemle verilir. @thm:kpit-height gereğince yerel halkasının boyutu en az $(n + 1) - (n - 1) = 2$'dir. Ama düğümün boyutu $1$'dir. Pürüzsüz noktalar bir açık küme oluşturur, dolayısıyla $x = 0$ olan hiçbiri yoktur.
4. Evet. $S = \mathbb{A}^1_k$'yi ve $\mathbb{G}_m \subset S$'ye izdüşümle $X = \mathbb{A}^d \times \mathbb{G}_m$'yi alın ve $S'$ orijin olsun. Boş şema her $d$ için göreli boyutu $d$ olan pürüzsüz bir şemadır, çünkü test edilecek nokta yoktur.
:::

::: answer chk:smo-regular
1. İkisi de değildir. $\mathbb{Z}[x]$'te $\mathfrak{n} = (2, x - 1)$ olsun. O zaman $x^2 - 5 = (x - 1)^2 + 2(x - 1) - 4 \in \mathfrak{n}^2$'dir. $\mathbb{Z}[x]_{\mathfrak{n}}$ halkası düzenlidir, dolayısıyla @cor:rlr-hypersurface gereğince bölüm halkası düzenli değildir. $2$ üzerindeki lif $\operatorname{Spec}\mathbb{F}_2[x]/(x - 1)^2$'dir. İndirgenmiş değildir, dolayısıyla @thm:smo-regular teoreminin 2. maddesi gereğince $\mathbb{F}_2$ üzerinde pürüzsüz değildir.
2. Bütün yerel halkalar düzenlidir, dolayısıyla tamlık bölgeleridir (@thm:rlr-domain). Nilpotent bir fonksiyon her yerel halkada $0$'dır, dolayısıyla $X$ indirgenmiştir. İki indirgenemez bileşen $x$'te kesişiyorsa $\mathcal{O}_{X,x}$'in iki minimal asalı vardır. Bir tamlık bölgesinde bu olanaksızdır. Noether bir $X$'in sonlu sayıda bileşeni vardır ve burada bunlar ayrık ve kapalıdır. Demek ki bağlantılı bir $X$'in yalnız bir bileşeni vardır ve $X$ bir tamlık şemasıdır (@prop:schm-integral).
3. Karakteristik $2$'de $f = y^2 - x^3 - tx$ için türevler $\partial f/\partial y = 0$ ve $\partial f/\partial x = x^2 + t$'dir. $x^2 = t$ için sıfır olurlar. O zaman $y^2 = x(x^2 + t) = 0$, dolayısıyla $y = 0$'dır. Bu, maksimal ideali $\mathfrak{m} = (x^2 + t, y)$ ve kalan sınıfı cismi $k(\sqrt{t})$ olan tek bir $z$ kapalı noktasıdır. Düzlemin yerel halkasında $x$ tersinirdir ve $f = y^2 - x(x^2 + t)$, $\mathfrak{m}^2$'de değildir. Demek ki eğri $z$'de düzenlidir (@cor:rlr-hypersurface).
4. $\kappa = k(t^{1/p})$ kalan sınıfı cismi $k$ üzerinde ayrılabilir değildir. Demek ki $\Omega_{\kappa/k}$'nin boyutu $1$'dir ve $\operatorname{trdeg}_k\kappa = 0$'dır.
:::

::: answer chk:smo-etale
1. Türev $3(x^2 - 1)$'dir. Demek ki $x = 1$ ve $x = -1$ dışında étaledir. Bu noktaların görüntüleri $-2$ ve $2$'dir.
2. Birincisi étaledir, çünkü türev $-1$'dir. İkincisi için türev $0$'dır ve $x^p - 1 = (x - 1)^p$'dir. Étale değildir.
3. $x^2 - x + 5$ modülünde $(2x - 1)^2 = 4(x^2 - x) + 1 = -19$'dur. Demek ki $2x - 1$ türevi ancak ve ancak $p \neq 19$ ise tersinirdir.
4. $dy = -x^{-2}\,dx$ olduğundan $xy = 1$'de $x$'i alın. Orijini çıkarılmış düzlemde $x$ ve $y$'yi alın: $\mathbb{A}^2_k$'ye içerme bir açık daldırmadır.
:::

::: answer chk:smo-lifting
1. $3$ modülünde $4$ çözüm vardır: $(0, \pm 1)$ ve $(\pm 1, 0)$. $3$'ten $9$'a ve $9$'dan $27$'ye her adım sayıyı $3$ ile çarpar. Demek ki $36$ elde ederiz.
2. Hayır, $8$ modülündeki kareler $0$, $1$ ve $4$'tür. $2x$ türevi $2$ modülünde $0$'dır. Demek ki $\operatorname{Spec}\mathbb{Z}_2[x]/(x^2 - 5)$, kapalı lifin noktasında $\mathbb{Z}_2$ üzerinde pürüzsüz değildir.
3. $X$, $S$'nin bir açık alt şeması olsun. Bir kaldırma, verilen $T \to S$ morfizmasının $X$ üzerinden bir çarpanlanmasıdır. $T$'nin noktaları $T_0$'ınkilerdir ve $X$'in içine giderler. Demek ki yalnız bir çarpanlanma vardır ve bir açık daldırma étaledir.
4. $R = k[t]/(t^3)$, $I = (t^2)$ olsun ve $T_0$, düğüme $x \mapsto t$, $y \mapsto t$ ile gitsin. $R/I$'da $t^2 = 0$ olduğundan buna izin vardır. Bir kaldırma, $a, b \in k$ ile, $x$'i $t + at^2$'ye ve $y$'yi $t + bt^2$'ye gönderir. $R$'de çarpım $t^2 \neq 0$'dır. Demek ki kaldırma yoktur. $T$'nin tek bir noktası olduğundan bu noktanın yakınında kaldırma yoktur.
:::

::: answer chk:smo-canonical
1. Bir açık küme üzerinde $e_1, e_2$, $\mathcal{E}$'nin, $l$ ise $\mathcal{L}$'nin bir tabanı olsun. $(e_1 \otimes l) \wedge (e_2 \otimes l)$'yi $(e_1 \wedge e_2) \otimes (l \otimes l)$'ye gönderin. $l$'nin yerine $ul$ gelirse iki taraf da $u^2$ ile çarpılır. $e_i$'ler bir matrisle değişirse iki taraf da onun determinantıyla çarpılır. Demek ki dönüşümler yapışır.
2. $\omega_Y \cong \mathcal{O}(d - 5)|_Y$'dir ve bu $d = 5$ için aşikârdır. Başka $d$'ler için aşikâr değildir. Bunu görmek için $m = d - 5 \neq 0$ olsun ve $\mathcal{O}(m)|_Y \cong \mathcal{O}_Y$ olduğunu varsayın. $k$'yi cebirsel kapalı ve, dual de aşikâr olduğundan, $m > 0$ alabiliriz. $x_i^m$ kesitleri $Y$ üzerinde fonksiyonlar olur. Bir $Y'$ bağlantılı bileşeni üzerinde bunlar $c_i$ sabitleridir (@prop:vlc-constants). Demek ki $Y'$ üzerinde $c_ix_j^m = c_jx_i^m$'dir ve $c_i$'lerin en az biri $0$'dan farklıdır. Bu yüzden $Y'$ sonludur. Ama boyutu $3$'tür.
3. Sonuç, $n = 2$ ve $d = 1$ ile $\mathcal{O}(-2)|_Y$'yi verir. Doğru $\mathbb{P}^1_k$'ye izomorftur ve $\omega_{\mathbb{P}^1_k} \cong \mathcal{O}(-2)$'dir.
4. Türevler $3x_i^2$'dir. $\mathbb{F}_2$ ve $\mathbb{F}_5$ üzerinde ortak sıfırları yoktur ve eğri pürüzsüzdür. $\mathbb{F}_3$ üzerinde form $(x_0 + x_1 + x_2)^3$'tür ve eğri pürüzsüz değildir.
:::

::: answer chk:smo-link-g4
1. Evet, çünkü orada $(2x, 2y)$ türevi $(2, 2i) \neq 0$'dır. Değer $1 + i^2 = 0$'dır. Lif $x^2 + y^2 = (x + iy)(x - iy) = 0$'dır. Bu, iki doğrunun birleşimidir ve nokta bunlardan birinin üzerindedir.
2. Hayır. $3x^2$ türevi $0$'da $0$'dır, dolayısıyla $\Omega$'nın lifinin boyutu orada $1$'dir. Gerçek noktalar üzerindeki bir homeomorfizma bu konuda hiçbir şey söylemez.
:::

::: answer chk:smo-computing
1. $y^2 - x^3 - 1$'in türevleri $2y$ ve $-3x^2$'dir. $p \ge 5$ için ortak bir sıfırda $x = y = 0$'dır ve bu nokta eğrinin üzerinde değildir. $p = 2$ için $(0, 1)$ noktası tekildir. $p = 3$ için $(-1, 0)$ noktası tekildir. Demek ki kötü asallar $2$ ve $3$'tür.
2. Burada $e = 1$ ve $\partial g/\partial y = 1$'dir. Demek ki $R_1 = 1$ ve $N = 1$'dir ve kötü asal yoktur.
3. Afin düzlemde eğri üzerinde $2x = 2y = 0$ yalnızca $p = 2$ için olanaklıdır; orada denklem $(x + y + 1)^2 = 0$'dır. Demek ki $2$ biricik kötü asaldır. $x^2 + y^2 = z^2$ kapanışı için $2x$, $2y$, $-2z$ türevlerinin, $p$ tek sayı ise, ortak sıfırı yoktur. Demek ki yanıt yine $2$'dir.
4. $16Y^2 = 16X^3 - X$ elde ederiz. $\mathbb{F}_2$ üzerinde bu, pürüzsüz olan $X = 0$ doğrusudur. Projektif kapanış $16Y^2Z = 16X^3 - XZ^2$'dir ve $\mathbb{F}_2$ üzerinde $XZ^2 = 0$'dır. Bu tekildir: $Z = 0$ doğrusu iki kez geçer. Demek ki afin parça bir kötü asalı gizleyebilir. Son soru, projektif eğrinin bütün kübik denklemleri hakkındadır. Bir “hayır” için, her denklemden hesaplayabileceğiniz, kötü asalları içeren ve koordinatların bir değişiminde denetimli bir biçimde değişen bir sayıya ihtiyacınız vardır. Kübik denklemler için diskriminantın bu özelliği vardır. Eliptik eğriler teorisi, yanıtın “hayır” olduğunu bu yolla gösterir. Bunu burada ispatlamıyoruz.
:::

## Alıştırmalar

::: solution exr:smo-seven
@eq:smo-dual gereğince $(a + \varepsilon)^7 = a^7 + 7a^6\varepsilon = a^7$'dir ve Fermat teoremi gereğince $a^7 = a$'dır. Demek ki $x^7$'nin her $a$'daki değeri $a$, türevi $0$'dır. $x^7 - x$ için $a - (a + \varepsilon) = 6\varepsilon$ elde ederiz, dolayısıyla değer $0$, türev $-1$'dir.

$x \mapsto f(x)$ morfizması $\operatorname{Spec}\mathbb{F}_7[t][x]/(f(x) - t) \to \operatorname{Spec}\mathbb{F}_7[t]$'dir. $f = x^7$ için bağıntı $0 \cdot dx = 0$'dır. Demek ki $\Omega$ rankı $1$ olan bir serbest modüldür ve morfizma hiçbir noktada étale değildir. $f = x^7 - x$ için türev tersinir olan $-1$'dir ve morfizma her noktada étaledir.
:::

::: solution exr:smo-double-point
@prop:smo-jacobian gereğince $\Omega_{B/k} = B\,dx/(2x\,dx)$'tir. Karakteristik $2$'de bağıntı $0$'dır, dolayısıyla $\Omega_{B/k} = B\,dx$ rankı $1$, $k$ üzerindeki boyutu $2$ olan bir serbest modüldür. Karakteristik $3$'te $2$ sayısı tersinirdir, dolayısıyla $x\,dx = 0$'dır. Modül $k\,dx$'tir ve boyutu $1$'dir. Aynısı $2$'den farklı her karakteristikte geçerlidir. Sonlu ranklı bir serbest $B$-modülünün $k$ üzerindeki boyutu çift sayıdır, dolayısıyla $\Omega_{B/k}$ yalnızca karakteristik $2$'de serbesttir.
:::

::: solution exr:smo-nodal-five
$g = y^2 - x^3 - x^2$ olsun. Türevler $2y$ ve $-3x^2 - 2x = -x(3x + 2)$'dir. @thm:smo-regular gereğince $X$, tam olarak $X$ üzerindeki ortak sıfırlarda pürüzsüz değildir. Bunlarda $y = 0$'dır ve $x = 0$ ya da $3x = -2 = 3$, yani $x = 1$'dir. $(1, 0)$'da $g = -2 \neq 0$'dır. Demek ki biricik nokta $(0, 0)$'dır.

$(0, 0)$'da bütün $(u, v)$ vektörleri teğet vektördür. $(-1, 0)$'da $\partial g/\partial x = -3 + 2 = -1$'dir, dolayısıyla koşul $u = 0$'dır. Teğet vektörler $(0, v)$'lerdir.
:::

::: solution exr:smo-cubic-quintic
1. $n = 2$ ile @cor:smo-hypersurface gereğince $\mathcal{O}(d - 3)|_Y$ elde ederiz. Bu, kübik için $\mathcal{O}_Y$, derecesi beş olan eğri için $\mathcal{O}(2)|_Y$'dir.
2. Türevler $5x_i^4$'tür. $p \neq 5$ için $\mathbb{P}^2$'de ortak sıfırları yoktur, dolayısıyla eğri $\mathbb{F}_p$ üzerinde pürüzsüzdür. $p = 5$ için form $(x_0 + x_1 + x_2)^5$'tir. Eğri indirgenmiş değildir, dolayısıyla pürüzsüz değildir (@thm:smo-regular). Yanıt şudur: bütün $p \neq 5$'ler.
:::

::: solution exr:smo-quadratic-rings
1. $B = \mathbb{Z}[x]/(x^2 - d)$'dir, dolayısıyla $\Omega_{B/\mathbb{Z}} \cong B/(2\sqrt{d})$'dir. İdealin elemanları $2\sqrt{d}(a + b\sqrt{d}) = 2db + 2a\sqrt{d}$'dir. Demek ki grup olarak $\Omega_{B/\mathbb{Z}} \cong \mathbb{Z}/2d \oplus \mathbb{Z}/2$'dir ve $4\lvert d\rvert$ elemanı vardır. Sonlu bir değişmeli grubun uzunluğu, mertebesinin asal çarpanlarının sayısıdır. Demek ki burada $4d$'nin, katlılıklarıyla sayılan asal çarpanlarının sayısıdır. $d = -1$ için bu @ex:smo-gaussian örneğidir.
2. $2d$'yi bölmeyen $p$ asalları üzerinde $2\sqrt{d}$ türevi tersinirdir, çünkü karesi $4d$'dir. Demek ki morfizma orada étaledir. $p \mid 2d$ ise $\Omega_{B/\mathbb{Z}} \otimes \mathbb{F}_p \neq 0$'dır. Demek ki morfizma $p$ üzerindeki bir noktada dallanır.
3. $\varphi = \frac{1 + \sqrt{5}}{2}$ sayısı, $2\varphi - 1 = \sqrt{5}$ türeviyle, $x^2 - x - 1$'in bir köküdür. Demek ki $\Omega \cong \mathbb{Z}[\varphi]/(\sqrt{5})$'in $5$ elemanı vardır ve uzunluğu $1$'dir. Morfizma $5$ asalı dışında étaledir. $\mathbb{Z}[\sqrt{5}]$ için $20$ eleman vardır, uzunluk $3$'tür ve $2$ asalı da dallanır. $2$'yi tersinir yaptıktan sonra iki halka eşittir. Büyük halka $2$ üzerinde düzenlidir, çünkü orada $\mathbb{Z}$ üzerinde étaledir; küçük halka ise @chk:smo-regular sorularının birincisi gereğince düzenli değildir.
:::

::: solution exr:smo-conic-three
$F = x^2 + y^2 - 3z^2$'nin türevleri $2x$, $2y$ ve $-6z$'dir. Pürüzsüz bir morfizmanın lifleri pürüzsüzdür (@prop:smo-permanence). Tersine, bir haritadaki denklemin bir türevi bir noktada $0$'dan farklı olsun. O zaman @lem:smo-minor gereğince morfizma orada pürüzsüzdür.

Demek ki haritalara bakarız. $z = 1$ haritasında türevler $2x$ ve $2y$'dir. $p \ge 5$ için ve karakteristik $0$'da yalnızca orijinde sıfır olurlar ve orada $-3 \neq 0$'dır. $p = 3$ için orijinde sıfır olurlar ve bu nokta koniğin üzerindedir. $x = 1$ haritasında denklem, $2y$ ve $-6z$ türevleriyle, $1 + y^2 - 3z^2 = 0$'dır. $p = 3$ için $y = 0$ iken ikisi de sıfır olur, ama o zaman $1 = 0$'dır. $p \ge 5$ için ikisi yalnızca $y = z = 0$'da sıfır olur ve $1 \neq 0$'dır. $y = 1$ haritası aynıdır.

$p = 2$ için denklem $(x + y + z)^2 = 0$'dır. Lif hiçbir noktada indirgenmiş değildir, dolayısıyla hiçbir noktada pürüzsüz değildir. Demek ki $X$'in ve afin parçanın kötü asalları $2$ ve $3$'tür. $X \to \operatorname{Spec}\mathbb{Z}$'nin pürüzsüz olmadığı noktalar, $2$ üzerindeki lifin bütün noktaları ve $3$ üzerindeki $(0 : 0 : 1)$ noktasıdır.
:::

::: solution exr:smo-etale-field
@ex:smo-etale gereğince alıştırmadaki gibi bir ayrık birleşim étaledir ve sonlu tiplidir.

$X$, $k$ üzerinde étale ve sonlu tipli olsun. @prop:smo-unramified gereğince her $\mathcal{O}_{X,x}$ yerel halkası bir cisimdir, bu cisim $\kappa(x)$'tir ve $k$ üzerinde sonlu ve ayrılabilirdir. $U = \operatorname{Spec} B$ bir afin açık küme olsun. $B$ halkası Noether'dir ve bütün yerel halkalar cisim olduğundan her asal ideal maksimaldir. Demek ki $B$ Artin'dir ve @thm:nart-structure gereğince $B_i = \kappa(x_i)$ yerel halkalarının sonlu bir çarpımıdır. Demek ki $U$ sonlu bir ayrık uzaydır. $X$, böyle sonlu sayıda $U$'nun birleşimi olduğundan o da sonlu bir ayrık uzaydır. Bu yüzden $\operatorname{Spec}\kappa(x)$ noktalarının ayrık birleşimidir.
:::

::: hint exr:smo-composition
Önce $f$ ve $g$'nin afin açık kümelerini $Y$ üzerinde eşit yapın. Sonra iki sunumu tek bir sunum olarak yazın. Jacobi matrisinin sıfırlardan oluşan bir bloku vardır.
:::

::: solution exr:smo-composition
*Ortak afin kümeler.* $y = f(x)$ olsun. $Y$'de, $B$'nin, $\operatorname{Spec} A \subseteq S$ olan bir $A$ halkası üzerinde standart pürüzsüz olduğu bir $\operatorname{Spec} B \ni y$ afin açık kümesi vardır. Bir $\operatorname{Spec} B' \ni y$ afin açık kümesi ve onun üzerinde, $C'$'nün $B'$ üzerinde standart pürüzsüz olduğu bir $\operatorname{Spec} C' \ni x$ afin açık kümesi vardır. @prop:schm-basis önermesinin 3. maddesi gereğince kesişimde, ikisinde de temel açık küme olan bir $W \ni y$ açık kümesi vardır. Demek ki bir $b \in B$ ve bir $b' \in B'$ için $W = \operatorname{Spec} B_b = \operatorname{Spec} B'_{b'}$'dür. @lem:smo-minor gereğince $B_b$ halkası $A$ üzerinde standart pürüzsüzdür. $C = C'_{b'}$ taban değişimi $B'_{b'} = B_b$ üzerinde standart pürüzsüzdür ve $x \in \operatorname{Spec} C$'dir. Demek ki $B_b$ için $B$ yazabiliriz.

*Tek bir sunum.* $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ ve $C = B[y_1, \dots, y_m]/(g_1, \dots, g_q)$ olsun. $g_i$'lerin katsayılarını $A[x_1, \dots, x_n]$'deki polinomlara kaldırın. Bu, $G_i \in A[x_1, \dots, x_n, y_1, \dots, y_m]$'leri verir ve
$$ C = A[x_1, \dots, x_n, y_1, \dots, y_m]/(f_1, \dots, f_r, G_1, \dots, G_q) . $$
olur. $x_1, \dots, x_r, y_1, \dots, y_q$ değişkenlerine ait minörü alın. $f_i$'ler $y_j$'leri içermez, dolayısıyla matris şudur:
$$ \begin{pmatrix} \partial f_i/\partial x_j & 0 \\ \partial G_i/\partial x_j & \partial G_i/\partial y_j \end{pmatrix} . $$
Determinantı verilen iki minörün çarpımıdır, dolayısıyla $C$'de tersinirdir. Bu yüzden $C$, $A$ üzerinde standart pürüzsüzdür. Göreli boyut $(n + m) - (r + q) = (n - r) + (m - q)$'dur.
:::

::: solution exr:smo-product-map
Kaynak, $\operatorname{Spec} k[t]$ üzerinde $\operatorname{Spec} k[t][x, y]/(xy - t)$'dir ve türevler $y$ ve $x$'tir. Orijinin dışında bunlardan biri $0$ değildir. Demek ki $m$ orada göreli boyutu $2 - 1 = 1$ olan pürüzsüz bir morfizmadır (@lem:smo-minor). Orijinde $\Omega$'nın lifinin boyutu $2$'dir. $m$ orijinde pürüzsüz ise $\Omega$ onun yakınında serbesttir ve rankı $2$'dir. Ama orijinin her komşuluğunda başka noktalar vardır ve orada rank $1$'dir. Demek ki $m$ orijinde pürüzsüz değildir.

$x^2y$ için türevler $2xy$ ve $x^2$'dir. Bir noktada $x \neq 0$ ise morfizma orada göreli boyutu $1$ olan pürüzsüz bir morfizmadır. $x = 0$ ise iki türev de $0$'dır ve $\Omega$'nın rankı $2$'dir. Böyle bir noktanın her komşuluğunda, rankın $1$ olduğu, $x \neq 0$ olan noktalar vardır. Önceki gibi, morfizma orada pürüzsüz değildir. Demek ki her karakteristikte tam olarak $D(x)$ üzerinde pürüzsüzdür.
:::

::: solution exr:smo-products
1. İzdüşümler $p^\ast\Omega_{X/S}$ ve $q^\ast\Omega_{Y/S}$'den $\Omega_{X \times_S Y/S}$'ye morfizmalar verir (@prop:smo-sheaf-rules), dolayısıyla toplamdan bir morfizma verirler. Bunun, çarpımı örten $\operatorname{Spec} B \times_{\operatorname{Spec} A}\operatorname{Spec} C$ afin açık kümeleri üzerinde bir izomorfizma olduğunu göstermek yeter. Herhangi değişken ve denklem kümeleriyle $B = A[x_i]/(f_j)$ ve $C = A[y_l]/(g_m)$ olsun. O zaman $B \otimes_A C = A[x_i, y_l]/(f_j, g_m)$'dir. @prop:smo-jacobian gereğince diferansiyeller modülünün üreteçleri $dx_i$, $dy_l$ ve bağıntıları $df_j = 0$, $dg_m = 0$'dır. Birinci bağıntılar yalnızca $dx_i$'leri, ikinciler yalnızca $dy_l$'leri içerir. Demek ki modül $\Omega_{B/A} \otimes_A C$ ve $B \otimes_A \Omega_{C/A}$'nın toplamıdır.
2. Çarpım $k$ üzerinde göreli boyutu $a + b$ olan pürüzsüz bir şemadır (@prop:smo-permanence). @lem:smo-det lemmasını 1. maddedeki toplama uygulayın. Bir determinantın geri çekmesi, geri çekmenin determinantıdır, çünkü bir taban bir tabana gider. Bu, $\omega_{X \times Y} \cong p^\ast\omega_X \otimes q^\ast\omega_Y$'yi verir. $\mathbb{P}^1_k \times \mathbb{P}^1_k$ için $p^\ast\mathcal{O}(-2) \otimes q^\ast\mathcal{O}(-2)$ elde ederiz.
:::

::: solution exr:smo-lean
`Ω[S⁄R]` adı, Mathlib'in `KaehlerDifferential R S` için gösterimidir. Değişkenlerin diferansiyellerinden oluşan taban `KaehlerDifferential.mvPolynomialBasis`'tir.

```lean
import Mathlib.RingTheory.Kaehler.Polynomial

open KaehlerDifferential in
example (R I : Type*) [CommRing R] :
    Module.Free (MvPolynomial I R) (Ω[MvPolynomial I R⁄R]) :=
  Module.Free.of_basis (KaehlerDifferential.mvPolynomialBasis R I)
```

Kâğıt üzerinde: $B = R[x_i : i \in I]$'nın $R$ üzerinde, bir $M$ modülüne giden bir $D$ türetmesi $D(x_i)$ elemanlarıyla verilir ve $m_i \in M$ elemanlarının her seçimi, $D(f) = \sum_i (\partial f/\partial x_i)\,m_i$ ile, ortaya çıkar. Demek ki tabanı $dx_i$ olan serbest modülün $\Omega_{B/R}$'nin evrensel özelliği vardır. Bu, denklemsiz @prop:smo-jacobian önermesidir ve $I$ sonsuz olabilir.
:::

::: solution exr:smo-fifty
1. Kötü asalları program (ya da 2. maddedeki sayı) verir. Örneğin $a = -1$, $b = 0$ için $37$'yi, $a = 2$, $b = 3$ için $5, 7, 29$'u verir. $3$ asalı $a = 0$ olan $10$ eğri için kötüdür ve başka hiçbir eğri için kötü değildir. Tam olarak $18$ eğrinin yalnız bir kötü asalı vardır. En büyük kötü asal, $a = -1$ ve $b = 9$ için, $36899$'dur.

2. $g = y^2 + y - x^3 - ax - b$'nin $y$'ye göre türevi $2y + 1$'dir. $p = 2$ için bu $1$'dir, dolayısıyla $2$ hiçbir zaman kötü değildir. $64a^3 + 27(4b + 1)^2$ sayısı tek sayıdır, dolayısıyla iddia $p = 2$ için geçerlidir. $p$ tek sayı olsun ve $c = 4b + 1$ koyun. Tekil bir noktada $y = -1/2$'dir ve $4g = (2y + 1)^2 - (4x^3 + 4ax + c)$'dir. Demek ki $x$, $h = 4x^3 + 4ax + c$'nin ve $3x^2 + a = h'/4$ türevinin bir köküdür. Tersine, her ortak kök tekil bir nokta verir. Demek ki $p$, ancak ve ancak $h$'nin $\overline{\mathbb{F}}_p$ üzerinde çok katlı bir kökü varsa kötüdür. Bu, $h/4 = x^3 + ax + c/4$'ün diskriminantının $0$ olduğu anlamına gelir. A5, @prop:cgal-cubic-formula gereğince bu $-4a^3 - 27(c/4)^2 = -(64a^3 + 27c^2)/16$'dır. Bu formül tam sayı katsayılı bir özdeşliktir, dolayısıyla her karakteristikte geçerlidir.
:::

::: hint exr:smo-open-diagonal
1\. maddede köşegenin idealinin sonlu tipli olduğunu gösterin ve Nakayama lemmasını kullanın. 2\. maddede bir kaldırmayla $J = J^2$'yi bulun.
:::

::: solution exr:smo-open-diagonal
*Bir açıklama.* $i : Z \to O$, $\mathcal{I}$ ideali sonlu tipli olan ve $i(Z)$'nin her noktasının yakınında $\mathcal{I} = \mathcal{I}^2$ olan bir kapalı daldırma olsun. O zaman $i$ bir açık daldırmadır. Gerçekten de $z \in i(Z)$ olsun. $\mathcal{I}$'nın $z$'deki lifi $\mathcal{I}_z/\mathfrak{m}_z\mathcal{I}_z$'dir ve $\mathcal{I}_z = \mathcal{I}_z^2 \subseteq \mathfrak{m}_z\mathcal{I}_z$'dir. Demek ki lif $0$'dır. @prop:qcoh-nakayama gereğince $z$'nin bir $V$ açık komşuluğu üzerinde $\mathcal{I} = 0$'dır. Demek ki $V \subseteq i(Z)$'dir ve $i$, $V$ üzerinde bir izomorfizmadır. Bu yüzden $i(Z)$ açıktır ve $i$ bu açık alt şema üzerine bir izomorfizmadır.

1. $\Delta$, $X \times_S X$'in $O$ açık alt şemasına, ideali $\mathcal{I}$ olan bir kapalı daldırma olsun. $\Delta(X)$ kümesi, $B$'nin $A$ üzerinde sonlu sayıda $b_1, \dots, b_n$ elemanıyla üretildiği $\operatorname{Spec} B \otimes_A B$ kümeleriyle örtülür. Orada $I$ idealini, @prop:smo-diagonal önermesinin ispatındaki gibi, bütün $\delta(b)$'ler üretir. $\delta(bb')$ formülü $\delta(b_1), \dots, \delta(b_n)$'nin yettiğini gösterir. Demek ki $\mathcal{I}$, $\Delta(X)$'in yakınında sonlu tiplidir. $f$ dallanmamış ise $\mathcal{I}/\mathcal{I}^2 = \Omega_{X/S} = 0$'dır, yani bu kümeler üzerinde $I = I^2$'dir. Açıklama gereğince $\Delta$ bir açık daldırmadır. Tersine, $\Delta$ bir açık daldırma ise $O = \Delta(X)$ ve $\mathcal{I} = 0$ alabiliriz. Demek ki $\Omega_{X/S} = 0$'dır.
2. $\operatorname{Spec} B \subseteq X$ afin ve açık, $\operatorname{Spec} B/J$ onun $Y$'deki ters görüntüsü olsun. Bir étale morfizma yerel olarak sonlu sunumludur, dolayısıyla $J$ sonlu üreteçlidir (@prop:mph-presentation). $T_0 \to \operatorname{Spec} B/J$ birim dönüşümü ve $T \to \operatorname{Spec} B$ içermesiyle, $T_0 = \operatorname{Spec} B/J$ ve $T = \operatorname{Spec} B/J^2$ olan test karesini ele alın. @thm:smo-lifting gereğince $X$ üzerinde bir $T \to Y$ kaldırması vardır. Bu, $B$-cebirlerinin bir $B/J \to B/J^2$ homomorfizmasıdır. Demek ki $J$, $B/J^2$ üzerinde $0$ olarak etki eder ve $J = J^2$'dir. Açıklama gereğince $i$ bir açık daldırmadır.
:::

::: solution exr:smo-etale-maps
*Sonlu sunum.* $S = \operatorname{Spec} A$, $Y = \operatorname{Spec} B$ ve $X = \operatorname{Spec} C$ alabiliriz. $b_1, \dots, b_m$, $B$'yi $A$ üzerinde, $c_1, \dots, c_n$ ise $C$'yi $A$ üzerinde üretsin. $y_i \mapsto h^\flat(b_i)$ ve $x_j \mapsto c_j$ olan örten $A[y_1, \dots, y_m, x_1, \dots, x_n] \to C$ homomorfizmasının sonlu üreteçli bir çekirdeği vardır (@prop:mph-presentation). Üreteçlerin görüntüleri $B[x_1, \dots, x_n] \to C$'nin çekirdeğini üretir. Demek ki $h$ yerel olarak sonlu sunumludur.

*Kaldırma.* $h$ için bir test karesi verilsin: $v|_{T_0} = h \circ u$ ile $u : T_0 \to X$ ve $v : T \to Y$. $v$'yi $Y \to S$ ile bileştiririz. $X$, $S$ üzerinde étale olduğundan $w|_{T_0} = u$ olan yalnız bir $w : T \to X$ $S$-morfizması vardır. $h \circ w = v$ olduğunu göstermeliyiz. İkisi de, $T_0$'a kısıtlaması $h \circ u$ olan $T \to Y$ $S$-morfizmalarıdır. $Y$, $S$ üzerinde dallanmamış olduğundan eşittirler. Demek ki $w$, $h$ için bir kaldırmadır. $h$ için başka bir kaldırma $S$ üzerinde de bir kaldırmadır, dolayısıyla $w$'dir. @thm:smo-lifting teoreminin 3. maddesi gereğince $h$ étaledir.

$Y$ hakkında yalnızca onun $S$ üzerinde dallanmamış olduğunu kullandık.
:::

::: solution exr:smo-not-reduced
$\theta = t^{1/p}$ ve $K = k(\theta)$ olsun. $u^p - t$ polinomu $k$ üzerinde indirgenemezdir (A5, @ex:sepn-xp-t), dolayısıyla $k[u]/(u^p - t) = K$'dir.

1. $U$ üzerinde $u = x/y$ koyun. O zaman $U = \operatorname{Spec} k[u, y, 1/y]/(u^p - t) = \operatorname{Spec} K[y, 1/y]$'dir. Bu, bir esas ideal bölgesinin bir yerelleştirmesidir. Jenerik noktadaki yerel halka $K(y)$ cismidir. Öteki noktalarda, monik indirgenemez bir $h \neq y$ ile, $K[y]_{(h)}$ halkasıdır ve bu bir ayrık değerleme halkasıdır. Demek ki $U$ düzenlidir ve boyutu $1$'dir. Orijinde, düzlemin yerel halkasında $\mathfrak{m} = (x, y)$ olsun. $x^p - ty^p$ denklemi $\mathfrak{m}^p \subseteq \mathfrak{m}^2$'dedir ve $0$ değildir. Demek ki $X$ orada düzenli değildir (@cor:rlr-hypersurface).
2. $U \times_k \operatorname{Spec} k' = \operatorname{Spec} k'[u, y, 1/y]/((u - \theta)^p)$'dir. $u - \theta$ fonksiyonu nilpotenttir ve $0$ değildir. Demek ki şema indirgenmiş değildir. $x^p - ty^p$'nin iki türevi de $0$'dır. Demek ki $\Omega_{X/k}$ rankı $2$ olan bir serbest demettir. Ama $X$ düzlemde bir eğridir ve boyutu $1$'dir. @thm:smo-regular gereğince $X$ hiçbir noktada $k$ üzerinde pürüzsüz değildir.
3. $z = 1$ haritasında halka $k[x, y]/(x^p + sy^p + t)$'dir. Bu,
$$ \mathbb{F}_p[s, t, x, y]/(t + x^p + sy^p) \cong \mathbb{F}_p[s, x, y] , $$
halkasının bir yerelleştirmesidir, çünkü yalnızca $\mathbb{F}_p[s, t]$'nin $0$ olmayan elemanlarını tersinir yaparız. Polinom halkası düzenlidir (@prop:rlr-polynomial), yerelleştirmeleri de öyledir. $y = 1$ haritasında $x^p + s + tz^p = 0$'ı aynı yolla $s$ için çözeriz. İki haritanın da dışındaki bir noktada $y = z = 0$, dolayısıyla $x^p = 0$ olurdu; böyle bir nokta yoktur. Demek ki eğri düzenlidir. Her haritada iki türev de $0$'dır, dolayısıyla $\Omega$'nın rankı $2$'dir. Boyut $1$'dir ve eğri hiçbir noktada $k$ üzerinde pürüzsüz değildir.
:::

::: hint exr:smo-section
Afin kümeler üzerinde kesit bir $B \to A$ homomorfizmasıdır. @eq:smo-second, $A \to B \to A$ için ne söyler?
:::

::: solution exr:smo-section
$X$'te $\operatorname{Spec} B \ni x$ ve $S$'de $\operatorname{Spec} A \ni s$ afin açık kümelerini, $B$, $A$ üzerinde standart pürüzsüz olacak biçimde seçin. $\sigma^{-1}(\operatorname{Spec} B) \cap \operatorname{Spec} A$ kümesi $s$'nin bir açık komşuluğudur, dolayısıyla $a \in A$ olan bir $D(a) \ni s$ içerir. $A$'nın yerine $A_a$, $B$'nin yerine $B_a$ koyun. Şimdi $\sigma$, $\operatorname{Spec} A$'yı $\operatorname{Spec} B$'nin içine gönderir. $\sigma(s') \in \operatorname{Spec} B$ ise $s'$ onun $\operatorname{Spec} A$'daki görüntüsüdür. Demek ki $\sigma(S) \cap \operatorname{Spec} B$, örten $\sigma^\flat : B \to A$ homomorfizmasının kapalı alt şemasıdır. $J$ onun çekirdeği olsun. $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ ve $a_i = \sigma^\flat(x_i)$ için onu $x_1 - a_1, \dots, x_n - a_n$ üretir.

$A \to B \to B/J = A$ için @eq:smo-second dizisini kullanırız. $A \to B \to B/J^2$ yapı dönüşümü $B/J^2 \to A$'nın bir kesitidir. Demek ki $\beta$ birebirdir ve görüntüsü bir direkt toplam terimidir. $\Omega_{A/A} = 0$ olduğundan
$$ \beta : J/J^2 \to A \otimes_B \Omega_{B/A}, \qquad g \mapsto 1 \otimes dg , $$
dönüşümü bir izomorfizmadır. $\kappa(s) = \kappa(x)$ ile tensör çarpımını alın. Boyutu $d$ olan vektör uzaylarının bir $J \otimes_B \kappa(x) \to \Omega_{X/S} \otimes \kappa(x)$ izomorfizmasını elde ederiz. Sınıfları $J \otimes_B \kappa(x)$'in bir tabanı olan $g_1, \dots, g_d \in J$ seçin. @prop:qcoh-nakayama gereğince bunlar $x$'in yakınında $J$'yi üretir. Diferansiyelleri $\Omega_{X/S} \otimes \kappa(x)$'in bir tabanıdır, dolayısıyla @thm:smo-etale-local gereğince $x$'in yakınında étale koordinatlardır. $U$ olarak, üzerinde ikisinin de geçerli olduğu bir açık küme alın.
:::

::: solution exr:smo-dense
1. Küme @def:smo-smooth gereğince açıktır. $V \subseteq X$ boş olmayan bir açık küme ve $\operatorname{Spec} B \subseteq V$ afin olsun ve boş olmasın. $\eta$, $B$'nin bir minimal asalı olsun. $B_\eta$ yerel halkasının tek bir asal ideali vardır ve halka indirgenmiştir, dolayısıyla maksimal ideali $0$'dır. Demek ki $\mathcal{O}_{X,\eta}$ bir cisimdir ve $X$, $\eta$'da düzenlidir. $k$ mükemmel olduğundan $X$, $\eta$'da pürüzsüzdür (@thm:smo-regular). Demek ki $V$ bir pürüzsüz nokta içerir.
2. $k = \mathbb{F}_p(t)$ ile $\operatorname{Spec} k[x, y]/(x^p - t)$'yi alın. Bu, $K = k(t^{1/p})$ cismiyle $\operatorname{Spec} K[y]$'dir, dolayısıyla indirgenmiştir, hatta düzenlidir ve boyutu $1$'dir. $x^p - t$'nin iki türevi de $0$'dır, dolayısıyla $\Omega$'nın rankı her noktada $2$'dir. @thm:smo-regular gereğince şema hiçbir noktada $k$ üzerinde pürüzsüz değildir.
:::

::: hint exr:smo-minkowski
1\. maddede $\mathbb{Z}[x_1, \dots, x_n]$'nin yerel halkasının boyutu $n + 1$'dir ve maksimal idealini $p$ ile $n$ denklem üretir. 3\. maddede $K$'nin diskriminantına bakın.
:::

::: solution exr:smo-minkowski
1. Bir kapalı noktanın sonlu bir morfizma altındaki görüntüsü kapalıdır (@prop:mph-finite-closed), dolayısıyla $x$ bir $p$ asalının üzerindedir. @def:smo-smooth gereğince $\mathcal{O}_{X,x} = R/(f_1, \dots, f_n)$'dir; burada $R$, $P = \mathbb{Z}[x_1, \dots, x_n]$'nin, $p \in \mathfrak{n}$ olan bir $\mathfrak{n}$ maksimal idealindeki yerel halkasıdır. $R$ halkası düzenlidir (@prop:rlr-polynomial). $\mathbb{F}_p[x_1, \dots, x_n]$'nin $\mathfrak{n}/(p)$ idealinin yüksekliği $n$'dir (@prop:rlr-polynomial-local) ve $(0) \subset (p)$ bir adım daha verir. Demek ki $\dim R \ge n + 1$'dir.

   @prop:smo-unramified gereğince $\mathcal{O}_{X,x}$'in maksimal idealini $p$ üretir. Demek ki $R$'nin maksimal idealini $n + 1$ tane $p, f_1, \dots, f_n$ elemanı üretir. Bu yüzden $\dim R = n + 1$'dir ve bu elemanlar bir düzenli parametre sistemidir. @prop:rlr-quotient gereğince $\mathcal{O}_{X,x}$ düzenlidir ve boyutu $1$'dir. Demek ki maksimal ideali $(p)$ olan bir ayrık değerleme halkasıdır (@prop:rlr-dimension-one).
2. $f$ sonlu olduğundan, $B$ sonlu üreteçli bir $\mathbb{Z}$-modülü olmak üzere, $X = \operatorname{Spec} B$'dir. $B$'nin her yerel halkası, bir kapalı noktadaki yerel halkanın bir yerelleştirmesidir. Demek ki bütün yerel halkalar tamlık bölgeleridir. $X$ bağlantılı, Noether ve boş olmayan olduğundan, @chk:smo-regular sorularının ikincisindeki gibi, bir tamlık şemasıdır. Demek ki $B$ bir tamlık bölgesidir. 1\. madde gereğince bir kapalı noktanın altındaki hiçbir $p$ asalı $B$'de $0$ değildir. Bir $q$ asalı $B$'de $0$ ise bütün noktalar $q$ üzerindedir ve bu bir çelişkidir. Demek ki $\mathbb{Z} \subseteq B$'dir ve $B$'nin kesirler cismi $K$, $\mathbb{Q}$'nun sonlu bir genişlemesidir. $B$'nin maksimal ideallerdeki yerel halkaları tam kapalıdır, dolayısıyla $B$ tam kapalıdır (@prop:intx-normal-local). Ayrıca $\mathbb{Z}$ üzerinde tamdır. Demek ki $B = \mathcal{O}_K$'dir. 1\. madde gereğince hiçbir $p$ asalı $K$'de dallanmaz: $\mathcal{O}_K$'nin $p$ üzerindeki maksimal idealleri $p\,\mathcal{O}_K$'de $1$ üssüyle geçer.
3. Sayı teorisinden gelen kısım budur. Minkowski teoremi, bir $K \neq \mathbb{Q}$ sayı cisminin $d_K$ diskriminantının $\lvert d_K\rvert > 1$'i sağladığını söyler [@minkowski1891] (T2, @thm:geon-ramified-prime). Dedekind teoremi gereğince $d_K$'nin her asal böleni $K$'de dallanır (T2, @thm:ramk-discriminant). Demek ki $K = \mathbb{Q}$ ve $B = \mathbb{Z}$'dir ve $f$ bir izomorfizmadır.
:::
