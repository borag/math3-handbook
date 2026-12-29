---
title: "Bir yana genişletme"
source: content/N15-several-complex-variables/11-bergman-kernel/08-berg-lewy-extension.md
source_hash: "2c4557ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:berg-bochner bütün sınırı gerektirir. Levi formu 0 değilse bir hiperyüzeyin küçük bir parçası yeterlidir. Yine $M = \{ \operatorname{Im} w = \lvert z \rvert^2 \}$ ile başlıyoruz. $v > 0$ olan $w = u + iv$ için $\{ (z, w) : \lvert z \rvert^2 < v \}$ diskinin sınır çemberi $M$'dedir. $v > \lvert z \rvert^2$ yanında holomorf olan bir fonksiyonu her disk üzerinde, bu çember üzerindeki değerleri belirler. $v \to 0$ için diskler $M$'nin $(0, u)$ noktasına büzülür (@fig:berg-discs).

::: figure fig:berg-discs {fig=n15-berg-discs width=0.65}
$\operatorname{Im} z = \operatorname{Re} w = 0$ düzleminde $\operatorname{Im} w = \lvert z \rvert^2$ hiperyüzeyi. Her yatay doğru parçası, $w$'si sabit olan bir disktir. İki uç noktası, $M$'de bulunan sınır çemberine aittir.
:::

::: theorem thm:berg-lewy-extension (Lewy genişletme teoremi) {lean="none: not in Mathlib"}
$M \subset \mathbb{C}^2$, $C^\infty$ sınıfından bir gerçek hiperyüzey ve $p \in M$ olsun. $\rho$, $M$'nin, Levi formu $H_p \setminus \{0\}$ üzerinde pozitif olan yerel bir $C^\infty$ tanımlayıcı fonksiyonu olsun. O zaman $p$'nin her $U$ komşuluğu, $p$'nin şu özelliği taşıyan bir $U'$ komşuluğunu içerir. $M \cap U$ üzerinde $C^\infty$ sınıfından her $f$ CR fonksiyonu için, $\{ z \in U' : \rho(z) \le 0 \}$ üzerinde sürekli, $\{ z \in U' : \rho(z) < 0 \}$ üzerinde holomorf ve $M \cap U'$ üzerinde $f$'ye eşit olan tam olarak bir $F$ fonksiyonu vardır.
:::

Levi formu negatifse $-\rho$'yu alın. Demek ki **Lewy genişletme teoremi** (Lewy's extension theorem), Levi formu $p$'de 0 değilse uygulanır ve formun işareti yanı verir.

