---
title: "Çözümler"
source: content/N15-several-complex-variables/04-pseudoconvexity/solutions.md
source_hash: "8faae2f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:plsh-opening
1. $\mathbb{C}$'deki tek karmaşık doğru $\mathbb{C}$'nin kendisidir. Demek ki $\frac12$'den geçen ve deliğin dışında kalan bir karmaşık doğru yoktur. $\varphi_x$ disk ailesi eksiktir.
2. Küçük bir $r > 0$ ve $0 < t \le 1$ ile $\varphi_t(\zeta) = (r \zeta, -\alpha r^2 \zeta^2 - t)$ alın. @eq:plsh-model içindeki eşitsizliğin sol tarafı $-t - r^2 \lvert \zeta \rvert^2 < 0$'dır. Demek ki diskler $\Omega$'nın içindedir. $(0, -t)$ merkezleri 0'a yaklaşır. Sınır çemberleri üzerinde sol taraf, $t = 0$ için de, en çok $-r^2$'dir, dolayısıyla bu çemberler $\Omega$'nın kompakt bir altkümesinde kalır.
:::

::: answer chk:plsh-subharmonic
1. Birincisi değildir, çünkü $\partial \bar\partial v = -1$'dir. İkincisi alt harmoniktir, çünkü $\operatorname{Re} z$ ve $-\operatorname{Re} z$ harmonik fonksiyonlarının maksimumudur. Böyle bir maksimum iki ortalamanın maksimumunu, dolayısıyla maksimumun ortalamasını aşmaz.
2. $v(0) = 1$ için fonksiyon üstten yarı süreklidir, ama $a = 0$'da 1 değeri, 0 olan ortalamalardan büyüktür. $v(0) = -1$ için ortalama değer eşitsizliği her noktada geçerlidir. Ama $\limsup_{z \to 0} v(z) = 0 > v(0)$'dır, dolayısıyla $v$ üstten yarı sürekli değildir.
3. Fatou lemması, her $k \ge k_a$ için, sabit $D(a, r)$ diski üzerindeki integralin bir kestirimini verir. $D(z, r + \delta)$ diski $D(a, r)$'yi içerir ve $v_k \le 0$'dır, dolayısıyla kestirim ona geçer. $D(z, r)$ diski $D(a, r)$'yi içermez. Onun için her $z$'ye yeni bir $k_a$ gerekirdi.
:::

::: answer chk:plsh-separate
1. 3\. ve 4. adımlarda. $v_k$ fonksiyonları, $\lvert z_n \rvert \le \frac R2$'yi içinde bulunduran bir disk üzerinde, ortak bir sınırla alt harmonik olmalıdır. Sonda, $f$'nin üzerinde sınırlı olduğu küme $z_n$'si küçük olan noktaları içermelidir.
2. $E_M$ kümesi kapalıdır, çünkü $f(\cdot, z_n)$ her $z_n$ için süreklidir. Yalnızca $f(\cdot, z_n)$'nin $n - 1$ değişkeninin her birine göre holomorf olduğunu biliyoruz. $n - 1$ değişken için teorem onu holomorf, dolayısıyla sürekli yapar.
3. Polinomlar holomorftur, dolayısıyla $f$ her değişkene göre holomorftur. @thm:plsh-separate gereğince $f \in \mathcal{O}(\mathbb{C}^2)$'dir.
:::

::: answer chk:plsh-functions
1. Birincisi, üçüncüsü ve dördüncüsü. $\operatorname{Re}(zw)$ fonksiyonu çoklu harmoniktir. $\lvert z \rvert^2 - \lvert w \rvert^2$'nin Levi formu $(0, 1)$ vektöründe $-1$'dir. Logaritmaların toplamı $\log \lvert zw \rvert$'dir ve $\lvert zw \rvert$, $\chi(t) = e^t$ ile $\chi(\log \lvert zw \rvert)$'dir.
2. $(s, t)$ vektöründe $\lvert s + t \rvert^2$'dir. $t = -s$ için 0'dır.
3. Birim çemberin bir $p$ noktasında $v_1$'in üst limiti $0 > -1 = v_2(p)$'dir, dolayısıyla @eq:plsh-glue yanlıştır. $v$ fonksiyonu diskin içinde 0, dışında $-1$'dir. Çember üzerinde üstten yarı sürekli değildir, dolayısıyla alt harmonik değildir.
:::

::: answer chk:plsh-pseudoconvex
1. $\mathbb{C}^n$'nin tümleyeni boştur, dolayısıyla $d_\Omega$ tanımlı değildir.
2. $\Omega = \mathbb{C} \setminus \{0\}$ ve her $t$ için $\varphi_t(\zeta) = \zeta$ alın. Sınır çemberi $\Omega$'nın içindedir, $\varphi_t(0) = 0$ noktası ise değildir. Düzlemde bir açık küme olarak $\Omega$ sözde dışbükeydir.
3. @ex:plsh-standard ve üstel fonksiyon gereğince $v = \lvert f_1 \rvert^2 + \cdots + \lvert f_m \rvert^2$ çoklu alt harmoniktir. Ayrıca $\mathbb{C}^n$ sözde dışbükeydir. @prop:plsh-operations önermesinin 5. maddesini $c = 1$ ile kullanın.
:::

