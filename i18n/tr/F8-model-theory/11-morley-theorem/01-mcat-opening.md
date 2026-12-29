---
title: "Bir büyüklük karar verir"
source: content/F8-model-theory/11-morley-theorem/01-mcat-opening.md
source_hash: "24e86673"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün başındaki tablonun üç satırında her sayılamaz büyüklüğün tam olarak bir modeli vardır. Bir küme için her şeye büyüklüğü karar verir. $\mathbb{Q}$ üzerinde bir vektör uzayı ve karakteristiği $0$ olan cebirsel kapalı bir cisim için bir boyut karar verir ve sayılamaz bir modelin olabilecek tek bir boyutu vardır: kendi büyüklüğü. Bu kısım tablonun tamamını kontrol eder ve bütün sayılamaz büyüklüklerin birbiriyle uyuştuğunun ispatını planlar.

**Bölüm boyunca geçerli varsayım.** Bu bölümde, başka bir şey söylemezsek, $\mathcal{L}$ sayılabilir bir dil ve $T$, sonsuz modelleri olan tam bir $\mathcal{L}$-teorisidir. $T$ tam olduğundan sonlu modeli yoktur. @cor:mstr-each-size gereğince her sonsuz büyüklükte bir modeli vardır.

::: example ex:mcat-size-table (Beş büyüklükte beş teori)
$I(T, \kappa)$, $T$'nin $\kappa$ büyüklüğündeki modellerinin izomorfizma farkıyla sayısı olsun.

1. *Sonsuz kümeler.* Bir kümeyi büyüklüğü belirler, dolayısıyla her değer $1$'dir.
2. *$\mathbb{Q}$ üzerinde vektör uzayları, $0$ hariç.* $V$'nin boyutu $d \geq 1$ olsun. $d$ sonlu ya da $\aleph_0$ ise $\lvert V \rvert = \aleph_0$ olur. $d$ sayılamaz ise $\lvert V \rvert = d$ olur. Demek ki $\aleph_0$ büyüklüğündeki boyutlar $1, 2, 3, \dots, \aleph_0$'dır ve her sayılamaz $\kappa$ büyüklüğündeki tek boyut $\kappa$'dır.
3. *Karakteristiği $0$ olan cebirsel kapalı cisimler.* Boyutun yerinde $0, 1, 2, \dots, \aleph_0$ aşkınlık dereceleriyle sayım aynıdır (@prop:mstr-spectra).
4. *İki sonsuz sınıf.* $E$, ikisi de sonsuz olan tam olarak iki sınıflı bir denklik bağıntısı olsun. Bir modeli, sınıflarının $\lambda \leq \mu$ büyüklükleri belirler ve modelin kendi büyüklüğü $\mu$'dür. Demek ki $I(T, \aleph_0) = 1$ ve $I(T, \aleph_1) = 2$ olur. $\mu = \aleph_n$ için $\lambda$ kardinali $\aleph_0, \dots, \aleph_n$'den biridir ve bu $n + 1$ model verir. $\mu = \aleph_\omega$ için $\aleph_0$ olanak vardır. Teori $\aleph_0$-kategorik olduğundan ve sonlu modeli olmadığından @thm:mstr-vaught gereğince tamdır.
5. *Uç noktasız yoğun sıralamalar.* Cantor'un teoremi gereğince tek bir sayılabilir model vardır. $\kappa = \aleph_1$ için $2^{\aleph_1}$ model vardır (@exr:mstr-many-orders). O alıştırmanın çözümü $\alpha < \omega_1$ için $D_\alpha$ bloklarını art arda koyar ve her blokta iki seçimden birini yapar. Her $\alpha < \kappa$ ordinali için bir blokla aynı ispat, her sayılamaz $\kappa$ için $\kappa$ büyüklüğünde $2^\kappa$ model verir. Daha fazlası yoktur, çünkü sayılabilir bir dilin evreni $\kappa$ olan en çok $2^\kappa$ yapısı vardır.
:::

İlk üç satırda bütün sayılamaz değerler $1$'dir, son iki satırda ise hiçbiri $1$ değildir. 4. satırın teorisi $\aleph_0$-kategoriktir ve bu, sayılamaz büyüklüklerde bir işe yaramaz.

::: definition def:mcat-uncountably-categorical (Sayılamaz kardinallerde kategorik teori)
Sayılabilir bir dilde, sonsuz modelleri olan ve her sayılamaz $\kappa$ kardinali için $\kappa$-kategorik olan tam bir teoriye **sayılamaz kardinallerde kategorik teori** (uncountably categorical theory) denir.
:::

