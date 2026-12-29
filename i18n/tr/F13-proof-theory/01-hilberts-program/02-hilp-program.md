---
title: Program
source: content/F13-proof-theory/01-hilberts-program/02-hilp-program.md
source_hash: "c1098fc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1900 dolaylarında matematik sonsuz kümeleri büyük bir başarıyla kullanıyordu, ama Russell paradoksu (@thm:russell) gibi çelişkilerle de karşılaşmıştı. Başta Brouwer olmak üzere bazı matematikçiler sonsuz yöntemlerin bir kısmından vazgeçmek istiyordu. Hilbert bunların hiçbirini yitirmek istemiyordu. Cevabı bir plandı: Sonsuz yöntemleri, kendisi sonlu olan bir ispatla haklı çıkarmak.

## Gerçek ve ideal önermeler

Hilbert sonsuzu, geometrinin ideal noktalarıyla karşılaştırdı. Sonsuzdaki doğru, çizilebilen bir doğru değildir. Onu, noktalar ve doğrular için yasalar onunla daha basit olduğu için ekleriz. Bunun bir zararı da yoktur, çünkü olağan noktalar hakkındaki teoremler doğru kalır. Hilbert aynısını önermeler için istedi.

Bazı önermelerin kontrol edilebilen bir içeriği vardır. “$2 + 3 = 3 + 2$” bunlardan biridir, “$1009$ bir asal sayıdır” da bir başkasıdır. “Her $x$ ve $y$ için $x + y = y + x$” önermesi de böyle anlaşılır: İki sayı veren herkes o durumu kontrol edebilir. Hilbert bu türden önermelere *gerçek* (reel) önerme dedi. Başka önermelerin böyle bir kontrolü yoktur. “Gerçek sayıların sınırlı ve artan her dizisinin bir limiti vardır” önermesi, sonsuz sayıda sonsuz nesneden aynı anda söz eder. Hilbert için bu bir *ideal* önermeydi. Böyle bir önerme, gerçek sonuçları daha çabuk elde etmek için kullandığımız bir sisteme aittir ve kendi başına bir anlam taşıması gerekmez.

Aritmetiğin dili $\mathcal{L}_A$'da (@def:pa-language) buna uyan bir cümle sınıfı vardır. Bir $\Pi_1$ cümlesinin, $\theta$ içindeki bütün niceleyiciler sınırlı olmak üzere $\forall x_1 \cdots \forall x_k \, \theta$ biçiminde olduğunu hatırlayın (@def:ginc-sigma-one). Verilen $n_1, \dots, n_k$ sayıları için $\theta(\bar{n}_1, \dots, \bar{n}_k)$ cümlesinin doğru olup olmadığına bir program karar verir (@alg:pa-delta-zero). Bu kitapta “gerçek önerme”, bir $\Pi_1$ cümlesi demek olacaktır. Böyle bir cümle yanlışsa, tek bir karşı örnekle yapılan sonlu bir kontrol bunu gösterir.