::: answer chk:plsh-exhaustion
1. Bir $x \in L'$ noktası $U$'da değildir, dolayısıyla örtüde değildir. Bu, $v(x) > \max_K v$ olan $v$ fonksiyonunu verir.
2. $p(z) = \lvert z \rvert^2 - 2$ alın. Levi formu $\lvert w \rvert^2$'dir ve alt düzey kümeleri kapalı yuvarlardır. $K$ üzerinde $p \le -1$, $U$'nun dışında $p \ge 2$'dir.
3. $\mathbb{C}^n$'nin tamamında tanımlı, sınırlı ve desteği sınırlı olan bir fonksiyonu yumuşattık. Demek ki $v_j \in C^\infty(\Omega)$'dır. Yalnızca kestirim ve çoklu alt harmonik olma özelliği $K_j$'nin bir komşuluğuyla sınırlıdır.
:::

::: answer chk:plsh-levi
1. $\rho = \lvert z \rvert^2 + \lvert w \rvert^2 - 1$ için $(1, 0)$'daki koşul $s = 0$'dır. Demek ki bunlar $(0, t)$ vektörleridir. $\{ (1, \tau) \}$ doğrusu birim küreye, $\{ (\frac12, \tau) \}$ doğrusunun kabuğun iç küresine değdiği gibi değer.
2. $\rho$'nun $p$'deki Levi formu ikinci türevler gerektirir. İspatta $s$'nin $\partial\Omega$ yakınında $C^2$ sınıfından olduğunu da kullanırız. Bu, $\log d_\Omega$ için Taylor formülünü verir ve $z \to p$ iken $L_s(z; w)$'nin $L_s(p; w)$'ye yaklaşmasını sağlar.
3. $\rho = \operatorname{Re} w$ ile Levi formu her yerde 0'dır. Demek ki koşul geçerlidir ve $\Omega$ sözde dışbükeydir. $(1, 0)$ vektörü, formun değerinin 0 olduğu bir karmaşık teğet vektördür, dolayısıyla hiçbir sınır noktası güçlü sözde dışbükey değildir.
:::

::: answer chk:plsh-tubes
1. Bütün aralıklar için, çünkü bir aralık dışbükeydir. Bu, $\mathbb{C}$'deki her açık kümenin sözde dışbükey olduğu sonucuyla uyuşur.
2. Hayır. @prop:plsh-operations önermesinin 1. maddesi gereğince $(0, 1) \cup (2, 3) \subset \mathbb{R}$ üzerindeki tüp sözde dışbükeydir. $\omega$'nın her bileşeni dışbükeydir, ama $\omega$ değildir.
3. Her $\alpha$ için sözde dışbükeydir. $G = \Delta \setminus \{0\}$ ve harmonik olan $v(z) = -\alpha \log \lvert z \rvert$ için $G_v$'dir. $\alpha < 0$ için $v(0) = -\infty$ alabiliriz, $\alpha = 0$ için $v(0) = 0$ alırız. $\alpha > 0$ için $z \to 0$ iken $v(z)$ değerleri $\infty$'a gider, dolayısıyla hiçbir $v(0) < \infty$ değeri $v$'yi üstten yarı sürekli yapmaz.
:::

## Alıştırmalar

::: solution exr:plsh-four
1. Evet. $g = z + iw$ için bu, $\max(\operatorname{Re} g, -\operatorname{Re} g)$'dir, yani iki çoklu harmonik fonksiyonun maksimumudur.
2. Hayır. $\partial \bar\partial (\operatorname{Re} z)^2 = \frac14 \cdot 2 = \frac12$'dir. Demek ki $(s, t)$'deki Levi formu $\frac12 (\lvert s \rvert^2 - \lvert t \rvert^2)$'dir ve $(0, 1)$ için negatiftir.
3. Evet. $\lvert z \rvert^2 + \operatorname{Re} w$ fonksiyonu $\lvert s \rvert^2$ Levi formuyla çoklu alt harmoniktir ve üstel fonksiyon dışbükey ve artandır.
4. Hayır. Fonksiyon $1 + z \bar w + \bar z w + \lvert zw \rvert^2$'dir ve şunlar geçerlidir:
$$ v_{z \bar z} = \lvert w \rvert^2 , \qquad v_{z \bar w} = 1 + \bar z w , \qquad v_{w \bar w} = \lvert z \rvert^2 . $$
0'da Levi formu $s \bar t + \bar s t$'dir. $(s, t) = (1, -1)$ için $-2$'dir.
:::

::: solution exr:plsh-product-square
$F(z, w) = zw$ ve $\mathbb{C}$ üzerindeki $\lvert \cdot \rvert^2$ ile @eq:plsh-levi-map gereğince, $(s, t)$'deki Levi formu $\lvert ws + zt \rvert^2$'dir. $(0, 0)$'da bütün vektörler için 0'dır. Başka her noktada, ancak ve ancak $(z, -w)$'nin katları için 0'dır.

Bu vektörler, noktadan geçen $zw = c$ eğrisinin teğet vektörleridir. Bu eğri üzerinde $v$'nin değeri sabit $\lvert c \rvert^2$'dir, dolayısıyla Levi formu orada 0 olmak zorundadır.
:::

::: solution exr:plsh-log-one
$\chi(t) = \log(1 + t)$ ile @eq:plsh-levi-chi formülünü kullanırız. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ L(z; w) = \frac{\lvert w \rvert^2}{1 + \lvert z \rvert^2} - \frac{\lvert \langle w, z \rangle \rvert^2}{(1 + \lvert z \rvert^2)^2} \ge \frac{\lvert w \rvert^2 (1 + \lvert z \rvert^2) - \lvert w \rvert^2 \lvert z \rvert^2}{(1 + \lvert z \rvert^2)^2} = \frac{\lvert w \rvert^2}{(1 + \lvert z \rvert^2)^2} . $$
Bu, $w \ne 0$ için pozitiftir.
:::

