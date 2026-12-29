---
title: Paley-Wiener teoremi
source: content/N24-integral-equations/01-volterra-equations/08-volt-paley-wiener.md
source_hash: "85653e71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a$, bütün $(0, \infty)$ yarı doğrusu üzerinde integrallenebilir olsun. Rezolventi olan $r$, $L^1_{\mathrm{loc}}$'dedir. $r$ ne zaman $(0, \infty)$ üzerinde de integrallenebilirdir? Öyleyse $u = g + r * g$ her sınırlı $g$ için sınırlıdır. O zaman çekirdeğe *kararlı* deriz.

Önemli olan, @ex:volt-exponential-kernel örneğindeki gibi, $1 - \hat a$'nın nerede 0 olduğudur. $L^1(0, \infty)$ için $L^1$ yazın. $\hat a(z)$ dönüşümü kapalı $\operatorname{Re} z \ge 0$ yarı düzleminde vardır.

::: lemma lem:volt-half-plane (Yarı düzlemde dönüşüm) {lean="none: Mathlib has no Laplace transform on a half-plane"}
$a \in L^1$ olsun. O zaman $\operatorname{Re} z \ge 0$ için $|\hat a(z)| \le \lVert a \rVert_1$'dir. $\hat a$ fonksiyonu $\operatorname{Re} z \ge 0$ üzerinde sürekli, $\operatorname{Re} z > 0$ için holomorftur ve $\operatorname{Re} z \ge 0$'da $|z| \to \infty$ iken $\hat a(z) \to 0$'dır.
:::

::: proof
$\operatorname{Re} z \ge 0$ ve $t > 0$ için $|e^{-zt}| \le 1$'dir. Bu, sınırı verir; baskın yakınsaklık da sürekliliği verir. $z \mapsto e^{-zt}$ bir tam fonksiyon olduğundan, $\hat a$'nın $\operatorname{Re} z > 0$'daki kapalı bir üçgenin sınırı üzerindeki integrali Fubini teoremi gereğince 0'dır. Demek ki $\hat a$ orada Morera teoremi (@thm:cif-morera) gereğince holomorftur.

Limit için önce $a = \mathbf{1}_{(b, c)}$ olsun. O zaman $\hat a(z) = \frac{e^{-bz} - e^{-cz}}{z}$ ve $|\hat a(z)| \le \frac{2}{|z|}$'dir. Demek ki her basamak fonksiyonu için limit 0'dır. $a \in L^1$ ve $\varepsilon > 0$ için $\lVert a - b \rVert_1 < \varepsilon$ olan bir $b$ basamak fonksiyonu vardır (@thm:lsp-dense). O zaman $|z|$ büyükse $|\hat a(z)| < \varepsilon + |\hat b(z)| < 2\varepsilon$'dur.
:::

## Yarı doğru için bir cebir

$L^1$'in evrişim için bir birimi olsaydı, $r = a + a * r$ denklemi $(1 - a) * (1 + r) = 1$ derdi. Böyle bir birim yoktur, bu yüzden bir tane ekleriz.

