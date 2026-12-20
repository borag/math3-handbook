---
title: Liouville teoremleri
source: content/N5-complex-analysis/13-elliptic/02-ell-liouville.md
source_hash: "7359ce5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Liouville, eliptik fonksiyonlarla ilgili ilk genel gerçekleri 1847'de buldu. Bunların hepsi önceki bölümlerdeki iki araçtan gelir: tam fonksiyonlar için Liouville teoremi ve temel paralelkenarın sınırı üzerinde rezidü teoremi. Bu kısım boyunca $\Lambda$, $(\omega_1, \omega_2)$ tabanlı bir kafestir ve $P_a$, @def:ell-fundamental-parallelogram içindeki temel paralelkenardır.

## Kutup yoksa değişim yok

::: theorem thm:ell-liouville-constant (Liouville'in birinci teoremi)
Kutbu olmayan bir eliptik fonksiyon sabittir.
:::

::: proof
$f$, kutbu olmayan bir eliptik fonksiyon olsun. O zaman $f$ tam fonksiyondur ve özellikle kompakt $\bar P_0$ kümesi üzerinde süreklidir, dolayısıyla orada $|f| \le C$ olur. $f$'nin her değeri $P_0$ üzerinde de alınan bir değerdir, bu yüzden $\mathbb{C}$ üzerinde $|f| \le C$ olur. Liouville teoremi (@thm:cif-liouville) gereğince $f$ sabittir.
:::

::: corollary cor:ell-same-poles (Eşit esas kısımlar)
$\Lambda$ için iki eliptik fonksiyonun kutupları aynıysa ve bu kutuplardaki esas kısımları da aynıysa, bu fonksiyonlar bir sabitle farklıdır.
:::

::: proof
Farkları eliptiktir ve her kutupta esas kısımlar birbirini götürür, bu yüzden farkın yalnızca kaldırılabilir tekil noktaları vardır (@thm:laur-riemann-removable). @thm:ell-liouville-constant gereğince fark sabittir.
:::

Demek ki bir eliptik fonksiyon, toplamsal bir sabit farkıyla, kutupları ve bunların esas kısımlarıyla belirlenir. Sonraki teoremler hangi kutupların mümkün olduğunu söyler.

## Rezidüler toplamı sıfırdır

$f$ eliptik olsun. Kutupları yalıtılmıştır (@def:laur-meromorphic), bu yüzden kapalı $\bar P_a$ paralelkenarı bunlardan yalnızca sonlu sayıda içerir. $a$'yı, hiçbir kutup $P_a$'nın sınırı üzerinde olmayacak biçimde seçebiliriz. Gerçekten de $\bar P_0$ içindeki kutuplar, $\omega_1$'e paralel sonlu sayıda doğru ve $\omega_2$'ye paralel sonlu sayıda doğru üzerindedir ve küçük bir $a$ kayması sınırı bunların hepsinden uzaklaştırır. O zaman $\partial P_a$; $a$, $a + \omega_1$, $a + \omega_1 + \omega_2$, $a + \omega_2$ noktalarından geçen kapalı çokgendir ve $\operatorname{Im}(\omega_2 / \omega_1) > 0$ ise saat yönünün tersine dolaşılır. Bundan sonra bu yönlendirmeyi varsayarız; aksi hâlde $\omega_1$ ile $\omega_2$'nin yerini değiştirin. @fig:ell-parallelogram-contour içindeki resim konturu gösteriyor.

::: figure fig:ell-parallelogram-contour {fig=n5-ell-parallelogram-contour width=0.55}
$P_a$'nın saat yönünün tersine dolaşılan sınırı ve içindeki üç kutup. $\omega_2$ kadar öteleme alt kenarı üst kenara götürür ve sınır üst kenarı ters yönde dolaşır. $\omega_1$ kadar öteleme sol ve sağ kenar için aynısını yapar.
:::

::: lemma lem:ell-opposite-sides (Karşılıklı kenarlar birbirini götürür)
$g$, $\partial P_a$ üzerinde sürekli olsun ve $\partial P_a$ yakınında tanımlı olduğu yerde $\Lambda$ için periyodik olsun. O zaman $\int_{\partial P_a} g(z) \, dz = 0$ olur.
:::

::: proof
@fig:ell-parallelogram-contour içindeki resimde görüldüğü gibi alt kenar $z = a + t \omega_1$, $0 \le t \le 1$ biçimindedir ve üst kenar aynı yolun $\omega_2$ kadar ötelenip ters yönde dolaşılmış hâlidir. Bu yüzden iki integral $\int_0^1 g(a + t\omega_1) \omega_1 \, dt$ ve $-\int_0^1 g(a + \omega_2 + t\omega_1) \omega_1 \, dt$ olur. $g(z + \omega_2) = g(z)$ olduğundan bunlar birbirini götürür. Sol ve sağ kenar da, $\omega_2$ yerine $\omega_1$ ile, aynı biçimde birbirini götürür.
:::

::: theorem thm:ell-residue-sum (Liouville'in ikinci teoremi)
$f$ eliptik olsun ve $f$'nin hiçbir kutbu $\partial P_a$ üzerinde bulunmasın. O zaman $f$'nin $P_a$ içindeki kutuplarındaki rezidülerin toplamı $0$'dır.
:::

::: proof
Rezidü teoremi (@thm:res-residue-theorem) gereğince, içerideki rezidülerin toplamının $2\pi i$ katı $\int_{\partial P_a} f(z) \, dz$ ifadesine eşittir ve bu integral @lem:ell-opposite-sides gereğince $0$'dır.
:::

::: corollary cor:ell-no-order-one (Tek bir basit kutup olamaz)
Hiçbir eliptik fonksiyonun $P_a$ içindeki kutupları tek bir basit kutuptan ibaret olamaz.
:::

::: proof
Basit bir kutbun rezidüsü $\ne 0$'dır (@prop:res-simple-pole), bu yüzden rezidülerin toplamı $0$ olmazdı.
:::

@thm:ell-residue-sum içindeki toplam $a$'ya bağlı değildir. $P_a$ içindeki her kutup, $P_b$ içindeki tek bir kutupla denktir ve denk kutuplardaki rezidüler eşittir, çünkü $f(z + \omega) = f(z)$ eşitliği $z_0$ ve $z_0 + \omega$ çevresinde aynı Laurent serisini verir.

## Mertebe

::: definition def:ell-order (Eliptik fonksiyonun mertebesi)
Bir $P_a$ temel paralelkenarı içindeki kutupların, her biri kendi mertebesiyle (@def:laur-order) sayılarak bulunan sayısına, $f$ için **eliptik fonksiyonun mertebesi** (order of an elliptic function) denir.
:::

Rezidüler için kullanılan akıl yürütme gereğince mertebe de $a$'ya bağlı değildir. Bir sabitin mertebesi $0$'dır ve @thm:ell-liouville-constant gereğince mertebesi $0$ olan tek eliptik fonksiyon türü sabitlerdir. @cor:ell-no-order-one gereğince mertebesi $1$ olan eliptik fonksiyon yoktur. Yani sabit olmayan bir eliptik fonksiyonun mertebesi en az $2$'dir. @sec:ell-weierstrass-p mertebesi $2$ olan bir fonksiyon kurar.

::: theorem thm:ell-zeros-poles (Liouville'in üçüncü teoremi)
$f$, mertebesi $n$ olan sabit olmayan bir eliptik fonksiyon olsun ve $c \in \mathbb{C}$ olsun. O zaman $f(z) = c$ denkleminin $P_a$ içinde, katlılıklarıyla sayılarak, tam $n$ çözümü vardır.
:::

::: proof
$g = f - c$ fonksiyonu, $f$ ile aynı kutuplara ve mertebelere sahip bir eliptik fonksiyondur ve sıfır fonksiyonu değildir. Bu yüzden $g'/g$ eliptiktir. $a$'yı, $g$'nin hiçbir sıfırı ya da kutbu $\partial P_a$ üzerinde olmayacak biçimde seçin; rezidüler için kullanılan akıl yürütme gereğince bu sayı $a$'ya bağlı değildir. Argüman ilkesi (@thm:argp-argument-principle) gereğince şu eşitlik geçerlidir:
$$ \frac{1}{2\pi i} \int_{\partial P_a} \frac{g'(z)}{g(z)} \, dz = Z - N , $$
burada $Z$, $P_a$ içindeki sıfırların ve $N = n$, kutupların katlılıklarıyla sayılmış sayısıdır. İntegral @lem:ell-opposite-sides gereğince $0$'dır, dolayısıyla $Z = n$ olur.
:::

Demek ki mertebesi $n$ olan bir eliptik fonksiyon, toru $\mathbb{C} \cup \{ \infty \}$ küresi üzerine gönderir ve her değeri tam $n$ kez alır. $c = \infty$ için bu, mertebenin tanımıdır.

## Abel bağıntısı

Sıfırların ve kutupların konumları serbest değildir.

::: theorem thm:ell-abel (Abel bağıntısı)
$f$, sabit olmayan bir eliptik fonksiyon olsun. $a_1, \dots, a_n$ onun $P_a$ içindeki sıfırları ve $b_1, \dots, b_n$ kutupları olsun; her biri katlılığı kadar sayılsın ve hiçbiri $\partial P_a$ üzerinde olmasın. O zaman şu bağıntı geçerlidir:
$$ a_1 + \dots + a_n - (b_1 + \dots + b_n) \in \Lambda . $$ {#eq:ell-abel}
:::

::: proof
$z f'(z) / f(z)$ fonksiyonunun, $\pm k$ mertebeli bir sıfır ya da kutup olan $z_0$ noktasındaki rezidüsü $k z_0$'dır, çünkü $f'/f$ orada $\pm k$ rezidüsüne sahiptir (@prop:argp-log-derivative-residues). Bu yüzden rezidü teoremi gereğince şu eşitlik geçerlidir:
$$ \frac{1}{2\pi i} \int_{\partial P_a} z \frac{f'(z)}{f(z)} \, dz = \sum_j a_j - \sum_j b_j . $$
$z$ çarpanı periyodik değildir, bu yüzden kenarlar artık birbirini götürmez. Alt kenarda ve üst kenarda $z$ ile $z + \omega_2$ arasında $\omega_2$ kadar fark vardır ve $f'/f$ aynı değerleri alır. İki integralin toplamı şudur:
$$ -\omega_2 \int_a^{a + \omega_1} \frac{f'(z)}{f(z)} \, dz . $$
$a$'dan $a + \omega_1$'e giden doğru parçası boyunca $f'/f$ integrali, $f$'nin sürekli bir logaritmasının değişimidir. $f(a)$ ve $f(a + \omega_1)$ değerleri eşittir, bu yüzden değişim bir $k$ tam sayısı için $2\pi i k$'dır. Sol ve sağ kenar da aynı biçimde bir $l$ tam sayısı için $2\pi i l \, \omega_1$ verir. $2\pi i$'ye bölünce $\sum a_j - \sum b_j$ toplamı $l \omega_1 - k \omega_2 \in \Lambda$ olur.
:::

Karşıtı da doğrudur: $a_j$ ve $b_j$ noktaları @eq:ell-abel bağıntısını sağlıyorsa ve hiçbir $a_j$ bir $b_k$ ile denk değilse, sıfırları ve kutupları yalnızca bunlar olan bir eliptik fonksiyon vardır. İspat, her kafes noktasında basit bir sıfırı olan ve Bölüm 11'deki gibi kurulan tam fonksiyon olan Weierstrass $\sigma$-fonksiyonunu gerektirir; biz bunu vermiyoruz.

::: example ex:ell-order-two (Mertebe iki)
$f$, $P_a$ içinde iki basit kutbu $b_1, b_2$ olan, mertebesi $2$ olan bir fonksiyon olsun. @thm:ell-residue-sum gereğince rezidüleri $r$ ve $-r$'dir. @thm:ell-zeros-poles gereğince her $c$ için $f = c$ denkleminin iki çözümü $z_1, z_2$ vardır ve @thm:ell-abel gereğince $z_1 + z_2 \equiv b_1 + b_2$ olur. Yani çözümler $z$ ve $b_1 + b_2 - z$ çiftleri hâlinde gelir ve her $z$ için $f(b_1 + b_2 - z) = f(z)$ olur.
:::

::: check chk:ell-liouville
$f$, mertebesi $3$ olan bir eliptik fonksiyon olsun. (a) $f(z) = 5$ denkleminin $P_a$ içinde kaç çözümü vardır? (b) $P_a$ içindeki kutuplar $b$ noktasındaki üçlü bir kutuptan ibaretse, üç sıfırın toplamı hakkında ne söyleyebilirsiniz? (c) $f$'nin $b_1$ noktasında çift katlı bir kutbu ve $b_2$ noktasında basit bir kutbu olabilir mi; $b_2$'deki rezidü $1$, $b_1$'deki rezidü $0$ olsun?
:::
