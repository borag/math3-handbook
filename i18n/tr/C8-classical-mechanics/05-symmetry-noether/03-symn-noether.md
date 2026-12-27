---
title: "Noether teoremi"
source: content/C8-classical-mechanics/05-symmetry-noether/03-symn-noether.md
source_hash: "a9e2be71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek parametreli bir simetri grubu bir integral verir ve bunun için bir formül vardır [@noether1918; @arnold1989, §20]. Özel bir harita gerekmez.

## Bir vektör alanının integrali

$TQ$'nun bir $(p, v)$ noktası ve bir $w \in T_pQ$ vektörü için şunu yazın:
$$ \Bigl\langle\frac{\partial L}{\partial v}(p, v), w\Bigr\rangle = \frac{d}{ds}\Big|_{s=0} L(p, v + sw) = \sum_i \frac{\partial L}{\partial v^i}(q, v)\,w^i . $$ {#eq:symn-fiber}
Ortadaki terim hiçbir harita kullanmaz, dolayısıyla sağ taraf her doğal haritada aynı sayıdır. $\partial L/\partial v$ kovektörünün bileşenleri $p_i$ genelleştirilmiş momentumlarıdır.

::: definition def:symn-noether-integral (Noether integrali)
$X$, $Q$ üzerinde pürüzsüz bir vektör alanı olsun. $TQ$ üzerinde şu fonksiyonu verir:
$$ I_X(p, v) = \Bigl\langle\frac{\partial L}{\partial v}(p, v), X(p)\Bigr\rangle $$ {#eq:symn-noether-integral}
$X$'in $h_s$ akışı $L$'yi koruyorsa $I_X$, $h_s$'nin Noether integralidir.
:::

::: lean def:symn-noether-integral
:::

::: theorem thm:symn-noether (Noether teoremi)
$(Q, L)$ Lagranjiyen bir sistem ve $h_s$, üreteci $X$ olan tek parametreli bir simetri grubu olsun. O zaman
$$ I_X = \Bigl\langle\frac{\partial L}{\partial v}, \frac{d}{ds}\Big|_{s=0} h_s\Bigr\rangle $$
her hareket boyunca sabittir. $h_s$ yalnızca, $L$'yi koruyan bir $X$ alanının yerel akışıysa da aynısı doğrudur. $L$, $t$'ye bağlı değilse ve $W$ matrisi $TQ$ üzerinde tersinirse $I_X$, hareketlerin $TQ$ üzerindeki $Z$ alanının bir ilk integralidir.
:::

::: lean thm:symn-noether
:::

Bu, mekanik için **Noether teoremi**dir (Noether's theorem). İki ispat veriyoruz. Birincisi kısa bir hesaptır. İkincisi sabitin nereden geldiğini gösterir.

::: proof
Plan: $I_X$'in herhangi bir eğri boyunca türevini hesaplayın, sonra denklemleri kullanın.

$q(t)$ bir haritada pürüzsüz bir eğri olsun ve onun boyunca $\mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i}$ olsun. Çarpım kuralı şunu verir:
$$ \frac{d}{dt}I_X(q, q') = \sum_i \mathcal{E}_iX^i + \Bigl( \sum_i X^i\frac{\partial L}{\partial q^i} + \sum_{i,j} \frac{\partial X^i}{\partial q^j}(q^j)'\frac{\partial L}{\partial v^i} \Bigr) . $$ {#eq:symn-identity}
Bu, her eğri için geçerlidir. $X$, $L$'yi koruyorsa @eq:symn-infinitesimal gereğince parantez $0$'dır. Eğri bir hareketse bütün $\mathcal{E}_i$'ler $0$'dır. Demek ki $I_X$'in türevi her haritada $0$'dır ve $I_X$ hareketin tamamı boyunca sabittir. Son cümle @prop:lagm-second-order-field önermesinden çıkar, çünkü $TQ$'nun her noktası bir hareketin başlangıcıdır.
:::

İspat, koşulu yalnızca yükseltilmiş eğrinin noktalarında kullanır. $h_s$'nin bütün $s$'ler için var olmasını gerektirmez. @eq:symn-identity özdeşliği, hareket olmayan eğriler hakkında da bir şey söyler ve Noether teoremini bu biçimde ifade etmişti.

## Hamilton ilkesiyle ispat

Bir $\gamma \colon [a, b] \to Q$ eğrisinin etkisi, $L$'nin eğrinin yükseltmesi boyunca integralidir. Bölüm 3 Hamilton ilkesini ispatlar: bir hareket, uçlar sabit tutulduğunda etkisi durağan olan bir eğridir. $h_s$ dönüşümleri etkiyi korur, ama uçları hareket ettirir. Demek ki $h_s \circ \gamma$'yı ilkeye olduğu gibi koyamayız. İkinci ispat simetriyi aralığın içinde açıp kapatır.

::: proof
$\gamma$ bir aralık üzerinde bir hareket, $t_0$ bu aralığın içinde bir an ve $[a, b]$, $t_0$ çevresinde, görüntüsü tek bir haritada bulunan küçük bir aralık olsun. $\eta$, $[a, b]$ üzerinde, $a$ yakınında ve $b$ yakınında $0$ olan pürüzsüz bir fonksiyon olsun. Küçük $s$ için şu eğrileri tanımlayın:
$$ \gamma_s(t) = h_{s\eta(t)}(\gamma(t)) . $$ {#eq:symn-cutoff}
Bunlar uçların yakınında $\gamma$ ile çakışır, dolayısıyla bu, izin verilen bir varyasyondur. $s = 0$'da $\delta q = \partial\gamma_s/\partial s$ koyun. O zaman $\delta q = \eta X$'tir ve
$$ \frac{d}{ds}\Big|_{s=0}\int_a^b L(\gamma_s, \gamma_s', t)\,dt = \int_a^b \sum_i\Bigl( \frac{\partial L}{\partial q^i}\delta q^i + \frac{\partial L}{\partial v^i}(\delta q^i)' \Bigr)dt = -\int_a^b \sum_i \mathcal{E}_i\,\delta q^i\,dt = 0 . $$ {#eq:symn-stationary}
Kısmi integrasyonda uç terimleri yoktur, çünkü $\delta q$, $a$ ve $b$ yakınında $0$'dır. Hamilton ilkesinin bize gereken kısmı budur.

Şimdi aynı türevi simetriyle hesaplayın. $\sigma = s\eta(t)$ ile, $t$'ye göre zincir kuralı gereğince
$$ \gamma_s'(t) = d(h_\sigma)(\gamma'(t)) + s\eta'(t)\,X(\gamma_s(t)) . $$
Son terim olmasaydı $L$, $L(Th_\sigma(\gamma, \gamma')) = L(\gamma, \gamma')$ olurdu ve bu $s$'ye bağlı değildir. Son terim, @eq:symn-fiber gereğince, $L$'yi $s$'ye göre birinci mertebede $s\eta'(t)\,I_X(\gamma, \gamma')$ kadar değiştirir. Demek ki @eq:symn-stationary, böyle her $\eta$ için şunu söyler:
$$ \int_a^b \eta'(t)\,I_X(\gamma(t), \gamma'(t))\,dt = 0 , \qquad \text{dolayısıyla} \qquad \int_a^b \eta\,\frac{d}{dt}I_X(\gamma, \gamma')\,dt = 0 $$ {#eq:symn-eta}
$I_X$'in türevi $t_0$'da $0$ olmasaydı, $t_0$ yakınında tek bir işareti olurdu. O zaman, $\eta(t_0) > 0$ olan ve bu parçanın dışında $0$ olan bir $\eta \ge 0$ fonksiyonu, sıfırdan farklı bir integral verirdi. Demek ki türev $t_0$'da $0$'dır ve $t_0$, aralığın içindeki herhangi bir andı.
:::

İkinci ispat integrali açıklar. Simetri bütün eğriyi bedelsiz hareket ettirir. $s$'nin zamanla değişmesinin bedeli $\eta' I_X$'tir ve bir hareket üzerinde bu bedel her $\eta$ için götürülmelidir. Demek ki $I_X$ değişemez.

## Bir vida alanı

Bir tel, $z$ ekseni çevresine, her dönüşte $2\pi\beta$ kadar yükselen bir helis olarak sarılmıştır. Onun kuvvet alanı,
$$ h_s(\mathbf{x}) = R_s\mathbf{x} + \beta s\,\mathbf{e}_3 , \qquad X(\mathbf{x}) = \mathbf{e}_3 \times \mathbf{x} + \beta\mathbf{e}_3 , $$ {#eq:symn-screw}
vida dönüşümleri altında değişmez; burada $R_s$, $z$ ekseni etrafında $s$ açısıyla dönmedir. Alan dönmeler altında ve kaydırmalar altında değişir.

::: example ex:symn-screw (Bir vida alanının integrali)
$U \circ h_s = U$ ile $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$ olsun. $h_s$ dönüşümleri izometridir, dolayısıyla @prop:symn-natural gereğince simetridir. Noether integrali şudur:
$$ I = m\mathbf{x}' \cdot (\mathbf{e}_3 \times \mathbf{x}) + \beta mz' = M_z + \beta p_z , $$ {#eq:symn-screw-integral}
çünkü $\mathbf{x}' \cdot (\mathbf{e}_3 \times \mathbf{x}) = \mathbf{e}_3 \cdot (\mathbf{x} \times \mathbf{x}')$'dür. Genel olarak $M_z$ ve $p_z$'nin ikisi de değişir. Nokta $M_z$'de yitirdiğini $\beta p_z$'de kazanır.
:::

@fig:symn-noether böyle bir alanda, yarıçapı $1$ olan bir silindir üzerinde tutulan bir noktayı gösterir. Koordinatlar $\varphi$ açısı ve $z$ yüksekliğidir. $m = 1$, $\beta = \frac12$ ve $U = \cos(\varphi - 2z)$ ile $L = \frac12(\varphi'^2 + z'^2) - U$'dur. Grubun yörüngeleri, eğimi $\frac12$ olan doğrulardır; bunlar silindir üzerinde helislerdir ve $I = \varphi' + \frac12z'$'dür.

::: figure fig:symn-noether {fig=c8-symn-noether width=0.95}
(a) Kesilip açılmış silindir. Gri doğrular vida dönüşümlerinin yörüngeleridir ve $U$ bunların her biri üzerinde sabittir. Eğri, $\varphi = 0$, $z = 0.2$'den $\varphi' = 1$, $z' = 0.8$ ile başlayan harekettir. (b) Bu hareket boyunca $\varphi'$ ve $\frac12z'$ değişir ve toplamları $1.4$ değerini korur.
:::

## Noktalar ve dönüşüm grupları

::: example ex:symn-shift-rotation ($N$ noktanın kaydırmaları ve dönmeleri)
$L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x}_1, \dots, \mathbf{x}_N)$ olsun. $U$, bütün noktalar $s\mathbf{b}$ kadar kaydırıldığında değişmiyorsa üreteç $X = (\mathbf{b}, \dots, \mathbf{b})$'dir ve
$$ I_X = \sum_i m_i\mathbf{v}_i \cdot \mathbf{b} = \mathbf{P} \cdot \mathbf{b} . $$
$U$, bütün noktalar $\mathbf{n}$ birim vektörü etrafında döndüğünde değişmiyorsa $X = (\mathbf{n} \times \mathbf{x}_i)_i$'dir ve
$$ I_X = \sum_i m_i\mathbf{v}_i \cdot (\mathbf{n} \times \mathbf{x}_i) = \mathbf{n} \cdot \sum_i \mathbf{x}_i \times m_i\mathbf{v}_i = \mathbf{M} \cdot \mathbf{n} . $$
Burada $\mathbf{P}$ [[linear-momentum|doğrusal momentum]] (@def:nwtn-linear-momentum) ve $\mathbf{M}$ toplam [[angular-momentum|açısal momentum]]dur.
:::

Birinci satır yine @prop:nwtn-momentum önermesinin 2. maddesidir. Simetri yalnızca bir yön için de geçerli olabilir. $U = \sum_i m_igz_i$ ağırlık alanında integraller $P_x$, $P_y$ ve $M_z$'dir.

Bir Riemann manifoldu üzerindeki $L = \frac12\lvert v\rvert_g^2$ serbest hareketi için her $X$ Killing alanı $\langle X, v\rangle_g$ integralini verir. Eksene uzaklığı $r$ olan bir dönel yüzeyde bu $r^2\varphi'$'dür. Bu, $r$ ile meridyenlere dik hızın çarpımıdır.

::: pitfall pit:symn-family (Tek bir simetri integral vermez)
$U = x^4 + y^4$ potansiyeli çeyrek dönüş altında simetriktir. Açısal momentum sabit değildir, çünkü kuvvet merkezî değildir. Teorem, bütün küçük $s$'ler için $h_s$ dönüşümleri gerektirir ve sonlu bir simetri grubunun üreteci yoktur.
:::

::: check chk:symn-noether
1. $L = \frac12(x'^2 + y'^2) - U(x - y)$ olsun. Tek parametreli bir simetri grubu ve onun integralini bulun.
2. Bir nokta, ekseni düşey olan sürtünmesiz bir koni üzerinde, ağırlık alanında hareket ediyor. Simetriden hangi integral gelir?
3. İkinci ispatta $[a, b]$'nin tamamında $\eta = 1$ alın ve uçları hareket eden bir eğri alın. Hesap o zaman ne söyler?
:::