::: example ex:hilp-goldbach (Goldbach sanısı)
“Her $x \ge 4$ çift sayısı iki asalın toplamıdır.” $\mathcal{L}_A$ içinde bunu şöyle yazabiliriz:
$$ \forall x \, \bigl( \mathrm{Even}(x) \wedge \bar{4} \le x \rightarrow \exists p < x \, \exists q < x \; ( \mathrm{Prime}(p) \wedge \mathrm{Prime}(q) \wedge p + q = x ) \bigr) . $$ {#eq:hilp-goldbach}
Burada $\mathrm{Prime}(p)$, $\bar{2} \le p$ olduğunu ve çarpımı $p$ olan $y < p$ ve $z < p$ sayılarının bulunmadığını söyler. $\mathrm{Even}(x)$ ise bir $y < S(x)$ için $x = y + y$ olduğunu söyler. $\forall x$'ten sonraki bütün niceleyiciler sınırlıdır, bu yüzden @eq:hilp-goldbach bir $\Pi_1$ cümlesidir. Bu bir gerçek önermedir. Tek tek her $x$ için cevap sonlu sayıda adımda bulunur ve yanlış bir durum, herkese gösterilebilecek sonlu bir nesne olurdu. Oliveira e Silva, Herzog ve Pardi, $4 \cdot 10^{18}$'e kadar bütün çift sayıları kontrol etti [@oliveiraesilva2014]. Sanı hâlâ açıktır.
:::

“Sonsuz sayıda asal vardır” önermesi farklı görünür. Olağan biçimi $\forall x \, \exists y \, (x < y \wedge \mathrm{Prime}(y))$ cümlesidir ve $y$'nin niceleyicisinin sınırı yoktur. Bunu bir teorem onarır: Bertrand ve Chebyshev'e göre her $x \ge 1$ için $x < y \le 2x$ olan bir $y$ asalı vardır. Dolayısıyla $y < S(S(S(x + x)))$ sınırı bütün $x$ değerleri için iş görür ve bu sınırla önerme gerçektir. İkiz asal sanısı için bilinen bir sınır yoktur (@exr:hilp-twin-primes).

## Hilbert ne istedi

Hilbert'in 1920'lerde sunduğu biçimiyle **Hilbert programı** (Hilbert's program) iki adımdan oluşur [@hilbert1926].

1. Matematiğin tamamını biçimsel bir sistem olarak yazın: hepsi kesin olarak verilmiş bir dil, aksiyomlar ve kurallar. Bir ispat, sonlu bir dizgiler listesi olur ve bir makine onu denetleyebilir. @sec:hilp-opening kısmındaki kurallar bunun küçük bir örneğidir.
2. Sistemde çelişki olmadığını, yani hiçbir ispatın $0 = 1$ ile bitmediğini ispatlayın. Bu ikinci ispat ideal yöntemler kullanmamalıdır, çünkü amacı onları haklı çıkarmaktır. @prop:hilp-toy-consistent ispatının yaptığı gibi yalnızca sonlu dizgilerden söz edebilir. Sonlucu (finitist) yöntemlerle yapılan bu türden bir ispata **sonlucu ispat** (finitary proof) denir.

İlk adım, matematiğin anlamsız bir oyun olduğunu söylemez. İspatları sonlu nesnelere dönüştürür, böylece bir gerçek önerme onlardan söz edebilir. “$T$ sistemindeki hiçbir ispat $0 = 1$ ile bitmez” önermesinin kendisi de “her sonlu nesne için sonlu bir kontrolün cevabı hayırdır” biçimindedir.

Hilbert neden doğruluğu değil de tutarlılığı ister? Bir neden, ideal önermeler için doğruluğun anlamının olmamasıdır. Öbür neden, tutarlılığın ona gereken şey için yetmesidir. Bir teorinin, sonsuz kümelerin yardımıyla bir gerçek önermeyi ispatladığını varsayalım. Teoride çelişki yoksa önerme, kontrol edilebilen her durumda doğrudur. Sonraki önerme bunu söyler. Önerme, sayılar hakkında sekiz basit olgudan oluşan sonlu bir liste olan Robinson'un $\mathsf{Q}$ teorisini (@def:pa-robinson) kullanır.

::: proposition prop:hilp-real-statements (Tutarlı teoriler gerçek önermeler hakkında haklıdır) {lean="none: Mathlib has no theory Q and no derivations for first-order arithmetic"}
$T$, dili $\mathcal{L}_A$'yı içeren ve $\mathsf{Q}$'nun her aksiyomunu ispatlayan tutarlı bir teori olsun. $T$, $\mathcal{L}_A$'nın bir $\Pi_1$ cümlesi $A$'yı ispatlıyorsa $A$ doğal sayılarda doğrudur.
:::

::: proof
$A$, sınırlı bir $\theta$ formülüyle $\forall x_1 \cdots \forall x_k \, \theta(x_1, \dots, x_k)$ olsun ve $A$'nın yanlış olduğunu varsayalım. O zaman $\theta(\bar{n}_1, \dots, \bar{n}_k)$ cümlesinin yanlış olduğu $n_1, \dots, n_k$ sayıları vardır. Bu cümlenin yalnızca sınırlı niceleyicileri vardır, bu yüzden $\mathsf{Q}$ ona karar verir (@prop:pa-delta-zero-absolute) ve $\mathsf{Q} \vdash \neg \theta(\bar{n}_1, \dots, \bar{n}_k)$. $T$ teorisi $\mathsf{Q}$'nun aksiyomlarını, dolayısıyla bu değillemeyi de ispatlar. Ama $T$, $A$'yı da, böylece $\theta(\bar{n}_1, \dots, \bar{n}_k)$ cümlesini de ispatlar. Demek ki $T$ tutarlı değildir.
:::

Birinin Goldbach sanısını, aritmetiğin sembollerini de içeren kümeler teorisinde ispatladığını ve ispatın her sayfasında büyük sonsuz kümeler bulunduğunu varsayalım. Burada cümlenin niceleyicileri sonlu ordinaller üzerinde dolaşır ve önermenin ispatı yine geçerlidir. Dolayısıyla kümeler teorisinin tutarlılığı, hiçbir $x \ge 4$ çift sayısının sanıyı hiçbir zaman bozmayacağını garanti eder. O zaman sonsuzdan geçen ispat, her durumun sonlu bir kontrolü kadar iyidir. Önerme $\Sigma_1$ cümleleri hakkında hiçbir şey söylemez. Tutarlı bir teori, belli bir özelliği olan bir sayı bulunmadığı hâlde böyle bir sayının var olduğunu ispatlayabilir ve @exr:hilp-finite-extension buna bir örnek verir.

@fig:hilp-program programın bir haritasıdır. Aşağıdan gelen ok, tutarlılık ispatıdır. Bu ispat sonlucuysa, yalnızca sonlu nesneleri kabul eden bir matematikçi bile üst dünyanın gerçek sonuçlarını kabul edebilir. Önermenin ispatı da böyle bir tutarlılık ispatını gerçek önermenin sonlucu bir ispatına çeviren bir yöntemdir ve @exr:hilp-pi-one-reflection bunu kesinleştirir.

::: figure fig:hilp-program {fig=f13-hilp-program width=0.95}
Harita olarak program. İdeal matematik yukarıdadır. Gerçek önermeler, kontrol edilebilen sonlu nesnelerle birlikte aşağıdadır. Bir ispat gerçek önermelerden başlayıp yukarı çıkabilir, sonsuz kümeleri kullanabilir ve yeniden bir gerçek önermeye inebilir. Sağdaki kutu, yukarıdaki sistemin tutarlı olduğunun sonlucu bir ispatıdır. Böyle bir ispat, bu dolambaçların her birini güvenli kılardı.
:::

Hilbert ilk başta aritmetiğin ve analizin tutarlılık ispatının yakın olduğuna inanıyordu. 1930'da Gödel engeli buldu. Tam olarak ne bulduğunu görmek için “sonlucu” sözcüğünün kesin bir biçimine ihtiyacımız var. Sonraki kısmın görevi budur.

::: check chk:hilp-program

1. “$2^{61} - 1$ bir asal sayıdır” bir gerçek önerme midir? Kaç durum kontrol edilir?
2. Bir $\Pi_1$ cümlesinin değillemesi bir gerçek önerme midir?
3. @prop:hilp-real-statements ispatı, $T$'nin tutarlı olduğunu nerede kullanır?
:::
