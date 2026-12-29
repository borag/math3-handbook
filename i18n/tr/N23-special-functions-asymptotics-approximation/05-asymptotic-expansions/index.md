---
title: Asimptotik açılımlar ve Watson lemması
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/index.md
source_hash: "3468639e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Terimleri $(-1)^n n! \, x^n$ olan $1 - x + 2x^2 - 6x^3 + 24x^4 - \cdots$ serisi hiçbir $x \ne 0$ için yakınsamaz. Yine de bir fonksiyonu hesaplar. $x = 0.1$ noktasında ilk dokuz teriminin toplamı $0.91582$'dir. Şu integrale bakalım:
$$ S(x) = \int_0^\infty \frac{e^{-t}}{1 + xt} \, dt $$
Bu integralin aynı noktadaki değeri $0.91563$'tür. @fig:asxp-euler, $S$ fonksiyonunu ve dört kısmi toplamı gösteriyor. Her kısmi toplam 0 yakınında iyidir, daha uzakta ise kötüdür. Daha çok sayıda terim yalnızca daha kısa bir aralıkta daha iyidir.

::: figure fig:asxp-euler {fig=n23-asxp-euler width=0.85}
$[0, 0.5]$ üzerinde $S(x)$ fonksiyonu (kalın) ve $1 - x + 2x^2 - 6x^3 + \cdots$ serisinin ilk 2, 3, 6 ve 9 teriminin toplamları. Kesikli düşey doğru $x = 0.1$ yerini gösterir. 6 ve 9 terimli toplamlar $x = 0.35$ ve $x = 0.25$ noktalarında resimden çıkar.
:::

Bu türden bir seri bir asimptotik açılımdır. Bir fonksiyonun bir noktanın yakınında ya da sonsuzun yakınında nasıl davrandığını söyler ve terimlerinin bir toplamı olduğunu ileri sürmez. Bu bölüm kavrama kesin anlamını verir ve cebirin ve analizin hangi işlemlerine izin olduğunu söyler. Her sayı dizisi, ne kadar hızlı büyürse büyüsün, böyle bir açılımın katsayı dizisidir.

Açılımların çoğu integrallerden ve diferansiyel denklemlerden gelir. Watson lemması, $t = 0$ noktasındaki bir seriyi, her terim için bir satırda, $z \to \infty$ iken $\int_0^\infty e^{-zt} f(t) \, dt$ integralinin bir açılımına dönüştürür. İkinci bir teorem, $w'' = q w$ denkleminin sonsuzdaki çözümlerini $q$'nun ilk katsayılarından bulur. Sonra $S(x)$'e döneriz. Serinin nerede kesilmesi gerektiğini, orada hatanın ne kadar küçük olduğunu ve $x$ karmaşık düzlemde 0'ın çevresinde dönerken ne olduğunu söyleriz. Son kısım, $x \tan x = 1$ ve $W e^W = y$ gibi denklemlerin büyük çözümlerini bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir asimptotik açılımın neyi ileri sürdüğünü ve neyi ileri sürmediğini söylemek;
- açılımları çarpmak, bölmek ve integrallerini almak, bir açılımın türevini ne zaman alabileceğinizi söylemek;
- açılımı verilmiş olan bir holomorf fonksiyon kurmak;
- Watson lemmasını gerçek ve karmaşık argümanlar için bir hata sınırıyla kullanmak;
- bir ilmek integralini açmak ve $w'' = q(x) w$ denkleminin sonsuzdaki çözümlerini bulmak;
- ıraksak bir seriyi en iyi yerde kesmek ve hatayı kestirmek;
- Stokes olayını $S$ fonksiyonuyla açıklamak;
- bir denklemin büyük köklerini yinelemeyle bulmak.

## Ön koşullar

N1'den Taylor formülü ve kısmi integrasyon gerekir. N4'ten doğrusal denklemlerin çözümlerinin bütün aralıkta var olması (@thm:lvar-global) ve çözüm uzayının boyutu (@thm:lvar-dimension) gerekir.

N5'ten Cauchy teoremi (@thm:cint-simply-connected), [[cauchy-estimates]] (@thm:cif-estimates), [[identity-theorem]] (@thm:cif-identity), limitler üzerine Weierstrass teoremi (@thm:cif-weierstrass), bir [[removable-singularity|kaldırılabilir tekil nokta]] üzerine Riemann teoremi (@thm:laur-riemann-removable) ve [[residue-theorem]] (@thm:res-residue-theorem) gerekir. Bir alıştırma, N8'deki Phragmén-Lindelöf teoremini kullanır (@prop:uncp-phragmen-lindelof).

Bu cildin Bölüm 1'inden [[gamma-function]], yarı doğru üzerindeki holomorf integraller (@lem:gmfn-parameter) ve Hankel integrali (@thm:gmfn-hankel) gerekir. Hiçbir ispat Bölüm 2, 3 ya da 4'ü kullanmaz.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ olan esas logaritmadır ve $z^s = e^{s \operatorname{Log} z}$'dir. Argüman bu aralığın dışına çıkabiliyorsa $\arg z$ yazarız ve o zaman hangi değeri aldığımızı söyleriz. *Yarıklı düzlem* $\mathbb{C} \setminus (-\infty, 0]$'dır.