::: solution exr:plsh-product
1. Çarpım kuralı $\partial_j \bar\partial_k (uv) = u v_{j \bar k} + v u_{j \bar k} + \partial_j u \, \bar\partial_k v + \partial_j v \, \bar\partial_k u$ verir. $U = \sum_j \partial_j u \, w_j$ ve $V = \sum_j \partial_j v \, w_j$ koyun. $u$ ve $v$ gerçek olduğundan $\sum_k \bar\partial_k v \, \bar w_k = \overline{V}$'dir. Demek ki şu geçerlidir:
$$ L_{uv} = u L_v + v L_u + 2 \operatorname{Re}(U \overline{V}) . $$

2. İki fonksiyon için de $4 \partial \bar\partial = 2 > 0$'dır. Çarpım $(x^2 - x)^2$'dir ve ikinci türevi $2(2x - 1)^2 + 4(x^2 - x)$'tir. Bu, $x = \frac12$'de $-1$'dir.

3. $\log u + \log v$ fonksiyonu çoklu alt harmoniktir. Çarpım, onun dışbükey ve artan olan üstel fonksiyon altındaki görüntüsüdür.
:::

::: solution exr:plsh-sum-pluriharmonic
$h = v + w$ olsun. Değerleri gerçektir, dolayısıyla $v$ ve $w$'nin değerleri de gerçektir. $-v = w + (-h)$ fonksiyonu iki çoklu alt harmonik fonksiyonun toplamıdır. Demek ki $v$ çoklu harmoniktir ve simetri gereğince $w$ de öyledir.

$v$ gerçek olduğundan hiçbir bileşen üzerinde $-\infty$ değildir. Demek ki $\Omega_\varepsilon$ üzerinde $v_\varepsilon$ yumuşatılmış fonksiyonları elimizdedir ve @prop:plsh-calculus önermesinin 4. maddesi gereğince $v_\varepsilon \ge v$'dir. $-v$ için aynı ifade $-v_\varepsilon \ge -v$ verir. Demek ki $\Omega_\varepsilon$ üzerinde $v = v_\varepsilon$'dur ve $v_\varepsilon$, $C^\infty$ sınıfındandır. $\Omega_\varepsilon$ kümeleri $\Omega$'yı örter.
:::

::: solution exr:plsh-liouville
*Madde 1.* $M \ge m$ alabiliriz.
$$ h(z) = m + (M - m) \frac{\log \lvert z \rvert}{\log R} $$
fonksiyonu $1 < \lvert z \rvert < R$ üzerinde harmoniktir. Birim çember üzerinde $m$, $\lvert z \rvert = R$ çemberi üzerinde $M$'dir. Demek ki $v - h$ çemberlerin arasında alt harmoniktir ve iki çemberdeki üst limitleri de en çok 0'dır. Maksimum ilkesi gereğince $v \le h$'dir. Sabit $z$ ve $R \to \infty$ için, $\lvert z \rvert > 1$ olan her $z$'de $v(z) \le m$ elde ederiz. Maksimum ilkesi gereğince disk üzerinde de $v \le m$'dir.

$m_0$, $v$'nin birim çember üzerindeki maksimumu olsun. $m_0 = -\infty$ ise sonuç her gerçek $m$ için geçerlidir ve $v = -\infty$'dur. $m_0$ gerçekse $m = m_0$ alın. O zaman $v$'nin bir en büyük değeri vardır ve onu birim çember üzerinde alır. @prop:plsh-subharmonic önermesinin 1. maddesi gereğince sabittir.

*Madde 2.* $z \in \mathbb{C}^n$ olsun. $\tau \mapsto v(\tau z)$ fonksiyonu $\mathbb{C}$ üzerinde alt harmoniktir ve üstten sınırlıdır. Demek ki sabittir ve $v(z) = v(0)$'dır.
:::

::: solution exr:plsh-real-part
$w = -v$ ile @exr:plsh-sum-pluriharmonic gereğince $v$ fonksiyonu $C^\infty$ sınıfındandır. $v$ ve $-v$'nin Levi formları $\ge 0$'dır, dolayısıyla her $j$ ve $k$ için $L_v = 0$ ve $\partial_j \bar\partial_k v = 0$'dır. Demek ki $g_j = 2 \partial_j v$ fonksiyonları holomorftur ve $\partial_k g_j = \partial_j g_k$'dir. Şunu koyun:
$$ f(z) = v(0) + \sum_{j=1}^n z_j \int_0^1 g_j(tz) \, dt . $$
İntegral altında türev alabiliriz. Demek ki $f$ holomorftur ve şu geçerlidir:
$$ \partial_k f(z) = \int_0^1 \Bigl( g_k(tz) + t \sum_{j=1}^n z_j \, (\partial_j g_k)(tz) \Bigr) dt = \int_0^1 \frac{d}{dt} \bigl( t \, g_k(tz) \bigr) dt = g_k(z) . $$
$\partial_k \overline{f} = 0$ olduğundan $\partial_k \operatorname{Re} f = \frac12 g_k = \partial_k v$'dir. $\operatorname{Re} f - v$ gerçek fonksiyonu için her $k$'de $\partial_k = 0$'dır, dolayısıyla bütün gerçek kısmi türevleri 0'dır. Sabittir ve 0'daki değeri 0'dır.

