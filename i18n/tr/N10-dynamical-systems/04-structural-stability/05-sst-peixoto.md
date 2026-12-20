---
title: Düzlemde akışlar
source: content/N10-dynamical-systems/04-structural-stability/05-sst-peixoto.md
source_hash: "5d597465"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Akışlar için sorular dönüşümlerdekiyle aynıdır; tek fark, “aynı dinamik” sayılan şeydedir. Bu kısım doğru kavramı verir ve düzlemsel bir akışın kararlı olmayabileceği iki durumu gösterir. Sonra bir yüzeydeki bütün durumları sıralayan Andronov, Pontryagin ve Peixoto teoremini ifade eder.

## Akışların denkliği

Akışların, @def:lzn-conjugate tanımındaki gibi ama bütün bölge üzerinde tanımlı bir eşlenikliği zamanı korur. $t$ anında $x$ noktasından geçen çözümü, $t$ anında $h(x)$ noktasından geçen çözüme götürür. Bu yüzden periyodik yörüngelerin periyotlarını korur. Bir vektör alanındaki küçük bir değişiklik bu periyotları değiştirir, dolayısıyla periyodik yörüngesi olan hiçbir akış, eşleniklik farkıyla kararlı olamaz. Doğru kavram zamanı unutur ve yörüngeleri yönleriyle birlikte korur. Birinci akışın her yörüngesini ikinci akışın bir yörüngesine, zamanın yönünü koruyarak götüren bir $h$ homeomorfizması varsa iki akışa *topolojik denk* denir.

Bir denklik denge noktalarını denge noktalarına götürür, çünkü bunlar tek noktadan oluşan yörüngelerdir; periyodik yörüngeleri de periyodik yörüngelere götürür, çünkü bunlar kapalı eğri olan yörüngelerdir. @def:pbt-omega-limit tanımındaki limit kümelerini de korur: $h(\omega(x)) = \omega(h(x))$ ve $h(\alpha(x)) = \alpha(h(x))$ olur, çünkü $h$, bir yörüngenin ileri yarısını görüntü yörüngenin ileri yarısına götürür. $X$ ve $Y$ vektör alanları için $d_1(X, Y)$, @def:sst-c1-distance içindeki gibi, değerleri arasındaki ve türevleri arasındaki en büyük uzaklıktır. Kapalı bir yüzeyde bu uzaklık, yüzeyi örten sonlu sayıda haritada ölçülür. $X$, düzlemin kompakt bir bölgesinde ya da kapalı bir yüzeyde bir vektör alanı olsun. $d_1(X, Y) < \varepsilon$ koşulunu sağlayan her $C^1$ alan $Y$ için $Y$'nin akışı $X$'in akışına topolojik denk olacak biçimde bir $\varepsilon > 0$ varsa $X$ yapısal kararlıdır.

## Eyer bağlantıları

::: definition def:sst-saddle-connection (Eyer bağlantısı)
Düzlemsel bir akışın, bir $p$ eyerinin kararsız manifoldunda ve bir $q$ eyerinin kararlı manifoldunda bulunan bir yörüngesine **eyer bağlantısı** (saddle connection) denir. $p = q$ ise bu yörünge homoklinik bir yörüngedir.
:::

Eyer bağlantısı, $\alpha$-limiti ve $\omega$-limiti eyer olan bir yörüngedir. Bir denklik onu aynı türden bir yörüngeye götürür. Bölümün başındaki @fig:sst-opening içindeki resim, eyer bağlantılarının neden kırılgan olduğunu sezdirir. Bir eyerin kararsız manifoldu ile öbür eyerin kararlı manifoldu düzlemde iki eğridir ve küçük bir değişiklik bunları birbirinden ayırır.

