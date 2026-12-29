---
title: Bir soruya iki cevap
source: content/F13-proof-theory/02-cuts-and-herbrand/01-focl-opening.md
source_hash: "34871ebf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a^b$ rasyonel olacak biçimde irrasyonel $a$ ve $b$ sayıları var mıdır? Okumayı sürdürmeden önce deneyin. $\sqrt 2$'nin irrasyonel olduğunu kullanabilirsiniz.

Böyle sayıların var olduğunun bir ispatı şöyledir. $c = \sqrt 2^{\sqrt 2}$ sayısına bakın. $c$ rasyonelse $a = b = \sqrt 2$ alın. $c$ irrasyonelse $a = c$ ve $b = \sqrt 2$ alın, çünkü o zaman
$$ a^b = \bigl(\sqrt 2^{\sqrt 2}\bigr)^{\sqrt 2} = \sqrt 2^{\sqrt 2 \cdot \sqrt 2} = \sqrt 2^{\,2} = 2. $$
İki durumda da kuvveti rasyonel olan iki irrasyonel sayımız vardır.

İspat doğrudur ve hangi ikilinin doğru olduğunu söylemez. Ama iki ikilinin adını verir, $(\sqrt 2, \sqrt 2)$ ve $(\sqrt 2^{\sqrt 2}, \sqrt 2)$, ve ikisinden birinin bu özelliği taşıdığını gösterir. @fig:focl-opening iki durumu gösterir.

## İspatın kullandıkları

İspatın kullanmadığı her şeyi çıkarın. $s$, $\sqrt 2$ için bir sabit, $p$ de $p(x, y)$'nin $x^y$'yi gösterdiği bir fonksiyon sembolü olsun ve $Q(x)$, $x$'in rasyonel olduğunu söylesin. İspat bu semboller hakkında iki olgu kullanır:
$$ \neg Q(s), \qquad Q(p(p(s, s), s)). $$
İspatladığı cümle $\exists x \, \exists y \, E(x, y)$'dir ve burada $E(x, y)$, $\neg Q(x) \wedge \neg Q(y) \wedge Q(p(x, y))$ formülüdür. İki ikili, terim ikilileridir: $(s, s)$ ve $(p(s, s), s)$. İki olgu altında $E(s, s)$, $Q(p(s, s))$ ile aynı şeyi, $E(p(s, s), s)$ ise $\neg Q(p(s, s))$ ile aynı şeyi söyler. Dolayısıyla
$$ E(s, s) \vee E(p(s, s), s) $$ {#eq:focl-two-pairs}
formülü, iki olgudan tek serbest girdili bir doğruluk tablosuyla çıkar. İçinde hiç niceleyici kalmamıştır ve gerçek sayıların hiçbir özelliğine gerek yoktur.

Tek bir terim ikilisi bu ikisinin yerini alamaz. Bunu görmek için terimlerden yapılar kurun: Evren, $s$ ve $p$ ile kurulan bütün terimlerin kümesidir ve her terim kendisini gösterir. Birinci yapıda $Q$ yalnızca $p(p(s, s), s)$ için sağlanır. İki olgu doğrudur ve $E(t, u)$ yalnızca $p(t, u)$ terimi $p(p(s, s), s)$ ise, yani yalnızca $(p(s, s), s)$ ikilisi için doğrudur. İkinci yapıda $Q$, $p$ ile başlayan her terim için sağlanır. İki olgu yine doğrudur ve $E(t, u)$, $\neg Q(t)$ ile $\neg Q(u)$'yu gerektirir, dolayısıyla $t = u = s$. İki yapıda da doğru olan bir ikili yoktur. İspat tek bir cevap veremezdi, çünkü kullandığı iki olgu hangi cevabın doğru olduğunu belirlemez.

(Gerçek sayılar için soru çözülmüştür. Gelfond ve Schneider'in bir teoremi gereğince $\sqrt 2^{\sqrt 2}$ irrasyoneldir [@gelfond1934]. Demek ki ikinci ikili doğrudur, birincisi değildir.)

## Bu bölümün sorusu

Bir varlık önermesinin her ispatı geriye sonlu bir aday listesi bırakır mı? Yukarıdaki ispat kısaydı ve listeyi ondan okuyabildik. Daha uzun bir ispat önce $\forall x \, B(x)$'i ispatlayıp $B(t)$'yi, ispatın başka bir yerinden gelen bir $t$ terimi için kullanabilir. O zaman liste görünmez.

Plan, böyle dolambaçları kaldırmaktır. @sec:focl-calculus kısmında, dolambacın tek bir kural, kesme olduğu bir hesap seçeriz. @sec:focl-elimination kısmında kesmeleri kaldırır ve bunun bedelini daha büyük bir türetimle öderiz. Bundan sonra listenin her terimi türetimin içinde durur ve @sec:focl-herbrand onu oradan okur. Bu, Herbrand teoremidir.

Cevabın iki koşula ihtiyacı vardır. İspatın hipotezleri, yukarıdaki iki olgu gibi evrensel önermeler olmalıdır. $\exists x \, P(x)$ gibi bir hipotez adı olmayan bir nesne verir ve o zaman hiçbir terimin doğru olması gerekmez. İspatladığımız önerme de, $A$'da niceleyici bulunmamak üzere $\exists x \, A$ biçiminde olmalıdır. $\exists x \, \forall y \, A$ için listenin biçimi başkadır ve onu @sec:focl-skolem bulur.

::: check chk:focl-opening
1. Baştaki sorunun ispatı hangi iki durumu ayırır? Durum olarak hangi niceleyicisiz formülü kullanır?
2. $c$ bir sabit, $f$ bir fonksiyon sembolü olsun. Her yapıda $P(t) \to P(f(t))$'nin en az biri için doğru olduğu sonlu bir $t$ terimleri listesi bulun. Tek bir terim yeter mi?
3. $\exists x \, P(x)$'in doğru olduğu her yapıda $P$ özelliğini taşıyan bir eleman vardır. Neden $\{c, f, P\}$ dilinin hiçbir kapalı $t$ terimi bütün bu yapılarda $P(t)$'yi sağlamaz?
:::
