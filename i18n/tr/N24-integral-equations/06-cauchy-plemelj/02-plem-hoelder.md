---
title: Bir eğri üzerinde Hölder fonksiyonları
source: content/N24-integral-equations/06-cauchy-plemelj/02-plem-hoelder.md
source_hash: "75bb3d81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Eğri

Bu bölümde $\Gamma$, $C^2$ sınıfından bir kapalı eğridir. Bu, $C^2$ sınıfından, $2\pi$ periyotlu, bütün $s$'ler için $\gamma'(s) \ne 0$ olan ve $[0, 2\pi)$ üzerinde birebir olan bir $\gamma \colon \mathbb{R} \to \mathbb{C}$ fonksiyonunun izidir. Jordan eğri teoremi (@thm:jordan-curve) gereğince $\Gamma$'nın tümleyeni iki bağlantılı açık kümeden oluşur. İç bölgeye $D$ deriz; sınırlıdır. Dış bölge ötekidir. $\Gamma$ eğrisi bunların her birinin sınırıdır. $\Gamma$'nın bir noktasına $t$ ya da $\tau$, parametresine $s$ ya da $\sigma$ deriz.

$i$ ile çarpma bir vektörü bir dik açı kadar sola döndürür. Demek ki şu nokta
$$ z_\rho(s) = \gamma(s) + i\rho \, \gamma'(s) $$ {#eq:plem-normal-point}
$\gamma(s)$'deki normalin üzerindedir. $\rho > 0$ için eğrinin solunda, $\rho < 0$ için sağındadır (@fig:plem-sides). Sonraki lemma kirişleri parametre farklarıyla karşılaştırır ve $\Gamma$'nın yakınındaki bütün noktaların @eq:plem-normal-point biçiminde olduğunu söyler.

::: lemma lem:plem-chord-arc (Yay ve kiriş) {lean="none: the library has no closed curves of class C2 and no Jordan curve theorem"}
Şu özellikleri olan $0 < c \le 1 \le A$ ve $\rho_0 > 0$ sayıları vardır.

1. $|\sigma - s| \le \frac{3\pi}{2}$ ise $c \, |\sigma - s| \le |\gamma(\sigma) - \gamma(s)| \le A \, |\sigma - s|$'dir.
2. $|\sigma - s| \le \frac{3\pi}{2}$ ve $|\rho| \le \rho_0$ ise $|\gamma(\sigma) - z_\rho(s)| \ge c \, (|\sigma - s| + |\rho|)$'dur.
3. $z$'nin $\Gamma$'ya uzaklığı en çok $c\rho_0$ olsun ve $\gamma(s)$, $\Gamma$'nın $z$'ye en yakın bir noktası olsun. O zaman $|\rho| \le \rho_0$ ile $z = z_\rho(s)$'dir.
4. $\gamma$'nın iki yönünden biri için, $0 < \rho \le \rho_0$ ve bütün $s$'ler için $z_\rho(s) \in D$'dir ve $-\rho_0 \le \rho < 0$ için $z_\rho(s)$ dış bölgededir.
:::

::: proof
*Madde 1.* $u = \sigma - s$ için, $q(s, u) = \int_0^1 \gamma'(s + \theta u) \, d\theta$ ile $\gamma(s + u) - \gamma(s) = u \, q(s, u)$'dur. $q$ fonksiyonu süreklidir ve $s$'ye göre periyodu $2\pi$'dir. $0 < |u| \le \frac{3\pi}{2}$ için 0 değildir, çünkü bu $u$'lar için $\gamma(s + u) \ne \gamma(s)$'dir. $u = 0$ için 0 değildir, çünkü $q(s, 0) = \gamma'(s)$'dir. Demek ki $|u| \le \frac{3\pi}{2}$ için $|q|$'nun pozitif bir $m$ minimumu ve sonlu bir maksimumu vardır.

