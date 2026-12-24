---
title: Bir sınıfta doğruluk
source: content/F9-forcing/01-models-absoluteness/02-absm-relativization.md
source_hash: "b9f4ec07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir cümledeki her niceleyici yalnızca $M$'nin elemanlarından söz ettiğinde cümle doğru oluyorsa, bu cümle $M$ sınıfında doğrudur. Bu kısım bu okumayı formüller üzerinde biçimsel bir işleme dönüştürür. Sonra, bazı aksiyomların doğru olduğu bir sınıfın nasıl bir tutarlılık ispatı verdiğini gösterir.

## Bir sınıfın niceleyicileri

Bütün formüller kümeler teorisinin formülleridir (@def:zfc-formula): mantıksal semboller dışındaki semboller yalnızca $\in$ ve $=$ sembolleridir. Bir $M$ sınıfı, belki bazı sabit kümeleri parametre olarak içeren bir $\mu(x)$ formülüyle verilir ve $x \in M$ yazımı $\mu(x)$ yerine geçer (@def:zfc-class). Bütün kümelerin sınıfı için $\mathbf{V}$, bütün ordinallerin sınıfı için $\mathbf{Ord}$ yazarız.

::: definition def:absm-relativization (Görelileştirme)
$M$ bir sınıf ve $\varphi$ bir formül olsun. $\varphi^M$ ile gösterilen, $\varphi$ formülünün $M$'ye **görelileştirme**si (relativization), $\varphi$ üzerinde özyinelemeyle tanımlanır.

1. $(x \in y)^M$, $x \in y$ formülüdür ve $(x = y)^M$, $x = y$ formülüdür.
2. $(\neg \varphi)^M$, $\neg \varphi^M$ formülüdür ve $(\varphi \wedge \psi)^M$, $\varphi^M \wedge \psi^M$ formülüdür. Öteki bağlaçlar aynı kurala uyar.
3. $(\exists x\, \varphi)^M$, $\exists x\, (x \in M \wedge \varphi^M)$ formülüdür ve $(\forall x\, \varphi)^M$, $\forall x\, (x \in M \to \varphi^M)$ formülüdür.

$a_1, \dots, a_n \in M$ için, $\varphi^M(a_1, \dots, a_n)$ doğruysa $\varphi(a_1, \dots, a_n)$ formülü $M$'de *doğrudur* ya da $M$'de *geçerlidir* deriz.
:::

$\varphi$'de bağlı olan değişkenler, $M$'nin $\mu$ formülündeki değişkenlerden farklı olmalıdır. Farklı değillerse önce onları yeniden adlandırırız. Madde 3'teki iki niceleyici için $\exists x \in M$ ve $\forall x \in M$ yazarız. @fig:absm-relativization bu işlemi bir formülün ağacı üzerinde gösterir.

::: figure fig:absm-relativization {fig=f9-absm-relativization width=0.95}
Solda: ağaç olarak $\forall x\, \exists y\, (x \in y)$ formülü. Sağda: onun $M$'ye görelileştirmesi. Her niceleyici, değişkenini $M$'nin içinde tutan, renkli çizilmiş yeni bir düğüm alır. Yapraktaki atomik formül olduğu gibi kalır.
:::

Bir kısaltmayı görelileştirmeden önce açık biçimde yazmak gerekir. Örneğin $x \subseteq y$, $\forall z\, (z \in x \to z \in y)$ yerine geçer. Bu yüzden $(x \subseteq y)^M$, $x$'in *$M$'de olan* her elemanının $y$'nin bir elemanı olduğunu söyler. $M$'nin içinden bakınca alt küme gibi görünen bir küme, alt küme olmayabilir. Aynı şey kümelerin eşitliğinin de başına gelebilir.

::: example ex:absm-look-equal (Eşit görünen iki küme)
$M = \{0, 1, \{0, 2\}\}$ olsun; burada $0 = \emptyset$, $1 = \{0\}$ ve $2 = \{0, 1\}$. $M$ kümesinin üç elemanı vardır. Bunların her birinin $M$'de olan elemanlarını hesaplayalım.

