---
title: Toplamayla tam sayılar
source: content/F8-model-theory/04-quantifier-elimination/06-qelm-presburger.md
source_hash: "c160b4a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ grubunda bölemeyiz. $\exists x \, (a < 2x \wedge 3x < b)$'nin bir çözümü olup olmadığı sorusu şimdi bir eşitsizlikten fazlasına bağlıdır. Bu kısım tam sayılar için doğru dili bulur, niceleyicileri eler ve Presburger aritmetiği hakkında F2'nin ispatsız bıraktığı bir teoremi ispatlar.

## Bir aralıktaki bir kat

::: example ex:qelm-divisibility (İki sınır)
$a < 2x$ ve $3x < b$ koşullarını, ikisinde de $x$'in çarpanı $6$ olacak biçimde çarpın: $3a < 6x$ ve $6x < 2b$. $\mathbb{Q}$ üzerinde $6x$ sayısı keyfîdir, dolayısıyla bir çözüm ancak ve ancak $3a < 2b$ ise vardır. $\mathbb{Z}$ üzerinde $6x$ sayısı $6$'nın bir katıdır. Dolayısıyla bir çözüm, ancak ve ancak *$3a$ ile $2b$'nin kesin olarak arasında $6$'nın bir katı varsa* vardır. $a = 0$ ve $b = 1$ için $0$ ile $2$ arasında böyle bir kat yoktur. $a = 0$ ve $b = 4$ için bir tane vardır, $0$ ile $8$ arasındaki $6$ sayısı, ve $x = 1$ olur.

Böyle bir kat varsa $3a$'dan sonraki ilk altı sayı arasında da bir tane vardır. Dolayısıyla formül $\mathbb{Z}$ içinde şuna denktir:
$$ \bigvee_{r = 1}^{6} \bigl( 3a + r < 2b \; \wedge \; 6 \text{ şunu böler: } 3a + r \bigr) . $$
Niceleyici gitti, ama sonuç $6$ ile bölünebilmeyi kullanır.
:::

@fig:qelm-divisibility dört durumu karşılaştırır.

::: figure fig:qelm-divisibility {fig=f8-qelm-divisibility width=0.95}
$a$ ve $b$'nin dört seçimi için $6x$ sayılarının doğrusu. Kalın parça $3a$'dan $2b$'ye açık aralıktır ve çizgiler $6$'nın katlarıdır. İkinci ve üçüncü satırda aralık $6$'nın bir katını içerir. Birinci satırda aralık rasyonel sayılar içerir ama $6$'nın hiçbir katını içermez, son satırda ise boştur.
:::

Örnek, dile sabit sayılarla bölünebilmeyi eklememizi düşündürür. O olmadan eleme mümkün değildir (@exr:qelm-even).

## Dil ve aksiyomlar

$\mathcal{L}_{\mathbb{Z}} = \{+, <, 0, 1\} \cup \{D_n : n \geq 2\}$ olsun; burada $D_n$ bir tekli yüklemdir. $\mathbb{Z}$ içinde $D_n(x)$ formülü $n$'nin $x$'i böldüğü anlamına gelir. Bir $t$ terimi ve $n \in \mathbb{N}$ için $n$ tane $t$ teriminin toplamına $nt$, $n \cdot 1$'e de $n$ yazarız. $T_{\mathbb{Z}}$, şu aksiyomları olan teori olsun.

1. Yapı, doğrusal sıralaması olan bir değişmeli gruptur ve $x < y$ ise $x + z < y + z$ olur.
2. $0 < 1$'dir ve $0 < x < 1$ olan hiçbir $x$ yoktur.
3. Her $n \geq 2$ için: her $x$ için $x = ny$ ya da $x = ny + 1$ ya da ... ya da $x = ny + (n - 1)$ olan bir $y$ vardır.
4. Her $n \geq 2$ için: $D_n(x)$, ancak ve ancak $x = ny$ olan bir $y$ varsa geçerlidir.

Dilin eksi işareti için bir sembolü yoktur. Modeller grup olduğundan onlarda yine de $s - t$ yazarız ve formüller onsuz yazılabilir: $s - t < u$, $s < u + t$ demektir ve $D_n(s - t)$, $D_n(s + (n - 1) t)$ demektir.

