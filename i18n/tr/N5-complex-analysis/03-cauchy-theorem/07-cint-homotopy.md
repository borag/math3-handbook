---
title: Homotopi
source: content/N5-complex-analysis/03-cauchy-theorem/07-cint-homotopy.md
source_hash: "8f3ff67e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok bölge yıldız biçimli değildir. Dairesel halka ya da bir spiral boyunca yarıklı bir disk bunlara örnektir. Bu bölgeler için doğru soru, kapalı bir eğrinin bölgenin içinde hareket ettirilerek bir noktaya dönüştürülüp dönüştürülemeyeceğidir. Holomorf bir fonksiyonun integrali böyle bir harekette değişmez.

## Homotopik eğriler

Doğrusal bir değişken değiştirmesinden sonra, tüm kapalı eğrileri $[0, 1]$ üzerinde alırız.

::: definition def:cint-homotopy (Homotopik kapalı eğriler)
$U \subseteq \mathbb{C}$ açık olsun ve $\gamma_0, \gamma_1 \colon [0, 1] \to U$ sürekli kapalı eğriler olsun. Her $s, t \in [0, 1]$ için şu koşulları sağlayan sürekli bir $H \colon [0, 1] \times [0, 1] \to U$ dönüşümüne, $U$ içinde $\gamma_0$'dan $\gamma_1$'e bir **kapalı eğrilerin homotopisi** (homotopy of closed curves) denir:
$$ H(s, 0) = \gamma_0(s) , \qquad H(s, 1) = \gamma_1(s) , \qquad H(0, t) = H(1, t) $$
Böyle bir dönüşüm varsa $\gamma_0$ ve $\gamma_1$, $U$ içinde homotopiktir. $U$ içinde sabit bir eğriye homotopik olan kapalı eğriye, $U$ içinde sıfır-homotopik denir.
:::

::: lean def:cint-homotopy
:::

Her $t$ için $\gamma_t(s) = H(s, t)$ eğrisi kapalıdır. $t$, $0$'dan $1$'e giderken bu eğriler $U$ içinde $\gamma_0$'dan $\gamma_1$'e doğru hareket eder. Eğrilerin yalnızca sürekli olması yeter. Bu yüzden aşağıdaki ispat onları çokgenlerle değiştirir.

Homotopi, $U$ içindeki kapalı eğriler üzerinde bir denklik bağıntısıdır. $H(s, t) = \gamma_0(s)$ dönüşümü yansıma özelliğini verir. $H(s, 1 - t)$ ise $\gamma_1$'den $\gamma_0$'a geri döner. $\gamma_1$'den $\gamma_2$'ye giden bir $K$ homotopisi için, $t \le \frac12$ iken $H(s, 2t)$'yi, $t \ge \frac12$ iken $K(s, 2t - 1)$'i izleyin.

