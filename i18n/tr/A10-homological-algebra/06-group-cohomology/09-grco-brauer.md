---
title: "Brauer grubu"
source: content/A10-homological-algebra/06-group-cohomology/09-grco-brauer.md
source_hash: "ade75769"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koçevrimlerden cebirler {#sec:grco-link-brauer link=A5}

*A5'ten ve A6'dan anımsatma.* $L/k$, grubu $G$ olan $n$ dereceli sonlu bir Galois genişlemesi olsun. Merkezî basit $k$-cebirlerinin sınıfları, $[A][B] = [A \otimes_k B]$ ile $\operatorname{Br}(k)$ Brauer grubunu oluşturur (@thm:csa-brauer-group). $A \otimes_k L$, $L$ üzerinde bir matris cebiri olduğunda $L$ cismi $A$'yı parçalar. $L$'nin parçaladığı sınıflar bir $\operatorname{Br}(L/k)$ alt grubu oluşturur.

*Homolojik cebirin kattığı.* Bu sınıfları sayar. Açılış kısmında tek bir $u^2$ karesi, bir çekirdek üzerindeki bir grubu betimledi. Çekirdek yerine $L^\times$ ile aynı düşünce, bir cisim üzerindeki bir cebiri betimler. Hamilton'ın kuaterniyonları, $jx = \bar xj$ ve $j^2 = -1$ ile $\mathbb{C} \oplus \mathbb{C}j$'dir ve $-1$ karesi $H^2(C_2, \mathbb{C}^\times)$'te bir sınıftır.

::: definition def:grco-crossed-product (Çaprazlanmış çarpım cebiri) {lean="none: Mathlib has no crossed product algebras"}
$f\colon G \times G \to L^\times$, çarpmayla yazılan, normalleştirilmiş bir koçevrim olsun. $A_f$ **çaprazlanmış çarpım cebiri** (crossed product algebra), şu çarpımla $\bigoplus_{\sigma \in G} L u_\sigma$ $L$-vektör uzayıdır:
$$ (xu_\sigma)(yu_\tau) = x \, \sigma(y) \, f(\sigma, \tau) \, u_{\sigma\tau} , \qquad x, y \in L . $$ {#eq:grco-crossed-product}
:::

Demek ki $u_\sigma x = \sigma(x)u_\sigma$ ve $u_\sigma u_\tau = f(\sigma, \tau)u_{\sigma\tau}$'dur. @thm:grco-extensions teoreminin ispatındaki gibi, $f$ bir koçevrim olduğundan çarpım birleşmelidir ve $f$ normalleştirilmiş olduğundan $u_1 = 1$'dir. Her $u_\sigma$ tersinirdir. $A_f$'nin $k$ üzerindeki boyutu $n^2$'dir. $f = 1$ ve $n = 3$ için @fig:grco-brauer içindeki resim $A_f$'yi bir matris cebiri olarak gösterir.

::: proposition prop:grco-crossed-product (Çaprazlanmış çarpımlar merkezî basittir) {lean="none: the statement uses crossed product algebras, which Mathlib does not have"}
$A_f$, $n$ dereceli bir merkezî basit $k$-cebiridir ve $L$ onu parçalar.
:::

::: proof
$J \neq 0$ iki yanlı bir ideal olsun ve $z = \sum_{\sigma \in S} x_\sigma u_\sigma$, $J$'nin, $x_\sigma \neq 0$ terimlerinin sayısı en küçük olan sıfırdan farklı bir elemanı olsun. Sağdan bir $u_\sigma^{-1}$ ile çarpabiliriz, dolayısıyla $1 \in S$ olsun. $y \in L$ için $yz - zy = \sum_{\sigma \in S} x_\sigma(y - \sigma(y))u_\sigma$ elemanı $J$'dedir ve $\sigma = 1$ için terimi yoktur. Demek ki $0$'dır. Demek ki her $\sigma \in S$ bütün $y \in L$'leri sabit bırakır ve $S = \{1\}$'dir. O zaman $z \in L^\times$ tersinirdir ve $J = A_f$'dir.

$z = \sum x_\sigma u_\sigma$ merkezde olsun. O zaman bütün $y \in L$ için $yz = zy$'dir ve aynı formül $z = x_1 \in L$ olduğunu gösterir. $u_\sigma z = zu_\sigma$'dan bütün $\sigma$ için $\sigma(z) = z$ elde ederiz, dolayısıyla $z \in k$'dir. Demek ki $A_f$ merkezî basittir. $n$ dereceli $L$ cismini içerir, dolayısıyla $L$ onu parçalar (@prop:csa-subfield-splits).
:::

::: figure fig:grco-brauer {fig=a10-grco-brauer width=0.95}
Aşikâr koçevrim ve $G = C_3 = \{1, \sigma, \sigma^2\}$ için, $L$ üzerinde matrisler olarak çaprazlanmış çarpım. $x \in L$ elemanı, üç eşleniğinin köşegen matrisidir ve $u_\sigma$ devirli bir permütasyondur. $xu_\sigma$ çarpımı tek bir kırık köşegeni doldurur ve üç kırık köşegen matrisi doldurur.
:::

## Cebir sınıfları koçevrim sınıflarıdır

::: lemma lem:grco-splitting (Parçalanma cismini içeren bir cebir) {lean="none: the proof is long and is left to a later pass"}
$B$, $L$'nin parçaladığı bir merkezî basit $k$-cebiri olsun. O zaman $B$'nin sınıfı, $L \subseteq A$ olan, $n = [L : k]$ dereceli bir $A$ cebiri içerir.
:::

::: proof
$m$, $B$'nin derecesi olsun. Karşıt cebir de parçalanır, dolayısıyla $m$ boyutlu bir $V$ $L$-vektör uzayı için $B^{\mathrm{op}} \otimes_k L \cong \operatorname{End}_L(V)$'dir. Demek ki $V$, $mn$ boyutlu bir $k$-vektör uzayıdır ve basit olduğundan $B^{\mathrm{op}}$, $\operatorname{End}_k(V)$'nin bir alt cebiridir. $A$ onun merkezleyeni olsun. @thm:csa-double-centralizer gereğince $A$ merkezî basittir, $B^{\mathrm{op}} \otimes_k A \cong \operatorname{End}_k(V)$ ve $\dim_k A = (mn)^2/m^2 = n^2$'dir. Demek ki $[A] = [B^{\mathrm{op}}]^{-1} = [B]$'dir. $B^{\mathrm{op}}$'un elemanları $V$ üzerinde $L$-doğrusal dönüşümlerle etki eder. Demek ki $L$'nin elemanlarıyla çarpmalar $A$'dadır.
:::

::: theorem thm:grco-brauer (Bir kohomoloji grubu olarak Brauer grubu) {lean="none: Mathlib has no the Brauer group as a cohomology group"}
$L/k$, grubu $G$ olan sonlu bir Galois genişlemesi olsun. $f \mapsto [A_f]$ dönüşümü bir $H^2(G, L^\times) \cong \operatorname{Br}(L/k)$ izomorfizmasını indükler.
:::

::: proof
*İyi tanımlı.* Her sınıf normalleştirilmiş bir koçevrim içerir. $f$ ve $f'$, $f' = f \cdot db$ olan normalleştirilmiş koçevrimler olsun. O zaman $1 = b(1)$'dir ve $b(\sigma)u_\sigma \in A_f$ elemanları, @thm:grco-extensions teoremindeki başka bir kesit için yapılan hesap gereğince, $A_{f'}$'nin kurallarını sağlar. Demek ki $A_{f'} \cong A_f$'dir.