- $0$'ın hiç elemanı yoktur.
- $1$'in elemanı $0$'dır ve bu eleman $M$'dedir.
- $\{0, 2\}$ kümesinin elemanları $0$ ve $2$'dir. Yalnızca $0$, $M$'dedir.

Demek ki $1$ ve $\{0, 2\}$ kümeleri farklıdır, ama $M$'deki elemanları aynıdır. Genişleme aksiyomu $M$'de yanlıştır. Ayrıca $(\{0, 2\} \subseteq 1)^M$ doğrudur, oysa $\{0, 2\} \subseteq 1$ yanlıştır. Bunun nedeni $M$'nin geçişken olmamasıdır: $2 \in \{0, 2\} \in M$, ama $2 \notin M$. $2$'yi eklersek $\{0, 1, 2, \{0, 2\}\}$ geçişken kümesini elde ederiz. Bu kümede dört eleman içeriden bakınca da birbirinden farklıdır ve genişleme aksiyomu doğrudur.
:::

## “Model” sözcüğünün iki anlamı

Bir aksiyom listesindeki aksiyomların her biri $M$'de doğruysa, $M$ bu listenin bir *modelidir* deriz. ZFC'nin aksiyomları gibi sonsuz bir liste için bu dikkat ister, çünkü “doğru” iki biçimde kullanılır.

*Bir $M$ sınıfı için.* “$M$, ZFC'nin bir modelidir” ifadesi kümeler teorisinin tek bir cümlesi değildir. Bu bir şemadır: ZFC'nin her $\sigma$ aksiyomu için $\sigma^M$ cümlesi vardır ve bunların her birinin bir ispatı olduğunu öne süreriz. Genel olarak hiçbir formül bütün bu cümleleri bir cümlede toplamaz. $M = \mathbf{V}$ için bu, aritmetiğin yerine kümeler teorisi konduğunda, Tarski'nin doğruluk üzerine teoremidir (@thm:inc-tarski).

*Bir $M$ kümesi için.* Bu kez $(M, \in)$, @def:fol-structure anlamında bir yapıdır ve $\mathbf{V}$'nin bir elemanıdır. Formüller kalıtsal sonlu kümelerle kodlanabilir. O zaman sağlama (@def:fol-satisfaction), kodlar üzerinde bir özyinelemeyle tanımlanır ve “$(M, \in) \models \varphi$”, $M$ ve $\varphi$ olmak üzere iki değişkenli bir formüldür. Böylece “$(M, \in)$, ZFC'nin bir modelidir” ifadesi, aynı anda bütün aksiyomlar hakkında olan, kümeler teorisinin tek bir cümlesidir.

::: lemma lem:absm-two-readings (İki okuma uyuşur)
$\varphi(x_1, \dots, x_n)$ bir formül ve $\ulcorner \varphi \urcorner$ onun kodu olsun. ZF şunu ispatlar: boş olmayan her $M$ kümesi ve bütün $a_1, \dots, a_n \in M$ için
$$ \varphi^M(a_1, \dots, a_n) \iff (M, \in) \models \ulcorner \varphi \urcorner [a_1, \dots, a_n] . $$
:::

::: proof
$\varphi$'nin uzunluğu üzerinde tümevarım kullanırız. Atomik bir formül için her iki taraf da $a_i \in a_j$ ya da $a_i = a_j$ der. Bağlaçlarla ilgili adımlar, sağlamanın bağlaçlarla ilgili maddelerini kullanır. $\varphi = \exists x\, \psi$ için sol taraf, bir $a \in M$ için $\psi^M(a, a_1, \dots, a_n)$ olduğunu söyler. Sağ taraf, bir $a \in M$ için $(M, \in) \models \ulcorner \psi \urcorner [a, a_1, \dots, a_n]$ olduğunu söyler. $\psi$ için tümevarım hipotezi gereğince bunlar uyuşur.
:::

Bu lemma da bir şemadır: her $\varphi$ için bir teorem. Demek ki bir $M$ kümesi ve verilen bir formül için “$M$'de doğru” ifadesinin tek bir anlamı vardır. Bütün aksiyomlar birlikte alındığında iki anlam farklıdır ve bu konu Kısım 1.7'de yeniden karşımıza çıkar.