::: example ex:cint-straight-homotopy (Doğrusal homotopiler)
$\gamma_0$ ve $\gamma_1$, $U$ içinde kapalı eğriler olsun. Her $s$ için $U$'nun $[\gamma_0(s), \gamma_1(s)]$ doğru parçasını içerdiğini varsayın. O zaman aşağıdaki dönüşüm $U$ içinde bir homotopidir:
$$ H(s, t) = (1 - t) \, \gamma_0(s) + t \, \gamma_1(s) $$ {#eq:cint-straight-homotopy}
Örneğin $U = \mathbb{C} \setminus \{0\}$ olsun, $\gamma_0$, $a, b > 0$ için $a \cos 2\pi s + i b \sin 2\pi s$ elipsi olsun ve $\gamma_1 = C(0, 1)$ olsun. $H(s, t)$ noktasının gerçek kısmı $((1 - t) a + t) \cos 2\pi s$, sanal kısmı $((1 - t) b + t) \sin 2\pi s$'dir. Kosinüsün ve sinüsün önündeki iki çarpan pozitiftir, bu yüzden $H(s, t) \ne 0$ olur.
:::

@fig:cint-homotopy doğrusal bir homotopiyi gösteriyor.

::: figure fig:cint-homotopy {fig=n5-cint-homotopy width=0.5}
$\mathbb{C} \setminus \{0\}$ içinde, $\gamma_0(s) = (1 + 0.4 \cos 6\pi s) e^{2\pi i s}$ eğrisinden $\gamma_1 = C(0, 0.6)$ çemberine bir homotopi. $t = 0.25$, $0.5$ ve $0.75$ için $\gamma_t$ eğrileri ikisinin arasında yer alır. İnce doğru parçaları, $12$ farklı $s$ değeri için $t \mapsto H(s, t)$ yollarıdır. Bütün eğriler $0$ noktasına en az $0.6$ uzaklıkta kalır.
:::

## Homotopik eğriler aynı integrali verir

::: theorem thm:cint-homotopy (Homotopik eğriler için Cauchy teoremi) {lean="none: Mathlib has no homotopy form of the theorem of Cauchy"}
$U$ açık ve $f$, $U$ üzerinde holomorf olsun. $\gamma_0$ ve $\gamma_1$, $U$ içinde homotopik olan kapalı parçalı pürüzsüz eğriler olsun. O zaman şu eşitlik geçerlidir:
$$ \oint_{\gamma_0} f(z) \, dz = \oint_{\gamma_1} f(z) \, dz . $$ {#eq:cint-homotopy}
:::

::: proof
$H$, $U$ içinde $\gamma_0$'dan $\gamma_1$'e bir homotopi olsun. Görüntüsü $K$, @thm:mcont-compact-image gereğince kompakttır. $U \ne \mathbb{C}$ ise $z$'nin $\mathbb{C} \setminus U$'ya uzaklığı $K$ üzerinde sürekli ve pozitif bir fonksiyondur. @thm:mcont-extreme-value gereğince bu fonksiyonun pozitif bir minimumu $\delta$ vardır ve her $z \in K$ için $D(z, \delta) \subseteq U$ olur. $U = \mathbb{C}$ ise $\delta = 1$ alın.

$H$ dönüşümü, kompakt kare üzerinde @thm:mcont-heine-cantor gereğince düzgün süreklidir. Bu yüzden, $|s - s'| \le \frac1n$ ve $|t - t'| \le \frac1n$ olduğunda $|H(s, t) - H(s', t')| < \delta$ olacak şekilde bir $n$ tam sayısı vardır. Şunları tanımlayalım:
$$ z_{j, k} = H \big( \tfrac{j}{n}, \tfrac{k}{n} \big) , \qquad D_{j, k} = D(z_{j, k}, \delta) \qquad (0 \le j, k \le n) . $$
$H$ dönüşümü, $[\frac{j}{n}, \frac{j + 1}{n}] \times [\frac{k}{n}, \frac{k + 1}{n}]$ küçük karesini $U$ içinde bulunan $D_{j, k}$ diskine götürür. @thm:cint-cauchy-disc gereğince bu disklerin her birinde $f$'nin bir ilkeli vardır.

Her $k$ için $P_k$, $[z_{0, k}, z_{1, k}, \dots, z_{n, k}]$ kapalı çokgeni olsun. $z_{n, k} = H(1, \frac{k}{n}) = H(0, \frac{k}{n}) = z_{0, k}$ olduğundan çokgen kapalıdır. $\sigma_{j, k}$ şu kapalı çokgen olsun:
$$ \sigma_{j, k} = [z_{j, k}, \, z_{j + 1, k}, \, z_{j + 1, k + 1}, \, z_{j, k + 1}, \, z_{j, k}] \qquad (0 \le j, k < n) . $$
Dört köşesi dışbükey $D_{j, k}$ diskinde bulunur, bu yüzden bütün çokgen orada kalır ve $\oint_{\sigma_{j, k}} f = 0$ olur. Sabit bir $k$ için bu integralleri $j = 0, \dots, n - 1$ üzerinden toplayın. $\sigma_{j, k}$'nın $[z_{j + 1, k}, z_{j + 1, k + 1}]$ kenarı $\sigma_{j + 1, k}$ içinde ters yönde görünür ve iki integral birbirini götürür. İlk ve son düşey kenarlar $[z_{0, k + 1}, z_{0, k}]$ ve $[z_{n, k}, z_{n, k + 1}]$'dir. $z_{n, \cdot} = z_{0, \cdot}$ olduğundan bunlar birbirinin tersidir. Geriye, $P_k$'yı oluşturan alt kenarlar ve $P_{k + 1}$'in tersini oluşturan üst kenarlar kalır. Böylece şunu buluruz:
$$ 0 = \sum_{j = 0}^{n - 1} \oint_{\sigma_{j, k}} f = \oint_{P_k} f - \oint_{P_{k + 1}} f . $$

Geriye $\gamma_0$'ı $P_0$ ile karşılaştırmak kalıyor. $\gamma_0^j$, $\gamma_0$'ın $[\frac{j}{n}, \frac{j + 1}{n}]$ üzerindeki parçası olsun. Bu parça $D_{j, 0}$ içinde yer alır, $[z_{j, 0}, z_{j + 1, 0}]$ doğru parçası da öyle. $f$'nin bu disk üzerindeki ilkeli, @thm:cint-primitive-integral gereğince $\int_{\gamma_0^j} f = \int_{[z_{j, 0}, z_{j + 1, 0}]} f$ verir. $j$ üzerinden toplam $\oint_{\gamma_0} f = \oint_{P_0} f$ olur. Aynı yolla $\oint_{\gamma_1} f = \oint_{P_n} f$ bulunur. $P_0$'dan $P_n$'e uzanan eşit integraller zinciri @eq:cint-homotopy eşitliğini verir.
:::

Homotopi teoremi @ex:cint-estimate örneğini tamamlar. $R_1, R_2 > 1$ için $C(0, R_1)$ ve $C(0, R_2)$ çemberleri, @eq:cint-straight-homotopy gereğince $|z| > 1$ bölgesinde homotopiktir. Dolayısıyla $1/(z^2 + 1)$ fonksiyonunun integrali bu çemberlerin hepsinde aynıdır ve $0$'dır.

## Basit bağlantılı bölgeler

::: definition def:cint-simply-connected (Basit bağlantılı bölge)
$U$ içindeki her kapalı eğri $U$ içinde sıfır-homotopik ise $U$ bölgesine **basit bağlantılı bölge** (simply connected region) denir.
:::

::: lean def:cint-simply-connected
:::

Her yıldız biçimli bölge basit bağlantılıdır. $U$, $c$ noktasına göre yıldız biçimliyse ve $\gamma$, $U$ içinde kapalı bir eğriyse, $H(s, t) = (1 - t) \gamma(s) + t c$ noktası $\gamma(s)$ ile $c$ arasındaki doğru parçası üzerindedir, dolayısıyla $U$ içindedir. Bu; diskleri, yarı düzlemleri, dışbükey bölgeleri ve yarıklı düzlem $\mathbb{C} \setminus (-\infty, 0]$'yı kapsar. Basit bağlantılı bir bölgenin, sürekli ve sürekli tersi olan bir dönüşümle görüntüsü yine basit bağlantılıdır: homotopiyi dönüşümle bileştirin.

::: theorem thm:cint-simply-connected (Basit bağlantılı bölgeler için Cauchy teoremi) {lean="none: rests on thm:cint-homotopy"}
$U$ basit bağlantılı bir bölge ve $f$, $U$ üzerinde holomorf olsun. O zaman $U$ içindeki her kapalı parçalı pürüzsüz $\gamma$ eğrisi için $\oint_\gamma f(z) \, dz = 0$ olur ve $f$'nin $U$ üzerinde bir ilkeli vardır.
:::

::: proof
$\gamma$ eğrisi $U$ içinde sabit bir eğriye homotopiktir ve sabit eğrinin integrali $0$'dır. @thm:cint-homotopy gereğince $\oint_\gamma f = 0$ olur. Sonra @thm:cint-primitive-exists ilkeli verir.
:::

Delikli bir bölge basit bağlantılı değildir. @fig:cint-hole, $A = \{ 1 < |z| < 2 \}$ dairesel halkasını ve içindeki $C(0, \frac32)$ çemberini gösteriyor. $1/z$ fonksiyonu $A$ üzerinde holomorftur ve çember boyunca integrali $2\pi i \ne 0$'dır. Çember $A$ içinde sıfır-homotopik olsaydı @thm:cint-homotopy $0$ verirdi. Demek ki $A$ basit bağlantılı değildir. Aynı argüman delinmiş disk için ve $\mathbb{C} \setminus \{0\}$ için de geçerlidir.

::: figure fig:cint-hole {fig=n5-cint-hole width=0.42}
$1 < |z| < 2$ dairesel halkası ve $C(0, 1.5)$ çemberi. $1/z$ fonksiyonunun çember boyunca integrali $2\pi i$'dir, bu yüzden çember dairesel halkada sıfır-homotopik değildir. Kesikli çemberler, merkeze doğru doğrusal homotopinin $s \mapsto 1.5 (1 - t) e^{2\pi i s}$ eğrileridir ($t = \frac13$ ve $t = \frac23$ için). $t \ge \frac13$ için bu eğriler dairesel halkanın dışına çıkar.
:::

::: corollary cor:cint-log-simply-connected (Logaritmalar ve kökler)
$U$ basit bağlantılı bir bölge ve $f$, $U$ üzerinde sıfırı olmayan holomorf bir fonksiyon olsun. O zaman $U$ üzerinde $e^{g} = f$ olacak şekilde holomorf bir $g$ vardır. Her $m \ge 2$ tam sayısı için $U$ üzerinde $h^m = f$ olacak şekilde holomorf bir $h$ vardır.
:::

::: proof
Bölüm 4, holomorf bir fonksiyonun türevinin holomorf olduğunu ispatlar (@thm:cif-derivative-formula) ve bu ispat bu sonucu kullanmaz. Bu yüzden $f'/f$, $U$ üzerinde holomorftur ve @thm:cint-simply-connected gereğince bir $G$ ilkeline sahiptir. O zaman şunu buluruz:
$$ \big( f e^{-G} \big)' = f' e^{-G} - f G' e^{-G} = \big( f' - f \cdot \tfrac{f'}{f} \big) e^{-G} = 0 . $$
Bir bölgede türevi $0$ olan fonksiyon sabittir (@thm:hol-zero-derivative), bu yüzden $c \ne 0$ için $f e^{-G} = c$ olur. Üstel fonksiyon $0$ dışındaki her değeri alır (Bölüm 2), dolayısıyla bir $b$ için $c = e^b$ olur. O zaman $g = G + b$ için $e^g = f$ olur. $h = e^{g/m}$ alalım. O zaman $h^m = e^{g} = f$ olur.
:::

::: lean cor:cint-log-simply-connected
:::

$f$'nin bir $g$ logaritması, eklenen bir $2\pi i k$ sabiti farkıyla tektir, çünkü bir bölgede $e^{g_1 - g_2} = 1$ olması $g_1 - g_2$'nin $2\pi i \mathbb{Z}$ değerli sürekli bir fonksiyon olmasını gerektirir (@prop:mcon-constant). $\mathbb{C} \setminus \{0\}$ üzerinde $z$ fonksiyonunun logaritması yoktur (@prop:cps-no-global-log). Bu da $\mathbb{C} \setminus \{0\}$'ın basit bağlantılı olmadığının bir başka ispatıdır.

Topolojide kapalı eğrilerin homotopi sınıflarına temel grubun elemanları denir ve bir bölge, ancak ve ancak bu grubun tek bir elemanı varsa basit bağlantılıdır. Bölüm 10, düzlemin bir bölgesi için basit bağlantılı olmanın her holomorf fonksiyonun bir ilkeli olması anlamına geldiğini gösterir. Bu aynı zamanda hiçbir kapalı eğrinin, bölgenin dışındaki bir noktaya göre sıfırdan farklı bir indisinin olmaması demektir.

::: check chk:cint-homotopy
1. $\mathbb{C}$ içinde $C(0, 1)$'den $C(3, 1)$'e bir homotopi yazın. Bu homotopi $0$ noktasından kaçınabilir mi?
2. $\{ 1 < |z| < 2 \} \setminus [-2, -1]$ yarıklı dairesel halkası basit bağlantılı mıdır? Nedenini söyleyin.
3. $\mathbb{C} \setminus \{0\}$ basit bağlantılı mıdır?
:::
