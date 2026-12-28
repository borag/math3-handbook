---
title: Yarı ömür
source: content/S18-exponentials-and-logarithms/10-half-lives/02-hlf-half-life.md
source_hash: "9ada0958"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[exponential-decay|Üstel azalma]] gösteren bir niceliğin $b$ [[decay-factor|azalma çarpanı]] 0 ile 1 arasındadır. Nicelik ikiye katlanmaz. Yarıya iner ve @sec:hlf-doubling-time kısmındaki gerekçenin aynısıyla, hangi andan başlarsak başlayalım, aynı sürede yarıya iner.

## Her zaman aynı sürede yarıya inmek

::: theorem thm:hlf-half-life (Yarı ömür)
$Q(t) = a \cdot b^t$ olsun; burada $a > 0$ ve $0 < b < 1$ olsun. Öyle tek bir $H > 0$ sayısı vardır ki her $t$ gerçek sayısı için $Q(t + H) = \frac12 Q(t)$ olur. Bu sayı ve model için şu eşitlikler geçerlidir:
$$ H = \log_b \tfrac12 = \frac{\log 2}{\log \frac1b} = \frac{\ln 2}{\ln \frac1b}, \qquad \text{ve} \qquad Q(t) = a \left(\tfrac12\right)^{t/H}. $$
:::

::: proof
@thm:hlf-doubling ispatındaki gibi, $Q(t + s) = Q(t) \, b^s$ ve $Q(t) > 0$ olur. Bu yüzden $Q(t + s) = \frac12 Q(t)$ eşitliği ancak ve ancak $b^s = \frac12$ ise sağlanır. Bu koşulda $t$ yoktur. @thm:xeq-solve gereğince tek çözümü $s = \log_b \frac12$ sayısıdır. $x \mapsto b^x$ azalan olduğu ve $\frac12 < 1 = b^0$ olduğu için $s > 0$ olur. Taban değiştirmeyle ve çarpmaya göre tersin logaritmasıyla $\log_b \frac12 = \frac{\log \frac12}{\log b} = \frac{-\log 2}{-\log \frac1b} = \frac{\log 2}{\log \frac1b}$ bulunur. Son olarak $b^H = \frac12$ eşitliğinden $b = \left(\frac12\right)^{1/H}$ çıkar, dolayısıyla $b^t = \left(\frac12\right)^{t/H}$ olur.
:::

::: definition def:hlf-half-life (Yarı ömür)
Azalan bir üstel model olan $Q(t) = a \cdot b^t$ için **yarı ömür** (yarılanma süresi), $H = \log_b \frac12$ sayısıdır. Uzunluğu $H$ olan her zaman diliminde nicelik yarıya düşer.
:::

Bir yarı ömür sonra başlangıcın yarısı kalır. İki yarı ömür sonra dörtte biri, üç yarı ömür sonra sekizde biri, $n$ yarı ömür sonra ise $\frac{1}{2^n}$ kesri kalır. @fig:hlf-halves, doktorların tiroit bezi hastalıklarını tedavi etmek için kullandığı bir atom olan iyot-131'in yarılanma adımlarını gösteriyor. Yarı ömrü yaklaşık 8.02 gündür.

::: figure fig:hlf-halves {fig=s18-hlf-halves width=0.7}
Yarı ömrü 8.02 gün olan 80 mg iyot-131'in kütlesi. 8.02, 16.04, 24.06 ve 32.08 gün sonra 40, 20, 10 ve 5 mg kalır. Grafik 0'a yaklaşır ama ona hiç ulaşmaz.
:::

::: pitfall pit:hlf-twice (İki yarı ömür her şeyi yok etmez)
“Yarı ömür 8 gün, öyleyse 16 gün sonra hiçbir şey kalmaz.” Bu yanlıştır. İkinci 8 gün, kalanın yarısını yok eder, yani dörtte biri kalır. Bir üstel model hiçbir zaman 0'a ulaşmaz, çünkü $b^t > 0$ olur.
:::

## Vücuttaki ilaç

Bölüm 1'de bir hastanın kanında 200 mg ilaç vardı ve vücut her saat bunun $\%30$'unu atıyordu (@ex:dbl-medicine). $t$ saat sonraki miktar $200 \cdot 0.7^t$ olur. Bunun yarı ömrü şudur:
$$ H = \frac{\log 2}{\log \frac{1}{0.7}} \approx \frac{0.30103}{0.15490} \approx 1.94 \text{ saat}. $$