3\. aksiyomda kalan tektir. $0 \leq r < r' < n$ ile $ny + r = ny' + r'$ ise $n(y - y') = r' - r > 0$ olur. Dolayısıyla $y - y' > 0$, buradan 2. aksiyom gereğince $y - y' \geq 1$ ve $n(y - y') \geq n > r' - r$ olur; bu bir çelişkidir. $x - y$ modelde $n$'nin bir katıysa $x \equiv y \pmod n$ yazarız. Her eleman $n$ modülünde $0, 1, \dots, n - 1$'den tam olarak birine, dolayısıyla $1, 2, \dots, n$'den de tam olarak birine denktir.

$\mathbb{Z}$ grubu $T_{\mathbb{Z}}$'nin bir modelidir, ama tek modeli değildir. Kompaktlık gereğince, bütün $n \cdot 1$'lerden büyük elemanları olan modeller vardır. Dolayısıyla her elemana $0$'dan sonlu sayıda adımda ulaşıldığını kullanmamalıyız.

## Lemma

Sonraki lemmada $x$ içeren her atomik formül $x$'i yalnızca bir kez içerir. $x$ içermeyen $t$ terimleri, tam sayı katsayılı $y$ değişkenlerinin ve bir tam sayının toplamlarıdır.

::: lemma lem:qelm-test-points (Sonlu sayıda test noktası)
$\varphi(x, y)$, $\wedge$ ve $\vee$ ile, şu biçimlerdeki formüllerden
$$ t < x, \qquad x < t, \qquad D_m(x + t), \qquad \neg D_m(x + t), $$
ve $x$ içermeyen formüllerden kurulmuş olsun. $B$, $t < x$ parçalarındaki $t$ terimlerinin kümesi olsun. $\Delta \geq 1$, geçen bütün $m$'lerin bir ortak katı olsun. $\varphi_{-\infty}$, her $t < x$ parçasının yerine $\bot$ ve her $x < t$ parçasının yerine $\neg \bot$ konmuş $\varphi$ olsun. O zaman $T_{\mathbb{Z}}$'nin her modelinde, $y$'nin bütün değerleri için
$$ \exists x \, \varphi(x, y) \iff \bigvee_{r = 1}^{\Delta} \varphi_{-\infty}(r, y) \; \vee \; \bigvee_{t \in B} \; \bigvee_{r = 1}^{\Delta} \varphi(t + r, y) . $$
:::

::: proof
*Soldan sağa.* $x$ bir çözüm olsun. $\varphi$ formülü yalnızca $\wedge$ ve $\vee$ ile kurulmuştur. Dolayısıyla dört türden parçaların $x$'te doğru olan her biri $x'$'nde de doğruysa, formül başka bir $x'$ elemanında da doğru kalır.

*Durum 1: bir $t \in B$'nin değeri $x$'in altındadır.* $t$, $x$'in altındaki değeri en büyük olan olsun. $t + r \equiv x \pmod \Delta$ olan bir $r \in \{1, \dots, \Delta\}$ seçin ve $x' = t + r$ olsun. $x' \leq x$ olduğunu iddia ediyoruz. Bir $w$ için $x - t = \Delta w + r$ olur. $w < 0$ ise $w \leq -1$ ve $x - t \leq r - \Delta \leq 0$ olur, oysa $x - t > 0$'dır. Demek ki $w \geq 0$ ve $x \geq t + r$ olur. Şimdi parçaları karşılaştırın. Bir $s \in B$ terimi için $s < x$ doğruysa $s \leq t < x'$ olur. $x < s$ doğruysa $x' \leq x < s$ olur. Her $m$, $\Delta$'yı böldüğünden bölünebilme parçalarının doğruluğu $x$ ve $x'$'nde aynıdır. Demek ki $\varphi(t + r, y)$ doğrudur.

*Durum 2: hiçbir $t \in B$'nin değeri $x$'in altında değildir.* O zaman bütün $t < x$ parçaları $x$'te yanlıştır. $r \equiv x \pmod \Delta$ olan bir $r \in \{1, \dots, \Delta\}$ seçin. O zaman $x$'te doğru olan her parça, yerine koymadan sonra $r$'de doğrudur. Demek ki $\varphi_{-\infty}(r, y)$ doğrudur.

*Sağdan sola.* $\varphi(t + r, y)$ doğruysa $t + r$ bir çözümdür. $\varphi_{-\infty}(r, y)$ doğru olsun. $u$, $0$'ın ve $t < x$ ile $x < t$ parçalarındaki bütün $t$'lerin değerlerinin en küçüğü olsun. $z = r - u + 1$ ve $x = r - \Delta z$ koyun. O zaman $z \geq 1$, dolayısıyla $x \leq r - z = u - 1$ olur. Demek ki $x$'te bütün $t < x$ parçaları yanlış ve bütün $x < t$ parçaları doğrudur. Bölünebilme parçalarının doğruluğu $x$ ve $r$'de aynıdır. Dolayısıyla $\varphi(x, y)$ ile $\varphi_{-\infty}(r, y)$'nin doğruluğu aynıdır ve $x$ bir çözümdür.
:::

