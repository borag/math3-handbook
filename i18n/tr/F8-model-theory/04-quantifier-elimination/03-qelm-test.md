---
title: Bir test
source: content/F8-model-theory/04-quantifier-elimination/03-qelm-test.md
source_hash: "d6dcc82b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her yeni teori için bir algoritma bulmak zor iştir, çünkü formülleri izlememiz gerekir. Bu kısımdaki test elemanlarla ve modellerle çalışır. Bazı elemanları paylaşan iki modelin bu elemanlar hakkında uyuşup uyuşmadığını sorar.

## Ortak bir parçası olan iki model

İki $\mathcal{L}$-yapısı $\mathfrak{M}$ ve $\mathfrak{N}$'nin *ortak alt yapısı*, ikisinin de alt yapısı olan bir $\mathfrak{A}$ yapısıdır. Dolayısıyla her fonksiyon sembolünün $A$ üzerindeki değerleri $\mathfrak{M}$ ve $\mathfrak{N}$'de aynıdır, her yüklemin $A$ üzerindeki doğruluğu aynıdır ve her sabitin değeri aynıdır. Bir evren boş değildir. Ama $\mathcal{L}$'nin sabit sembolü yoksa bir istisna yaparız: o zaman *boş* kümeyi de herhangi iki yapının bir ortak alt yapısı sayarız. Onun içindeki tek sıralı boş sıralıdır.

::: theorem thm:qelm-separation (Bir formül ne zaman niceleyicisiz bir formüle denktir)
$T$ bir $\mathcal{L}$-teorisi ve $\varphi(x)$, $x$'in $n \geq 0$ değişkenli bir sıralı olduğu bir $\mathcal{L}$-formülü olsun. Aşağıdakiler denktir.

1. $T \models \forall x \, (\varphi(x) \leftrightarrow \theta(x))$ olan niceleyicisiz bir $\theta(x)$ formülü vardır.
2. $\mathfrak{M}$ ve $\mathfrak{N}$, $T$'nin $\mathfrak{A}$ ortak alt yapısı olan modelleri ve $a$, $A$ içinde uzunluğu $n$ olan bir sıralı olsun. $\mathfrak{M} \models \varphi(a)$ ise $\mathfrak{N} \models \varphi(a)$ olur.
:::

::: proof
*1'den 2'ye.* $\theta(a)$'nın doğruluk değeri $\mathfrak{M}$'de, $\mathfrak{A}$'da ve $\mathfrak{N}$'de aynıdır (@prop:fol-substructure-qf). $A$ boşsa $n = 0$'dır ve $\theta$, $\bot$'tan kurulur. Dolayısıyla doğruluk değeri bütün yapılarda aynıdır.

*2'den 1'e.* $n$ yeni sabitten oluşan bir $c$ sıralısı alın. $\Gamma$, $T \models \forall x \, (\varphi(x) \to \theta(x))$ olan niceleyicisiz $\theta(x)$ $\mathcal{L}$-formülleriyle bütün $\theta(c)$ cümlelerinin kümesi olsun. Şunu iddia ediyoruz:
$$ T \cup \Gamma \models \varphi(c) . $$
Bu doğruysa kompaktlık (@cor:lsk-compactness-consequence) gereğince $\Gamma$'nın sonlu sayıda $\theta_1(c), \dots, \theta_r(c)$ elemanı yeter. $\theta$ onların tümel evetlemesi, $r = 0$ için ise $\neg \bot$ olsun. O zaman $T \models \theta(c) \to \varphi(c)$ olur ve $\Gamma$'nın seçimi gereğince $T \models \varphi(c) \to \theta(c)$ olur. @lem:mstr-new-constants gereğince $c$'nin yerine değişkenler koyabiliriz ve bu 1'dir.

İddianın yanlış olduğunu varsayalım. O zaman $T$'nin bir $\mathfrak{N}$ modeli ve $N$ içinde bir $a$ sıralısı vardır ki $\mathfrak{N} \models \neg \varphi(a)$ ve her $\theta(c) \in \Gamma$ için $\mathfrak{N} \models \theta(a)$ olur. $T$'nin, bir $b$ sıralısının $\varphi$'yi ve $a$'nın $\mathfrak{N}$'de sağladığı niceleyicisiz formüllerin aynılarını sağladığı bir $\mathfrak{M}$ modelini arıyoruz.

*Adım 1, yeni semboller.* $c$ sabitlerini yeniden kullanırız.

*Adım 2, cümleler.* $\Sigma$, $T$'den, $\varphi(c)$'den ve $\mathfrak{N} \models \theta(a)$ olan niceleyicisiz $\theta(x)$ formülleriyle bütün $\theta(c)$'lerden oluşsun.