$\mathcal{A}$, $\alpha \in \mathbb{C}$ ve $f \in L^1$ olan $\alpha \delta + f$ formal toplamlarının kümesi olsun. Norm $\lVert \alpha\delta + f \rVert = |\alpha| + \lVert f \rVert_1$, çarpım ise şudur:
$$ (\alpha \delta + f)(\beta \delta + g) = \alpha\beta \, \delta + (\alpha g + \beta f + f * g) . $$ {#eq:volt-algebra}
Uzay tamdır ve $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$'dir. Demek ki $\mathcal{A} = \mathbb{C}\delta \oplus L^1(0, \infty)$, @def:gelf-banach-algebra anlamında, birimi $\delta$ olan değişmeli bir [[banach-algebra]]dir. @prop:gelf-maximal gereğince bir eleman, ancak ve ancak hiçbir karakter onun üzerinde 0 değilse tersinirdir. Demek ki bütün karakterlere ihtiyacımız var.

::: lemma lem:volt-characters (Cebirin karakterleri) {lean="none: Mathlib does not have this algebra"}
$\mathcal{A} = \mathbb{C}\delta \oplus L^1(0, \infty)$'un karakterleri $\varphi_\infty(\alpha\delta + f) = \alpha$ dönüşümü ve şu dönüşümlerdir:
$$ \varphi_z(\alpha\delta + f) = \alpha + \hat f(z) , \qquad \operatorname{Re} z \ge 0 . $$ {#eq:volt-characters}
Bunların hepsi birbirinden farklıdır.
:::

::: proof
Bu dönüşümler doğrusaldır, $\delta$'da 1'dir ve @eq:volt-laplace-product gereğince @eq:volt-algebra çarpımına uyar. $f = e^{-t}$ için $\hat f(z) = \frac{1}{1 + z}$ değeri 0 değildir ve farklı $z$'ler için farklıdır. Demek ki dönüşümler birbirinden farklı karakterlerdir.

Şimdi $\varphi$ bir karakter olsun. @lem:gelf-character-norm gereğince $\varphi(\delta) = 1$ ve $|\varphi(x)| \le \lVert x \rVert$'tir. $L^1$ üzerinde $\varphi = 0$ ise $\varphi = \varphi_\infty$'dur. Aksi hâlde $\varphi(f) \ne 0$ olan bir $f \in L^1$ sabitleyin.

*Adım 1: bir $\chi$ fonksiyonu.* $h \ge 0$ için, $t > h$ ise $f_h(t) = f(t - h)$ ve $t \le h$ ise $f_h(t) = 0$ olsun. Laplace dönüşümleri, $g \in L^1$ için $f_h * g = f * g_h$ olduğunu gösterir, çünkü ikisinin de dönüşümü $e^{-hz} \hat f(z) \hat g(z)$'dir. Demek ki $\varphi(f_h) \varphi(g) = \varphi(f) \varphi(g_h)$'dir. $\chi(h) = \varphi(f_h) / \varphi(f)$ ile bu şunu söyler:
$$ \varphi(g_h) = \chi(h) \, \varphi(g) \qquad (g \in L^1, \ h \ge 0) . $$
$\chi(h + h') = \chi(h) \chi(h')$'yü elde etmek için $g = f_{h'}$ alın. Ayrıca $\chi(0) = 1$'dir ve $h \mapsto f_h$, $L^1$'e sürekli olduğundan (@prop:lsp-translation) $\chi$ süreklidir. Son olarak her $h$ için $|\chi(h)| \le C = \lVert f \rVert_1 / |\varphi(f)|$'dir. Demek ki her $n$ için $|\chi(h)|^n = |\chi(nh)| \le C$'dir ve $|\chi(h)| \le 1$'dir.

*Adım 2: $\chi$ bir üstel fonksiyondur.* $J = \int_0^c \chi(x) \, dx \ne 0$ olan bir $c > 0$ seçin. $\chi(0) = 1$ ve $\chi$ sürekli olduğundan bu mümkündür. O zaman $\chi(h) J = \int_0^c \chi(h + x) \, dx = \int_h^{h + c} \chi(x) \, dx$'tir. Sağ tarafın $h$'ye göre sürekli bir türevi vardır, dolayısıyla $\chi$'nin de vardır. $\chi(h + h') = \chi(h) \chi(h')$'nün $h' = 0$'da $h'$'ye göre türevini alın. Bu, $\chi' = \chi'(0) \chi$ verir, dolayısıyla $z = -\chi'(0)$ ile $\chi(h) = e^{-zh}$'dir. $|\chi| \le 1$ olduğundan $\operatorname{Re} z \ge 0$'dır.

*Adım 3: $\varphi = \varphi_z$.* Her $g \in L^1$ için şunu gösteririz:
$$ \varphi(f * g) = \varphi(f) \int_0^\infty g(h) \, \chi(h) \, dh . $$ {#eq:volt-character-integral}
İki taraf da $L^1$ normuna göre $g$'de süreklidir ve ikisi de doğrusaldır. Demek ki @thm:lsp-dense gereğince $g = \mathbf{1}_{(b, c)}$ alabiliriz. $(b, c)$'yi, uzunluğu $\eta = \frac{c - b}{N}$ ve sol uçları $h_j$ olan $N$ tane $I_j$ aralığına bölün. O zaman $(f * g)(t) = \int_b^c f_h(t) \, dh$'dir ve Tonelli teoremi gereğince
$$ \Big\lVert f * g - \sum_{j=1}^N \eta \, f_{h_j} \Big\rVert_1 \le \sum_{j=1}^N \int_{I_j} \lVert f_h - f_{h_j} \rVert_1 \, dh \le (c - b) \sup_{0 \le h \le \eta} \lVert f_h - f \rVert_1 . $$
Bu, $N \to \infty$ iken 0'a yakınsar. $\varphi$'yi uygulayın: $\sum_j \eta \, \varphi(f) \chi(h_j)$ sayıları $\varphi(f * g)$'ye yakınsar. Bunlar Riemann toplamlarıdır ve $\varphi(f) \int_b^c \chi$'ye yakınsar. Bu, @eq:volt-character-integral eşitliğini ispatlar. Onun sol tarafı $\varphi(f) \varphi(g)$'dir. $\varphi(g) = \int_0^\infty g(h) e^{-zh} \, dh = \hat g(z)$'yi elde etmek için $\varphi(f)$'ye bölün.
:::

@lem:volt-half-plane gereğince $|z| \to \infty$ iken $\varphi_z(x) \to \varphi_\infty(x)$'tir.

## Teorem

::: theorem thm:volt-paley-wiener (Paley ve Wiener) {lean="none: Mathlib does not have this theorem"}
$a \in L^1(0, \infty)$ olsun ve $r \in L^1_{\mathrm{loc}}$ onun rezolventi olsun. O zaman ancak ve ancak şu koşul sağlanıyorsa $r \in L^1(0, \infty)$'dur:
$$ 1 - \hat a(z) \ne 0 \quad \text{şu sayıların her biri için: } z \in \mathbb{C} \text{ ve } \operatorname{Re} z \ge 0 . $$ {#eq:volt-pw-condition}
Bu durumda $\operatorname{Re} z \ge 0$ için $\hat r = \dfrac{\hat a}{1 - \hat a}$'dır.
:::

::: proof
İspat planının dört adımı vardır.

1. $r$ integrallenebilirse $r = a + a * r$ denkleminin dönüşümünü alın ve $1 - \hat a$'nın çarpmaya göre tersi olduğunu görün.
2. $1 - \hat a$'nın sıfırı yoksa $\mathcal{A}$'nın bütün karakterleri $\delta - a$'da 0'dan farklıdır.
3. Demek ki $\delta - a$'nın $\mathcal{A}$'da bir tersi vardır ve bu, $b \in L^1$ ile $\delta + b$'dir.
4. $b$ fonksiyonu rezolventin denklemini çözer, dolayısıyla $b = r$'dir.

*Adım 1.* $r \in L^1$ olsun. @eq:volt-laplace-product gereğince $\operatorname{Re} z \ge 0$ için $\hat r = \hat a + \hat a \hat r$'dir. Demek ki $(1 - \hat a)(1 + \hat r) = 1 + \hat r - \hat a - \hat a \hat r = 1$ ve $1 - \hat a(z) \ne 0$'dır. $\hat r$ için formül de buradan çıkar.

*Adım 2.* @eq:volt-pw-condition geçerli olsun ve $x = \delta - a \in \mathcal{A}$ olsun. @lem:volt-characters gereğince karakterlerin $x$'teki değerleri $\varphi_\infty(x) = 1$ ve $\operatorname{Re} z \ge 0$ ile $\varphi_z(x) = 1 - \hat a(z)$'dir. Bunların hiçbiri 0 değildir.

*Adım 3.* @prop:gelf-maximal gereğince $x$ tersinirdir. $y = \beta\delta + b$, $b \in L^1$ ile, onun tersi olsun. O zaman $1 = \varphi_\infty(xy) = \beta$'dır.

*Adım 4.* $(\delta - a)(\delta + b) = \delta$ denklemi $b - a - a * b = 0$ der. Demek ki $b = a + a * b$'dir. @prop:volt-convolution-resolvent gereğince bu denklemin $L^1_{\mathrm{loc}}$'de yalnız bir çözümü vardır, dolayısıyla $r = b \in L^1$'dir.
:::

Bu, **Volterra denklemleri için Paley-Wiener teoremi**dir (Paley-Wiener theorem for Volterra equations). $\hat a$ fonksiyonu $\operatorname{Re} z = 0$ doğrusu üzerinde yalnızca süreklidir ve koşula orada da ihtiyacımız vardır. Sonsuzda hiçbir koşul gerekmez, çünkü $1 - \hat a \to 1$'dir. İspat $\lVert r \rVert_1$ için bir sınır vermez, çünkü @prop:gelf-maximal tersi kurmaz.

::: corollary cor:volt-bounded (Sınırlı çözümler) {lean="none: Mathlib does not have the theorem of Paley and Wiener"}
$a \in L^1(0, \infty)$, @eq:volt-pw-condition koşulunu sağlasın ve sınırlı ölçülebilir bir $g$ fonksiyonuyla $u = g + a * u$ olsun. O zaman hemen her $t$ için $|u(t)| \le (1 + \lVert r \rVert_1) \sup |g|$'dir. $t \to \infty$ iken $g(t) \to 0$ ise $u = g + r * g$ fonksiyonu 0'a yakınsar.
:::

::: proof
Sınır, $u = g + r * g$ ve $|(r * g)(t)| \le \lVert r \rVert_1 \sup |g|$'den çıkar. $g(t) \to 0$ olsun. Sabit $s$ için $g(t - s) \mathbf{1}_{\{s < t\}}$ sayıları $t \to \infty$ iken 0'a yakınsar. Demek ki $|r(s)| \sup |g|$ sınırıyla baskın yakınsaklık gereğince $(r * g)(t) = \int_0^\infty r(s) \, g(t - s) \mathbf{1}_{\{s < t\}} \, ds \to 0$'dır.
:::

::: pitfall pit:volt-closed-half-plane (Sanal eksendeki sıfırlar da hesaba katılır)
$a(t) = e^{-t}$ olsun. O zaman $1 - \hat a(z) = \frac{z}{1 + z}$'dir ve tek sıfır, sınırın üzerindeki $z = 0$'dır. Burada $r = 1$'dir ve $g = 1$ için $u(t) = 1 + t$ çözümü sınırlı değildir.
:::

## Sıfırlar nasıl görülür

$\hat a(z) = 1$ denklemi sık sık elle çözülemez. O zaman, $y$, $+\infty$'dan $-\infty$'a giderken kapalı $\hat a(iy)$ eğrisini çizin. Eğri, @fig:volt-half-plane içindeki gibi, 0'da başlar ve 0'da biter. 1 noktasından geçmiyorsa, $1 - \hat a$'nın $\operatorname{Re} z > 0$ olan ve katlılıklarıyla sayılan sıfırlarının sayısı, eğrinin 1 etrafındaki dolanım sayısıdır.

Bu, $1 - \hat a$ için, büyük bir yarım disk üzerindeki argüman ilkesidir (@thm:argp-argument-principle); yay üzerinde $1 - \hat a$ 1'e yakındır. $\hat a$, sınırı üzerinde holomorf olsun diye yarım diski biraz sağa kaydırırız ve $\hat a$'nın sürekliliğini kullanırız. Demek ki çekirdek, ancak ve ancak eğri 1 noktasından geçmiyorsa ve onun etrafında dolanmıyorsa kararlıdır.

::: figure fig:volt-half-plane {fig=n24-volt-half-plane width=1}
$a(t) = -\frac c2 t^2 e^{-t}$ çekirdekleri için $\hat a(iy)$, $y \in \mathbb{R}$, eğrileri ve 1 noktası. (a) $c = 4$ için küçük ilmek $\frac12$'de biter. Eğri 1'in etrafında dolanmaz. (b) $c = 16$ için küçük ilmek 2'de biter ve eğri 1'in etrafında iki kez dolanır. Eğrinin $-16$ yakınındaki parçası resmin dışındadır.
:::

::: example ex:volt-feedback (Geç gelen bir düzeltme)
$c > 0$ ile $a(t) = -\frac c2 t^2 e^{-t}$ olsun. $u = 1 + a * u$ denkleminde $u$'nun geçmiş değerleri onu aşağıda tutar ve bunu en güçlü biçimde 2 zaman birimi sonra yapar. Burada $\hat a(z) = -\frac{c}{(1 + z)^3}$'tür. Demek ki $\hat a(z) = 1$, $(1 + z)^3 = -c$ demektir ve sıfırlar, $w^3 = -1$ ile $z = -1 + c^{1/3} w$'dir. Burada $\hat a$, integralin yakınsamadığı yerlerde de formülü gösterir. En büyük gerçek kısım, $w = e^{\pm i\pi/3}$ için, $-1 + \frac12 c^{1/3}$'tür. Bu, ancak ve ancak $c < 8$ ise negatiftir.

$c = 4$ için bu sayı $-0.206$'dır. Çözümün gittikçe küçülen dalgaları vardır ve @exr:volt-limit gereğince $\frac{1}{1 + c} = \frac15$'e yakınsar. $c = 16$ için sayı $0.260$'tır ve dalgalar büyür.

| $t$ | 2 | 5 | 10 | 20 | 30 |
| --- | --- | --- | --- | --- | --- |
| $u(t)$, $c = 4$ | $-0.0431$ | $0.4705$ | $0.2845$ | $0.1985$ | $0.1985$ |
| $u(t)$, $c = 16$ | $-0.8200$ | $-1.2592$ | $-8.5781$ | $101.9982$ | $-1140.6459$ |

Demek ki düzeltme geç ve güçlüyse negatif bir çekirdek çözümü kararsız yapabilir.
:::

::: check chk:volt-paley-wiener
1. Hangi gerçek $\lambda$'lar için $a(t) = \lambda t e^{-t}$ çekirdeği kararlıdır?
2. $a \in L^1$ gerçek ve $\int_0^\infty a(t) \, dt > 1$ olsun. $1 - \hat a$'nın gerçek eksende bir $z > 0$ sıfırı olduğunu gösterin.
3. @lem:volt-characters lemmasının ispatı $\mathbb{C}\delta \oplus L^1(\mathbb{R})$ cebiri için nasıl değişir? Orada karakterlerin listesi nedir?
:::
