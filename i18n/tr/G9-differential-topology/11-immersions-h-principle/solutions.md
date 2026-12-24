---
title: Çözümler
source: content/G9-differential-topology/11-immersions-h-principle/solutions.md
source_hash: "6415f182"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hpri-opening
1. $x = (0, 0, 1)$ noktasında $u = (1, 0, 0)$, $v = (0, 1, 0)$ tabanı pozitiftir. $f$ dönüşümü doğrusaldır ve $u$ ile $v$'yi sabit bırakır. Bu yüzden $\nu_f(x) = u \times v = (0, 0, 1)$ olur. Bu vektör $f(x) = (0, 0, -1)$ noktasında durur ve orada merkeze doğru bakar.
2. $c_t'(s) = 2\pi i e^{2\pi i s} (1 + 2t e^{2\pi i s})$ olur. Bu, ancak ve ancak $2t = 1$ ve $e^{2\pi i s} = -1$ ise $0$'dır. Bu yüzden yalnız $t = 1/2$ kötüdür ve orada $s = 1/2$ olur.
3. Gömülü bir kürenin uzayda bir iç tarafı ve bir dış tarafı vardır. Gömmelerden geçen bir hareket boyunca kırmızı taraf dış taraf olarak kalır, çünkü $\nu_{f_t}$ birinden öbürüne sıçrayamaz. $x \mapsto -x$ dönüşümünde kırmızı taraf içtedir. Bu yüzden kürenin içini dışına çeviren bir hareket, birebir olmayan dönüşümler içermek zorundadır.
:::

::: answer chk:hpri-regular
1. $c'(s) = 2\pi i \, e^{2\pi i s} \bigl( 1 + \frac{3}{4} e^{4\pi i s} \bigr)$ olur. Parantez, merkezi $1$ ve yarıçapı $\frac{3}{4}$ olan diskin içinde kalır ve bu disk $0$'ı içermez. Bu yüzden $c$ regülerdir ve parantezin derecesi $0$'dır. Dönme sayısı $1$'dir.
2. Normal biçimde bir eğri $0$'dan $0$ açısıyla başlar ve hızı $1$'dir. Taban noktası başka olan bir çemberin normal biçimi $c_0$'ınkiyle aynıdır. Bu yüzden $u_0 = u_1$ ve bütün $r$'ler için $c_r = c_0$ olur.
3. Teğet ilmekleri $S^1$ içinde yatar. Derecesi $0$ olmayan bir ilmek $S^1$'in her noktasından geçer, bu yüzden görüntüsünün dışında bir $q$ noktası yoktur. Sard teoremi de böyle bir nokta vermez, çünkü bir $S^1 \to S^1$ dönüşümünün kritik olmayan noktaları olabilir.
:::

::: answer chk:hpri-relations
1. Bağıntı, $L(e_1) > 0$ olan bütün $(x, y, L)$'lerin kümesidir. Açıktır. h-ilkesi geçerlidir. $(f, A)$ biçimsel bir çözüm, $a = A(e_1) > 0$ ve $b = A(e_2)$ olsun; $g(x_1, x_2) = \int_0^{x_1} a(s, x_2) \, ds$ koyalım. Taban dönüşümü $(1 - t)f + tg$, türevleri $a$ ve $(1 - t)b + t \partial_2 g$ olan ikililer $(f, A)$'yı $(g, dg)$'ye bağlar.
2. Hiç yoktur. Biçimsel bir çözümün her $T_xS^2$ üzerinde $L_x \neq 0$ olan bir doğrusal dönüşümü vardır. Kürenin metriğiyle bu dönüşüm, sıfırı olmayan bir $X$ vektör alanı için $L_x(v) = \langle X(x), v \rangle$ biçimindedir. O zaman her $x$ için $X(x)$ ve $x \times X(x)$, $T_xS^2$'nin bir tabanıdır ve $TS^2$ aşikârdır. Bu, @thm:vbd-ts2-nontrivial ile çelişir.
3. Bağıntı açık değildir. Bu yüzden, $\Psi$'ye $\eta$ uzaklığı içindeki bütün ikililerin onu sağladığı bir $\eta > 0$ yoktur. Yaklaşım bağıntının dışına çıkar.
:::

::: answer chk:hpri-loops
1. $\gamma(s) = 10 - 9 \cos 2\pi s$ ilmeği $1$'de başlar, $1$ ile $19$ arasında değerler alır ve ortalaması $10$'dur.
2. Düzlemin bütün noktaları. $\Omega$ kümesi açık ve bağlantılıdır, dışbükey örtüsü de $\mathbb{R}^2$'dir.
3. $\Gamma_{i,x}^1$ ilmekleri yalnız $x \in U_i$ için vardır. Onlarla $\gamma_x$, $x$'in $U_i$'den çıktığı yerde sıçrardı. $\chi_i(x)$ sayısı, $x$ henüz $U_i$'den çıkmadan $0$'a gider, bu yüzden $\Gamma_{i,x}^{\chi_i(x)}$ ilmeği sabit bir ilmeğe büzülür.
:::

