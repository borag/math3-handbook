---
title: Normal biçimler
source: content/N10-dynamical-systems/05-bifurcations/03-bif-normal-forms.md
source_hash: "daf7291d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:bif-saddle-node testi yalnızca bir noktadaki $f_{xx}$ ve $f_\mu$ değerlerini kullandı. Taylor serisinin öbür katsayıları resmi değiştirmez: iki sabit nokta birleşir ve yok olur. Bu kısım bunu kesin hâle getirir. Aynı resme sahip iki aileye denk denir. Belirli bir çatallanmaya sahip bütün aileleri temsil eden basit bir aile de o çatallanmanın normal biçimidir. Ana araç Poincaré yöntemidir: polinom bir değişken değişimi, Taylor açılımındaki rezonant olmayan her terimi yok eder.

## Denk aileler

::: definition def:bif-normal-form (Denk aileler, normal biçim)
$f(x, \mu)$ ve $g(y, \nu)$, $(0, 0)$ yakınında $\mathbb{R}^n$ üzerinde iki dönüşüm ailesi olsun. $\mathbb{R}$ içinde $0$'ın komşulukları arasında $\varphi(0) = 0$ olan bir $\nu = \varphi(\mu)$ homeomorfizması ve $\mathbb{R}^n$ içinde $0$'ın komşulukları arasında, $\mu$'ye göre sürekli olan ve iki tarafın da tanımlı olduğu her yerde
$$ h_\mu \circ f_\mu = g_{\varphi(\mu)} \circ h_\mu $$
eşitliğini sağlayan $h_\mu$ homeomorfizmaları varsa bu iki aileye **yerel topolojik denk** (locally topologically equivalent) aileler denir. Akış aileleri için $h_\mu$ dönüşümünün, $f_\mu$ akışının yörüngelerini $g_{\varphi(\mu)}$ akışının yörüngelerinin üzerine götürmesi ve zamanın yönünü koruması istenir. Bir **çatallanmanın normal biçimi** (normal form of a bifurcation), çatallanmanın koşullarını sağlayan her ailenin yerel topolojik denk olduğu polinom bir ailedir.
:::

Akışlar için tanım, akışların topolojik denkliğinde olduğu gibi (@sec:sst-peixoto) hızın değişmesine izin verir. Buna gerek vardır: bir katlanmanın yakınında darboğazı geçme süresi aileye bağlıdır ama yörüngeler bağlı değildir.

::: example ex:bif-straighten-fold (Bir katlanmayı doğrultmak)
$x' = \mu - x^2 + x^3$ ailesinin denge noktaları $\mu = x^2 - x^3$ eğrisi üzerindedir. $x < 1$ için $y = x\sqrt{1 - x}$ alın, böylece $y^2 = x^2 - x^3$ olur. O zaman $x' = \mu - y^2$ olur ve şu eşitlikler geçerlidir:
$$ y' = \frac{dy}{dx} \, x' = k(y) \, (\mu - y^2) , \qquad \frac{dy}{dx} = \frac{2 - 3x}{2\sqrt{1 - x}} , $$
burada $x < \frac23$ için $k(y) > 0$'dır. $k$ çarpanı hızı değiştirir ama yörüngeleri ve yönlerini değiştirmez. Böylece $x < \frac23$ için aile, $\varphi(\mu) = \mu$ ve her $\mu$ için $h_\mu(x) = x\sqrt{1 - x}$ ile $y' = \mu - y^2$ ailesine yerel topolojik denktir. Denge noktaları eğrisi $\mu = y^2$ parabolüne dönüşür (@fig:bif-normal-form).
:::