## Bir sınıftan tutarlılık

Bir teori, bir cümleler kümesidir ve ondan hiçbir çelişki türetilemiyorsa tutarlıdır (@def:fnd-consistent-theory). Bir $S$ teorisinin tutarlı olduğunu göstermek istiyoruz. Onu, zaten güvendiğimiz bir $T$ teorisiyle karşılaştırırız.

::: theorem thm:absm-relative-consistency (Göreli tutarlılık)
$S$ ve $T$ kümeler teorisinin dilinde teoriler olsun ve $N$, parametresiz bir $\nu(x)$ formülüyle verilen bir sınıf olsun. $T$'nin $\exists x\, (x \in N)$ cümlesini ispatladığını ve $T$'nin, $S$'nin her $\sigma$ aksiyomu için $\sigma^N$ cümlesini ispatladığını varsayalım. $S$ tutarsızsa $T$ de tutarsızdır.
:::

Bu, kümeler hakkında bir teorem değildir. İspatı, sonlu bir ispatı bir başkasına dönüştüren bir kuraldır. Bunu yürütmek için aritmetik yeterlidir. İspat ilk okumada zordur. İddiayı doğru kabul edip Bölüm 2'den önce ispata geri dönebilirsiniz.

::: proof
F2, Bölüm 6'daki gibi doğal çıkarım kullanırız. Dilde fonksiyon sembolü yoktur, bu yüzden her terim bir değişkendir. Sonlu bir $W$ değişkenler kümesi için $\nu(W)$, $w \in W$ olmak üzere $\nu(w)$ varsayımlarının kümesi olsun; $\Gamma^N$ de $\Gamma$'nın formüllerinin görelileştirmelerinin kümesi olsun.

*İddia.* $\varphi$'nin $\Gamma$'dan bir türetimi varsa, sonlu bir $W$ değişkenler kümesi ve $\varphi^N$'nin $\Gamma^N \cup \nu(W)$ kümesinden bir türetimi vardır.

Türetim üzerinde tümevarım kullanırız ve türetimin son kuralına bakarız. $\varphi \in \Gamma$ ise yapılacak bir şey yoktur. Görelileştirme bağlaçlara ve atomik formüllere dokunmaz. Bu yüzden bağlaçların ve eşitliğin kuralları, görelileştirmeden sonra da kural olarak kalır. Öncüllerin $W$ kümelerinin birleşimini alırız. Geriye dört kural kalır.

- *$\forall x\, \varphi$ formülünden $\varphi[y/x]$ çıkarılır.* Elimizde $\forall x\, (\nu(x) \to \varphi^N)$ formülünün bir türetimi vardır. Bu türetim $\nu(y) \to \varphi^N[y/x]$ formülünü, $y$'yi $W$'ye eklediğimizde de $\varphi^N[y/x]$ formülünü verir.
- *$\varphi$ formülünden $\forall x\, \varphi$ çıkarılır*; burada $x$, $\Gamma$'da serbest değildir. Elimizde $\varphi^N$'nin $\Gamma^N \cup \nu(W)$ kümesinden bir türetimi vardır. $\nu(x)$ varsayımını kapatırız ve $\nu(x) \to \varphi^N$ formülünü $\Gamma^N \cup \nu(W \setminus \{x\})$ kümesinden elde ederiz. $x$ değişkeni bu varsayımlarda serbest değildir, bu yüzden $\forall x\, (\nu(x) \to \varphi^N)$ formülünü çıkarabiliriz.
- *$\varphi[y/x]$ formülünden $\exists x\, \varphi$ çıkarılır.* $y$'yi $W$'ye ekleriz ve $\exists x\, (\nu(x) \wedge \varphi^N)$ formülünü çıkarırız.
- *$\exists x\, \varphi$ formülünden ve $\psi$'nin $\varphi$ ile $\Gamma$'dan bir türetiminden $\psi$ çıkarılır*; burada $x$, $\psi$'de ve $\Gamma$'da serbest değildir. $\psi^N$'nin türetimi $\varphi^N$'yi, $\nu(W)$'yi ve $\Gamma^N$'yi kullanır. Hem $\varphi^N$ hem de, $x \in W$ ise, $\nu(x)$ tek bir varsayımdan, $\nu(x) \wedge \varphi^N$ varsayımından elde edilir. Bu yüzden aynı kural $\exists x\, (\nu(x) \wedge \varphi^N)$ formülüne uygulanır ve $x$, $W$'den çıkar.

