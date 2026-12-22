---
title: Kaosun anlamı
source: content/N10-dynamical-systems/10-chaos/01-chao-definition.md
source_hash: "c80f3dee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$L(x) = 4x(1 - x)$ lojistik dönüşümü, Lorenz sistemindeki etkinin aynısını tek bir değişkende gösterir. @fig:chao-sensitive, birbirinden $10^{-10}$ uzakta başlayan iki yörüngeyi izliyor. Aralarındaki uzaklık her adımda ortalama olarak iki katına çıkar, bu yüzden yaklaşık $32$ adım sonra aralığın kendisi kadar büyür. $16$ basamak saklayan bir bilgisayar, başlangıç noktasının bir ikili basamağını her adımda kaybeder ve $53$ adım sonra hiç basamağı kalmaz.

::: figure fig:chao-sensitive {fig=n10-chao-sensitive panels=1 width=0.8}
$L(x) = 4x(1 - x)$ altında $x_0 = 0.3$ ve $y_0 = 0.3 + 10^{-10}$ başlangıç noktalı yörüngelerin $|x_n - y_n|$ uzaklığı, logaritmik ölçekte, $0 \le n \le 45$ için, $60$ ondalık basamakla hesaplanmıştır. Kesikli çizgi $10^{-10} \cdot 2^n$ eğrisidir. Uzaklık, $n = 32$ civarında $0.4$'e ulaşana kadar, bazen biraz altında kalarak bu çizgiyi izler, sonra $1$'in altında dolaşır.
:::

Başlangıç koşullarına hassas bağımlılık tek başına kaos değildir. Gerçek sayı doğrusunun $x \mapsto 2x$ dönüşümü herhangi iki yörüngeyi birbirinden ayırır, yine de $0$ dışındaki her yörünge en düzenli biçimde sonsuza gider. Kaos için yörüngelerin geri dönmesi ve karışması gerekir. Devaney'nin tanımı iki tür geri dönüş ister. $f \colon X \to X$, bir metrik uzayın sürekli bir dönüşümü olsun. Şu koşulu sağlayan bir $\delta > 0$ varsa dönüşümün başlangıç koşullarına hassas bağımlılığı vardır: her $x \in X$ ve her $\varepsilon > 0$ için $d(x, y) < \varepsilon$ olan bir $y$ noktası ve $d(f^n(x), f^n(y)) \ge \delta$ olan bir $n \ge 0$ bulunur. Bu, N4'teki @def:dep-sensitive tanımıdır ve yalnızca $t$ zamanının yerini $n$ adımı almıştır.

::: definition def:chao-devaney (Devaney anlamında kaos)
Bir metrik uzayın sürekli bir $f \colon X \to X$ dönüşümü, aşağıdaki koşullar sağlanıyorsa **Devaney anlamında kaotik** (chaotic in the sense of Devaney) olarak adlandırılır:

1. $f$ topolojik geçişlidir (@def:symb-transitive),
2. $f$'nin periyodik noktaları $X$'te yoğundur ve
3. $f$'nin başlangıç koşullarına hassas bağımlılığı vardır.
:::

Birinci koşul, yörüngelerin her bölgeden diğer her bölgeye geçtiğini söyler, bu yüzden uzay, değişmez iki açık parçaya ayrılamaz. İkinci koşul, düzenli yörüngelerden oluşan yoğun bir iskelet verir. Üçüncü koşul, yörüngeleri sabit bir doğrulukla öngörmeyi imkânsız kılar. Üçüncü koşulun ilk ikisinin bir sonucu olduğu ortaya çıkmıştır.

::: theorem thm:chao-banks (Banks, Brooks, Cairns, Davis ve Stacey)
$X$ sonsuz bir metrik uzay olsun ve $f \colon X \to X$ sürekli, topolojik geçişli ve periyodik noktaları yoğun bir dönüşüm olsun. O zaman $f$'nin başlangıç koşullarına hassas bağımlılığı vardır.
:::

::: proof
$X$'in sonlu yoğun bir alt kümesi kapalı olurdu, dolayısıyla $X$'in tamamı olurdu. Demek ki $f$'nin sonsuz sayıda periyodik noktası vardır ve bunlardan ikisinin, $q_1$ ve $q_2$'nin, ayrık $O_1$ ve $O_2$ yörüngeleri vardır. $\delta_0 = d(O_1, O_2) > 0$ olsun; bu, $O_1$'in bir noktası ile $O_2$'nin bir noktası arasındaki en küçük uzaklıktır. Üçgen eşitsizliği gereğince her $x \in X$ için iki yörüngeden birinin $x$'e uzaklığı en az $\delta_0/2$'dir. $\delta = \delta_0/8$ olsun.

$x \in X$ ve $0 < \varepsilon < \delta$ olsun, $U$ da $x$ merkezli $\varepsilon$ yarıçaplı yuvar olsun. Periyodu $n$ olan bir $p \in U$ periyodik noktası ve yörüngesinin $x$'e uzaklığı en az $4\delta$ olan bir $q$ periyodik noktası alın. Şu kümeyi ele alın:
$$ V = \bigcap_{i = 0}^{n} f^{-i}\bigl(B(f^i(q), \delta)\bigr) $$
Bu küme açıktır ve $q$'yu içerir. Geçişlilik gereğince $f^k(y) \in V$ olan bir $y \in U$ ve bir $k \ge 1$ vardır. $0 \le nj - k \le n$ olacak biçimde $j$ seçin ve $m = nj$ olsun. O zaman $f^m(p) = p$ olur ve $f^m(y) = f^{m - k}(f^k(y))$ noktasının $f^{m - k}(q)$ noktasına uzaklığı $\delta$'dan küçüktür. Şimdi $d(p, f^{m - k}(q)) \ge 4\delta - \varepsilon > 3\delta$ olduğundan şu eşitsizlik geçerlidir:
$$ d(f^m(p), f^m(y)) \ge d(p, f^{m - k}(q)) - d(f^{m - k}(q), f^m(y)) > 2\delta . $$
Demek ki $f^m(x)$ noktasının $f^m(p)$ ya da $f^m(y)$ noktasına uzaklığı en az $\delta$'dır ve hem $p$'nin hem de $y$'nin $x$'e uzaklığı $\varepsilon$'dan küçüktür.
:::

