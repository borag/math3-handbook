---
title: "Bileşkeler"
source: content/S24-precalculus/02-new-from-old/03-nfo-compositions.md
source_hash: "99fedb35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki fonksiyonu birleştirmenin dördüncü yolu, birinin çıktısını ötekine girdi olarak vermektir. S17 bunu bir [[function-composition|bileşke]] diye adlandırdı ve $(f \circ g)(x) = f(g(x))$ yazdı. Bu kısım, yeni fonksiyonların grafiklerini kurmak ve okumak için bileşkeleri kullanır.

## Makine zincirleri

Bir fonksiyonu, bir sayı alıp bir sayı veren bir makine olarak düşünün. $f \circ g$ bileşkesi iki makineyi arka arkaya bağlar: $x$ girdisi $g$'ye girer, $g(x)$ çıktısı $f$'ye girer. @fig:nfo-machines, $y = e^{-x^2}$ çan eğrisi için üç makineli zinciri gösteriyor.

::: figure fig:nfo-machines {fig=s24-nfo-machines width=0.95}
Solda: $x = 1.5$ girdisi “kare”, “işaret değişimi” ve “$e$ üssü” makinelerinden geçer ve $e^{-2.25} \approx 0.105$ olarak çıkar. Sağda: $y = e^{-x^2}$ grafiği ve işaretli $(1.5, 0.105)$ noktası.
:::

Zincir, çanın biçimini açıklar. İlk makine $x^2$ verir. Bu, $x = 0$ noktasında 0'dır ve iki yanda büyür. İkinci makine bunu $-x^2$ yapar. Bu, merkezde 0'dır ve iki yanda azalır. Üçüncü makine $e^u$ uygular. Bu, $u = 0$ noktasında 1'dir, artar ve pozitif kalır. Böylece $e^{-x^2}$, $x = 0$ noktasında 1'dir, iki yanda azalır ve eksenin üstünde kalır. $x^2$ çift olduğu için çan simetriktir. Uzakta $-x^2$ büyük bir negatif sayıdır ve $e^{-x^2}$ sayısı 0'a yakındır.

Bu akıl yürütmenin son adımı genel bir kuraldır.

::: proposition prop:nfo-monotone (Artan fonksiyonların bileşkeleri)
$g$, bir $I$ aralığında artan olsun. $f$ de, $I$ içindeki $x$ değerleri için bütün $g(x)$ değerlerini içeren bir aralıkta artan olsun. O zaman $f \circ g$, $I$ üzerinde artandır. Bunun yerine $f$ ve $g$ fonksiyonlarından biri artan, öbürü azalan ise $f \circ g$, $I$ üzerinde azalandır. İkisi de azalan ise $f \circ g$, $I$ üzerinde artandır.
:::

::: proof
$I$ içinde $x_1 < x_2$ olsun. $g$ artan ise $g(x_1) < g(x_2)$ olur. $f$ de artan ise $f(g(x_1)) < f(g(x_2))$ olur. $g$ artan ve $f$ azalan ise ikinci eşitsizlik yön değiştirir ve $f(g(x_1)) > f(g(x_2))$ olur. $g$ azalan ve $f$ artan olduğunda durum aynıdır, yalnızca birinci eşitsizlik yön değiştirir. İkisi de azalan ise iki eşitsizlik de yön değiştirir ve yeniden $f(g(x_1)) < f(g(x_2))$ olur.
:::

$e^{-x^2}$ için: $x \le 0$ aralığında iç fonksiyon $-x^2$ artar ve $e^u$ artar, bu yüzden çan yükselir. $x \ge 0$ aralığında iç fonksiyon azalır, bu yüzden çan alçalır. Kural yine işaret kuralı gibi işler: artan $+$, azalan $-$ demektir.

## Bir formülü parçalara ayırmak

Bir formülü okumak için zincirini bulun: hesap makinesi önce hangi işlemi yapar, sonra hangisini, en son hangisini? Son işlem dış fonksiyondur.

::: example ex:nfo-decompose (Dört zincir)
1. $\sin (x^2)$: önce kare, sonra sinüs. Dış fonksiyon $\sin$, iç fonksiyon $x^2$'dir.
2. $\sqrt{1 - x^2}$: kare, 1'den çıkarma, sonra karekök. Grafiği birim çemberin üst yarısıdır, çünkü $y = \sqrt{1 - x^2}$, $y \ge 0$ olmak üzere $x^2 + y^2 = 1$ demektir.
3. $\ln (\ln x)$: logaritma, sonra yine logaritma.
4. Lojistik fonksiyon $\frac{1}{1 + e^{-x}}$: işaret değişimi, $e$ üssü, 1 ekleme, sonra çarpmaya göre ters. $x$ arttıkça $-x$ azalır, $e^{-x}$ azalır, $1 + e^{-x}$ azalır ve çarpmaya göre tersi artar. @prop:nfo-monotone önermesindeki gibi iki azalan adım birbirini götürür ve lojistik fonksiyon artandır.
:::