$\mathbb{C} \setminus \{0\}$ üzerinde $\log \lvert z \rvert = \operatorname{Re} f$ olduğunu varsayın. O zaman $f' = 2 \partial \log \lvert z \rvert = \frac1z$'dir. Ama $f'$'nün birim çember üzerindeki integrali 0, $\frac1z$'ninki ise $2\pi i$'dir.
:::

::: solution exr:plsh-minimum
1. 0'daki değer 0'dır. 0 çevresindeki her çember üzerinde fonksiyon $\le 0$'dır ve çemberin bir yarısında negatiftir. Demek ki ortalamalar negatiftir.
2. $\min(u_1, u_2) - u_2 = \min(u_1 - u_2, 0)$ fonksiyonu çoklu alt harmonik ve $\le 0$'dır. Bir noktada 0 değerini alıyorsa bu onun en büyük değeridir. O zaman maksimum ilkesi gereğince $\Omega$ üzerinde 0'dır ve $u_1 \ge u_2$'dir. 0 değerini almıyorsa $\Omega$ üzerinde $u_1 < u_2$'dir.
:::

::: solution exr:plsh-siegel
1. $\rho = \lvert z \rvert^2 - \operatorname{Re} w$ olsun. Levi formu $\lvert s \rvert^2$'dir ve bir $(s, t)$ karmaşık teğet vektörü $\bar z s - \frac12 t = 0$'ı sağlar. Demek ki $s = 0$, $t = 0$ verir ve form, $\ne 0$ olan bütün karmaşık teğet vektörlerde pozitiftir.
2. Hayır. $y \in \mathbb{R}$ olan bütün $(0, 1 + iy)$ noktalarında 0'dır ve bu noktaların hepsini içeren bir kompakt küme yoktur.
3. $\zeta_1 = \frac{2z}{w + 1}$ ve $\zeta_2 = \frac{w - 1}{w + 1}$ olsun. $w \ne -1$ için şu geçerlidir:
$$ 1 - \lvert \zeta_1 \rvert^2 - \lvert \zeta_2 \rvert^2 = \frac{\lvert w + 1 \rvert^2 - \lvert w - 1 \rvert^2 - 4 \lvert z \rvert^2}{\lvert w + 1 \rvert^2} = \frac{4 (\operatorname{Re} w - \lvert z \rvert^2)}{\lvert w + 1 \rvert^2} . $$
$D$ üzerinde $\operatorname{Re} w > 0$'dır, dolayısıyla $w \ne -1$'dir. Bu yüzden $F$ dönüşümü $D$'yi $B_2$'nin içine götürür. $w + 1 = \frac{2}{1 - \zeta_2}$ olduğundan tersi $w = \frac{1 + \zeta_2}{1 - \zeta_2}$, $z = \frac{\zeta_1}{1 - \zeta_2}$'dir. $B_2$ üzerinde $\zeta_2 \ne 1$'dir ve yukarıdaki formül görüntünün $D$'nin içinde olduğunu gösterir.

@eq:plsh-ball gereğince $u = -\log(1 - \lvert \zeta \rvert^2)$ fonksiyonu $B_2$'nin kesin çoklu alt harmonik bir tüketme fonksiyonudur. Demek ki $u \circ F$, $D$'nin bir tüketme fonksiyonudur. $F'(z)$ tersinir olduğundan @eq:plsh-levi-map gereğince kesin çoklu alt harmoniktir. $-\log 4$ sabiti farkıyla şuna eşittir:
$$ -\log(\operatorname{Re} w - \lvert z \rvert^2) + 2 \log \lvert w + 1 \rvert . $$
:::

::: solution exr:plsh-quartic
1. $\rho = \lvert z \rvert^4 - \operatorname{Im} w$ olsun. Levi formu $4 \lvert z \rvert^2 \lvert s \rvert^2 \ge 0$'dır, dolayısıyla $D$ sözde dışbükeydir. Karmaşık teğet vektörler $2 \lvert z \rvert^2 \bar z s + \frac i2 t = 0$'ı sağlar. Demek ki $t$'yi $s$ belirler ve $\ne 0$ olan teğet vektörlerde $s \ne 0$'dır. Form böyle bir vektörde ancak ve ancak $z = 0$ için 0'dır. Zayıf noktalar $x \in \mathbb{R}$ olan $(0, x)$'lerdir.
2. $w = x$ doğrusunu alın. Üzerinde $\operatorname{Im} w = 0$'dır ve $\overline D$ için $0 \ge \lvert z \rvert^4$ gerekir. Demek ki tek ortak nokta $(0, x)$'tir. @eq:plsh-kohn-nirenberg bölgesi için $w = 0$ doğrusu işe yaramaz: $\frac{15}{7} > 1$ olduğundan eşitsizliğin sağ tarafı bazı $z$'ler için, örneğin $z^6 < 0$ olan yerde, negatiftir.
:::

::: solution exr:plsh-change
1. $\sum_j \partial_j \rho(p) \, w_j = \sum_j \bar p_j w_j = \langle w, p \rangle$'dir. $\chi(t) = t + A t^2$ ile @eq:plsh-levi-chi gereğince şu geçerlidir:
$$ L_{\rho_A}(p; w) = \lvert w \rvert^2 + 2A \, \lvert \langle w, p \rangle \rvert^2 . $$
$A < 0$ ise $\lvert w \rvert = 1$ için en küçük değer $w = p$'dekidir ve $1 + 2A$'dır. Demek ki form, ancak ve ancak $A < -\frac12$ için negatif değerler alır. Karmaşık teğet vektörlerde $\langle w, p \rangle = 0$'dır ve form her $A$ için $\lvert w \rvert^2$'dir.