::: answer chk:hpri-corrugation
1. $\gamma$'nın ortalaması $0 = f'$ olur. Bu yüzden $\Gamma(u) = \int_0^u \cos 2\pi s \, ds = \frac{1}{2\pi} \sin 2\pi u$, $f_N(x) = \frac{1}{2\pi N} \sin 2\pi N x$ ve $c_0 = \frac{1}{2\pi}$ olur.
2. Her $q$ için $\partial_jf(q) > 0$ olduğunu söyler. Bu yüzden formül ancak $f$ zaten $x_j$ yönünde artansa kullanılabilir.
3. İlmek, $0 \leq s < \frac{1}{2}(1 + f'(q))$ için $\gamma_q(s) = 1$, periyodun geri kalanı için $-1$'dir. Ortalaması $f'(q)$'dur. Bu yüzden $u = \frac{1}{2}(1 + f'(q))$ değerine kadar $\Gamma(q, u) = (1 - f'(q)) u$, sonra da $\Gamma(q, u) = (1 + f'(q))(1 - u)$ olur. Grafik bir çadırdır. Örnek, parçalar düz olsun diye $f'(q)$ yerine aralığın ortalama eğimi $\sigma$'yı alır.
:::

::: answer chk:hpri-ample
1. Evet. $e_1 \in H$ ise $L'(e_1) = L(e_1)$, $w$'ye bağlı değildir ve dilim $\mathbb{R}^2$ ya da boştur. $e_1 \notin H$ ise $v = e_1$ alırız. Dilim $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ olur; bu küme bağlantılıdır ve örtüsü $\mathbb{R}^2$'dir.
2. Hayır. Dilim $|w| < 1$ diskidir ve kendi dışbükey örtüsüdür.
3. Homotopi $K_{j-1}$ dışında hiçbir şeyi değiştirmemelidir. Orada $\chi_1 = 0$ olur, bu yüzden $\gamma_q(t\chi_1 N x_j) = \gamma_q(0) = A_j$ olur. $\gamma_q(tNx_j)$ ile sütun her yerde ilmek boyunca ilerler ve $t = 1$ anında $A_j$'de değil $\gamma_q(Nx_j)$'de dururdu.
:::

::: answer chk:hpri-immersions
1. Bir sınıf. Biçimsel bir daldırma, bir $S^1 \to \mathbb{R}^3$ dönüşümü ile bir $S^1 \to \mathbb{R}^3 \setminus \{\mathbf{0}\}$ dönüşümünden oluşan bir ikilidir. Her iki uzay da basit bağlantılı ve bağlantılıdır, bu yüzden bütün ikililer homotoptur.
2. Teorem, $C$'nin bir *komşuluğunda* holonom olan bir aile ister. Aile $t < 1/3$ için ve $t > 2/3$ için holonomdur. $t = 1/3$ olan noktaların bir komşuluğu, ailenin holonom olmadığı daha sonraki anları da içerir.
3. $x = (0, 0, 1)$ ve $t = \frac{1}{2}$ ile $A(v) = x \times v$ elde ederiz. Bu, $(1, 0, 0)$'ı $(0, 1, 0)$'a ve $(0, 1, 0)$'ı $(-1, 0, 0)$'a gönderir. Matris $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ olur.
:::

::: answer chk:hpri-flexible
1. Bir batırma açık bir dönüşümdür, bu yüzden $f(M)$ açıktır. Kompakttır, bu yüzden kapalıdır. $N$ bağlantılı olduğundan ve $M$ boş olmadığından $f(M) = N$ olur ve $N$ kompakttır. Bu yüzden kapalı bir manifoldun $k \geq 1$ olmak üzere $\mathbb{R}^k$'ye hiçbir batırması yoktur. Ama $M$ paralelleştirilebilirse ve boyutu en az $k$ ise, bir aşikârlaştırmanın ilk $k$ koordinatı biçimsel bir $M \to \mathbb{R}^k$ batırması verir.
2. $f(x) = \varepsilon x$ için $|df_x(v)| = \varepsilon|v| < |v|$ olur. $f(x) = -x$ için iki uzunluk eşittir, bu yüzden $f$ izometriktir.
3. $(1 - y\kappa_1(x)) c_1'(x)$ formülünde. $|y| < \frac{1}{4}$ ve $|\kappa_1| < 4$ için çarpan pozitiftir. Daha geniş bir bantta $\kappa_1(x) = 4$ olmasına izin verilseydi, $y = \frac{1}{4}$'teki paralel eğrinin türevi böyle bir noktada $\mathbf{0}$ olurdu.
:::

::: answer chk:hpri-computing
1. $1$'e yakın $u$ için $I_1 - u \, \partial_jf(q)$ dalgası, mutlak değeri $10^{-3}$ olan $I_2 - \partial_jf(q)$'ya yakındır. $u = 0$ için $0$'dır. Bu yüzden eğri $1/N$'nin her katında $10^{-3}/N$ kadar sıçrar.
2. $\zeta = 1$'de $A = i$, $Z = 0$, $S = 2$ ve $D = 1 + \sqrt{2}/16 \approx 1.0884$ olur. Bu yüzden $F_{0,1} = (2^{1/4} i / D, \ \sqrt{2}/4D) \approx (1.0926 \, i, \ 0.3248)$ olur. $\zeta = i$'de aynı $Z$, $S$, $D$ ile $A = -i$ ve $A\zeta = 1$ olur. Bu yüzden $F_{0,1} \approx (1.0926, \ 0.3248)$ olur. Simetrinin söylediği gibi, $R$ çeyrek dönüşü ikinci noktayı birinciye gönderir.
3. Lemma her $d$ için doğrudur. Ama $n(c)$'ye ortogonal bir $d$ vektörü için @eq:hpri-clear eşitsizliğinin sol tarafı $0$'dır ve test hiçbir zaman başarılı olmaz. Uzunluğu sabit olan bütün $d$'ler arasında $d \cdot n(c)$, $d$'nin yönü $n(c)$'nin yönü ise en büyüktür.
:::

## Alıştırmalar

::: solution exr:hpri-limacon
Karmaşık sayı olarak $c(t) = e^{it} + 2e^{2it}$ ve $c'(t) = ie^{it}(1 + 4e^{it})$ olur. $|1 + 4e^{it}| \geq 3$ olduğundan eğri regülerdir. $1 + 4e^{it}$ ilmeği, $0 \leq \mu \leq 1$ olmak üzere $\mu + 4e^{it}$ üzerinden $4e^{it}$ ilmeğine taşınabilir, bu yüzden $0$ etrafındaki derecesi $1$'dir. Bir çarpımın derecesi derecelerin toplamıdır. Bu yüzden $\operatorname{tn}(c) = 1 + 1 = 2$ olur.

$c(t) = c(t')$ ise $|c(t)|^2 = 5 + 4\cos t$ eşitliği $\cos t = \cos t'$ verir. Bu yüzden bir çift nokta için $t' = -t$ olur ve $c(-t) = \overline{c(t)}$, $c(t)$'nin gerçek olduğunu söyler: $\sin t + 2 \sin 2t = \sin t \, (1 + 4\cos t) = 0$. $\sin t = 0$ için $t$ ve $-t$ parametreleri aynıdır. Bu yüzden $\cos t = -\frac{1}{4}$ ve o zaman $c(t) = \cos t + 2(2\cos^2 t - 1) = -\frac{1}{4} - \frac{7}{4} = -2$ olur. Çift nokta $(-2, 0)$'dır.
:::

::: solution exr:hpri-one-double-point
$a$ ve $b$ çift noktadaki iki hız vektörü olsun. Eğri noktadan $a$ hızıyla ayrılır, $b$ hızıyla geri gelir, $b$ ile devam eder ve $a$ ile geri gelir. Bu yüzden iki basit kapalı eğriden oluşur ve her birinin çift noktada bir köşesi vardır. Birincinin köşesinde yön, $\alpha \in (-\pi, \pi)$ olan bir dış açıyla $b$'den $a$'ya değişir. Bu açı $\pi$ ya da $0$ değildir, çünkü teğet doğrular farklıdır. İkincinin köşesinde yön, $-\alpha$ ile $a$'dan $b$'ye değişir.

Basit kapalı eğriler hakkındaki teorem gereğince birinci eğrinin teğeti pürüzsüz kısmı boyunca $\pm 2\pi - \alpha$ kadar, ikincinin teğeti ise $\pm 2\pi + \alpha$ kadar döner. Toplam $4\pi$, $0$ ya da $-4\pi$'dir. Bu yüzden dönme sayısı $2$, $0$ ya da $-2$'dir.

@ex:hpri-turning içindeki sekiz eğrisinin dönme sayısı $0$'dır. @exr:hpri-limacon alıştırmasındaki eğrininki $2$'dir, ters yönle ise $-2$'dir. Her ikisinin de tek bir çift noktası vardır.
:::

::: solution exr:hpri-det-ample
1. $H$, $h$ tarafından gerilsin ve $L(h) = z$ olsun. $z = \mathbf{0}$ ise dilim boştur. Değilse $\det(z, w) \neq 0$ olan $w$'lerin kümesidir. Bunlar $\mathbb{R}z$ doğrusunun iki yanındaki iki açık yarı düzlemdir. Her biri bir bileşendir ve kendi dışbükey örtüsüdür. Bu yüzden bağıntı bol değildir.
2. Evet. $L(h) \neq \mathbf{0}$ ise dilim $\mathbb{R}^2$'dir. $L(h) = \mathbf{0}$ ise $\mathbb{R}^2 \setminus \{\mathbf{0}\}$'dır; bu küme bağlantılıdır ve örtüsü $\mathbb{R}^2$'dir.
3. Bir $f$ dönüşümü üzerinde biçimsel bir çözüm varsa, $f$'ye yakın olan ve diferansiyeli hiçbir yerde $0$ olmayan bir dönüşüm vardır. Küre için $(x, y, z) \mapsto (x, y)$ izdüşümü bir çözümdür: izdüşümün çekirdeği düşey doğrultudur, bu yüzden diferansiyelin her teğet düzlemdeki rankı en az $1$'dir.
:::

::: solution exr:hpri-half-circle
1. İlmek eşit açılarda eşit süreler geçirir. Bu yüzden ortalaması $\frac{1}{\pi} \int_{-\pi/2}^{\pi/2} e^{i\theta} \, d\theta = \frac{2}{\pi}$ olur.
2. Bunlar $\{|g| < 1, \operatorname{Re} g > 0\}$ açık yarı diskinin noktaları ve $B$'nin noktalarıdır.

*Başka nokta yoktur.* Ortalama, $B$'nin kapalı olan dışbükey örtüsünde yatar. Bu, kapalı yarı disktir. Ortalama, $|g| = 1$ olan $g$ olsun. O zaman integrali alınan fonksiyon en az $0$ olmak üzere $\int_0^1 (1 - \operatorname{Re}(\overline{g}\gamma)) \, ds = 0$ olur. Bu yüzden her yerde $\gamma = g$ ve $g \in B$ olur. $\operatorname{Re} g = 0$ ise her yerde $\operatorname{Re} \gamma = 0$ olur. Bu yüzden $\gamma$ yalnız $i$ ve $-i$ değerlerini alır ve süreklilikten dolayı sabittir.

*Bütün bu noktalar.* $B$'nin bir noktası sabit ilmeğin ortalamasıdır. Açık yarı diskin bir $g$ noktası, $B$'nin dışbükey örtüsünün içindedir. Bu yüzden 1. kısımdaki ilmek $g$'yi çevreler. @lem:hpri-loop ispatının 3. adımı, hızı ortalama $g$ olacak şekilde değiştirir. Bu adım yalnız ilmeğin $g$'yi çevrelediğini kullanır, kümenin açık olduğunu kullanmaz.
:::

::: solution exr:hpri-eight-disc
1. $c'(s) = df_{e^{2\pi i s}}(2\pi i e^{2\pi i s})$ olduğundan ve $df$ birebir olduğundan $c$ regülerdir. $0 \leq r \leq 1$ için $s \mapsto df_{re^{2\pi i s}}(i e^{2\pi i s})$ ilmeklerini ele alalım. Bunların sıfırı yoktur ve $r$'ye sürekli bağlıdırlar. Bu yüzden $c'/|c'|$'nin derecesi $s \mapsto df_{\mathbf{0}}(i e^{2\pi i s})$ ilmeğinin derecesidir. Determinantı pozitif olan matrislerin grubu bağlantılıdır. Bu yüzden bu ilmek, $\det df_{\mathbf{0}} > 0$ ise $ie^{2\pi i s}$ ilmeğine, $\det df_{\mathbf{0}} < 0$ ise onun ayna görüntüsüne taşınabilir. Derece $1$ ya da $-1$'dir. Sekiz eğrisininki $0$'dır.

2. $f^{-1}(p)$ kümesi kompakt diskin kapalı bir alt kümesidir ve noktaları yalıtılmıştır, çünkü $f$ yerel bir difeomorfizmadır. Bu yüzden sonludur ve sınırla kesişmez. $\overline{D_1}, \dots, \overline{D_r}$, noktalarının etrafında küçük ayrık kapalı diskler olsun. $\eta$, $p$ etrafındaki açı formu olsun; böylece bir ilmeğin dolanım sayısı, $\eta$'nın integralinin $\frac{1}{2\pi}$ katıdır. Bu form kapalıdır. $\overline{D} \setminus \bigcup D_i$ üzerinde $f^*\eta$ için Stokes teoremi (@thm:stk-stokes) gereğince $c$'nin dolanım sayısı, $f(x_i + \varrho e^{2\pi i s})$ ilmeklerinin dolanım sayılarının toplamıdır; burada $x_i$, $D_i$'nin merkezi, $\varrho$ da yarıçapıdır. Küçük $\varrho$ için $\bigl( f(x_i + \varrho e^{2\pi i s}) - p \bigr)/\varrho$ vektörü $df_{x_i}(e^{2\pi i s})$ vektörüne yakındır. Bu yüzden bu dolanım sayısı $\det df_{x_i}$'nin işaretidir. Disk bağlantılıdır, bu yüzden işaret $\overline{D}$'nin bütün noktaları için aynıdır.

3. $c'(\theta) = (-\sin\theta, 3\cos 3\theta)$ olur. $\sin\theta = 0$ ise $\cos 3\theta = \pm 1$ olur, bu yüzden $c$ regülerdir. Teğet, yalnız $\theta = 0$'da $(0, 1)$ yönünü gösterir ve orada $-\sin\theta$ pozitiften negatife geçer. Bu yüzden yön, $(0, 1)$'den sağdan sola, pozitif yönde, bir periyotta bir kez geçer. Bu yüzden derece $1$'dir.

$p = (p_1, 0)$ etrafındaki dolanım sayısı için $c$'nin, $p$'nin sağındaki ışını nasıl kestiğini sayarız: yukarı doğru $+1$ ile, aşağı doğru $-1$ ile. Eğri birinci ekseni $\theta = 0$'da, yukarı doğru, $x = 1$'de, $\theta = \pm\pi/3$'te ise aşağı doğru, $x = \frac{1}{2}$'de keser. Öbür kesişmelerde $x < 0$ olur. Bu yüzden dolanım sayısı $p_1 = \frac{3}{4}$ için $1$, $p_1 = 0$ için $1 - 2 = -1$ olur. İşaretler farklıdır. 2. kısım gereğince sınırı bu eğri olan daldırılmış bir disk yoktur.
:::

::: solution exr:hpri-rank-ample
1. $S = W_1 \cup \dots \cup W_l$ ve $w_0, w_1 \notin S$ olsun. $w_0$'dan $z$'ye giden doğru parçası $W_i$ ile kesişiyorsa $z$, $w_0$ ve $W_i$ tarafından gerilen afin alt uzayda yatar. Bunun koboyutu en az $1$'dir. Aynısı $w_1$ için de doğrudur. Sonlu sayıda öz afin alt uzay $\mathbb{R}^n$'yi doldurmaz. Bu yüzden her iki doğru parçasının da $S$'den kaçındığı bir $z$ vardır ve $\mathbb{R}^n \setminus S$ bağlantılıdır.

$w \in S$ olsun. $w$'yi içeren $W_i$'lerin hiçbirine paralel olmayan bir $e$ birim vektörü seçelim. Küçük $\mu > 0$ için $w \pm \mu e$ noktaları bu $W_i$'lerde değildir. Öbür $W_i$'lerde de değildirler, çünkü onlar kapalıdır ve $w$'yi içermezler. Bu yüzden $w$, $S$'nin dışındaki iki noktanın ortasıdır.

2. Ancak ve ancak $0$ olmayan bir $r \times r$ minör varsa $\operatorname{rank} L \geq r$ olur. Bu yüzden bağıntı açıktır. $\varrho$, $L|_H$'nin rankı olsun. $L'$'nin rankı $w \in L(H)$ ise $\varrho$, değilse $\varrho + 1$ olur. Bu yüzden dilim $\varrho \geq r$ için bütün $T_yN$'dir, $\varrho < r - 1$ için boştur, $\varrho = r - 1$ için de $T_yN \setminus L(H)$'dir. Son durum ortaya çıkar, çünkü $r - 1 \leq m - 1$ olur. Burada $L(H)$'nin koboyutu $n - r + 1$'dir. $r < n$ için bu en az $2$'dir ve 1. kısım bağıntının bol olduğunu gösterir. $r = n$ için $1$'dir, dilim iki açık yarı uzaydan oluşur ve bağıntı bol değildir.

$r = m < n$ için bu yine @prop:hpri-immersions-ample önermesidir. $r = n$ için batırmaların bağıntısıdır.
:::

::: solution exr:hpri-genus-two
1. $\Sigma$ yüzeyi $T_1$ ve $T_2$ simitlerinin bağlantılı toplamıdır (@def:cw-connected-sum). Bu yüzden $T_1 \setminus D_1$, $T_2 \setminus D_2$ ve iki sınır çemberini birleştiren bir $S^1 \times [-1, 1]$ tüpünden oluşur. $D_i$ için $(\frac{1}{2}, \frac{1}{2})$ noktası etrafındaki $0.45$ yarıçaplı açık diski alırız.

*Deliği büyütün.* @ex:hpri-torus-point örneğindeki gibi $\Sigma \setminus \{q\}$, $q$ etrafındaki kapalı bir $\overline{E}$ diski için $\Sigma \setminus \overline{E}$'ye difeomorftur. $q$'yu tüpün içine taşıyabiliriz. $J \subset S^1$ kısa bir açık yay olsun ve $\overline{E}$, $(S^1 \setminus J) \times [-1, 1]$'i içeren ve her iki simidin de biraz içine uzanan bir disk olsun. O zaman $\Sigma \setminus \overline{E}$; $T_1 \setminus D_1$, $T_2 \setminus D_2$ ve $J \times [-1, 1]$ bandının birleşiminde yatar.

*Daldırma.* $T \setminus D_i$ kompakt kümesi örnekteki $W$ açık kümesinde yatar. Bu yüzden $g$ onun bir komşuluğunda bir daldırmadır. Birinci simit için $g$'yi, ikincisi için $g$'yi ve ardından sağa doğru uzun bir ötelemeyi kullanın. $J$ kısaysa $g$, $\partial D_i$ çemberinin $J$ yayı yakınında birebirdir. Düzlemde, birinci yayın görüntüsünden $D_1$ tarafında ortogonal olarak ayrılan ve ikinci yayın görüntüsüne $D_2$ tarafından ortogonal olarak varan bir yol seçin. Bu yolun etrafındaki ince bir şerit, bandın bir daldırmasıdır. Resmin öbür kısımlarını kesebilir. Yüzey yönlendirilmiştir ve bütün parçalar yönlendirmeyi korur, bu yüzden şerit her iki uçta da burulmadan uyar. İki yayın yakınında bir pürüzsüzleştirmeden sonra $\Sigma \setminus \overline{E}$'nin bir daldırmasını elde ederiz.

2. $f$, bir $B$ yüzeyinin düzleme bir daldırması olsun. $\det(df_x(u), df_x(v)) > 0$ ise $T_xB$'nin bir $(u, v)$ tabanına pozitif diyelim. Bu, $B$'nin bir yönlendirmesidir. Möbius şeridinin yönlendirmesi yoktur (@prop:stk-mobius). Bu yüzden düzleme daldırması yoktur.

Aynı akıl yürütme, $df_x$ yerine $A_x$ ile, biçimsel bir $(f, A)$ daldırması için de işler. Bu yüzden @thm:hpri-open-manifolds ile bir çelişki yoktur: Möbius şeridi açıktır, ama biçimsel bir daldırma yoktur.
:::

::: solution exr:hpri-loop-plane
1. $\Omega$ açık olduğundan $\operatorname{conv} \Omega$ kümesi açıktır. Bu yüzden merkezi $g$ olan küçük bir kare içerir. Her köşe, $\Omega$'nın sonlu sayıda noktasının dışbükey bileşimidir. $q_1, \dots, q_r$ bütün bu noktalar olsun. O zaman $g$, onların dışbükey örtüsünün içindedir. $\Omega$ açık ve bağlantılı olduğundan $b$'den başlayıp $q_1, \dots, q_r$'den geçen ve $b$'ye dönen kapalı bir $\kappa \colon [0, 1] \to \Omega$ çokgeni vardır. $z = \int_0^1 \kappa$ onun ortalaması olsun. İlmek, zamanı $\varepsilon$ ile çarpılmış olarak $\kappa$ boyunca ilerler ve $q_i$'de $\tau_i$ süresince durur. Bütün süre $\varepsilon + \sum \tau_i = 1$'dir ve ortalama şudur:
$$ \varepsilon z + \sum_{i=1}^r \tau_i q_i . $$

2. $g_\varepsilon = (g - \varepsilon z)/(1 - \varepsilon)$ koyalım. $\varepsilon \to 0$ için bu $g$'ye yakınsar. Bu yüzden küçük $\varepsilon > 0$ için $q_i$'lerin dışbükey örtüsünde yatar ve $\lambda_i \geq 0$ ile $\sum \lambda_i = 1$ olmak üzere $g_\varepsilon = \sum \lambda_i q_i$ olur. $\tau_i = (1 - \varepsilon)\lambda_i$ alalım. O zaman $\varepsilon + \sum \tau_i = 1$ olur ve ortalama $\varepsilon z + (1 - \varepsilon) g_\varepsilon = g$ olur.

3. $\kappa$'yı süreler seçilmeden önce pürüzsüz yapın: her kenar boyunca @eq:pou-step ile verilen $h$ basamağıyla ilerleyin. O zaman $\kappa$ her köşenin yakınında, $q_i$'lerin yakınında ve uçlarının yakınında sabittir. $q_i$'de bir duruş ve periyodik genişletme ilmeği pürüzsüz bırakır. Noktalar aynı kalır. Ortalama $z$ başka bir nokta olabilir, 1. ve 2. kısımlar onunla da işler.

4. Çokgen, $\Omega$'nın bağlantılı ve açık olmasını gerektirir: bağlantılı bir açık küme çokgenlerle bağlantılıdır. $g$'nin sonlu sayıda noktanın örtüsünün *içinde* olması, $\Omega$'nın açık olmasını gerektirir. @exr:hpri-half-circle alıştırmasında küme açık değildir ve örtüsünün $|s| < 1$ olan $si$ noktaları ortalama değildir.
:::

::: solution exr:hpri-torus-curves
1. Biçimsel bir daldırma, $f \colon S^1 \to T$ ve $\alpha \colon S^1 \to \mathbb{R}^2 \setminus \{\mathbf{0}\}$ dönüşümlerinden oluşan bir $(f, \alpha)$ ikilisidir ve ikisi birbirinden bağımsız olarak hareket ettirilebilir. $f$'yi, $(a, b) \in \mathbb{Z}^2$ olmak üzere $\tilde{f}(s + 1) = \tilde{f}(s) + (a, b)$ olan bir $\tilde{f} \colon \mathbb{R} \to \mathbb{R}^2$ dönüşümüne yükseltin. Bu vektör yükseltmeye bağlı değildir ve bir homotopi boyunca sabittir, çünkü zamana sürekli bağlı olan bir tam sayı vektörüdür. İki dönüşümün vektörü aynıysa, yükseltmeleri arasındaki doğru parçaları bir homotopi verir. $\alpha$ için $\alpha/|\alpha|$'nın $k$ derecesi yegâne değişmezdir (@prop:fgrp-circle-classes). Bu yüzden sınıflar $(a, b, k)$ üçlülerine karşılık gelir.

2. $1 < 2$ olduğundan @thm:hpri-smale-hirsch uygulanır. Daldırmaların sınıfları da $(a, b, k)$ üçlülerine karşılık gelir ve her üçlü ortaya çıkar.

3. $k \neq 0$ ve $R > |(a, b)|$ için şu geçerlidir:
$$ c(s) = s \, (a, b) + \frac{R}{2\pi i k} \, e^{2\pi i k s} \quad \text{eğrisinin türevi şudur:} \quad c'(s) = (a, b) + R e^{2\pi i k s} . $$
Türevin sıfırı yoktur ve derecesi $k$'dir. Bu yüzden $c$, $(a, b, k)$'ye aittir; $(a, b) = (0, 0)$ için de böyledir. $k = 0$ ve $(a, b) \neq (0, 0)$ için türevi sabit olan $c(s) = s(a, b)$ eğrisini alın. $(0, 0, 0)$ üçlüsü küçük bir sekiz eğrisine aittir.

$c(s) = (s, 0)$ doğrusu ile $(1, 0, 1)$ sınıfının eğrisi ilmek olarak homotoptur, ama düzenli homotop değildir. İkincisi, üzerinde küçük bir ilmek bulunan doğruya benzer.
:::

::: solution exr:hpri-diffeo-turning
$\psi(tx) - \psi(\mathbf{0}) = \int_0^1 \frac{d}{d\tau} \psi(\tau t x) \, d\tau = t \int_0^1 d\psi_{\tau t x}(x) \, d\tau$ olur. Bu yüzden $\psi_t(x) = \int_0^1 d\psi_{\tau t x}(x) \, d\tau$ eşitliği $t \neq 0$ için geçerlidir. Sağ taraf bütün $t$'ler için $(t, x)$'e göre pürüzsüzdür ve $\psi_0 = d\psi_{\mathbf{0}}$ olur. $t \neq 0$ için $\psi_t$ dönüşümü bir difeomorfizmadır, $\psi_0$ ise tersinir bir doğrusal dönüşümdür. Bu yüzden $\psi_t \circ c$, $0 \leq t \leq 1$, $d\psi_{\mathbf{0}} \circ c$'den $\psi \circ c - \psi(\mathbf{0})$'a bir düzenli homotopidir. Bir öteleme türevi değiştirmez. Bu yüzden $\operatorname{tn}(\psi \circ c) = \operatorname{tn}(d\psi_{\mathbf{0}} \circ c)$ eşitliği @prop:hpri-turning gereğince doğrudur.

$\det d\psi_{\mathbf{0}} > 0$ ise $d\psi_{\mathbf{0}}$'dan $I$'ya tersinir matrislerden oluşan pürüzsüz bir yol vardır ve bu yol $d\psi_{\mathbf{0}} \circ c$'den $c$'ye bir düzenli homotopi verir. Determinant negatifse $(x, y) \mapsto (x, -y)$ yansımasına böyle bir yol vardır. $c$'nin ayna görüntüsünün dönme sayısı $-\operatorname{tn}(c)$'dir. $\det d\psi$'nin işareti bütün noktalarda aynıdır, çünkü düzlem bağlantılıdır.
:::

::: solution exr:hpri-frames
1. @prop:hpri-explicit ispatında $C$ dönüşümü $p = 1$ için birebirdir ve $E$, $C \circ G_{t,1}$'in değerlerini içeren bir küme üzerinde birebirdir. Bu yüzden kutup olmayan noktalar için $F_{t,1}$ bazı noktalarda aynı değeri ancak ve ancak $G_{t,1}$ aynı değeri alıyorsa alır. İki kutbun her ikisi de $\mathbf{0}$'a gider. Başka hiçbir nokta oraya gitmez: $E(w, z) = \mathbf{0}$ olması $w = 0$ ve $z = -1/a$ gerektirir ve bu, $1 + 2az > 0$ koşulunu bozar. Bu yüzden $\mathbf{0}$ yalnız iki noktanın görüntüsüdür. $F_{-t,1}$ ve $F_{t,1}$ dönüşümleri, kürenin bir difeomorfizması ve uzayın bir dönmesi kadar farklıdır, bu yüzden üçlü noktalarının sayısı eşittir.

2. $t = 0$ için $w = i(hu + \overline{u})$ olur ve bu ancak ve ancak $h = -\overline{u}^2$ ise $0$'dır. Sağ taraf gerçek olmalıdır, bu yüzden $\overline{u}^2 = 1$ ve $h = -1$ ya da $\overline{u}^2 = -1$ ve $h = 1$ olur. Bu, $(h, \varphi) = (-1, 0), (-1, \pi), (1, \frac{\pi}{2}), (1, -\frac{\pi}{2})$ dört noktasını verir. Her durumda $\sin 2\varphi = 0$, bu yüzden $z = 0$ olur. Dört yaprak orijinde buluşur.

3. Program, `examples/G9/immersions/triple.go` içindeki `TriplePoints` programıdır. Bilinmeyenler silindirin üç noktasıdır, yani altı sayıdır; $G(h_1, \varphi_1) = G(h_2, \varphi_2) = G(h_3, \varphi_3)$ denklemleri de altı tanedir. Yöntem, üçlülerden oluşan bir ızgarada başlar ve noktalardan ikisinin eşit olduğu çözümleri atar. Şunları bulur:

- $t = 0$ için bir nokta, 2. kısımdaki dörtlü nokta;
- $i \leq 37$ olmak üzere her $t = 0.015 \, i$ için, yani $t \leq 0.555$ için dört üçlü nokta;
- $i \geq 38$ için, yani $t \geq 0.570$ için hiçbir üçlü nokta.

Bednorz ve Bednorz, üçlü noktaların ikişer ikişer buluşup kaybolduğu anı hesaplar: $t = (\sqrt{17} - 3)/2 \approx 0.5616$ [@bednorz2019]. Bu an $0.555$ ile $0.570$ arasında yatar.

Küçük $t$ için dörtlü nokta dört üçlü noktaya ayrılır: bunların her biri dört yapraktan üçüne aittir.

Program bu sayıları ispatlamaz. Hiçbir başlangıç noktası ona götürmezse bir çözüm gözden kaçabilir. Ayrıca kayan noktalı hesapta küçük bir artık, yakında kesin bir çözüm olduğunu ispatlamaz. Newton yönteminin bir aralık sürümü, bulunan çözümleri ispatlardı. Başka çözüm olmadığı iddiası için @alg:hpri-crease-test içindeki gibi bütün kutuların bir testi gerekir.

Bir dörtlü noktanın ortaya çıkması rastlantı değildir. Banchoff ve Max'ın bir teoremi, kürenin içini dışına çeviren her hareketin bir dörtlü noktası olduğunu söyler. Hughes başka bir ispat verdi [@hughes1985].
:::

::: solution exr:hpri-lean-loop
$(g_1, g_2)$ noktası etrafında, yarıçapı $R = 1 + |g_1| + |g_2|$ olan bir çemberi sabit $g_3$ yüksekliğinde alın. Ortalaması $g$'dir, çünkü kosinüs ve sinüsün bir periyot üzerindeki ortalamaları $0$'dır. Eksen, çemberin içinde bir noktadır, çünkü $g_1^2 + g_2^2 < R^2$ olur.

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv

open Real

example (g : ℝ × ℝ × ℝ) : ∃ γ : ℝ → ℝ × ℝ × ℝ,
    ContDiff ℝ ⊤ γ ∧ (∀ s, γ (s + 1) = γ s) ∧
    (∀ s, (γ s).1 ≠ 0 ∨ (γ s).2.1 ≠ 0) ∧
    ∫ s in (0 : ℝ)..1, (γ s).1 = g.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.1 = g.2.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.2 = g.2.2 := by
  obtain ⟨a, b, c⟩ := g
  set R := 1 + |a| + |b| with hR
  have hcos : ∫ s in (0 : ℝ)..1, cos (2 * π * s) = 0 := by
    rw [intervalIntegral.integral_comp_mul_left cos (by positivity : 2 * π ≠ 0)]
    simp [sin_two_pi]
  have hsin : ∫ s in (0 : ℝ)..1, sin (2 * π * s) = 0 := by
    rw [intervalIntegral.integral_comp_mul_left sin (by positivity : 2 * π ≠ 0)]
    simp [cos_two_pi]
  refine ⟨fun s => (a + R * cos (2 * π * s), b + R * sin (2 * π * s), c),
    by fun_prop, fun s => ?_, fun s => ?_, ?_, ?_, by simp⟩
  · have h : 2 * π * (s + 1) = 2 * π * s + 2 * π := by ring
    simp only [h, cos_add_two_pi, sin_add_two_pi]
  · by_contra! h
    have h1 : R * cos (2 * π * s) = -a := by linarith [h.1]
    have h2 : R * sin (2 * π * s) = -b := by linarith [h.2]
    have h3 : R ^ 2 = a ^ 2 + b ^ 2 := by
      calc R ^ 2 = (R * cos (2 * π * s)) ^ 2 + (R * sin (2 * π * s)) ^ 2 := by
            linear_combination -R ^ 2 * sin_sq_add_cos_sq (2 * π * s)
        _ = a ^ 2 + b ^ 2 := by rw [h1, h2]; ring
    nlinarith [abs_nonneg a, abs_nonneg b, sq_abs a, sq_abs b,
      mul_nonneg (abs_nonneg a) (abs_nonneg b)]
  · rw [intervalIntegral.integral_add (by simp) (by
      apply Continuous.intervalIntegrable; fun_prop)]
    simp [hcos]
  · rw [intervalIntegral.integral_add (by simp) (by
      apply Continuous.intervalIntegrable; fun_prop)]
    simp [hsin]
```
:::

::: solution exr:hpri-space-classes
1. Bu, 2. kısmın $N = \mathbb{R}^n$ durumudur: $\mathbb{R}^n$'deki herhangi iki ilmek homotoptur.

2. $TN$'nin bir aşikârlaştırmasıyla $S^1$'in $N$'ye biçimsel bir daldırması, $f \colon S^1 \to N$ ve $\alpha \colon S^1 \to \mathbb{R}^n \setminus \{\mathbf{0}\}$ dönüşümlerinden oluşan bir ikilidir. İkinci uzay $S^{n-1}$'e homotopi denktir ve $n - 1 \geq 2$ olur. Bu yüzden bağlantılı ve basit bağlantılıdır (@prop:fgrp-sphere) ve bütün $\alpha$ dönüşümleri homotoptur. Bu yüzden iki biçimsel daldırma ancak ve ancak $f$ dönüşümleri homotop ise homotoptur; burada taban noktası hareket edebilir. $1 < n$ olduğundan uygulanabilen @thm:hpri-smale-hirsch gereğince aynısı daldırmaların düzenli homotopisi için de doğrudur.

$N$'deki bir ilmek pürüzsüz bir $f$ ilmeğine homotoptur (@cor:trnv-smooth-homotopy). Sabit bir $\alpha \neq \mathbf{0}$ ile bu, biçimsel bir daldırmadır. Teoremin 1. kısmı onu bir daldırmaya bağlar ve taban dönüşümleri ilmeklerin bir homotopisidir.

3. $S^3$ ve $SO(3)$ grupları paralelleştirilebilir (@prop:lgp-orientable), $S^1 \times \mathbb{R}^2$ de öyledir.

- $S^3$'te bütün ilmekler homotoptur, bu yüzden bir sınıf vardır.
- $\pi_1(SO(3))$ grubunun iki elemanı vardır. Değişmelidir, bu yüzden hareket eden bir taban noktası önem taşımaz ve iki sınıf vardır.
- $S^1 \times \mathbb{R}^2$'de ilmekler birinci bileşenlerinin derecesiyle sınıflandırılır. Bu yüzden her tam sayı için bir sınıf vardır.
:::

::: solution exr:hpri-sphere-two-classes
@ex:hpri-sphere-curves gereğince düzenli homotop eğrilerin işareti aynıdır. Karşıtını gösterelim.

1. $1/z = \overline{z}/|z|^2$ olduğundan şunu elde ederiz:
$$ \psi(1/z) = \frac{\bigl( 2\overline{z}/|z|^2, \ 1/|z|^2 - 1 \bigr)}{1/|z|^2 + 1} = \frac{\bigl( 2\overline{z}, \ 1 - |z|^2 \bigr)}{1 + |z|^2} . $$
Bu yüzden $\psi(1/z)$, $\psi(z) = (x, y, z')$ noktasından $(x, y, z') \mapsto (x, -y, -z')$ dönüşümüyle elde edilir. Bu, birinci eksen etrafında $\pi$ açısıyla dönmedir. $0 \leq t \leq 1$ olmak üzere $\pi t$ kadar dönmeler, $\psi \circ c$'yi küre üzerindeki regüler eğrilerden geçerek $\psi \circ (1/c)$'ye taşır.

2. $1/c$'nin türevi $-c'/c^2$'dir. Bu yüzden sıfırı yoktur ve yönünün derecesi, $c'$'nün derecesi eksi $c$'nin derecesinin iki katıdır. $-1$ çarpanının derecesi $0$'dır.

3. $1/|k| < \mu < 1$ olan bir $\mu$ seçin ve $c(s) = e^{2\pi i s} + \mu e^{2\pi i k s}$ koyun. Birinci terim mutlak değerce daha büyüktür, bu yüzden $0$ etrafındaki dolanım sayısı $1$'dir. $2\pi i (e^{2\pi i s} + \mu k e^{2\pi i k s})$ türevinde ikinci terim daha büyüktür, bu yüzden dönme sayısı $k$'dir. $-1$ dolanım sayısı için aynı şekilde $e^{-2\pi i s} + \mu e^{2\pi i k s}$ alın.

4. $c$, $S^2$ üzerinde regüler bir kapalı eğri olsun. $S^1$'in bütün noktaları kritiktir, bu yüzden @thm:pou-sard gereğince görüntünün dışında bir nokta vardır. Kürenin bir dönmesi onu kuzey kutbuna getirir ve yoldaki dönmeler bir düzenli homotopi verir. Bu yüzden kuzey kutbundan geçen bir eğri önce ondan uzaklaştırılır ve her eğri, düzlemdeki bir $c$ eğrisiyle $\psi \circ c$'ye düzenli homotoptur. @thm:hpri-whitney-graustein gereğince küre üzerindeki sınıfı yalnız $k = \operatorname{tn}(c)$'ye bağlıdır. Bu sınıf için $[k]$ yazalım.

1 ile 3 arasındaki kısımlar $|k| \geq 2$ için $[k] = [k - 2]$ ve $[k] = [k + 2]$ verir. $e^{2\pi i s}$ çemberinde $k = 1$ ve $w = 1$ olur, bu yüzden $[1] = [-1]$ olur. Bu yüzden çift $k$ için $2$'lik adımlarla $[0]$'a, tek $k$ için $[1]$'e gideriz. İşaret $\varepsilon = (-1)^k$'dir. Bu yüzden işareti aynı olan iki eğri aynı sınıftadır ve tam olarak iki sınıf vardır.
:::

::: solution exr:hpri-twice-dimension
1. $2m \geq 2m$ olduğundan @cor:trnv-generic. Daldırmalar her $d_q$ uzaklığında, yani $q$ mertebesine kadar bütün türevlerle birlikte $f$'ye yakındır. Oradaki ispat, rankı küçük olan jetlerin kümelerine transversalliği kullanır.

2. @thm:msrd-whitney gereğince $M \subseteq \mathbb{R}^K$ alabiliriz. $UM$, $M$'nin birim teğet vektörlerinin kümesi olsun. Bu, $2m - 1$ boyutlu bir manifolddur, $TM$ üzerindeki $|v|^2$ fonksiyonunun bir seviye kümesidir. $\mathcal{L}$, $B \colon \mathbb{R}^K \to \mathbb{R}^{2m}$ doğrusal dönüşümlerinin uzayı ve $UM \times \mathcal{L}$ üzerinde $\Phi(v, B) = Bv$ olsun. $v \neq \mathbf{0}$ olduğundan $\mathbb{R}^{2m}$'nin her vektörü $B'v$ biçimindedir. Bu yüzden $\Phi$ bir batırmadır. @thm:trnv-parametric gereğince $v \mapsto Bv$ dönüşümü hemen her $B$ için $\{\mathbf{0}\}$'a transversaldir. $\dim UM < 2m$ olduğundan bu dönüşümün sıfırı yoktur. Bu yüzden $B$'nin $M$'ye $g_0$ kısıtlaması bir daldırmadır.

3. Hedef $\mathbb{R}^{2m}$'dir, bu yüzden bütün teğet uzayları aynıdır. Bu yüzden $(f, dg_0)$, taban dönüşümü $f$ olan biçimsel bir daldırmadır. $m < 2m$ olduğundan daldırmaların bağıntısı açık ve boldur. $P$ için bir nokta ve $C = \varnothing$ ile @thm:hpri-ample, $(f, dg_0)$'dan $|g - f| < \delta$ olan holonom bir $(g, dg)$ ikilisine bir homotopi verir.

4. $(f, e^{2\pi i k s})$ ikilisi $S^1$'in $\mathbb{C}$'ye biçimsel bir daldırmasıdır. 3. kısımdaki gibi, $|c - f| < \varepsilon$ olan regüler bir kapalı $c$ eğrisi vardır ve $(c, c')$, $(f, e^{2\pi i k s})$'ye homotoptur. Bu yüzden $c'/|c'|$'nin derecesi $k$'dir.

1\. kısımda türevler de yakındır. $f$ regülerse ve $d_1(f, g)$ küçükse $g$'nin dönme sayısı aynıdır. Bu kısımda yalnız değerler yakındır. $c$ eğrisi $f$'yi birçok küçük dalga ya da ilmekle izler ve $c'$, $f'$'den uzaktır.
:::

::: solution exr:hpri-corrugation-constant
1. $\beta(s) = \gamma_q(s) - \partial_jf(q)$ olsun. $[0, 1]$ üzerindeki integrali $\mathbf{0}$'dır. Bu yüzden $0 \leq u \leq 1$ için $\Gamma(q, u) = \int_0^u \beta = -\int_u^1 \beta$ olur ve şunu elde ederiz:
$$ 2 |\Gamma(q, u)| \leq \int_0^u |\beta| + \int_u^1 |\beta| = \int_0^1 |\beta| . $$
$\Gamma$'nın $u$'ya göre periyodu $1$ olduğundan bu bütün $u$'lar için geçerlidir.

2. Cauchy ve Schwarz eşitsizliği gereğince ve $\partial_jf$, $\gamma_q$'nun ortalaması olduğundan şu geçerlidir:
$$ \Bigl( \int_0^1 |\beta| \Bigr)^2 \leq \int_0^1 |\beta|^2 = \int_0^1 |\gamma_q|^2 - |\partial_jf(q)|^2 \leq \ell^2 - |\partial_jf(q)|^2 . $$
Şimdi $|f_N - f| = |\Gamma(q, Nx_j)|/N$ ve 1. kısım iddiayı verir.

3. $\mathbb{R}$ üzerinde $f = 0$ olsun. Küçük $\mu > 0$ için $\gamma$, değerleri $[-1, 1]$'de olan, tek fonksiyon olan, $[0, \frac{1}{2}]$ üzerinde en az $0$ ve $[\mu, \frac{1}{2} - \mu]$ üzerinde $1$'e eşit olan pürüzsüz bir ilmek olsun. Ortalaması $0$'dır ve $\ell = 1$ olur. Bu yüzden sınır $1/2N$'dir. $x = 1/2N$'de $f_N(x) = \frac{1}{N} \int_0^{1/2} \gamma \geq \frac{1}{N}(\frac{1}{2} - 2\mu)$ olur. $\mu \to 0$ için bu, sınıra istediğimiz kadar yaklaşır.

4. Burada $|c'| = 2\pi$ ve $\ell = 6\pi$ olur. Bu yüzden $\frac{1}{2}\sqrt{36\pi^2 - 4\pi^2} = 2\sqrt{2}\,\pi \approx 8.886$ ve $|c_N - c| \leq 8.886/N$ olur. Tabloda yaklaşık $3.7/N$ vardır. Sınır, bu değerlere sahip bütün ilmekler için doğrudur ve örneğin özel ilmekleri daha iyidir: her periyotta ortalama yönlerinden iki kez geçerler. Uzaklık, $N \geq 889$ için kesinlikle en çok $0.01$'dir.
:::

::: solution exr:hpri-stable-range
$\mathcal{L}$, $B \colon \mathbb{R}^K \to \mathbb{R}^n$ doğrusal dönüşümlerinin uzayı, $UM$ de birim teğet vektörlerin $2m - 1$ boyutlu manifoldu olsun. $UM \times (0, 1) \times \mathcal{L}$ üzerinde şunu tanımlayalım:
$$ \Phi(v, t, B) = d(f_t)(v) = (1 - t) \, df_0(v) + t \, df_1(v) + t(1 - t) \, Bv . $$
$B' \in \mathcal{L}$ yönündeki türev $t(1 - t)B'v$'dir. $v \neq \mathbf{0}$ ve $t(1 - t) \neq 0$ olduğundan bu vektörler $\mathbb{R}^n$'yi doldurur. Bu yüzden $\Phi$ bir batırmadır. @thm:trnv-parametric gereğince $\Phi(\cdot, \cdot, B)$ dönüşümü hemen her $B$ için $\{\mathbf{0}\}$'a transversaldir. Tanım kümesinin boyutu $2m < n$'dir. Bu yüzden sıfırı yoktur. Böyle bir $B$ için $0 < t < 1$ olan bütün $f_t$'ler daldırmadır, $f_0$ ve $f_1$ de varsayım gereğince daldırmadır. Aile $(x, t)$'ye göre pürüzsüzdür. Bu yüzden bir düzenli homotopidir.

$m = 1$ ve $2m = 2$ için önerme yanlıştır: düzlemde dönme sayıları farklı olan iki kapalı eğri düzenli homotop değildir. İspat işlemez, çünkü $2$ boyutlu bir manifolddan $\mathbb{R}^2$'ye bir dönüşümün, her küçük değişiklikten sonra varlığını sürdüren sıfırları olabilir.
:::

::: solution exr:hpri-boy
1. $\mathbb{RP}^2$'nin $\{x, -x\}$ noktasındaki bir teğet vektörü bir $\{(x, v), (-x, -v)\}$ ikilisidir, çünkü $x \mapsto -x$ dönüşümünün diferansiyeli $v \mapsto -v$'dir. $A_{-x}(-v) = (-x) \times (-v) = A_x(v)$ olur. Bu yüzden $A$, $\mathbb{RP}^2$'nin teğet demeti üzerinde iyi tanımlıdır. Pürüzsüzdür ve birebirdir, çünkü $|x \times v| = |v|$ eşitliği $x$'e ortogonal $v$ için geçerlidir. Sabit $\mathbf{0}$ dönüşümüyle birlikte $\mathbb{RP}^2$'nin $\mathbb{R}^3$'e biçimsel bir daldırmasıdır. $2 < 3$ olduğundan @thm:hpri-smale-hirsch teoreminin 1. kısmı bir $b$ daldırması verir. Boy bu teoremden çok önce elle bir tane buldu ve yüzey onun adını taşır.

2. $\alpha(x) = -x$ olsun. Bu, $S^2$'nin bir difeomorfizmasıdır, bu yüzden $H_t \circ \alpha$ her $t$ için bir daldırmadır. $g \circ \alpha = g$ olur. $\iota$'dan $g$'ye $H_t$ boyunca, sonra $g = g \circ \alpha$'dan $\iota \circ \alpha = -\iota$'ya $H_{1-t} \circ \alpha$ boyunca gidin. $h$ basamağıyla iki kısım pürüzsüz olarak birleşir. Bu yüzden ikinci yarı, kürenin karşılıklı noktaları yer değiştirmiş olarak birinci yarıyı geriye doğru gösterir. $H$ homotopisi @cor:hpri-smale-sphere gereğince vardır. Francis ve Morin, Shapiro'nun bulduğu, çizilebilen bir homotopiyi betimler [@francismorin1980].

3. $(u, v)$, $T_xS^2$'nin pozitif bir tabanı olsun. O zaman $\det(-x, -v, -u) = \det(x, u, v) > 0$ olur, bu yüzden $(-v, -u)$, $T_{-x}S^2$'nin pozitif bir tabanıdır. $g \circ \alpha = g$ eşitliğinden $dg_{-x}(-v) = dg_x(v)$ ve $dg_{-x}(-u) = dg_x(u)$ elde ederiz. Bu yüzden $\nu(-x)$'in yönü $dg_x(v) \times dg_x(u)$'nun yönüdür ve $\nu(-x) = -\nu(x)$ olur. Bu yüzden $g_\varepsilon(-x) = g(x) - \varepsilon\nu(x) = g_{-\varepsilon}(x)$ olur. $\varepsilon = 0$ için $g_\varepsilon$ dönüşümü bir daldırmadır, $S^2$ kompakttır ve rank koşulu açıktır. Bu yüzden $g_\varepsilon$, küçük $|\varepsilon|$ için bir daldırmadır.

Küçük $\varepsilon > 0$ için $g_\varepsilon(S^2)$ yüzeyi, Boy yüzeyini her bir yanda $\varepsilon$ uzaklığında bir tane olmak üzere iki yaprakla örter. $\varepsilon$, $0$'dan geçerken yapraklar bir araya gelir, birbirinin içinden geçer ve yer değiştirir. $g_{-\varepsilon}(S^2)$ kümesi $g_\varepsilon(S^2)$'ye eşittir, ama kırmızı taraf ile mavi taraf rollerini değiştirmiştir.

4. @prop:hpri-explicit içindeki hareketin ortası $F_{0,1}(\zeta, s) = R \bigl( F_{0,1}(i\zeta, -s) \bigr)$ eşitliğini sağlar. Her iki durumda da kürenin yön değiştiren bir difeomorfizması, uzayın bir hareketine aittir: burada $(\zeta, s) \mapsto (i\zeta, -s)$ ve $R$ çeyrek dönüşü, orada $\alpha$ ve özdeşlik. Her iki durumda da hareketin ikinci yarısı, bu iki dönüşümle bileşkesi alınmış olarak birinci yarının geriye doğru hâlidir. 2. kısımda ortadaki yüzeyin her noktası iki kez örtülür. @prop:hpri-explicit içinde böyle değildir: $F_{0,1}$ dönüşümü bir eğriler kümesinin dışında birebirdir.
:::