::: figure fig:bif-normal-form {fig=n10-bif-normal-form panels=2 width=1.0}
(a) $x' = \mu - x^2 + x^3$ ailesinin $\mu = x^2 - x^3$ eğrisi üzerindeki denge noktaları: çeken (vurgulu) ve iten (kesik çizgili). Yatay doğrular, $y = x\sqrt{1 - x}$ değerinin $-0.6, -0.4, \ldots, 0.2$ olduğu $x$ değerlerindedir. (b) Aynı resim $y$ değişkeninde: eğri normal biçimin $\mu = y^2$ parabolüne dönüşür ve doğrular eşit aralıklıdır.
:::

Tablo, bu bölümdeki çatallanmaların normal biçimlerini listeler. Her biri için, çatallanmanın testini geçen her aile iki işaretten birine yerel topolojik denktir [@kuznetsov2004, Bölüm 3 ve 4]. Bu bölüm sabit noktalarla ve periyodik yörüngelerle ilgili kısımları ispatlar; $h_\mu$ homeomorfizmalarının varlığını Kuznetsov'dan alırız.

| çatallanma | normal biçim | test |
|:--|:--|:--|
| akışın katlanması | $x' = \nu \pm x^2$ | @prop:foe-saddle-node |
| dönüşümün katlanması | $x \mapsto x + \nu \pm x^2$ | @thm:bif-saddle-node |
| transkritik | $x' = \nu x \pm x^2$ | @prop:bif-transcritical |
| dirgen | $x' = \nu x \pm x^3$ | @exr:bif-pitchfork-theorem |
| Hopf | $r' = \nu r \pm r^3$, $\theta' = 1$ | @thm:bif-hopf |
| flip | $x \mapsto -(1 + \nu)x \pm x^3$ | @thm:bif-flip |
| Neimark-Sacker | $r \mapsto (1 + \nu) r \pm r^3$, $\theta \mapsto \theta + \theta_0$ (bu mertebeye kadar) | @thm:bif-neimark-sacker |

## Terimleri yok etmek