*Adım 3, sonlu bir parça.* Sonlu bir parçadaki son türden cümlelerin, $\mathfrak{N} \models \theta(a)$ olan bir $\theta(c)$ tümel evetlemesi vardır ve $\theta$ niceleyicisizdir.

*Adım 4, sonlu parçanın bir modeli.* $T \cup \{\varphi(c), \theta(c)\}$'nin modeli olmasaydı @lem:mstr-new-constants gereğince $T \models \forall x \, (\varphi(x) \to \neg \theta(x))$ olurdu. Dolayısıyla $\neg \theta(c) \in \Gamma$ ve $\mathfrak{N} \models \neg \theta(a)$ olurdu; bu bir çelişkidir.

Kompaktlık gereğince $T$'nin bir $\mathfrak{M}$ modeli ve $M$ içinde $\mathfrak{M} \models \varphi(b)$ olan bir $b$ sıralısı vardır ki, $\theta$ niceleyicisiz ve $\mathfrak{N} \models \theta(a)$ olduğunda $\mathfrak{M} \models \theta(b)$ olur. $\theta$ yerine $\neg \theta$ ile “ancak ve ancak” elde ederiz. Bir terimin $\mathfrak{N}$'deki $t(a)$ değerini $\mathfrak{M}$'deki $t(b)$ değerine gönderen dönüşümü ele alın. Bu dönüşüm iyi tanımlı ve birebirdir, çünkü $t(a) = t'(a)$, ancak ve ancak $t(b) = t'(b)$ ise geçerlidir. Fonksiyonları ve sabitleri korur, yüklemleri de aynı denklik gereğince korur. Dolayısıyla $\mathfrak{N}$'nin $a$'nın ürettiği $\mathfrak{A}$ alt yapısından $\mathfrak{M}$'nin bir alt yapısına bir izomorfizmadır ve $a$'yı $b$'ye gönderir. $n = 0$ olduğu ve sabit bulunmadığı için hiç terim yoksa $\mathfrak{A}$ boştur. $\mathfrak{M}$'nin elemanlarını, izomorfizma birim dönüşüm olacak biçimde yeniden adlandırın. O zaman $\mathfrak{A}$ bir ortak alt yapıdır ve $\mathfrak{M} \models \varphi(a)$ olur. 2 gereğince $\mathfrak{N} \models \varphi(a)$ olur; bu bir çelişkidir.
:::

::: example ex:qelm-empty (Boş küme neden gereklidir)
Dilin bir tekli $P$ yüklemi olsun. $T$, sonsuz sayıda eleman bulunduğunu ve bunların ya hepsinin $P$ içinde olduğunu ya da hiçbirinin olmadığını söylesin. Ortak bir $a$ elemanı olan iki model uyuşur: $P(a)$ doğruysa ikisinin de bütün elemanları $P$ içindedir. Yüklem başka bir şey vermez ve sonsuz kümelerde niceleyici eleme vardır. Dolayısıyla iki model, ortak elemanlar hakkındaki bütün formüllerde uyuşur. Ama $\forall x \, P(x)$ cümlesi $T$'nin bazı modellerinde doğru, bazılarında yanlıştır, dolayısıyla hiçbir niceleyicisiz cümle ona denk değildir. Test bunu boş ortak alt yapıyla bulur. $\mathcal{L}$'nin bir sabiti varsa ortak bir alt yapı onun değerini içerir ve istisnaya gerek yoktur.
:::

## Test

@lem:dfn-qe-one gereğince yalnızca bir niceleyicili formülleri ele almamız gerekir. Bu, testin bundan sonra kullanacağımız biçimini verir.

::: theorem thm:qelm-test (Niceleyici eleme testi)
Bir $T$ $\mathcal{L}$-teorisi için aşağıdakiler denktir.

1. $T$'de niceleyici eleme vardır.
2. $\mathfrak{M}$ ve $\mathfrak{N}$, $T$'nin $\mathfrak{A}$ ortak alt yapısı olan modelleri olsun. $\varphi(x, a)$, $A$ içindeki parametrelerin bir $a$ sıralısıyla, bir $x$ değişkeninde literallerin bir tümel evetlemesi olsun. $\varphi(x, a)$'nın $\mathfrak{M}$'de bir çözümü varsa $\mathfrak{N}$'de de bir çözümü vardır.
3. 2'nin aynısı, ama çözüm yalnızca $\mathfrak{N}$'nin bir elemanter genişlemesinde istenir.
:::

::: proof
*1'den 2'ye.* Bu, $\exists x \, \varphi(x, y)$ formülü için @prop:qelm-elementary önermesinin 1. maddesidir. $A$ boşsa $a$ boştur ve $\exists x \, \varphi(x)$ cümlesi $T$ modülünde $\bot$'a ya da $\neg \bot$'a denktir.