*Örten.* @lem:grco-splitting gereğince $\operatorname{Br}(L/k)$'deki bir sınıf, $L \subseteq A$ olan $n$ dereceli bir $A$ cebiri içerir. $\sigma \in G$ olsun. İki $1, \sigma\colon L \to A$ homomorfizması için Skolem-Noether teoremi (@thm:csa-skolem-noether) gereğince tersinir öyle bir $u_\sigma \in A$ vardır ki bütün $x \in L$ için $u_\sigma xu_\sigma^{-1} = \sigma(x)$ olur. $u_1 = 1$ alın. $f(\sigma, \tau) = u_\sigma u_\tau u_{\sigma\tau}^{-1}$ elemanı $L$ ile değişmelidir. $L$'nin $A$'daki merkezleyeni $L$'dir (@prop:csa-maximal-subfield), dolayısıyla $f(\sigma, \tau) \in L^\times$'dir. $A$ birleşmeli olduğundan $f$ bir koçevrimdir.

$u_\sigma$'lar $L$ üzerinde doğrusal bağımsızdır. Değillerse $\sum x_\sigma u_\sigma = 0$, sıfırdan farklı terimlerinin sayısı en küçük olan bir bağıntı olsun. $\sigma \neq \tau$ için olmak üzere en az iki terimi vardır. $\sigma(y) \neq \tau(y)$ olan bir $y \in L$ seçin. Bağıntıyı sağdan $y$ ile çarpın ve bağıntının $\tau(y)$ katını çıkarın. Sonuç daha kısa bir bağıntıdır ve $0$ değildir. Bu bir çelişkidir. Demek ki $\bigoplus Lu_\sigma \subseteq A$'nın boyutu $n^2$'dir ve $A \cong A_f$'dir.