$f$, $\mathbb{R}^n$ içindeki $0$ sabit noktası yakınında $C^{k+1}$ sınıfından bir dönüşüm olsun, $A = Df(0)$ olsun ve $f$'yi şöyle açın:
$$ f(x) = Ax + f_2(x) + f_3(x) + \cdots + f_k(x) + O(\lVert x \rVert^{k+1}) , $$
burada $f_m$, $m$ dereceli homojen bir polinom dönüşümdür. $x = h(y) = y + h_m(y)$ değişken değişimini deneyin; burada $h_m$, $m \ge 2$ dereceli homojendir. Bu değişim $0$ yakınında tersinirdir ve $h^{-1}(z) = z - h_m(z) + O(\lVert z \rVert^{2m - 1})$ olur. Yeni değişkende dönüşüm $g = h^{-1} \circ f \circ h$ olur. Bunu $m$. dereceye kadar hesaplayın. Önce $f(h(y)) = Ay + A h_m(y) + f_2(y) + \cdots + f_m(y) + O(\lVert y \rVert^{m+1})$ olur. $j \ge 2$ için bir $f_j(y + h_m(y))$ terimi, $f_j(y)$'den yalnızca $j - 1 + m \ge m + 1$ derecelerinde farklıdır. Sonra $h^{-1}$ uygulamak $h_m(Ay) + O(\lVert y \rVert^{m+1})$ çıkarır. Böylece şu bulunur:
$$ g(y) = Ay + f_2(y) + \cdots + f_{m-1}(y) + \big( f_m(y) + A h_m(y) - h_m(Ay) \big) + O(\lVert y \rVert^{m+1}) . $$ {#eq:bif-homological}
$m$'den küçük dereceli terimler değişmez ve $m$. dereceli terim $L_A h_m = A h_m - h_m \circ A$ kadar değişir. $L_A h_m = -f_m$ denklemine **homolojik denklem** (homological equation) denir. Bu denklemin bir çözümü varsa $m$. dereceli terim yok olur.

$A$ köşegen olduğunda $L_A$ tek terimlilerde kolayca hesaplanır. $\lambda_1, \ldots, \lambda_n$ özdeğerler, $e_i$ taban vektörleri olsun; $y^\alpha = y_1^{\alpha_1} \cdots y_n^{\alpha_n}$ ve $|\alpha| = \alpha_1 + \cdots + \alpha_n$ alın. $h_m(y) = y^\alpha e_i$ için şu bulunur:
$$ L_A (y^\alpha e_i) = \lambda_i y^\alpha e_i - (\lambda_1 y_1)^{\alpha_1} \cdots (\lambda_n y_n)^{\alpha_n} e_i = (\lambda_i - \lambda^\alpha) \, y^\alpha e_i , $$
burada $\lambda^\alpha = \lambda_1^{\alpha_1} \cdots \lambda_n^{\alpha_n}$'dir. Yani $L_A$, tek terimliler tabanında köşegendir ve $\lambda_i = \lambda^\alpha$ olmadıkça $y^\alpha e_i$ tek terimlisini yok edebilir. Bu, tam da @def:hgr-resonance anlamında bir rezonanstır.

::: theorem thm:bif-normal-form (Poincaré normal biçimi)
$f$, $\mathbb{R}^n$ içindeki $0$ sabit noktası yakınında $C^{k+1}$ sınıfından bir dönüşüm olsun ve $A = Df(0)$, belki $\mathbb{C}$ üzerinde, köşegen olsun. Öyle bir polinom değişken değişimi $x = y + h_2(y) + \cdots + h_k(y)$ vardır ki bu değişimden sonra dönüşüm şu biçimi alır:
$$ g(y) = Ay + g_2(y) + \cdots + g_k(y) + O(\lVert y \rVert^{k+1}) , $$
burada her $g_m$ rezonant tek terimlilerin toplamıdır: $|\alpha| = m$ ve $\lambda_i = \lambda^\alpha$ olan $y^\alpha e_i$ tek terimlileri. $x' = f(x)$ vektör alanı için aynısı $\lambda_i = \alpha_1 \lambda_1 + \cdots + \alpha_n \lambda_n$ rezonans koşuluyla geçerlidir.
:::

::: proof
Sırayla $m = 2, 3, \ldots, k$ alın. $m$. adımda, $m$. dereceli mevcut terimi $c_{\alpha, i} y^\alpha e_i$ tek terimlilerinin toplamı olarak yazın. Rezonant olmayan her tek terimli için $-c_{\alpha, i}/(\lambda_i - \lambda^\alpha)$ çarpı $y^\alpha e_i$'yi $h_m$ içine koyun ve $y + h_m(y)$ değişimini uygulayın. @eq:bif-homological gereğince $m$. dereceli rezonant olmayan tek terimliler yok olur, rezonant olanlar kalır ve daha düşük dereceli terimler değişmez. Daha yüksek dereceli terimler değişir ama bunlarla sonraki adımlarda ilgileniriz. Bir vektör alanı için $x = y + h_m(y)$ değişimi, $x' = Ax + \cdots$ denklemini şu denkleme çevirir:
$$ y' = \big( I + Dh_m(y) \big)^{-1} f(y + h_m(y)) = Ay + \cdots + \big( f_m(y) + A h_m(y) - Dh_m(y) \, Ay \big) + O(\lVert y \rVert^{m+1}) , $$
ve $h_m = y^\alpha e_i$ için $Dh_m(y) Ay = \langle \alpha, \lambda \rangle y^\alpha e_i$ olur. Geri kalan aynıdır.
:::

$A$'nın bir karmaşık özdeğer çifti olduğunda $\mathbb{C}$ üzerinde köşegenleştirilir ve $z$ ile $\bar z$ iki değişken olarak kullanılır. Değişim, eşlenik noktaları eşlenik noktalara götürecek biçimde seçilebilir; böylece gerçek bir değişken değişiminden gelir. $f(x, \mu)$ ailesi için aynı adımlar, $\mu$'ye bağlı katsayılarla çalışır; yeter ki yok edilen tek terimliler rezonanstan uzak kalsın: bu durumda küçük $\mu$ için $\lambda_i(\mu) - \lambda(\mu)^\alpha$, $0$'dan uzak kalır.

## Üç örnek

*Bir boyutta $1$ çarpanı.* Burada $\lambda = 1$ ve her $m$ için $\lambda^m = 1$'dir, bu yüzden her tek terimli rezonanttır ve hiçbir şey yok edilemez. Gerçekten de $x = y + cy^2$ değişimi, $x \mapsto x + ax^2 + bx^3$ dönüşümünü $3$. dereceye kadar değiştirmez (@exr:bif-normal-form-cubic). Geriye $x$'i ölçeklemek ve parametreyi değiştirmek kalır; bu, bir katlanmayı $x \mapsto x + \nu \pm x^2$ biçimine getirir.

*$-1$ çarpanı.* Burada $\lambda^m = (-1)^m$ olur ve bu yalnızca $m$ tek sayıyken $\lambda = -1$'e eşittir. Yani ikinci dereceden terim yok edilebilir, üçüncü dereceden terim edilemez. $f(x) = -x + ax^2 + bx^3 + O(x^4)$ için $2$. dereceden homolojik denklem $(\lambda - \lambda^2)c = -2c = -a$ olur, yani $c = a/2$. $x = y + \frac a2 y^2$ değişimi şunu verir:
$$ g(y) = -y + (a^2 + b) \, y^3 + O(y^4) . $$ {#eq:bif-flip-normal}
$a^2 + b$ katsayısı flip teoreminde yeniden karşımıza çıkar.

*Bir düzlem vektör alanının $\pm i\omega$ çifti.* $z = x + iy$ karmaşık değişkeninde doğrusal kısım $z' = i\omega z$ olur ve ikinci değişken $\bar z$'nin özdeğeri $-i\omega$'dir. $z$ denklemindeki $z^p \bar z^q$ tek terimlisi, $i\omega = p \, i\omega - q \, i\omega$ olduğunda, yani $p = q + 1$ olduğunda rezonanttır. Yani rezonant tek terimliler $z|z|^2, z|z|^4, \ldots$ terimleridir ve çift dereceli bütün tek terimliler yok edilebilir. Özdeğerleri $\alpha(0) = 0$ olmak üzere $\lambda(\mu) = \alpha(\mu) \pm i\omega(\mu)$ olan bir aile için bu şunu verir:
$$ z' = \lambda(\mu) z + c_1(\mu) \, z|z|^2 + O(|z|^5) . $$ {#eq:bif-hopf-normal}
$z = re^{i\theta}$ yazın. O zaman $r' + ir\theta' = e^{-i\theta} z'$ olur ve gerçek ve sanal kısımlar şunu verir:
$$ r' = \alpha(\mu) r + a(\mu) r^3 + O(r^5) , \qquad \theta' = \omega(\mu) + b(\mu) r^2 + O(r^4) , $$ {#eq:bif-hopf-polar}
burada $a = \operatorname{Re} c_1$ ve $b = \operatorname{Im} c_1$'dir. Bu, @thm:lzn-hopf teoreminin kutupsal biçimidir ve Hopf çatallanmasını $a(0)$ belirler.

::: check chk:bif-normal-forms
1. Düzlemin bir dönüşümünün doğrusal kısmı köşegendir ve özdeğerleri $\frac12$ ile $\frac14$'tür. $2$. ve $3$. dereceden hangi tek terimliler rezonanttır?
2. $x \mapsto -x + x^2$ dönüşümünün ikinci dereceden terimini yok eden $x = y + cy^2$ değişimini ve yeni dönüşümün üçüncü dereceden katsayısını bulun.
3. Özdeğerleri $\pm i\omega$ olan bir düzlem vektör alanı için, $z$ denkleminde $z^2 \bar z$ rezonant mıdır? $z^3$ rezonant mıdır?
:::