Durum 1, @ex:qelm-divisibility örneğinin fikridir: bir çözüm, en büyük alt sınıra yakın oluncaya kadar $\Delta$ adımlarıyla aşağı taşınabilir. Standart olmayan bir modelde bu sonsuz sayıda adım gerektirebilir ve ispat, 3. aksiyomla oraya bir kerede sıçrar.

::: theorem thm:qelm-presburger (Toplamayla tam sayılar için eleme)
$T_{\mathbb{Z}}$ teorisinde $\mathcal{L}_{\mathbb{Z}}$ dilinde niceleyici eleme vardır ve niceleyicisiz formülleri bulan bir program vardır.
:::

::: proof
@lem:dfn-qe-one gereğince, $\psi$'nin literallerin bir tümel evetlemesi olduğu bir $\exists x \, \psi$ formülünden $\exists x$'i eleriz. $\psi$'yi lemmanın biçimine getiririz.

*Değillemeler.* $1$ en küçük pozitif eleman olduğundan $\neg (s < t)$, $t < s + 1$'e denktir. $s = t$ formülü $s < t + 1 \wedge t < s + 1$'e, $\neg (s = t)$ ise $s < t \vee t < s$'ye denktir. Bu adımdan sonra yalnızca $D_m(s)$ formüllerinin önünde bir değilleme bulunabilir.

*Bir katsayı.* $x$'li terimleri toplayın. $x$ içeren her atomik formülün biçimi şimdi, $k \geq 1$ bir tam sayı olmak üzere, $t < kx$, $kx < t$ ya da $D_m(kx + t)$'dir. Son biçim için $D_m(-s)$'nin $D_m(s)$'ye denk olduğunu kullanırız. $l$, bütün $k$'lerin en küçük ortak katı olsun. Bir sıralı grupta $j \geq 1$ için $s < t$, ancak ve ancak $js < jt$ ise geçerlidir. Aynı biçimde $D_m(s)$, ancak ve ancak $D_{jm}(js)$ ise geçerlidir, çünkü $js = jmz$ ise $s = mz$ olur. $j = l / k$ ile her formülün katsayısı $l$ olur.