*Birebir.* $[A_f] = [A_{g}]$ olsun. İki cebirin de derecesi $n$'dir, dolayısıyla bir $\theta\colon A_f \to A_g$ izomorfizması vardır. Skolem-Noether gereğince $\theta$'nın bir iç otomorfizmayla bileşkesini alıp $\theta$'yı $L$ üzerinde birim yapabiliriz. $v_\sigma$, $A_g$'nin tabanı olsun. O zaman $b(\sigma) = \theta(u_\sigma)v_\sigma^{-1}$, $L$ ile değişmelidir, dolayısıyla $b(\sigma) \in L^\times$'dir. Demek ki $f = g \cdot db$'dir.

*Çarpımlar.* $u_\sigma$, $v_\sigma$, $w_\sigma$, sırasıyla $A_f$, $A_g$ ve $A_{fg}$'nin tabanları olsun. $V = A_f \otimes_L A_g$ olsun; burada $x \in L$ için $xa \otimes b = a \otimes xb$'dir. $A_f \otimes_k A_g$ cebiri $V$ üzerinde sağdan etki eder. $A_{fg}$ soldan şöyle etki etsin:
$$ (xw_\sigma)(a \otimes b) = xu_\sigma a \otimes v_\sigma b . $$
Bu iyi tanımlıdır: $u_\sigma xa \otimes v_\sigma b$ ve $u_\sigma a \otimes v_\sigma xb$'nin ikisi de $\sigma(x)(u_\sigma a \otimes v_\sigma b)$'dir. Bu bir etkidir, çünkü $w_\sigma w_\tau$, $u_\sigma u_\tau \otimes v_\sigma v_\tau = f(\sigma, \tau)g(\sigma, \tau)(u_{\sigma\tau} \otimes v_{\sigma\tau})$ olarak etki eder. İki etki değişmelidir. Demek ki $(A_f \otimes_k A_g)^{\mathrm{op}}$, $A_{fg}$'nin $\operatorname{End}_k(V)$'deki $C$ merkezleyenine gider. Bu dönüşüm birebirdir, çünkü cebir basittir. Şimdi $\dim_LV = n^2$'dir, dolayısıyla $\dim_kV = n^3$ ve $\dim_kC = n^6/n^2 = n^4$'tür. Demek ki dönüşüm bir izomorfizmadır. @thm:csa-double-centralizer gereğince $[A_{fg}][C] = 1$'dir ve dolayısıyla $[A_{fg}] = [A_f][A_g]$'dir.
:::

::: corollary cor:grco-cyclic-algebra (Devirli cebirler) {lean="none: the statement uses the Brauer group as a cohomology group, which Mathlib does not have"}
$L/k$, grubunun üreteci $\sigma$ olan $n$ dereceli bir devirli Galois genişlemesi ve $b \in k^\times$ olsun. Şu devirli cebir
$$ (L/k, \sigma, b) = \bigoplus_{i=0}^{n-1} Lu^i , \qquad ux = \sigma(x)u , \quad u^n = b , $$
merkezî basittir. $b \mapsto [(L/k, \sigma, b)]$ dönüşümü, $N$ norm olmak üzere, bir $k^\times/N(L^\times) \cong \operatorname{Br}(L/k)$ izomorfizmasını indükler. Demek ki $b$'nin devirli cebiri, ancak ve ancak $b$, $L$'den bir norm ise bir matris cebiridir.
:::

::: proof
Bu, @prop:grco-cyclic-extensions önermesindeki $c_b$ koçevriminin çaprazlanmış çarpımıdır ve $(L^\times)^G/N(L^\times)$, $k^\times/N(L^\times)$'dir.
:::

::: example ex:grco-quaternions (Gerçek sayılar ve sonlu cisimler)
1. $\mathbb{C}$'den norm $N(z) = \lvert z \rvert^2$'dir, dolayısıyla $\operatorname{Br}(\mathbb{C}/\mathbb{R}) = \mathbb{R}^\times/\mathbb{R}_{>0}$'ın iki elemanı vardır. $1$'in devirli cebiri $M_2(\mathbb{R})$'dir, $-1$'inki ise Hamilton'ın $\mathbb{H}$ cebiridir. $\mathbb{C}$ cebirsel kapalı olduğundan her cebiri parçalar (@prop:csa-dimension-square). Demek ki $\operatorname{Br}(\mathbb{R})$'nin iki elemanı vardır ve $\mathbb{H} \otimes \mathbb{H} \cong M_4(\mathbb{R})$'dir.
2. $L/\mathbb{F}_q$'nun derecesi $n$ olsun. Üreteç $x \mapsto x^q$'dur, dolayısıyla $N(x) = x^{(q^n-1)/(q-1)}$'dir. Mertebesi $q^n - 1$ olan $L^\times$ devirli grubu üzerinde bu dönüşümün, $(q^n-1)/(q-1)$ elemanlı bir çekirdeği vardır. Demek ki görüntüsünün $q - 1$ elemanı vardır ve $\mathbb{F}_q^\times$'in tamamıdır. Demek ki $\operatorname{Br}(L/\mathbb{F}_q) = 0$'dır.
:::

