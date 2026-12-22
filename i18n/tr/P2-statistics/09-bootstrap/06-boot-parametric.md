---
title: Parametrik bootstrap
source: content/P2-statistics/09-bootstrap/06-boot-parametric.md
source_hash: "4acf8eb5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımlardaki bootstrap, $F$ hakkında hiçbir şey varsaymaz. $\{P_\theta : \theta \in \Theta\}$ modeline güvendiğimizde $F$'yi $F_n$'den daha iyi kestirebiliriz: uydurulmuş $P_{\hat\theta}$ dağılımıyla. Uydurulmuş dağılımdan yeniden örneklemek parametrik bootstrap'i verir. Bu yöntem pürüzsüz bootstrap dağılımları üretir, maksimumu onarır ve modelin testleri için p-değerleri verir.

## Uydurulmuş modelden yeniden örnekleme

::: definition def:boot-parametric (Parametrik bootstrap)
$\hat\theta$, $\{P_\theta\}$ modelinde $\theta$'nın bir kestirimi olsun; örneğin [[maximum-likelihood-estimator|en çok olabilirlik kestiricisi]] (@def:mle-mle). $P_{\hat\theta}$ dağılımından b.a.d. $X_1^*, \dots, X_n^*$ örneklemleri çekip istatistiği bunların her birinde hesaplamaya **parametrik bootstrap** (parametric bootstrap) denir. Standart hata, yanlılık ve aralıklar bu kopyalardan Kısım 3 ve Kısım 4'teki gibi hesaplanır.
:::

::: lean def:boot-parametric
:::

Tek değişiklik, örneklem çektiğimiz dağılımdır. Go paketinde `Resample`, $F_n$'den çeker. Parametrik sürüm onu $P_{\hat\theta}$'dan çeken bir fonksiyonla değiştirir; örneğin P1'in kantil dönüşümüyle (@thm:quantile-transform). Kodun geri kalanı aynı kalır.

::: example ex:boot-parametric-median (Üstel bir örneklemin ortancası)
Ortalaması 1 olan üstel dağılımdan yirmi bekleme süresi simüle edilir (tohum 32). Bunların ortalaması $\bar x = 1.018$, ortancası 0.730'dur. Üstel modelde ortalamanın en çok olabilirlik kestirimi $\bar x$'tir. Parametrik bootstrap, ortalaması 1.018 olan üstel dağılımdan büyüklüğü 20 olan 2000 örneklem çeker ve ortanca için standart hatayı 0.225 bulur. Verinin 2000 yeniden örneklemiyle yapılan parametrik olmayan bootstrap ise 0.190 verir. @fig:boot-parametric iki bootstrap dağılımını gösteriyor.
:::

::: figure fig:boot-parametric {fig=p2-boot-parametric width=0.82}
20 üstel bekleme süresinin ortancasının bootstrap dağılımları; her biri 2000 kopyadan elde edilmiştir. (a) Uydurulmuş üstel dağılımdan yapılan parametrik bootstrap pürüzsüzdür. (b) Parametrik olmayan bootstrap, verinin ortasına yakın birkaç değerin üzerinde durur. Kesikli çizgiler örneklem ortancası 0.730'u gösterir.
:::

Hangi cevap gerçeğe daha yakındır? @prop:sdist-quantile-asymptotic içindeki büyük örneklem formülü, bir $m$ ortancası için $\frac{1}{2 f(m)\sqrt n}$ standart hatasını verir. Ortalaması $\mu$ olan üstel dağılım için ortanca $\mu \ln 2$'dir ve orada yoğunluk $\frac{1}{2\mu}$'dür; bu yüzden formül $\frac{\mu}{\sqrt n}$ verir. Yerine koyma değeri $\frac{1.018}{\sqrt{20}} = 0.228$'dir. Parametrik bootstrap bununla uyuşur, çünkü ikisi de modeli kullanır.

## Yine maksimum