Łoś 1954'te, sayılabilir bir dilde olan ve bir sayılamaz büyüklükte kategorik olan tam bir teorinin sayılamaz büyüklüklerin hepsinde kategorik olup olmadığını sordu [@los1954]. Morley bunu 1962 tarihli tezinde ispatladı ve makale 1965'te çıktı [@morley1965]. Daha fazlasını ispatlayacağız. Sıradaki iki özellik kategoriklikten söz etmez ve birlikte ona denktir. Birincisi, $T$'nin ω-kararlı olmasıdır. İkincisi, çevresindeki model büyürken hiçbir sonsuz tanımlanabilir kümenin aynı kalmamasıdır.

## İspatın planı

@fig:mcat-plan dört adımı gösterir. $T$ bir sayılamaz $\kappa$ büyüklüğünde kategorik olsun.

::: figure fig:mcat-plan {fig=f8-mcat-plan width=0.95}
İspatın dört adımı ve her adımın kullandığı sonuçlar. Birinci adım ve üçüncü adım, $T$'nin bir sayılamaz büyüklükte kategorik olduğunu kullanır. Öbür iki adım yalnızca üstlerindeki adımların sonuçlarını kullanır. Resim, her adımda bir tanesi dışında, önceki bölümlerin sonuçlarını göstermez.
:::

1. *Az tip.* Sıra tipi $\kappa$ olan bir ayırt edilemez dizi, her sayılabilir küme üzerinde yalnızca sayılabilir sayıda tip gerçekleyen $\kappa$ büyüklüğünde bir model üretir. $T$ ω-kararlı değilse $\kappa$ büyüklüğünde, sayılamaz sayıda tip gerçekleyen bir model de vardır. Demek ki $T$ ω-kararlıdır.
2. *Asal modeller.* ω-kararlı bir teoride bir modelin her $A$ alt kümesi üzerinde bir asal model vardır. Bu model adım adım kurulur ve her adım, tipi yalıtılmış olan bir eleman ekler. $A$ üzerinde tanımlı bir dönüşüm adımlar boyunca genişler.
3. *İki büyüklük yok.* Bir sonsuz tanımlanabilir kümenin daha büyük bir modelde aynı kaldığını varsayalım. O zaman $\kappa$ büyüklüğünde, bu kümenin sayılabilir olduğu bir model kurarız. Ama $\kappa$ büyüklüğünde, her sonsuz tanımlanabilir kümenin büyüklüğünün $\kappa$ olduğu bir model de vardır. Demek ki bu olamaz.
4. *Bir boyut.* Bu iki özellikten, parametreleri asal modelden olan güçlü minimal bir $\varphi(x, a)$ formülü buluruz. $\mathfrak{M}$'nin büyüklüğü $\lambda > \aleph_0$ olsun. 3. adım gereğince $\varphi(\mathfrak{M}, a)$ kümesinin büyüklüğü $\lambda$'dır ve onun bir tabanınınki de öyledir. Yine 3. adım gereğince $\mathfrak{M}$ bu küme üzerinde asaldır. Demek ki iki tabanın birebir örten bir eşlemesi modellerin bir izomorfizmasına genişler.

Adım 4 artık $\kappa$ büyüklüğünü kullanmaz. Her sayılamaz $\lambda$ için işler ve bir büyüklüğün bütün öbürleri hakkında karar vermesinin nedeni budur.

::: example ex:mcat-plan-fields (Bilinen bir durumda adımlar)
$\operatorname{ACF}_0$ için her adım tanıdıktır.

1. Asal ideallerin sayımı gereğince teori ω-kararlıdır (@ex:morr-stable-examples).
2. Bir $K$ cisminin bir $A$ alt kümesi üzerindeki asal model, $\mathbb{Q}(A)$'nın $K$ içindeki cebirsel kapanışıdır. Bu, @ex:mcat-acf-prime örneğidir.
3. $K$'nin her sonsuz tanımlanabilir alt kümesi sonlu tümleyenlidir (@cor:acfm-line), dolayısıyla $K$ büyürken büyür.
4. $x = x$ formülü güçlü minimaldir ve parametreye ihtiyaç duymaz. Bir taban bir aşkınlık tabanıdır.

Bu durumda $K$, güçlü minimal kümesine eşittir. Genel olarak, @ex:mcat-group-four örneğindeki gibi, model kümeden daha büyüktür ve aradaki farkı 2. adım kapatır.
:::

::: check chk:mcat-opening

1. $T$, hepsi sonsuz olan tam olarak üç sınıflı bir denklik bağıntısının teorisi olsun. $I(T, \aleph_0)$ ve $I(T, \aleph_1)$'i bulun.
2. $\mathbb{Q}$ üzerindeki vektör uzaylarının satırında neden $\aleph_0$ büyüklüğünde birçok model, $\aleph_1$ büyüklüğünde ise tek model vardır?
3. Dört adımdan hangileri $T$'nin en az bir sayılamaz büyüklükte kategorik olduğunu kullanır?
:::