Teorem, tanımın kontrol edilmesini kolaylaştırır: yalnızca ilk iki koşul için uğraşmak gerekir.

::: proposition prop:chao-examples (Kaotik dönüşümler)
Aşağıdaki dönüşümler Devaney anlamında kaotiktir: $N \ge 2$ için $\Sigma_N$ üzerindeki $\sigma$ kaydırma dönüşümü, $[0, 1]$ üzerindeki $T$ çadır dönüşümü ve $L = f_4$ lojistik dönüşümü ile $T^2$ üzerindeki $f_A$ kedi dönüşümü.
:::

::: proof
@thm:chao-banks gereğince geçişliliği ve yoğun periyodik noktaları göstermemiz yeter. Kaydırma dönüşümünde periyodik noktalar @thm:symb-shift gereğince yoğundur ve @prop:symb-dense-orbit gereğince yoğun bir yörünge vardır, dolayısıyla $\sigma$ geçişlidir.

Çadır dönüşümünde, $T^n$ her $I_{n,j} = [j 2^{-n}, (j + 1) 2^{-n}]$ aralığında $\pm 2^n$ eğimli doğrusal bir dönüşümdür ve $I_{n,j}$ aralığını $[0, 1]$ üzerine örten biçimde gönderir. Bu yüzden $T^n(x) - x$ ifadesi $I_{n,j}$ üzerinde işaret değiştirir. @thm:intermediate-value gereğince bu aralıkta periyodu $n$ olan bir nokta bulunur. Her açık küme bir $I_{n,j}$ aralığı içerir, dolayısıyla periyodik noktalar yoğundur ve $T^n$ açık kümeyi $[0, 1]$ üzerine gönderdiğinden $T$ geçişlidir.

@prop:orb-tent-logistic içindeki $h$ eşlenikliği, $h \circ T = L \circ h$ koşulunu sağlayan bir homeomorfizmadır. Periyodik noktaları periyodik noktalara, açık kümeleri açık kümelere gönderir, bu yüzden iki özellik de $T$'den $L$'ye geçer.

Kedi dönüşümünde periyodik noktalar @prop:sst-cat-periodic gereğince yoğundur. $e_u$, $A$'nın $\lambda = \frac{3 + \sqrt5}{2}$ özdeğerine karşılık gelen birim özvektörü olsun. @prop:sst-cat-dense-lines ve $T^2$'nin kompaktlığı gereğince her $r > 0$ için öyle bir $\ell_r$ uzunluğu vardır ki her $\{ z + t e_u : 0 \le t \le \ell_r \}$ doğru parçası, yarıçapı $r$ olan her yuvarla kesişir. Bir $U$ açık kümesi $\{ z + t e_u : 0 \le t \le \ell \}$ doğru parçasını içerir ve $f_A^n$ onu aynı yönde $\lambda^n \ell$ uzunluklu bir doğru parçası üzerine gönderir. $\lambda^n \ell \ge \ell_r$ olur olmaz bu parça yarıçapı $r$ olan her yuvarla kesişir, dolayısıyla $f_A$ geçişlidir.
:::

İkiye katlama dönüşümü de kaotiktir (@exr:chao-doubling-devaney). Kompakt uzaylar arasındaki bir eşleniklik hassas bağımlılığı korur, ama başka uzaylarda korumayabilir (@exr:chao-banks-finite). Yukarıdaki ispat bu sorundan, yalnızca ilk iki koşulu taşıyarak kaçınır.

::: pitfall pit:chao-li-yorke
Kaos sözcüğünün birden fazla anlamı vardır. Li ve Yorke bu sözcüğü karışık kümesi olan bir dönüşüm için kullandı (@def:logi-scrambled) ve @thm:logi-li-yorke, periyodu üç olan bir noktadan böyle bir küme verir. Bir dönüşüm bu anlamda kaotik olabilir ve aynı zamanda hemen hemen her yörüngenin yaklaştığı çeken bir çevrimi olabilir. Lojistik dönüşüm $\mu = 3.835$ değerinde böyledir. Devaney'nin tanımı $X$'in tamamını ilgilendirir, bu yüzden bu durumu dışarıda bırakır. Başka yazarlar pozitif topolojik entropi ister; bu, bir sonraki kısmın konusudur.
:::

::: check chk:chao-definition
1. $\alpha$ irrasyonel olmak üzere $R_\alpha$ dönmesi Devaney anlamında kaotik midir? Hangi koşullar sağlanır?
2. $T \circ T$ dönüşümünün tam olarak $4$ sabit noktası olduğunu gösterin ve bu noktaları bulun.
3. @thm:chao-banks ispatında, iki periyodik yörünge neden yalnızca farklı noktalar değil, ayrık da olmak zorundadır?
:::