2. $\rho'$, $p'$ yakınında bir tanımlayıcı fonksiyon olsun. O zaman $\rho = \rho' \circ F$, $p$ yakınında bir tanımlayıcı fonksiyondur, çünkü $F$'nin türevi tersinirdir. Zincir kuralı $\sum_j \partial_j \rho(p) \, w_j = \sum_i \partial_i \rho'(p') \, (F'(p) w)_i$ verir. Demek ki $w$, ancak ve ancak $F'(p) w$, $p'$'de bir karmaşık teğet vektörse $p$'de bir karmaşık teğet vektördür. @eq:plsh-levi-map gereğince $L_\rho(p; w) = L_{\rho'}(p'; F'(p) w)$'dir. $F'(p)$ dönüşümü karmaşık teğet vektörler arasında birebir ve örtendir, dolayısıyla iki iddia da çıkar. @lem:plsh-change gereğince tanımlayıcı fonksiyonların seçiminin önemi yoktur.
:::

::: solution exr:plsh-convex
1. $d\rho(p) b = -1$ olan bir $b$ vektörü seçin. $H(v) < 0$ olduğunu varsayın ve $\kappa = \frac14 H(v) < 0$ olsun. Taylor formülü şunu verir:
$$ \rho(p \pm tv + \kappa t^2 b) = -\kappa t^2 + \tfrac12 t^2 H(v) + o(t^2) = \tfrac14 H(v) \, t^2 + o(t^2) . $$
Bu, küçük $t > 0$ için negatiftir. Demek ki iki nokta da $\Omega$'dadır ve orta noktaları $p + \kappa t^2 b$ de öyledir. Ama $\rho(p + \kappa t^2 b) = -\kappa t^2 + o(t^2) > 0$'dır; bu bir çelişkidir.

2. $L_\rho(p; w)$ sayısı, @eq:plsh-levi-map gereğince, $\tau = 0$'da $\partial_\tau \bar\partial_\tau \rho(p + \tau w)$'dir. $\tau = \sigma + i\eta$ ile bu, $\sigma$ ve $\eta$'ya göre ikinci türevlerin, yani $H(w)$ ve $H(iw)$'nin, toplamının $\frac14$'üdür. $w$ bir karmaşık teğet vektörse $w$ ve $iw$ gerçek teğet vektörlerdir. 1\. madde gereğince iki sayı da $\ge 0$'dır.

3. $\rho = \operatorname{Re} w + \operatorname{Re} z^2$ ve $p = 0$ alın. Levi formu 0'dır. $v = (i, 0)$ vektörü bir gerçek teğet vektördür ve $\rho(tv) = -t^2$, $H(v) = -2$ verir.
:::

::: solution exr:plsh-reinhardt
*Madde 1.* $E$ dönüşümü $\mathbb{C}^n$'den $\mathbb{C}^n$'ye holomorftur ve $\mathbb{C}^n$ sözde dışbükeydir. @prop:plsh-operations önermesinin 4. maddesi gereğince $E^{-1}(\Omega)$ sözde dışbükeydir. $E(\zeta)$ noktasının modülleri $e^{\operatorname{Re} \zeta_j}$'dir ve $\Omega$ bir Reinhardt bölgesidir. Demek ki ancak ve ancak $\operatorname{Re} \zeta \in \log \lvert \Omega \rvert$ ise $E(\zeta) \in \Omega$'dır. Bu, $E^{-1}(\Omega)$'nın $\omega = \log \lvert \Omega \rvert$ üzerindeki tüp olduğunu söyler.

@lem:hart-tori gereğince $\omega$ kümesi açıktır, bağlantılıdır ve boş değildir. @thm:plsh-tube gereğince $\omega$ dışbükeydir.

*Madde 2.* $z \in \Omega$ olsun ve $p$, her $j$ için $\lvert p_j \rvert \le \lvert z_j \rvert$'yi sağlasın. @lem:hart-tori gereğince $\lvert z_j \rvert$'leri büyütebiliriz; böylece her $j$ için $\lvert z_j \rvert > 0$ olur. $s \in \omega$, $s_j = \log \lvert z_j \rvert$ olan nokta olsun.

Önce, her $h \in [0, \infty)^n$ için $s - h \in \omega$'dır. Çünkü $\Omega$ merkezi 0 olan bir polidisk içerir, dolayısıyla her $h \in [0, \infty)^n$ için $\omega$'nın $q - h$'yi içerdiği bir $q \in \mathbb{R}^n$ vardır. $\omega$ açık olduğundan, $s = (1 - \varepsilon) s' + \varepsilon q$ olan küçük bir $\varepsilon > 0$ ve bir $s' \in \omega$ vardır. Demek ki $s - h = (1 - \varepsilon) s' + \varepsilon (q - \frac1\varepsilon h)$, dışbükey $\omega$ kümesindedir. Bu yüzden $\Omega$, yukarıdaki gibi olan ve $p_1 \cdots p_n \ne 0$'ı sağlayan her $p$'yi içerir.