Bu, iddiayı ispatlar. Şimdi $S$ tutarsız olsun. Bir çelişkinin türetimi, $S$'nin yalnızca sonlu sayıda $\sigma_1, \dots, \sigma_k$ aksiyomunu kullanır. İddia, aynı $\bot$ çelişkisinin $\sigma_1^N, \dots, \sigma_k^N$ ve $\nu(w_1), \dots, \nu(w_m)$ formüllerinden bir türetimini verir. $\sigma_i^N$ formülleri cümledir, bu yüzden $w_1$ yalnızca $\nu(w_1)$'de serbesttir. Yukarıdaki son kural gereğince, $\exists x\, \nu(x)$ cümlesinden $\bot$'u $\nu(w_1)$ varsayımı olmadan elde ederiz. Bunu $w_2, \dots, w_m$ için yineleriz. Böylece $\bot$'un $\sigma_1^N, \dots, \sigma_k^N$ ve $\exists x\, \nu(x)$ cümlelerinden bir türetimi vardır. Bunların hepsi $T$'nin teoremleridir, bu yüzden $T$ tutarsızdır.
:::

Teorem çoğunlukla öbür yönde kullanılır: $T$ tutarlıysa $S$ tutarlıdır. Bu, model varlığı teoreminden de çıkar (@thm:henk-model-existence): $T$'nin bir modelinde $\nu$'yü sağlayan elemanlar $S$'nin bir modelini oluşturur. Yukarıdaki ispat daha fazlasını verir: $S$'deki bir çelişkiden $T$'deki bir çelişkiyi hesaplar.

::: example ex:absm-infinity-independent (Sonsuzluk aksiyomu ispatlanamaz)
$T$, ZFC olsun; $S$ de sonsuzluk aksiyomunun yerine değillemesi konmuş ZFC olsun. $N = V_\omega$ olsun. ZFC, $V_\omega$'nın boş olmadığını ispatlar ve $S$'nin her $\sigma$ aksiyomu için $\sigma^{V_\omega}$ cümlesini ispatlar (@thm:zfc-hf-model). Demek ki ZFC tutarlıysa $S$ tutarlıdır. Böylece ZFC tutarsız olmadıkça, ZFC'nin öteki aksiyomları sonsuzluk aksiyomunu ispatlamaz.
:::

Bölüm 2'de $N$, inşa edilebilir evren $\mathbf{L}$'dir. Bu sınıf şu türdendir.

::: definition def:absm-inner-model (İç model)
ZF'nin her aksiyomu $N$'de doğru olacak şekilde, $\mathbf{Ord} \subseteq N$ koşulunu sağlayan geçişken bir $N$ sınıfına **iç model** (inner model) denir.
:::

“ZF'nin her aksiyomu $N$'de doğrudur” ifadesi burada bir şemadır. En küçük iç model, Kısım 2.5'in ispatladığı gibi, $\mathbf{L}$'dir ve en büyüğü $\mathbf{V}$'dir. İç modeller CH'nin değillemesi için kullanılamaz. $\mathbf{V} = \mathbf{L}$ ise $\mathbf{V}$ biricik iç modeldir ve CH onda doğrudur. CH'nin değillemesi için sayılabilir bir kümeyi genişleteceğiz.

::: check chk:absm-relativization
1. $\varphi^M$'yi şu $\varphi$ formülü için açık biçimde yazın: $\exists y\, \forall z\, (z \in y \leftrightarrow z \subseteq x)$. Önce $\subseteq$ işaretini açık biçimde yazın.
2. “Boş bir küme vardır” cümlesi $M = \{1, \{1\}\}$ kümesinde doğru mudur?
3. @thm:absm-relative-consistency teoreminin hangi varsayımı $N = \emptyset$ sınıfı için sağlanmaz? Görelileştirilmiş aksiyomlardan hangileri bu $N$ için doğrudur?
:::