::: pitfall pit:hlf-linear (Yarı ömür, $\%50$'yi $\%30$'a bölerek bulunmaz)
“Her saat $\%30$ gidiyor, öyleyse $\%50$'nin gitmesi $\frac{50}{30} \approx 1.67$ saat sürer.” Bu akıl yürütme azalmayı doğrusal sayar. Vücut, kalanın $\%30$'unu atar ve kalan gittikçe küçülür. 1.67 saat sonra ilacın $0.7^{1.67} \approx 0.55$ kadarı hâlâ vücuttadır, bu da yarıdan fazladır. Doğru yarı ömür olan 1.94 saat daha uzundur.
:::

Bir doktor, vücuttaki miktar yeterince yüksek kalsın diye ilacı tekrar tekrar verir. Her doz, bir öncekinden bir yarı ömür sonra gelirse ne olur?

::: proposition prop:hlf-doses (Her yarı ömürde dozlar)
Bir hasta, bir ilacın $D$ dozunu $0, H, 2H, \ldots$ anlarında alıyor; burada $H$ ilacın yarı ömrüdür. $n$. dozdan hemen sonra vücuttaki miktar şudur:
$$ A_n = D\left(2 - \frac{1}{2^{n-1}}\right) < 2D. $$
:::

::: proof
$n$ üzerinden tümevarım kullanırız. İlk dozdan hemen sonra $A_1 = D = D(2 - 1)$ olur. Formülün $n$ için geçerli olduğunu varsayalım. Bir yarı ömür boyunca $A_n$ miktarı $\frac12 A_n$ değerine düşer, sonra bir sonraki doz $D$ ekler:
$$ A_{n+1} = \frac12 D\left(2 - \frac{1}{2^{n-1}}\right) + D = D - \frac{D}{2^n} + D = D\left(2 - \frac{1}{2^n}\right). $$
Bu, $n + 1$ için formüldür. $\frac{1}{2^{n-1}} > 0$ olduğundan her $A_n$ değeri $2D$'den küçüktür.
:::

Demek ki dozlardan hemen sonraki miktar $2D$'ye yaklaşır ama ona hiç ulaşmaz. Dozlardan hemen önceki miktar $\frac{D}{2}, \frac{3D}{4}, \frac{7D}{8}, \dots$ olur ve $D$'ye yaklaşır (@fig:hlf-doses). İlk doz $2D$ olursa vücuttaki ilaç miktarı hemen yüksek düzeye çıkar.

::: figure fig:hlf-doses {fig=s18-hlf-doses width=0.75}
Yarı ömrü 6 saat olan bir ilacın her 6 saatte bir 100 mg'lık dozları. Dozlardan hemen sonra miktarlar 100, 150, 175, 187.5 ve 193.75 mg olur. Bu miktarlar, kesikli çizgiyle gösterilen 200 mg düzeyine yaklaşır.
:::

## Radyoaktif atomlar

Radyoaktif bir atom her an bozunup başka bir elementin atomuna dönüşebilir. Büyük bir örnekte her saniye, o anda kalan atomların aynı oranı bozunur, bu yüzden atom sayısı bir üstel modele uyar. Yarı ömür, atomların yarısının bozunduğu süredir. @fig:hlf-atoms, 64 atomluk bir örneği üç yarı ömür boyunca gösteriyor.

::: figure fig:hlf-atoms {fig=s18-hlf-atoms width=0.85}
64 radyoaktif atomdan oluşan bir örnek. Her yarı ömürden sonra kalan atomların yarısı (beyaz) başka bir elementin atomuna (gri) dönüşmüştür: 64, 32, 16 ve 8 atom kalır. Gerçek bir örnekte sayılar bu sayılara yakındır, tam olarak eşit değildir.
:::

1986'daki Çernobil kazasından kalan sezyum-137'nin yarı ömrü 30.1 yıldır. 2026'da, 40 yıl sonra, bunun $\left(\frac12\right)^{40/30.1} \approx 0.40$ kadarı, yani yaklaşık $\%40$'ı hâlâ bozunmamıştır.

[[natural-exponential|Doğal üstel fonksiyonla]] kurulan $Q(t) = a\,e^{-kt}$ ($k > 0$) modelinde $b = e^{-k}$ olur, bu yüzden yarı ömrü $H = \frac{\ln 2}{k}$ olur. Fizikçiler $k$ sayısına bozunma sabiti der.

::: check chk:hlf-half-life
1. $t$ saat cinsinden olmak üzere $Q(t) = 50 \cdot 0.9^t$ modelinin yarı ömrünü bulun.
2. 80 mg iyot-131 içeren bir örnek 40 gün bir depoda kalıyor. Ne kadar iyot-131 kalır?
3. Bir ilacın yarı ömrü 4 saattir. 1 gün sonra bir dozun kaçta kaçı kalır?
4. @prop:hlf-doses önermesindeki dozlarla, miktarın $1.99\,D$ değerinden büyük olması için kaç doz gerekir?
:::