## Bütün parçalanma cisimleri birden

$k$, cebirsel kapanışı $\bar k$ olan mükemmel bir cisim olsun. $k$ üzerindeki her $A$ merkezî basit cebirini sonlu bir Galois genişlemesi parçalar. Gerçekten de $A \otimes_k \bar k$ bir matris cebiridir ve matris birimleri, $k$'nin sonlu bir $L$ genişlemesi için $A \otimes_k L$'dedir. $L$'yi bir Galois genişlemesine büyütebiliriz. Demek ki $\operatorname{Br}(k)$, $\operatorname{Br}(L/k)$ gruplarının birleşimidir.

$L \subseteq M$, $k$'nin iki sonlu Galois genişlemesi, $f$, $L$ için bir koçevrim olsun ve $\sigma, \tau \in \operatorname{Gal}(M/k)$ için $f_M(\sigma, \tau) = f(\sigma|_L, \tau|_L)$ olsun. O zaman $[A_{f_M}] = [A_f]$'dir. Bunu görmek için $A_{f_M}$, $V = M \otimes_L A_f$ üzerinde $(xw_\sigma)(y \otimes a) = x\sigma(y) \otimes u_{\sigma|_L}a$ ile etki etsin. Çarpımlar için argüman yine işler: $n = [L : k]$ ve $m = [M : L]$ ile $\dim_kV = mn^2$'dir ve $A_{f_M}$'nin merkezleyeninin boyutu $(mn^2)^2/(mn)^2 = n^2$'dir. Demek ki merkezleyen $A_f^{\mathrm{op}}$'tur. @thm:grco-profinite gereğince şunu elde ederiz:
$$ \operatorname{Br}(k) \cong H^2(G_k, \bar k^\times) . $$ {#eq:grco-brauer-full}
Özel olarak $\operatorname{Br}(k)$'nin her elemanının mertebesi sonludur, çünkü $[L : k]$, $H^2(\operatorname{Gal}(L/k), L^\times)$'i sıfırlar. Bunu cebirlerden görmek zordur. Bir önceki örneğin 2. maddesi gereğince $\operatorname{Br}(\mathbb{F}_q) = 0$'dır. Bu, Wedderburn'ün her sonlu bölme halkasının bir cisim olduğunu söyleyen teoreminin başka bir yoldan elde edilişidir (@thm:csa-little-wedderburn).

İzomorfizma, $\bar k$ yerine $k_s$ ile, her cisim için geçerlidir. O zaman her cebirin ayrılabilir bir parçalanma cismi olması gerekir; bunu ispatsız veriyoruz. Aritmetiğin iki sonucunu da ispatsız veriyoruz. $p$-adik sayıların $\mathbb{Q}_p$ cismi için $\operatorname{Br}(\mathbb{Q}_p) \cong \mathbb{Q}/\mathbb{Z}$'dir. Rasyonel sayılar için şu tam dizi vardır:
$$ 0 \to \operatorname{Br}(\mathbb{Q}) \to \operatorname{Br}(\mathbb{R}) \oplus \bigoplus_p \operatorname{Br}(\mathbb{Q}_p) \to \mathbb{Q}/\mathbb{Z} \to 0 . $$ {#eq:grco-brauer-q}
Demek ki $\mathbb{Q}$ üzerindeki bir merkezî basit cebir, $\mathbb{R}$ üzerinde ve her $\mathbb{Q}_p$ üzerinde bir matris cebiri olur olmaz bir matris cebiridir. Bu, Brauer, Hasse ve Noether'e dayanır [@brauerhassenoether1932]. İkisini de sayı teorisi üzerine planlanan bir cilt ispatlar.

::: check chk:grco-brauer
1. $u_\sigma$'nın tersi $A_f$'nin hangi elemanıdır?
2. $p$, $2$'den farklı bir asal olsun. $(\mathbb{Q}(i)/\mathbb{Q}, \sigma, p)$ devirli cebiri $p = 5$ için bir matris cebiri midir? Ya $p = 3$ için?
3. $[L : k] = 6$ ile $[A] \in \operatorname{Br}(L/k)$ olsun. Bu, $[A]$'nın hangi mertebelerine izin verir?
:::