Şimdi, ancak ve ancak $j$ boş olmayan bir $J$ kümesindeyse $p_j = 0$ olsun. Şu disklere bakın:
$$ \varphi_\sigma(\zeta) , \qquad \text{koordinatları: } \sigma p_j \ (j \notin J) \ \text{ ve } \ \sigma \zeta \lvert z_j \rvert \ (j \in J) , \qquad \sigma_0 \le \sigma \le 1 . $$
$\lvert \zeta \rvert = 1$ için hiçbir koordinat 0 değildir, dolayısıyla bu noktalar $\Omega$'dadır. Küçük bir $\sigma_0 > 0$ için $\varphi_{\sigma_0}$ diskinin tamamı, $\Omega$'daki, merkezi 0 olan polidiskin içindedir. @thm:plsh-pseudoconvex teoremindeki süreklilik ilkesi gereğince $p = \varphi_1(0) \in \Omega$'dır. ($\Omega = \mathbb{C}^n$ için ispatlanacak bir şey yoktur.)

@thm:dhol-reinhardt ile şunu elde ederiz: 0'ı içeren sözde dışbükey bir Reinhardt bölgesi bir holomorfluk bölgesidir.
:::

::: solution exr:plsh-compute
1. $X = \lvert z \rvert^2$ ve $Y = \lvert w \rvert^2$ olsun; böylece $\rho = X^2 + Y^2 + aXY - 1$ olur. $a > -2$ için $X^2 + aXY + Y^2$ kuadratik formu, $X, Y \ge 0$ için 0'ın dışında pozitiftir. Demek ki bir $c > 0$ ile en az $c(X^2 + Y^2)$'dir ve $D_a$ sınırlıdır. 0'dan ve bir $p$ sınır noktasından geçen gerçek doğru boyunca $\rho + 1$ fonksiyonu $t^4$'tür, dolayısıyla $t = 1$'deki türevi $4 \ne 0$'dır ve orada $d\rho \ne 0$'dır. $\lvert z \rvert^4$ fonksiyonu $\lvert z^2 \rvert^2$'dir. Demek ki @eq:plsh-levi-map gereğince şu geçerlidir:
$$ L_\rho = 4 \lvert z \rvert^2 \lvert s \rvert^2 + 4 \lvert w \rvert^2 \lvert t \rvert^2 + a \, \lvert ws + zt \rvert^2 . $$

2. $(z, w)$'deki karmaşık teğet vektörler, $\rho_z = (2X + aY) \bar z$ ve $\rho_w = (2Y + aX) \bar w$ ile, $(-\rho_w, \rho_z)$'nin katlarıdır. `examples/N15/levi/` içindeki `TangentMin` fonksiyonu sınır noktalarından oluşan bir ızgarayı dolaşır ve şu en küçük değerleri bulur:

| $a$ | En küçük değer | $(\lvert z \rvert, \lvert w \rvert)$ noktası |
| --- | --- | --- |
| $1$ | $1$ | $(1, 0)$ ve $(0, 1)$ |
| $0$ | $0$ | $(1, 0)$ ve $(0, 1)$ |
| $-\frac12$ | $-\frac12$ | $(1, 0)$ ve $(0, 1)$ |

3. $a \ge 0$ için Levi formu $\ge 0$ olan terimlerin toplamıdır, dolayısıyla $D_a$ sözde dışbükeydir. $(1, 0)$'da $(0, 1)$ vektörü bir karmaşık teğet vektördür ve oradaki form $a$'dır. Demek ki $-2 < a < 0$ için $D_a$ sözde dışbükey değildir ve $D_0$ güçlü sözde dışbükey değildir.

$a > 0$ olsun ve bir sınır noktasındaki bir $(s, t)$ karmaşık teğet vektöründe $L_\rho = 0$ olsun. O zaman $zs = 0$, $wt = 0$ ve $ws + zt = 0$'dır. $z \ne 0$ ve $w \ne 0$ ise $s = t = 0$'dır. $w = 0$ ise $z \ne 0$'dır, dolayısıyla $s = 0$ ve $t = 0$'dır. $z = 0$ durumu aynıdır. Bu yüzden $D_a$ her $a > 0$ için güçlü sözde dışbükeydir.
:::

::: solution exr:plsh-removable
*Madde 1.* Önce, $V < \infty$'dur ve $V$ üstten yarı süreklidir. $E$ kapalı kümesinin dışındaki noktalarda bu açıktır. $a \in E$ ve $c > V(a)$ olsun. $a$'nın çevresinde, $E$'nin dışındaki noktalarında $v < c' < c$ olan bir yuvar vardır ve o zaman yuvarın tamamında $V \le c' < c$'dir.

Küçük çemberler için ortalama değer eşitsizliğini gösteririz. $E$'nin dışında açıktır. $a \in E$ olsun ve $B$, $a$'nın çevresinde, üzerinde $g$'nin sınırlı ve $V \le M$ olduğu bir yuvar olsun. $B$ üzerinde $\lvert g \rvert < 1$ olacak biçimde $g$'yi küçük bir sabitle çarparız.

$j \ge 1$ için $B \setminus E$ üzerinde $v_j = v + \frac1j \log \lvert g \rvert$ ve $B \cap E$ üzerinde $v_j = -\infty$ olsun. $B \setminus E$ üzerinde $v \le M$ olduğundan $v_j$ fonksiyonu üstten yarı süreklidir. $E$'nin noktalarında ortalama değer eşitsizliği aşikârdır, öteki noktalarda ise küçük çemberler için geçerlidir. Demek ki $v_j \in \operatorname{PSH}(B)$ ve $v_j \le V$'dir.