*2'den 3'e.* $\mathfrak{N}$ yapısı kendisinin bir elemanter genişlemesidir.

*3'ten 1'e.* $\varphi(x, y)$ literallerin bir tümel evetlemesi olsun. $\exists x \, \varphi(x, a)$, $\mathfrak{M}$'de doğruysa 3 gereğince $\mathfrak{N}$'nin bir elemanter genişlemesinde doğrudur, dolayısıyla $\mathfrak{N}$'de doğrudur. Bu, $\exists x \, \varphi(x, y)$ formülü için @thm:qelm-separation teoreminin 2. koşuludur. Demek ki bu formül, serbest değişkenleri aynı olan niceleyicisiz bir formüle denktir. @lem:dfn-qe-one gereğince $T$'de niceleyici eleme vardır.
:::

@fig:qelm-test ne yapmamız gerektiğini gösterir. $\mathfrak{M}$'de bir $d$ çözümü verilmiştir ve öbür yanda bir $e$ çözümü ararız.

::: figure fig:qelm-test {fig=f8-qelm-test width=0.95}
Test. $\mathfrak{M}$ ve $\mathfrak{N}$ modelleri, $a$ parametrelerini içeren $\mathfrak{A}$ alt yapısını paylaşır. $d$ elemanı $\mathfrak{M}$'de $\varphi(x, a)$'yı çözer. $\mathfrak{N}$'de ya da bir $\mathfrak{N}^*$ elemanter genişlemesinde $\varphi(e, a)$'yı sağlayan bir $e$ elemanına ihtiyacımız vardır. Resim, kümelerin sonsuz olabileceğini ve $\mathfrak{M}$ ile $\mathfrak{N}$'nin daha çok ortak elemanı olabileceğini göstermez.
:::

::: example ex:qelm-test-dlo (Testle yoğun sıralamalar)
$\mathfrak{M}$ ve $\mathfrak{N}$ uç noktasız yoğun sıralamalar olsun ve $A$, ikisinde de aynı sıralamayı taşıyan, belki de boş olan bir ortak alt küme olsun. $d \in M$, $\varphi(x, a)$'yı çözsün. $d$, $a$'nın bir bileşeniyse $d \in N$ orada da bir çözümdür. Değilse $u$, varsa, $a$'nın $d$'nin altındaki en büyük bileşeni ve $v$, varsa, $d$'nin üstündeki en küçük bileşeni olsun. $\mathfrak{N}$ sıralamasının, duruma göre, $u$ ile $v$ arasında, $u$'nun üstünde, $v$'nin altında ya da herhangi bir yerde bir $e$ noktası vardır. O zaman $e$'nin $a$'nın bileşenlerine göre konumu $d$'ninkiyle aynıdır, dolayısıyla $\varphi$'nin bütün literallerinin doğruluk değeri $e$ ve $d$ için aynıdır. Demek ki $\operatorname{DLO}$'da niceleyici eleme vardır. İspatta yeniden yazılacak formül yoktur.
:::

İki açıklama örneklerde işe yarar. Birincisi, test bir değişkeni ve bir varlıksal niceleyiciyi ele alır. Daha çok niceleyicili formüllere hiç bakmayız. İkincisi, $\mathfrak{A}$'yı büyütebiliriz. $\mathfrak{B}$, $\mathfrak{A}$'nın bir genişlemesiyse ve $\mathfrak{M}$ ile $\mathfrak{N}$'nin ikisi de $\mathfrak{A}$ üzerinde $\mathfrak{B}$'nin kopyalarını içeriyorsa, yeniden adlandırmadan sonra $\mathfrak{B}$ bir ortak alt yapıdır. Cisimler için önce $\mathfrak{A}$'nın kesirler cismi, sonra bir cebirsel kapanış alınır. Bölüm 5 bunu yapar.

::: check chk:qelm-test

1. $\mathfrak{M} = (\mathbb{Z}, <)$ olsun. $\mathfrak{M}$'nin, $0$ noktasının adını koruduğu ve $1$ noktasının $2$ adını aldığı bir $\mathfrak{N}$ kopyasını yapın. O zaman $\{0, 2\}$ bir ortak alt yapıdır. Hangi $\varphi(x, a)$ formülü, $(\mathbb{Z}, <)$ teorisinin testi geçmediğini gösterir?
2. @thm:qelm-separation teoreminin ispatı, $\mathfrak{M}$'nin $T$'nin bir modeli olduğunu nerede kullanır?
3. Testte neden $\varphi$ içinde tikel evetlemelere ihtiyacımız yoktur?
:::