::: proposition prop:sst-saddle-connection (Eyer bağlantısı kırılır)
Her $\varepsilon \in \mathbb{R}$ için aşağıdaki sistemin tam olarak iki denge noktası vardır, bunlar $(-1, \varepsilon)$ ve $(1, -\varepsilon)$ eyerleridir:
$$ x' = 1 - x^2 , \qquad y' = xy + \varepsilon $$ {#eq:sst-connection-system}
$\varepsilon = 0$ için $\{ (x, 0) : -1 < x < 1 \}$ doğru parçası bir eyer bağlantısıdır. $\varepsilon \ne 0$ için sistemin eyer bağlantısı yoktur ve akışı, $\varepsilon = 0$ için olan akışa topolojik denk değildir.
:::

::: proof
Denge noktalarında $x = \pm 1$ ve buradan $y = \mp \varepsilon$ olur. $(-1, \varepsilon)$ noktasında Jacobi matrisi $\left(\begin{smallmatrix} 2 & 0 \\ \varepsilon & -1 \end{smallmatrix}\right)$, $(1, -\varepsilon)$ noktasında $\left(\begin{smallmatrix} -2 & 0 \\ -\varepsilon & 1 \end{smallmatrix}\right)$ olur, bu yüzden ikisi de eyerdir. $x = \pm 1$ doğruları değişmezdir ve üzerlerinde, eyerler dışındaki yörüngeler her sınırlı kümeyi terk eder. $|x| < 1$ şeridinde $x$, her yörünge boyunca $-1$'den $1$'e artar; $|x| > 1$ bölgelerinde ise yörüngeler zamanın bir yönünde sonsuza kaçar. Bu yüzden bir eyer bağlantısı şeritte bulunmalıdır ve $(-1, \varepsilon)$ noktasından $(1, -\varepsilon)$ noktasına gider.

Şeritteki bir yörünge boyunca $x = \tanh t$ alabiliriz. O zaman $y' = y \tanh t + \varepsilon$ denklemi doğrusaldır ve türevi $\operatorname{sech} t$ olan $\gamma(t) = 2\arctan e^t$ (Gudermann fonksiyonu artı $\frac\pi2$) ile çözümleri şunlardır:
$$ y(t) = \cosh t \, \big( C + \varepsilon \gamma(t) \big) . $$
$t \to -\infty$ iken $\cosh t \to \infty$ ve $\gamma(t) \to 0$ olur. Bu yüzden $y$ yalnızca $C = 0$ için sınırlı kalır ve o zaman $y \to \varepsilon$ olur. $t \to \infty$ iken $\gamma(t) \to \pi$ olur. Bu yüzden $y$ yalnızca $C = -\pi\varepsilon$ için sınırlı kalır ve o zaman $y \to -\varepsilon$ olur. Böylece $W^u(-1, \varepsilon)$ kümesinin şeritteki dalı ile $W^s(1, -\varepsilon)$ kümesinin şeritteki dalı şunlardır:
$$ y = \varepsilon \cosh t \gamma(t) , \qquad y = -\varepsilon \cosh t \, \big( \pi - \gamma(t) \big) , $$ {#eq:sst-connection-branches}
bunlar $x = 0$ doğrusunu $y = \frac{\pi}{2}\varepsilon$ ve $y = -\frac{\pi}{2}\varepsilon$ noktalarında keser. İkisi yalnızca $\varepsilon = 0$ için aynı yörüngedir; o zaman ikisi de $y = 0$ olur. $\varepsilon = 0$ akışından $\varepsilon \ne 0$ akışına giden bir denklik, eyer bağlantısını bir eyer bağlantısına götürürdü ve böyle bir bağlantı yoktur.
:::

$x = 0$ doğrusu üzerinde iki dal arasındaki açıklık $\pi\varepsilon$'dur; vektör alanındaki değişiklik ise herhangi bir sınırlı bölgede $C^1$ uzaklığında $\varepsilon$'dur. @fig:sst-opening içindeki resimde olduğu gibi, $\varepsilon > 0$ için kararsız dal kararlı dalın üstünden, $\varepsilon < 0$ için altından geçer. İki dalın arasındaki yörüngeler taraf değiştirir. $\varepsilon > 0$ için, sol eyerin biraz üstünden, $x = -1$ kararlı doğrusunun yakınından başlayan bir yörünge, sağ eyerin üstünde $x = 1$ doğrusunun yakınında biter. $\varepsilon < 0$ için altında biter.

## Bir merkez kırılır

Doğrusal bir sistemin merkezi kapalı yörüngelerle çevrilidir. Matristeki küçük bir değişiklik onu bir odağa çevirir ve kapalı yörüngeler kaybolur.

::: proposition prop:sst-center (Bir merkez kararlı değildir)
$\varepsilon \in \mathbb{R}$ için şu sistem verilsin:
$$ x' = -y + \varepsilon x , \qquad y' = x + \varepsilon y . $$ {#eq:sst-center-family}
$\varepsilon = 0$ için $0$ dışındaki her yörünge bir çemberdir. $\varepsilon \ne 0$ için $0$ denge noktası dışında hiçbir yörünge kapalı değildir. Yarıçapı $R$ olan daire üzerinde, $\varepsilon$ ve $0$ için alanlar arasındaki $C^1$ uzaklığı $|\varepsilon|(R + 1)$'dir ve iki akış topolojik denk değildir.
:::

::: proof
Kutupsal koordinatlarda sistem $r' = \varepsilon r$, $\theta' = 1$ olur, buradan $r(t) = r_0 e^{\varepsilon t}$ bulunur. $\varepsilon = 0$ için yarıçap sabittir ve her yörünge bir çemberdir. $\varepsilon \ne 0$ için yarıçap, $0$ dışındaki her yörünge boyunca kesin monotondur, bu yüzden böyle bir yörünge başlangıç noktasına dönmez. Alanların farkı $\varepsilon(x, y)$'dir; bunun daire üzerindeki normu en çok $|\varepsilon| R$, türevi ise normu $|\varepsilon|$ olan $\varepsilon I$'dir. Bir denklik kapalı yörüngeleri kapalı yörüngelere götürür, bu yüzden akışlar denk değildir.
:::

@fig:sst-center içindeki resim üç portreyi gösterir.

::: figure fig:sst-center {fig=n10-sst-center panels=3 width=1.0}
@eq:sst-center-family ailesi. (a) $\varepsilon = -0.1$ için kararlı bir odak: iki yörünge $1$ yarıçapından dört turda içe doğru spiral çizer. (b) $\varepsilon = 0$ için bir merkez: $0.3$, $0.6$ ve $0.9$ yarıçaplı çemberler. (c) $\varepsilon = 0.1$ için kararsız bir odak: iki yörünge dört turda $1$ yarıçapına doğru dışa spiral çizer.
:::

Aynı şey doğrusal olmayan merkezlerde de olur. N4'teki Lotka-Volterra çevrimleri bir merkezi çevreler ve avlar arasına rekabet eklemek hepsini yok eder (@pit:phpl-lv-fragile). @prop:lzn-center-fails önermesinde $\varepsilon$ büyüklüğünde doğrusal olmayan bir terim bir merkezi odağa çevirir. Orada doğrusallaştırma merkez olarak kalır, burada ise doğrusal kısmın kendisi değişir.

## Andronov, Pontryagin ve Peixoto teoremi

Düzlemsel bir akışın bir $\Gamma$ periyodik yörüngesinin çarpanı, yani Poincaré dönüşümünün bir transversal kesit üzerinde $\Gamma$'nın noktasındaki türevi $1$ değilse $\Gamma$ hiperboliktir (@prop:hgr-cycle-multipliers). Bir $x$ noktasının her $U$ komşuluğu ve her $T > 0$ için $\varphi_t(U) \cap U \ne \emptyset$ koşulunu sağlayan bir $t > T$ varsa $x$ noktasına *gezgin olmayan* nokta denir. Denge noktaları ve periyodik yörüngelerin noktaları gezgin olmayan noktalardır.

::: theorem thm:sst-peixoto (Yüzeylerde yapısal kararlı akışlar)
$X$, kapalı yönlendirilebilir bir yüzey üzerinde ya da düzlemdeki kapalı bir daire üzerinde tanımlı bir $C^1$ vektör alanı olsun; ikinci durumda $X$ sınır çemberi üzerinde içeri doğru baksın. O zaman $X$ ancak ve ancak şu koşullar sağlanıyorsa yapısal kararlıdır:

1. denge noktaları hiperbolik ve periyodik yörüngeleri hiperboliktir;
2. eyer bağlantısı yoktur;
3. gezgin olmayan noktalar, denge noktaları ile sonlu sayıda periyodik yörüngenin noktalarıdır.

Yapısal kararlı alanlar, $C^1$ uzaklığında açık ve yoğun bir küme oluşturur.
:::

Teorem burada ispatsız verilmiştir. Andronov ve Pontryagin [@andronov1937] daire durumunu 1937'de duyurdu. Orada, sonlu sayıda denge noktası olan bir alan için her limit kümesi bir denge noktası, bir periyodik yörünge ya da yörüngelerle birleştirilmiş denge noktalarıdır (@cor:pbt-general). Peixoto [@peixoto1962] teoremi 1962'de kapalı yönlendirilebilir yüzeyler için, yoğunluk kısmı da dahil olmak üzere ispatladı. Daire üzerinde 3. koşul 1. ve 2. koşullardan çıkar. Simit üzerinde çıkmaz: irrasyonel eğimli bir akışın denge noktası, periyodik yörüngesi ve eyer bağlantısı yoktur, ama her nokta gezgin olmayan bir noktadır ve her yörünge yoğundur.

Koşullar, son cümlenin anlamında jeneriktir. Tipik bir vektör alanı bunları sağlar ve bunları sağlamayan bir alan, keyfi derecede küçük bir değişiklikle bunları sağlayan bir alana taşınabilir. “Eğer” kısmının ispatı denkliği parça parça kurar: denge noktaları yakınında Hartman-Grobman teoremiyle, periyodik yörüngeler yakınında Poincaré dönüşümleriyle, aralarda ise yörüngeler boyunca. Yoğunluğun ispatı, @prop:sst-saddle-connection önermesindeki gibi, alanın küçük döndürmeleriyle eyer bağlantılarını ortadan kaldırır.

N4, Bölüm 11'deki portreler için teorem bir test verir. $x'' = -\sin x$ sarkacının $(2k\pi, 0)$ noktalarında merkezleri vardır ve ayırıcı eğriler $(\pm\pi, 0)$ eyerlerini birleştirir, bu yüzden sarkaç koşulları iki yerden bozar. Sönümlü sarkacın (@ex:lyap-damped-pendulum) $0$ noktasında bir çukuru ve $(\pm\pi, 0)$ noktalarında eyerleri vardır. Ayırıcı eğriler çukurlara gider, bu yüzden portresinin bu kısmı küçük değişikliklerde korunur. Bir gradyan sisteminin periyodik yörüngesi yoktur (@prop:phpl-gradient-no-cycle) ve @sec:sst-morse-smale kısmı onun ne zaman kararlı olduğunu gösterir.

::: check chk:sst-peixoto
1. $\gamma(0)$ değerini hesaplayın ve @eq:sst-connection-branches ile $\varepsilon = 0.15$ için iki dalın $x = 0$ doğrusunu nerede kestiğini bulun.
2. $x' = -y$, $y' = x$ ile $x' = -2y$, $y' = 2x$ akışları eşlenik midir? Topolojik denk midir?
3. $|x|, |y| \le 2$ karesinde $x' = x - x^3$, $y' = -y$ alanı @thm:sst-peixoto teoremindeki 1. ve 2. koşulları sağlar mı? Eyerlerini ve onlardan çıkan yörüngeleri bulun.
:::