$b \in B \setminus E$ olsun ve $\lvert \tau \rvert \le 1$ için $b + \tau w \in B$ olsun. O zaman $v_j(b)$, $v_j$'nin ortalamasını, dolayısıyla $V$'nin $b + e^{i\theta} w$ çemberi üzerindeki ortalamasını aşmaz. $j \to \infty$ iken $v_j(b) \to v(b) = V(b)$'dir.

Şimdi $\lvert \tau \rvert \le 1$ için $a + \tau w \in B$ olsun. $a_k \notin E$ ve $v(a_k) \to V(a)$ olan $a_k \to a$ seçin. Büyük $k$ için bu $w$ ile $b = a_k$ alabiliriz. $M - V(a_k + e^{i\theta} w)$ fonksiyonları $\ge 0$'dır, dolayısıyla Fatou lemması şunu verir:
$$ V(a) \le \limsup_{k \to \infty} \frac{1}{2\pi} \int_0^{2\pi} V(a_k + e^{i\theta} w) \, d\theta \le \frac{1}{2\pi} \int_0^{2\pi} \limsup_{k \to \infty} V(a_k + e^{i\theta} w) \, d\theta . $$
$V$ üstten yarı sürekli olduğundan son integrant en çok $V(a + e^{i\theta} w)$'dir.

*Madde 2.* $V' \in \operatorname{PSH}(\Omega)$, $E$'nin dışında $V' = v$ olan bir fonksiyon olsun ve $a \in E$ olsun. @thm:hsev-identity gereğince $g$, $a$'nın çevresindeki bir yuvar üzerinde özdeş olarak 0 değildir. Demek ki $a$'dan geçen ve üzerinde $g$'nin $a$ yakınında özdeş olarak 0 olmadığı bir karmaşık doğru vardır. $g$'nin bu doğru üzerindeki sıfırları yalıtılmıştır. Demek ki bu doğruda $a$'nın çevresindeki küçük çemberlerin hiçbiri $E$ ile kesişmez ve üzerlerinde $V' = V$'dir. @prop:plsh-subharmonic önermesinin 3. maddesi gereğince bu çemberler üzerindeki ortalamalar $V'(a)$'ya ve $V(a)$'ya yaklaşır. Demek ki $V'(a) = V(a)$'dır.

*Madde 3.* $\Omega = \mathbb{C}$, $g(z) = z$ ve $v(z) = -\log \lvert z \rvert$ olsun. Bu fonksiyon 0'ın dışında harmoniktir. 0'da $\infty$'a gider, dolayısıyla değerleri $[-\infty, \infty)$'da olan üstten yarı sürekli bir genişlemesi yoktur.
:::

::: solution exr:plsh-disc-boundary
1. $p = \varphi(\zeta_0)$'ın güçlü sözde dışbükey olduğunu varsayın. @lem:plsh-strong lemmasının 1. maddesi gereğince $p$ yakınında, Levi formu pozitif tanımlı olan bir $\rho$ tanımlayıcı fonksiyonu vardır. $\zeta_0$ yakınında $\rho(\varphi(\zeta)) = 0$'dır, dolayısıyla @eq:plsh-levi-map gereğince şu geçerlidir:
$$ 0 = \partial \bar\partial (\rho \circ \varphi)(\zeta) = L_\rho \bigl( \varphi(\zeta) ; \varphi'(\zeta) \bigr) . $$
Bu yüzden $\zeta_0$ yakınında $\varphi' = 0$'dır. Özdeşlik teoremi gereğince $\varphi$ sabittir; bu bir çelişkidir.

2. $\rho = \lvert z \rvert^2 + h(\lvert w \rvert^2) - 1$ olsun. $t > 1$ için $h$ fonksiyonu $h' > 0$ ile dışbükeydir, dolayısıyla $h(t) \to \infty$'dur ve bölge sınırlıdır. Bölgenin bir noktasından 0'a giden doğru parçası boyunca $\rho$ fonksiyonu artmaz, çünkü $h$ artandır. Demek ki bölge bağlantılıdır. $\rho_z = \bar z$ ve $\rho_w = h'(\lvert w \rvert^2) \bar w$'dir. Bir sınır noktasında $z = 0$ ise $h(\lvert w \rvert^2) = 1$'dir. Demek ki $\lvert w \rvert > 1$ ve $\rho_w \ne 0$'dır. Bu yüzden sınırda $d\rho \ne 0$'dır.

@eq:plsh-levi-chi gereğince $\rho$'nun Levi formu $\lvert s \rvert^2 + \bigl( h'(\lvert w \rvert^2) + \lvert w \rvert^2 h''(\lvert w \rvert^2) \bigr) \lvert t \rvert^2 \ge 0$'dır. Demek ki @thm:plsh-levi gereğince bölge sözde dışbükeydir. $\lvert z_0 \rvert = 1$ için $\zeta \mapsto (z_0, \zeta)$ diski sınırın içindedir, çünkü $\lvert \zeta \rvert < 1$ için $h = 0$'dır.
:::

::: solution exr:plsh-worm
$\lambda = \log \lvert w \rvert^2$ yazın. $w \ne 0$ için
$$ \rho(z, w) = \bigl\lvert z - e^{i\lambda} \bigr\rvert^2 - 1 + \eta(\lambda) = \lvert z \rvert^2 - 2 \operatorname{Re} \bigl( z e^{-i\lambda} \bigr) + \eta(\lambda) , $$
fonksiyonunu alın; böylece $W = \{ \rho < 0 \}$ olur.