*Madde 2.* $K = \max |\gamma''|$ olsun. Taylor formülü şunu verir:
$$ \gamma(\sigma) - z_\rho(s) = \gamma'(s)(u - i\rho) + r u^2 , \qquad |r| \le \tfrac K2 . $$ {#eq:plem-taylor}
$u_0 = \frac{m}{K + 1}$ olsun. $|u| \le u_0$ ise $|r u^2| \le \frac m2 |u| \le \frac m2 |u - i\rho|$'dur. $|\gamma'(s)| \ge m$ olduğundan @eq:plem-taylor ifadesinin modülü en az $\frac m2 |u - i\rho| \ge \frac m4 (|u| + |\rho|)$'dur. $u_0 \le |u| \le \frac{3\pi}{2}$ ise madde 1, $|\gamma(\sigma) - z_\rho(s)| \ge m u_0 - |\rho| \max |\gamma'|$ verir. $|\rho| \le \rho_0 = \frac{m u_0}{2 \max |\gamma'|}$ ise bu en az $\frac12 m u_0$'dır, oysa $|u| + |\rho| \le \frac{3\pi}{2} + \rho_0$'dır. Demek ki sınır iki durumda da küçük bir $c$ ile geçerlidir. $c$'yi $c \le 1$ ve $c \le m$ de olacak kadar küçük, $A \ge 1$'i madde 1 geçerli olacak kadar büyük alırız.

*Madde 3.* $\sigma \mapsto |\gamma(\sigma) - z|^2$ fonksiyonunun $s$'de bir minimumu vardır, dolayısıyla $2 \operatorname{Re} \big( \overline{\gamma'(s)} (\gamma(s) - z) \big)$ türevi 0'dır. Buradan gerçek bir $\rho$ ile $z - \gamma(s) = i\rho \gamma'(s)$'dir ve $|\rho| = \frac{|z - \gamma(s)|}{|\gamma'(s)|} \le \frac{c\rho_0}{m} \le \rho_0$'dır.

*Madde 4.* $\Gamma$'nın her noktası $|\sigma - s| \le \pi$ ile $\gamma(\sigma)$'dır. Demek ki madde 2 gereğince, $0 < |\rho| \le \rho_0$ ise $z_\rho(s)$ noktası $\Gamma$ üzerinde değildir. $0 < \rho \le \rho_0$ olan noktalar bağlantılı bir küme, bir şeridin görüntüsünü, oluşturur; dolayısıyla bu küme ya $D$'nin ya da dış bölgenin içindedir. $-\rho_0 \le \rho < 0$ olan noktalar için de aynısı doğrudur. $\Gamma$ hem $D$'nin hem dış bölgenin sınırı olduğundan, $\Gamma$'ya istediğimiz kadar yakın, ikisinin de noktaları vardır ve madde 3 gereğince bunlar bizim iki kümemizdedir. Demek ki iki kümeden biri $D$'nin, öteki dış bölgenin içindedir. $\Gamma$'yı öteki yönde dolaşırsak $\gamma'$ işaret değiştirir ve iki küme yer değiştirir.
:::

Bundan sonra 4. maddedeki yönü seçeriz: *$D$ iç bölgesi $\Gamma$'nın solundadır*. Bu, pozitif yöndür. İç bölgeye $\Omega$ denen Bölüm 5'in seçimi de budur (@lem:layr-tube) ve $D$'den dışarı bakan $n$ normali sağdadır.

::: figure fig:plem-sides {fig=n24-plem-sides width=0.72}
Yönüyle birlikte bir kapalı eğri. $D$ iç bölgesi soldadır. Bir normal üzerindeki $z_\rho(s)$ noktaları aynı $t$ noktasına iki taraftan yaklaşır.
:::

$\rho \ne 0$ için $\frac{1}{\gamma(\sigma) - z_\rho(s)}$ fonksiyonu $\sigma = s$'nin yakınında büyüktür. Sonraki lemma, sınırlı bir hata farkıyla, eğri bir doğruymuş gibi davrandığını söyler. Onu birkaç kez kullanırız.