$(0, \theta)$ üzerinde düzgün bir örneklem için parametrik bootstrap, $(0, X_{(n)})$ üzerindeki düzgün dağılımdan çeker. Bu durumda $X_{(n)}^*$ dağılımı süreklidir ve $X_{(n)}$ noktasında bir atom yoktur. Daha fazlası doğrudur. $(0, a)$ üzerinde düzgün bir değişken, $(0, 1)$ üzerindeki düzgün bir değişkenin $a$ katıdır. Bu yüzden $\frac{X_{(n)}^*}{X_{(n)}}$, veri verildiğinde, $(0, 1)$ üzerinde $n$ düzgün değişkenin maksimumunun dağılımına sahiptir. Bu aynı zamanda $\frac{X_{(n)}}{\theta}$'nın da dağılımıdır. Dolayısıyla şu iki değişken her $n$ için tamamen aynı dağılıma sahiptir:
$$ \frac{n(X_{(n)} - X_{(n)}^*)}{X_{(n)}} \quad \text{ve} \quad \frac{n(\theta - X_{(n)})}{\theta} $$
Parametrik bootstrap göreli hatanın dağılımını hatasız olarak yeniden üretir ve @thm:boot-max-fails içindeki başarısızlık ortadan kalkar.

## Bir modeli test etmek

Bölüm 6 testleri ve p-değerlerini ayrıntılı işler. Burada tek bir fikre ihtiyacımız var. Veri bir [[null-hypothesis|hipotez]] $H_0$ ile uyuşmadığında bir [[test-statistic|test istatistiği]] $T$ büyük olur. Gözlenen $t$ değerinin [[p-value|p-değeri]], $H_0$ altında hesaplanan $P(T \ge t)$'dir (@def:hyt-p-value). Küçük bir p-değeri $H_0$ aleyhine kanıttır. $T$'nin $H_0$ altındaki dağılımının bir formülü olmadığında parametrik bootstrap onu kestirir: $H_0$ altında uydurulmuş dağılımdan örneklemler çekin ve kaç kez $T^* \ge t$ olduğunu sayın.

::: example ex:boot-exponential-test (Dağılım üstel mi?)
Üstel dağılımda standart sapma ortalamaya eşittir, bu yüzden değişim katsayısı $T = \frac{S}{\bar X}$ 1'e yakın olmalıdır. @ex:boot-parametric-median içindeki 20 bekleme süresi için bu değer $t = 0.921$'dir. Ortalaması 1.018 olan üstel dağılımdan büyüklüğü 20 olan $B = 999$ örneklem çekiyoruz (tohum 41) ve her biri için $T^*$ hesaplıyoruz. Bunların 517'sinde $T^* \ge 0.921$ olur; bu yüzden bootstrap p-değeri $\frac{1 + 517}{1 + 999} = 0.518$'dir. Veri, üstel modelin aleyhine hiçbir kanıt vermiyor.
:::

$\frac{S}{\bar X}$ oranı, bütün değerler aynı sayıyla çarpıldığında değişmez. Bu yüzden üstel model altındaki dağılımı her ortalama için aynıdır ve uydurulan ortalamanın önemi yoktur. Bu durumda bootstrap testi kesin düzeye sahiptir; Kısım 8 bunu gösterir.

::: pitfall pit:boot-parametric-model (Parametrik bootstrap modele güvenir)
Parametrik bootstrap, modelin her varsayımını devralır. Veri üstel değilse, üstel örneklemlerden hesaplanan bir standart hata gerçeğe çok uzak olabilir ve kopyaların içinde bizi uyaran hiçbir şey yoktur. Önce modeli bir grafikle ya da @ex:boot-exponential-test gibi bir testle kontrol edin, ya da yanında parametrik olmayan bootstrap'i de bildirin.
:::

::: check chk:boot-parametric
1. Poisson modelinde $\bar X^2$ istatistiğinin parametrik bootstrap'ini anlatın.
2. En çok olabilirlikle uydurulmuş bir normal model için, veri verildiğinde $\bar X^*$'ın parametrik bootstrap dağılımı nedir?
3. $\frac{S}{\bar X}$ dağılımı neden her üstel dağılım için aynıdır?
:::