*Madde 1.* $x_2 > x_1 > \mu$ için $\eta$'nın $\mu$'den $x_2$'ye olan kirişinin eğimi, en az $\mu$'den $x_1$'e olan eğimdir ve bu pozitiftir. Demek ki $\eta$, $[\mu, \infty)$ üzerinde kesin artar ve $\infty$'a gider. $\eta(a) = 1$ olan tam olarak bir $a > \mu$ vardır ve $\eta'(a) > 0$'dır. $W$'nin noktaları için $\eta(\lambda) < 1$'dir, dolayısıyla $\lvert \lambda \rvert < a$ ve $\lvert z \rvert < 2$'dir. Bu yüzden $W$ sınırlıdır ve $\overline W$ üzerinde $e^{-a/2} \le \lvert w \rvert \le e^{a/2}$'dir. Demek ki $\rho$, $\overline W$ yakınında $C^\infty$ sınıfındandır.

$\rho = 0$ olan bir noktada $d\rho = 0$ olduğunu varsayın. $\partial_z \rho = \bar z - e^{-i\lambda}$'dır, dolayısıyla $z = e^{i\lambda}$'dır. O zaman $\rho = 0$, $\eta(\lambda) = 1$ ve $\lambda = \pm a$ verir. $\partial_w \lambda = \frac1w$ olduğundan şu geçerlidir:
$$ \partial_w \rho = \frac1w \Bigl( -2 \operatorname{Re} \bigl( -i z e^{-i\lambda} \bigr) + \eta'(\lambda) \Bigr) = \frac{\eta'(\pm a)}{w} \ne 0 , $$
çünkü $z e^{-i\lambda} = 1$'dir. Bu bir çelişkidir. Demek ki $\{ \rho = 0 \}$ üzerinde $d\rho \ne 0$'dır. O zaman $\rho$ bu noktaların her birinin yakınında pozitif ve negatif değerler alır, dolayısıyla $\partial W = \{ \rho = 0 \}$'dır.

*Madde 2.* $(z_0, w_0) \in \partial W$ olsun ve $B$, $\{ w \ne 0 \}$'da bu noktanın çevresindeki bir yuvar olsun. $B$ üzerinde, $\operatorname{Re} \ell = \lambda$ ve $\operatorname{Im} \ell = 2 \arg w$ olan holomorf bir $\ell = \log w^2$ dalı vardır. $m = e^{2 \arg w} > 0$ olsun. O zaman $e^{-i\ell} = m e^{-i\lambda}$ ve $\lvert e^{-i\ell} \rvert = m$'dir. Demek ki şu geçerlidir:
$$ m \rho = \bigl\lvert z^2 e^{-i\ell} \bigr\rvert - 2 \operatorname{Re} \bigl( z e^{-i\ell} \bigr) + \eta(\operatorname{Re} \ell) \, e^{\operatorname{Im} \ell} . $$
Birinci terim holomorf bir fonksiyonun modülüdür, dolayısıyla çoklu alt harmoniktir. İkinci terim çoklu harmoniktir. $\xi = x + iy$'nin $\eta(x) e^y$ fonksiyonu şunu sağlar:
$$ 4 \partial \bar\partial \bigl( \eta(x) e^y \bigr) = \bigl( \eta''(x) + \eta(x) \bigr) e^y \ge 0 . $$
Demek ki alt harmoniktir ve holomorf $\ell$ fonksiyonuyla bileşkesi çoklu alt harmoniktir. Bu yüzden $m\rho \in \operatorname{PSH}(B)$'dir ve @prop:plsh-operations önermesinin 5. maddesi gereğince $W \cap B = \{ m \rho < 0 \}$ sözde dışbükeydir. @cor:plsh-local sonucunun 2. maddesi gereğince $W$ sözde dışbükeydir.

*Madde 3.* $z = 0$ ve $\lvert \lambda \rvert \le \mu$ için $\rho = \eta(\lambda) = 0$'dır. Demek ki $\partial W$, $\{ (0, w) : e^{-\mu/2} \le \lvert w \rvert \le e^{\mu/2} \}$ dairesel halkasını içerir. İçi $\zeta \mapsto (0, w_0 + r \zeta)$ disklerini içerir, dolayısıyla @exr:plsh-disc-boundary gereğince iç noktaları güçlü sözde dışbükey değildir. Levi formunun sürekliliği gereğince iki sınır çemberi üzerindeki noktalar da güçlü sözde dışbükey değildir.
:::

::: solution exr:plsh-lean
```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.PosLog

open Real

theorem log_norm_le_circleAverage {a : ℂ} (ha : a ≠ 0) {r : ℝ} (hr : 0 < r) :
    log ‖a‖ ≤ circleAverage (fun z => log ‖z‖) a r := by
  have h := circleAverage_log_norm_sub_const_eq_log_radius_add_posLog
    (a := 0) (c := a) (R := r) hr.ne'
  simp only [sub_zero] at h
  rw [h, posLog]
  have hn : 0 < ‖a‖ := norm_pos_iff.mpr ha
  have h1 : log (r⁻¹ * ‖a‖) = log ‖a‖ - log r := by
    rw [log_mul (inv_ne_zero hr.ne') hn.ne', log_inv]; ring
  have h2 := le_max_right 0 (log (r⁻¹ * ‖a‖))
  linarith
```

Mathlib'de 0'ın logaritması 0'dır. $a = 0$ için iddia $0 \le \log r$ olurdu ve bu $r < 1$ için yanlıştır. Metnimizde $\log 0 = -\infty$'dur, dolayısıyla $a = 0$'daki eşitsizlik aşikârdır.
:::