::: lemma lem:plem-comparison (Bir doğruyla karşılaştırma) {lean="none: a lemma of this chapter on curves of class C2"}
Öyle bir $M$ sayısı vardır ki
$$ \left| \frac{\gamma'(\sigma)}{\gamma(\sigma) - z_\rho(s)} - \frac{1}{\sigma - s - i\rho} \right| \le M $$ {#eq:plem-comparison}
eşitsizliği, $\sigma = s$, $\rho = 0$ durumu dışında, $|\sigma - s| \le \frac{3\pi}{2}$ ve $|\rho| \le \rho_0$ için doğrudur.
:::

::: proof
$u = \sigma - s$ ve $|r_1| \le K = \max |\gamma''|$ ile $\gamma'(\sigma) = \gamma'(s) + r_1 u$ koyun. @eq:plem-taylor ile fark şudur:
$$ \frac{(\gamma'(s) + r_1 u)(u - i\rho) - \gamma'(s)(u - i\rho) - r u^2}{(\gamma(\sigma) - z_\rho(s))(u - i\rho)} = \frac{r_1 u (u - i\rho) - r u^2}{(\gamma(\sigma) - z_\rho(s))(u - i\rho)} . $$
$|u| \le |u - i\rho|$ olduğundan pay en çok $\frac{3K}{2} |u| \, |u - i\rho|$'dur. @lem:plem-chord-arc içindeki madde 2 gereğince payda en az $c \, |u| \, |u - i\rho|$'dur. Demek ki $M = \frac{3K}{2c}$ yeter.
:::

## $C^\alpha(\Gamma)$ sınıfı

::: definition def:plem-hoelder (Bir eğri üzerinde Hölder fonksiyonları) {lean="none: Mathlib has HolderWith, but no normed space of these functions on a curve"}
$0 < \alpha \le 1$ olsun. Aşağıdaki koşul sağlanıyorsa bir $\varphi \colon \Gamma \to \mathbb{C}$ fonksiyonu $C^\alpha(\Gamma)$'dadır:
$$ \lVert \varphi \rVert_\alpha = \sup_{t} |\varphi(t)| + \sup_{t \ne \tau} \frac{|\varphi(t) - \varphi(\tau)|}{|t - \tau|^\alpha} < \infty . $$ {#eq:plem-hoelder-norm}
:::

Demek ki bunlar $\Gamma$ üzerindeki [[holder-continuous|Hölder sürekli]] fonksiyonlardır. $\alpha = 1$ için Lipschitz fonksiyonlarıdır. Dikkat edin, burada $C^1(\Gamma)$, sürekli türevli fonksiyonların sınıfı değil, Lipschitz fonksiyonlarının sınıfıdır. Dört olguyu belirtelim.

- @lem:plem-chord-arc gereğince $\varphi \in C^\alpha(\Gamma)$ olması için ancak ve ancak $f(s) = \varphi(\gamma(s))$ bir $B$ için $|f(s) - f(\sigma)| \le B \, |s - \sigma|^\alpha$'yı sağlamalıdır. Bu özellikteki en küçük $B$ ile $\sup |f|$ birlikte, $\lVert \varphi \rVert_\alpha$'ya denk bir norm verir. Özel olarak, sürekli bir $f'$ türevi olan bir fonksiyon $C^1(\Gamma)$'dadır.
- $\varphi$ sınırlıysa, koşulu bir $\delta > 0$ ile $|t - \tau| \le \delta$ için kontrol etmek yeter. $|t - \tau| > \delta$ için bölüm en çok $2 \delta^{-\alpha} \sup |\varphi|$'dir.
- $\alpha < \beta$ ise $C^\beta(\Gamma) \subseteq C^\alpha(\Gamma)$'dır, çünkü $\Gamma$'nın çapına bağlı bir $A'$ sayısıyla $|t - \tau|^\beta \le A' |t - \tau|^\alpha$'dır.
- $\lVert \varphi\psi \rVert_\alpha \le \lVert \varphi \rVert_\alpha \lVert \psi \rVert_\alpha$'dır. Bu norm için bir Cauchy dizisi düzgün yakınsar ve limiti $C^\alpha(\Gamma)$'dadır, dolayısıyla $C^\alpha(\Gamma)$ bir Banach uzayıdır.

## Zayıf tekilliği olan çekirdekler

Çekirdeği $\frac{1}{\tau - t}$'den daha az tekil olan bir operatör fonksiyonları daha pürüzsüz yapar. Bunu $C^\mu(\Gamma)$ sınıflarıyla ölçeriz. $\int_\Gamma k(t, \tau) \, |d\tau|$ integrali $\int_0^{2\pi} k(t, \gamma(\sigma)) \, |\gamma'(\sigma)| \, d\sigma$'dır ve $L^\infty(\Gamma)$, $\Gamma$ üzerindeki sınırlı ölçülebilir fonksiyonların uzayıdır.

::: proposition prop:plem-weak-kernel (Zayıf bir tekillik Hölder fonksiyonları verir) {lean="none: the library has no integral operators with weakly singular kernels"}
$k(t, \tau)$, $\Gamma \times \Gamma$ üzerinde ölçülebilir olsun ve $0 \le \beta < 1$, $0 < \lambda \le 1$ ve $M$ şunları sağlasın:
$$ |k(t, \tau)| \le \frac{M}{|t - \tau|^\beta} , \qquad |k(t, \tau) - k(t', \tau)| \le M \, \frac{|t - t'|^\lambda}{|t - \tau|^{\beta + \lambda}} \quad \text{eğer } |t - \tau| \ge 2 |t - t'| > 0 . $$ {#eq:plem-weak-kernel}
O zaman $(K\varphi)(t) = \int_\Gamma k(t, \tau) \varphi(\tau) \, d\tau$, $L^\infty(\Gamma)$'dan $C^\mu(\Gamma)$'ya sınırlı bir operatör tanımlar; burada

- $\lambda \ne 1 - \beta$ ise $\mu = \min(\lambda, 1 - \beta)$'dır;
- $\lambda = 1 - \beta$ ise her $\mu < \lambda$ alınabilir.

$s \mapsto k(\gamma(s), \tau)$, $\gamma(s) \ne \tau$ için türevlenebilirse ve türevinin modülü en çok $M' \, |\gamma(s) - \tau|^{-\beta - 1}$ ise ikinci sınır $\lambda = 1$ ve bir $M$ ile doğrudur.
:::

::: proof
$B$, yalnızca $\Gamma$, $\beta$, $\lambda$ ve $M$'ye bağlı olan ve her yerde başka olabilen bir sayı olsun. $0 < r \le 1$ için @lem:plem-chord-arc gereğince
$$ \int_{|\tau - t| < r} \frac{|d\tau|}{|\tau - t|^\beta} \le B r^{1 - \beta} , \qquad \int_{|\tau - t| \ge r} \frac{|d\tau|}{|\tau - t|^{\beta + \lambda}} \le B \cdot \begin{cases} 1 & \text{eğer } \beta + \lambda < 1 , \\ 1 + |\log r| & \text{eğer } \beta + \lambda = 1 , \\ r^{1 - \beta - \lambda} & \text{eğer } \beta + \lambda > 1 , \end{cases} $$ {#eq:plem-zones}
olur, çünkü parametreyle yazılınca bunlar $|\sigma - s|$'nin kuvvetlerinin integralleridir. Birinci sınır, $|\tau - t| < r$ yerine bütün eğri ve sağda $B$ ile de doğrudur. Demek ki $\sup |K\varphi| \le B \sup |\varphi|$'dir.

Şimdi $\delta = |t - t'| \le \frac13$ olsun ve $|\varphi| \le 1$ olduğunu varsayın. $\Gamma$'yı $|\tau - t| < 2\delta$ olan parçaya ve kalana ayırırız. Birinci parça üzerinde $|\tau - t'| < 3\delta$ da doğrudur, dolayısıyla $|k(t, \tau)|$'nun ve $|k(t', \tau)|$'nun onun üzerindeki integralleri en çok $B \delta^{1 - \beta}$'dır. Kalan üzerinde @eq:plem-weak-kernel içindeki ikinci sınırı kullanırız. Bu, $M \delta^\lambda$ çarpı @eq:plem-zones içindeki ikinci integrali, $r = 2\delta$ ile, verir. Birlikte
$$ |K\varphi(t) - K\varphi(t')| \le B \, \big( \delta^{1 - \beta} + \delta^\lambda \, h(\delta) \big) , $$
olur; burada $h(\delta)$ üç durumda $1$, $1 + |\log 2\delta|$ ya da $\delta^{1 - \beta - \lambda}$'dır. Birinci durumda bu en çok $B\delta^\lambda$, üçüncü durumda en çok $B\delta^{1 - \beta}$'dır. İkinci durumda her $\mu < \lambda$ için, $\mu$'ye bağlı bir $B$ sayısıyla, $\delta^\lambda (1 + |\log 2\delta|) \le B \delta^\mu$'dür.

Son ifade için $\delta = |t - t'|$ ve $|t - \tau| \ge 2\delta$ olsun. $t = \gamma(s)$ ile $t' = \gamma(s')$ arasındaki kısa yayın her $t''$ noktası için $|t - t''| \le A \, |s - s'| \le \frac Ac \, \delta$'dır. $|t - \tau| \ge \frac{2A}{c} \, \delta$ ise yay üzerinde $|t'' - \tau| \ge \frac12 |t - \tau|$'dur ve ortalama değer eşitsizliği sınırı verir. $2\delta \le |t - \tau| < \frac{2A}{c} \, \delta$ ise $|k(t, \tau)| + |k(t', \tau)| \le \frac{3M}{|t - \tau|^\beta} \le \frac{6AM}{c} \, \frac{\delta}{|t - \tau|^{\beta + 1}}$'dir.
:::

@def:fdet-weak içindeki [[weakly-singular-kernel|zayıf tekilliği olan çekirdekler]] @eq:plem-weak-kernel içindeki birinci sınırı sağlar. $k(t, \tau) = \log |t - \tau|$ logaritması, $\lambda = 1$ ve her $\beta > 0$ ile iki sınırı da sağlar. Demek ki her $\mu < 1$ için $C^\mu(\Gamma)$'da fonksiyonlar verir.

::: example ex:plem-commutator (Farkların bir bölümü)
$0 < \alpha < 1$ ile $b \in C^\alpha(\Gamma)$ ve $k(t, \tau) = \frac{b(\tau) - b(t)}{\tau - t}$ olsun. O zaman $|k(t, \tau)| \le \lVert b \rVert_\alpha |\tau - t|^{\alpha - 1}$'dir, dolayısıyla $\beta = 1 - \alpha$'dır. İki $t$, $t'$ noktası için
$$ k(t, \tau) - k(t', \tau) = \frac{b(t') - b(t)}{\tau - t} + (b(\tau) - b(t')) \, \frac{t - t'}{(\tau - t)(\tau - t')} . $$ {#eq:plem-commutator}
$|\tau - t| \ge 2 |t - t'|$ olsun. O zaman $\frac12 |\tau - t| \le |\tau - t'| \le \frac32 |\tau - t|$'dir. Birinci terim en çok $\lVert b \rVert_\alpha \frac{|t - t'|^\alpha}{|\tau - t|}$'dir. İkincisi en çok $B \, \frac{|t - t'|}{|\tau - t|^{2 - \alpha}}$'dır ve bu da en çok $B \, \frac{|t - t'|^\alpha}{|\tau - t|}$'dir. Demek ki @eq:plem-weak-kernel içindeki ikinci sınır $\lambda = \alpha = 1 - \beta$ ile doğrudur. @prop:plem-weak-kernel gereğince $K$ operatörü, her $\mu < \alpha$ için, sınırlı fonksiyonları $C^\mu(\Gamma)$'ya gönderir. Bu çekirdek Bölüm 7'de gerekir.
:::

::: check chk:plem-hoelder
1. $\Gamma$ birim çember olsun. @lem:plem-chord-arc içindeki madde 1'i yalnızca $|\sigma - s| \le \pi$ için kullanırsak en iyi sabitler nedir?
2. Birim çember üzerinde $\varphi(t) = |t - 1|^{1/2}$, $C^{1/2}(\Gamma)$'da mıdır? Bir $\alpha > \frac12$ için $C^\alpha(\Gamma)$'da mıdır?
3. Lemmanın 1. maddesi 8 biçimindeki bir eğri için neden doğru değildir?
:::