Bir zincir farklı yerlerden de kesilebilir. $\sin^2 (3x) = (\sin 3x)^2$ fonksiyonu, $g(x) = \sin 3x$ ve $f(u) = u^2$ ile $f(g(x))$ biçimindedir. Ya da $G(x) = 3x$ ve $F(u) = \sin^2 u$ ile $F(G(x))$ biçimindedir. İkisi de doğrudur. En iyi kesim, bir sonraki adımı kolaylaştıran kesimdir.

## Sıra önemlidir

Genel olarak $f(g(x)) \neq g(f(x))$ olur. $f(x) = x^2$ ve $g(x) = \sin x$ ile iki sıra $\sin^2 x$ ve $\sin (x^2)$ verir. @fig:nfo-order bunları karşılaştırıyor.

::: figure fig:nfo-order {fig=s24-nfo-order width=0.95}
Solda: $y = \sin^2 x$ dalganın karesini alır, bu yüzden 0 ile 1 arasında kalır ve periyodu $\pi$'dir. Sağda: $y = \sin (x^2)$ dalganın genliğini korur ama onu hızlandırır: $x$ büyüdükçe sıfırları $\sqrt{k\pi}$ birbirine yaklaşır.
:::

İlki olan $\sin^2 x$, sinüsün değerlerini alıp karelerini alır. Her değer 0 ile 1 arasındadır ve negatif kemerler yukarı döner, bu yüzden periyot yarıya inerek $\pi$ olur. Gerçekten de S19'daki iki kat açı formüllerine göre $\sin^2 x = \frac{1 - \cos 2x}{2}$'dir. İkincisi olan $\sin (x^2)$, giderek daha hızlı büyüyen bir sayının sinüsünü alır. Sıfırları $x^2 = k\pi$ yani $x = \sqrt{k\pi}$ noktalarındadır ve $\sqrt{(k + 1)\pi} - \sqrt{k\pi}$ aralıkları küçülür. Dalgalar böylece sıklaşır. Hiç periyodik değildir.

## Bir bileşkenin tanım kümesi

Zincir, bir bileşkenin nerede tanımlı olduğunu da söyler. Girdi birinci makineye uygun olmalı, onun çıktısı da ikinci makineye uygun olmalıdır.

::: definition def:nfo-composite-domain (Bileşkenin tanım kümesi)
$f \circ g$ fonksiyonunun tanım kümesi, $g$'nin tanım kümesindeki ve $g(x)$ değeri $f$'nin tanım kümesinde olan $x$ sayılarının kümesidir.
:::

::: example ex:nfo-composite-domains (Zincirlerin tanım kümeleri)
1. $\sqrt{1 - x^2}$ için $1 - x^2 \ge 0$ gerekir, yani $-1 \le x \le 1$.
2. $\ln (\ln x)$ için iç logaritma açısından $x > 0$, dış logaritma açısından $\ln x > 0$ gerekir, yani $x > 1$.
3. $\sqrt{\sin x}$ için $\sin x \ge 0$ gerekir. Bu, $[0, \pi]$, $[2\pi, 3\pi]$ gibi aralıklarda ve $[-2\pi, -\pi]$ gibi aralıklarda sağlanır: $k$ bir tam sayı olmak üzere her $[2k\pi, (2k + 1)\pi]$ aralığında.
4. $e^{\sqrt{x}}$ için $x \ge 0$ gerekir. Dış fonksiyon $e^u$ her $u$ değerini kabul eder.
:::

::: pitfall pit:nfo-composite-domain (Önce iç fonksiyonu kontrol edin)
$f(g(x))$ formülü, $g$'nin tanımlı olmadığı bir sayıda anlamlı görünebilir. $g(x) = \sqrt{x}$ ve $f(u) = u^2$ ile $(\sqrt{x})^2$ formülü $x$'e sadeleşir. Ama bileşke yalnızca $x \ge 0$ için tanımlıdır, oysa $x$ her yerde tanımlıdır. Tanım kümesi sadeleştirilmiş formüle değil, zincire aittir.
:::

::: check chk:nfo-compositions
1. $\sqrt{\cos x}$ ve $e^{\sin x}$ ifadelerini zincir olarak yazın. Hangisi her $x$ için tanımlıdır?
2. $f(x) = 2x + 1$ ve $g(x) = x^2$ için $f(g(x))$ ve $g(f(x))$ ifadelerini bulun. Herhangi bir $x$ için eşit midirler?
3. $e^{-x^2}$, $x \ge 0$ aralığında artan mıdır, azalan mıdır? @prop:nfo-monotone önermesini kullanın.
4. $\ln (1 - e^x)$ fonksiyonunun tanım kümesini bulun.
:::