::: proof
*Koordinatlar.* Biholomorf dönüşümler CR fonksiyonlarını CR fonksiyonlarına götürür. @eq:plsh-second-order gereğince, üniter bir dönüşümden ve $\rho$'yu pozitif bir sayıyla çarptıktan sonra, derecesi 2 olan homojen holomorf bir $Q$ polinomuyla $p = 0$ ve $\rho = \operatorname{Re}(z_2 + Q) + L_\rho(0; \cdot) + o(\lvert \cdot \rvert^2)$ alabiliriz. $z = z_1$ ve $w = u + iv = -i(z_2 + Q)$ olsun. @thm:hsev-inverse gereğince bunlar $0$ yakınında koordinatlardır. O zaman $\operatorname{Re}(z_2 + Q) = -v$'dir. $z$'nin bir genleşmesinden sonra Levi formundaki $\lvert z \rvert^2$'li terimin çarpanı 1'dir. $\rho = 0$'ı $v$ için çözüyoruz. Demek ki $0$ yakınında şu geçerlidir:
$$ M = \{ v = g(z, u) \} , \qquad \{ \rho < 0 \} = \{ v > g(z, u) \} , \qquad g = \lvert z \rvert^2 + 2 \operatorname{Re}(b z u) + c u^2 + o(\lvert z \rvert^2 + u^2) $$ {#eq:berg-graph}
burada $g$ bir $C^\infty$ fonksiyonu, $b \in \mathbb{C}$ ve $c \in \mathbb{R}$ de sabittir.

*Diskler.* $r_0, \delta_0, \kappa_0 > 0$'ı şöyle seçin: $B = \{ \lvert z \rvert < r_0, \ \lvert u \rvert < \delta_0, \ \lvert v \rvert < \kappa_0 \}$ kutusu $U$'nun ve bu koordinatların tanım kümesinin içinde olsun, $g$, $\lvert z \rvert < r_0$ ve $\lvert u \rvert < \delta_0$ için tanımlı olsun ve @eq:berg-graph $B$'de geçerli olsun. $0$'da $g$'nin, $z$'nin iki gerçek koordinatına göre ikinci türevi, birim matrisin 2 katıdır. Demek ki $\lvert z \rvert \le r$ ve $\lvert u \rvert \le \delta_1$ için bu ikinci türevin en az birim matris olduğu $r < r_0$ ve $\delta_1 < \delta_0$ vardır. O zaman $\lvert z \rvert = r$ için $g(z, 0) \ge \frac12 r^2$'dir. $\delta' = \frac18 r^2$ alın. $g(0, 0) = 0$ olduğundan $r$ ve $\delta_1$'i, ayrıca $\delta' < \kappa_0$ olacak ve $\lvert z \rvert \le r$ ve $\lvert u \rvert \le \delta_1$ için $\lvert g(z, u) \rvert < \kappa_0$ olacak kadar küçük seçebiliriz. Süreklilik gereğince öyle bir $\delta \le \delta_1$ vardır ki $\lvert u \rvert < \delta$ için şu geçerlidir:
$$ g(z, u) > \delta' \ \text{ eğer } \lvert z \rvert = r , \qquad g(z, u) > - \tfrac12 \delta' \ \text{ eğer } \lvert z \rvert \le r . $$ {#eq:berg-discs}
$V = \{ w : \lvert u \rvert < \delta, \ \lvert v \rvert < \delta' \}$ ve $U' = \{ \lvert z \rvert < r \} \times V$ olsun. $w \in V$ için $D_w = \{ z : \lvert z \rvert < r, \ g(z, u) \le v \}$ olsun. Bu, kompakt ve dışbükey bir kümedir ve $v \le -\frac12 \delta'$ için boştur. Kutunun seçimi gereğince $U' \subset B \subset U$'dur ve her $(z, w) \in U'$ için $(z, u + i g(z, u))$ noktası $M \cap B$'dedir.

Şimdi $f$ verilsin. O zaman $f(z, u + i g(z, u))$ fonksiyonu $U'$ üzerinde tanımlıdır ve $C^\infty$ sınıfındandır. $f$'nin $v$'ye bağlı olmayan bir genişlemesidir. Onunla ve $\rho$'nun yerine $g - v$ ile başlarsak @lem:berg-flat lemmasının ispatı, $f_2$'yi bütün $U'$ üzerinde verir. Demek ki $U'$, $f$'ye bağlı değildir.

*Parametreli bir denklem.* $U'$'nün $v > g(z, u)$ olan noktalarında $\alpha = \bar\partial f_2$ ve $\mathbb{C} \times V$'nin bütün öteki noktalarında $\alpha = 0$ olsun. @thm:berg-bochner teoreminin ispatındaki gibi $\alpha = \alpha_1 \, d\bar z + \alpha_2 \, d\bar w$, $C^1$ sınıfındandır ve $\bar\partial\alpha = 0$'dır. Sabit $w$ için $D_w$'nin dışında 0'dır. Şunu alın:
$$ u_0(z, w) = \frac1\pi \int_{\mathbb{C}} \frac{\alpha_1(\zeta, w)}{z - \zeta} \, d\lambda(\zeta) . $$ {#eq:berg-u0}
@prop:hart-transform gereğince $u_0$, $\mathbb{C} \times V$ üzerinde $C^1$ sınıfındandır ve $\partial u_0 / \partial\bar z = \alpha_1$'dir. $\partial u_0 / \partial\bar w$ türevi, $\partial\alpha_1 / \partial\bar w = \partial\alpha_2 / \partial\bar z$'nin Cauchy dönüşümüdür ve bu, @eq:hart-pompeiu-compact gereğince $\alpha_2$'dir. Demek ki $\bar\partial u_0 = \alpha$'dır.

*Çözüm $M$ üzerinde 0'dır.* $u_0$ fonksiyonu bağlantılı $\{ \lvert z \rvert > r \} \times V$ açık kümesi üzerinde holomorftur ve $v < -\frac12 \delta'$ için 0'dır. Demek ki @thm:hsev-identity gereğince bu kümenin tamamında 0'dır. Her $w \in V$ için $u_0(\cdot, w)$ fonksiyonu $\mathbb{C} \setminus D_w$ üzerinde holomorftur. $D_w$ kompakt ve dışbükey olduğundan bu küme bağlantılıdır. Demek ki onun üzerinde $u_0 = 0$'dır. $(z, w) \in M \cap U'$ olsun, yani $g(z, u) = v$ olsun. Kesin dışbükey bir fonksiyonun yerel maksimumu yoktur, dolayısıyla $z$, $D_w$'nin dışındaki noktaların bir limitidir. O hâlde $u_0(z, w) = 0$'dır.

*Son.* $v \ge g(z, u)$ için $F = f_2 - u_0$ alın. Bu fonksiyon süreklidir, $v > g(z, u)$ için $\bar\partial F = \alpha - \alpha = 0$'dır ve $M \cap U'$ üzerinde $F = f$'dir. $F$ ve $\tilde F$ iki çözüm ise her $w$ için farkları, $D_w$'nin iç noktaları kümesi olan $\{ g(\cdot, u) < v \}$ üzerinde holomorftur ve sınırda 0'dır. Demek ki maksimum ilkesi gereğince 0'dır.
:::

Levi formu $H_p$'nin bir vektöründe pozitifse aynı ispat $\mathbb{C}^n$'de de yürür: $z_1$'i bu yönde, öteki bütün koordinatları da parametre olarak alın. Levi formunun $p$'de bir pozitif ve bir negatif özdeğeri varsa $p$ yakınındaki her pürüzsüz CR fonksiyonu iki yana da genişler.

Levi formu üzerindeki varsayımı atamayız. $M = \{ \operatorname{Im} w = 0 \}$ üzerinde $\operatorname{Re} w$'nin her pürüzsüz fonksiyonu bir CR fonksiyonudur ve bunların çoğu hiçbir yana genişlemez (@exr:berg-flat-piece).

Levi formu üzerinde bir koşul olmadan da bir yaklaşım vardır. Baouendi ve Treves [@baouenditreves1981], teğetsel denklemleri distribüsyonlar anlamında sağlayan sürekli fonksiyonları aldı. $M$'nin her noktasının, üzerinde bu fonksiyonların hepsinin holomorf polinomların düzgün limiti olduğu bir komşuluğu vardır.

::: check chk:berg-lewy-extension
1. $M$, $\mathbb{C}^2$'deki birim küre olsun. Küçük bir parça üzerindeki bütün pürüzsüz CR fonksiyonları $M$'nin hangi yanına genişler? Bir noktanın yakınında, öteki yana genişlemeyen bir CR fonksiyonu verin.
2. İspat, $D_w$ disklerinin bazı $w \in V$ için boş kaldığını nerede kullanır?
:::