*Katsayısız.* Şimdi $x$ yalnızca $lx$ içinde geçer. Dolayısıyla $\exists x \, \psi$, $\exists x \, (\psi' \wedge D_l(x))$'e denktir; burada $\psi'$'nde $lx$'in yerinde $x$ vardır. $l = 1$ için $D_l(x)$'i atın.

@lem:qelm-test-points, $\exists x$ içermeyen bir formül verir. Eksi işaretlerini yukarıdaki gibi kaldırın. Bütün adımlar sonlu yeniden yazımlardır, dolayısıyla bir program onları yapabilir.
:::

::: corollary cor:qelm-presburger-complete (Toplamayla tam sayıların teorisi)
$T_{\mathbb{Z}}$ tamdır, dolayısıyla sonuçları tam olarak $\mathcal{L}_{\mathbb{Z}}$'nin $\mathbb{Z}$ içinde doğru olan cümleleridir. $\mathcal{L}_{\mathbb{Z}}$'nin bir cümlesinin $\mathbb{Z}$ içinde doğru olup olmadığına karar veren bir program vardır.
:::

::: proof
$\mathfrak{G}$ bir model olsun. $\mathbb{Z}$'den $\mathfrak{G}$'ye $k \mapsto k \cdot 1$ dönüşümü $+$, $0$, $1$ ve $<$'yi korur. $n$, $k$'yi bölüyorsa $D_n(k \cdot 1)$ doğrudur. $0 < r < n$ ile $k = nq + r$ ise $k \cdot 1$'in kalanı $0$ değil $r$'dir, dolayısıyla $D_n(k \cdot 1)$ yanlıştır. Demek ki $\mathbb{Z}$ her modele gömülür ve @prop:qelm-complete gereğince $T_{\mathbb{Z}}$ tamdır. Niceleyicisiz bir cümle $k \cdot 1$ sayılarından söz eder ve bir program onun $\mathbb{Z}$ içindeki doğruluğunu hesaplar. İkinci iddia @rem:qelm-decision gereğince çıkar.
:::

## Tam sayıların tanımlanabilir kümeleri

::: proposition prop:qelm-integer-sets (Tam sayıların tanımlanabilir alt kümeleri)
Bir $X \subseteq \mathbb{Z}$ kümesine, bütün $x > N$ ve bütün $x < -N - p$ için $x \in X \iff x + p \in X$ olacak biçimde $N \geq 0$ ve $p \geq 1$ varsa *iki uçta periyodik* denir. $\mathbb{Z}$ içinde $\mathcal{L}_{\mathbb{Z}}$ dilinde parametrelerle tanımlanabilen kümeler, tam olarak iki uçta periyodik olan kümelerdir.
:::

::: proof
$\theta(x)$, $X$'i tanımlayan, parametreli niceleyicisiz bir formül olsun. Bölünebilme içermeyen bir atomik formülün doğruluk değeri, bir $N$ için, $x > N$ üzerinde ve $x < -N$ üzerinde sabittir. Bir $D_m(kx + b)$ atomik formülünün periyodu $m$'dir. Ortak bir $N$ alın ve $p$ bütün $m$'lerin çarpımı olsun. Tersine, iki uçta periyodik olan bir küme, sonlu bir kümenin, sonlu sayıda $\{x > N : x \equiv r \pmod p\}$ kümesinin ve sonlu sayıda $\{x < -N : x \equiv r \pmod p\}$ kümesinin birleşimidir. Bunların her biri tanımlanabilir.
:::

@fig:qelm-periodic böyle bir küme gösterir.

::: figure fig:qelm-periodic {fig=f8-qelm-periodic width=0.95}
$(x < -3 \wedge D_3(x)) \vee x = -2 \vee x = 1 \vee x = 2 \vee (5 < x \wedge \neg D_2(x))$ olan $x$ tam sayılarının kümesi, $-18$'den $18$'e kadar çizilmiş. İki yanda da periyodu $6$'dır, örüntüler farklıdır ve ortada örüntü yoktur. Resim sonsuz doğrunun bir parçasını gösterir.
:::

Kareler tanımlanabilir değildir, çünkü aralarındaki uzaklıklar büyür.

::: example ex:qelm-integers-without-names (Eleme olmadan model tam)
$D_n$ yüklemlerini atın ve $(\mathbb{Z}, +, <, 0, 1)$ yapısının $T$ teorisini alın. $D_n(x)$ formülü $\exists y \, (x = ny)$'ye denktir. 3. aksiyom ve kalanın tekliği gereğince değillemesi $\exists y \, (x = ny + 1 \vee \dots \vee x = ny + (n - 1))$'e denktir. İkisi de varlıksaldır. $T_{\mathbb{Z}}$ teorisinde niceleyici eleme vardır, dolayısıyla bu teori model tamdır ve @prop:qelm-drop-names gereğince $T$ model tamdır. Ama $T$'de niceleyici eleme yoktur, çünkü çift sayıların niceleyicisiz bir tanımı yoktur (@exr:qelm-even).
:::

## Presburger aritmetiği

F2, $\{0, S, +, <\}$ dilinde $\mathsf{Pr}$ Presburger aritmetiğini, doğal sayılar için aksiyomlarla ve bütün formüller için tümevarımla tanımladı (@def:pa-presburger). $\mathsf{Pr}$'nin tam olduğunu ispatsız ifade etti. Şimdi bunu ispatlayabiliriz. Fikir, $\mathsf{Pr}$'nin her modelinin $T_{\mathbb{Z}}$'nin bir modelinin negatif olmayan parçası olmasıdır.

::: corollary cor:qelm-pr-complete (Presburger aritmetiği tamdır)
$\mathsf{Pr}$ tamdır. Bir program, $\{0, S, +, <\}$'nin hangi cümlelerinin $\mathbb{N}$ içinde doğru olduğuna karar verir.
:::

::: proof
$\mathfrak{N}$, $\mathsf{Pr}$'nin bir modeli olsun. F2, @def:pa-presburger tanımından sonra, toplama yasalarının, sıralama yasalarının ve her standart sayıya bölmenin $\mathfrak{N}$'de geçerli olduğunu gösterir. Dolayısıyla $+$ değişmelidir, birleşmelidir ve $0$ etkisiz elemandır; $x + z = y + z$ ise $x = y$ olur; sıralama en küçük elemanı $0$ olan bir doğrusal sıralamadır ve $x < y$, ancak ve ancak $x + z = y$ olan bir $z \neq 0$ varsa geçerlidir. Ayrıca $S(x) = x + S(0)$'dır ve $S(0)$, $0$'ın üstündeki en küçük elemandır.

*Grup.* $N^2$ içindeki ikililer üzerinde $(a, b) \sim (a', b')$, $a + b' = a' + b$ demek olsun. Sınıflar, $\mathbb{Z}$'nin $\mathbb{N}$'den kurulduğu gibi, $(a, b) + (a', b') = (a + a', b + b')$ ile bir $G$ değişmeli grubu oluşturur. $(a, b)$'nin sınıfı $a - b$ ile yazılır ve $a \in N$, $a - 0$ ile özdeşleştirilir. $a - b < a' - b'$, $a + b' < a' + b$ demek olsun. Bu, toplamı koruyan bir doğrusal sıralamadır. Bir $a - b \geq 0$ elemanı için $b \leq a$, dolayısıyla $a = b + z$ ve $a - b = z \in N$ olur. Demek ki $N$, $G$'nin $\geq 0$ olan elemanlarının kümesidir. $1 = S(0)$ ile 2. aksiyom doğrudur. 3. aksiyom için $\mathfrak{N}$'de $a + (n - 1) b$'yi $n$'ye bölün: $0 \leq r < n$ ile $nq + r$ olur. O zaman $a - b = n (q - b) + r$ olur. $D_n$'yi 4. aksiyomla tanımlayın. Demek ki $G$, $T_{\mathbb{Z}}$'nin bir modelidir.

*Cümleler.* $\{0, S, +, <\}$'nin bir $\varphi$ formülü için $\varphi^+$, $S(t)$ yerine $t + 1$ konmuş olan ve her $\exists y$ ya da $\forall y$ niceleyicisinin yalnızca $y \geq 0$ olanlar üzerinde dolaştığı $\mathcal{L}_{\mathbb{Z}}$ formülü olsun. $\varphi$ üzerinde tümevarımla, $N$ içindeki bir $a$ sıralısı için $\mathfrak{N} \models \varphi(a)$, ancak ve ancak $G \models \varphi^+(a)$ ise geçerlidir. Bir $\sigma$ cümlesi ve grubu $\mathbb{Z}$ olan $\mathbb{N}$ modeli için şunu elde ederiz: $\mathbb{N} \models \sigma$, ancak ve ancak $\mathbb{Z} \models \sigma^+$ ise geçerlidir. @cor:qelm-presburger-complete gereğince $G$ ve $\mathbb{Z}$ aynı cümleleri sağlar. Dolayısıyla $\mathfrak{N} \models \sigma$, ancak ve ancak $\mathbb{N} \models \sigma$ ise geçerlidir. Demek ki $\mathsf{Pr}$ tamdır ve $\sigma^+$ için program $\sigma$'ya karar verir.
:::

Bu, @thm:pa-presburger-complete teoremini ispatlar. İspat, F2'nin @prop:dfn-presburger-periodic önermesinde kullandığı elemeyi de verir. F2'de $x \equiv_m y$ denklikleri dile aittir. $\varphi^+$ içinde $s \equiv_m t$ yerine $D_m(s + (m - 1) t)$, önceki gibi $S(t)$ yerine $t + 1$ yazarız. O dilin bir $\varphi$ formülü için $\varphi^+$, $T_{\mathbb{Z}}$ modülünde $\mathcal{L}_{\mathbb{Z}}$'nin niceleyicisiz bir $\theta$ formülüne denktir. $\theta$'nın terimlerinde eksi işareti yoktur, dolayısıyla $N$'nin elemanlarındaki değerleri $N$ içindedir ve $D_m(t)$, $t \equiv_m 0$ der. Demek ki $\theta$, $\mathsf{Pr}$'nin her modelinde $\varphi$'ye denk olan, F2'nin niceleyicisiz bir formülüdür.

::: check chk:qelm-presburger

1. $a = 5$ için $\exists x \, (a < 2x \wedge 3x < b)$'nin $\mathbb{Z}$ içinde doğru olduğu en küçük $b$ tam sayısını bulun.
2. @lem:qelm-test-points lemmasını $\exists x \, (x < y \wedge D_2(x))$'e uygulayın. $B$ nedir ve sonuç nedir?
3. Sözlük sıralaması ve $1 = (0, 1)$ ile $\mathbb{Z}^2$ grubunu alın. 1-3 numaralı aksiyomlardan hangileri doğrudur? $\mathbb{Q} \times \mathbb{Z}$ için ne değişir?
:::
