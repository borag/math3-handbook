---
title: Boole değerleriyle aksiyomlar
source: content/F9-forcing/12-forcing-proof-assistant/05-fpax-bvm-zfc.md
source_hash: "c99b380a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sigma$ ve $\tau$, @ex:fpax-membership içindeki adlar olsun. $x \ne \sigma$ olan bütün $x \in \tau$ elemanlarının kümesi nedir? $a$ dünyasında bu küme $\{\emptyset\}$, $b$ dünyasında ise $\{1\}$ kümesidir. Tek bir ad her iki kümenin de yerine geçmelidir. $\tau$'nun her girdisini tutar ve değerini küçültürüz. $(\emptyset, 1)$ girdisi $1 \wedge \lVert \emptyset \ne \sigma \rVert = a$ değerini, $(\check{1}, b)$ girdisi ise $b \wedge \lVert \check{1} \ne \sigma \rVert = b \wedge b = b$ değerini alır. Ad $\{(\emptyset, a), (\check{1}, b)\}$ olur ve her iki dünyada da doğrudur. Bu kısım, böyle adlarla ZFC'nin her aksiyomunun değerinin $1$ olduğunu gösterir. Önce $1$ değerinin ne işe yaradığını gösteririz.

## Türetimler değerleri korur

::: theorem thm:fpax-boolean-soundness (Boole değerleriyle sağlamlık)
$\Gamma$ bir formüller kümesi olsun ve Kısım 12.3'teki kurallarla $\Gamma \vdash \varphi$ olsun. Her serbest değişkenin yerine bir $\mathbb{B}$-adı koyun. $z \in \mathbb{B}$ her $\psi \in \Gamma$ için $z \le \lVert \psi \rVert$ koşulunu sağlıyorsa $z \le \lVert \varphi \rVert$ olur. Özel olarak, her $\psi \in \Gamma$ formülünün değeri $1$ ise $\varphi$'nin değeri $1$'dir.
:::

::: proof
Türetim üzerinde tümevarımı, bütün $z$'ler ve bütün ad seçimleri için aynı anda, her kurala bir durum ayırarak kullanırız.

*ax.* $\varphi$ formülü $\Gamma$'nın içindedir.

*impI.* $z \wedge \lVert \varphi \rVert$ elemanı $\Gamma, \varphi$ içindeki bütün formüllerin değerlerinin altındadır, bu yüzden $\lVert \psi \rVert$ değerinin de altındadır. Şimdi @eq:fpax-implies bağıntısını kullanın.

*impE.* $z \le (\lVert \varphi \rVert \Rightarrow \lVert \psi \rVert)$ ve $z \le \lVert \varphi \rVert$ bağıntılarından $z = z \wedge \lVert \varphi \rVert \le \lVert \psi \rVert$ elde ederiz.

*raa.* $z \wedge \neg \lVert \varphi \rVert$ elemanı $\Gamma, \neg \varphi$ içindeki bütün formüllerin değerlerinin altındadır. Bu yüzden $\lVert \bot \rVert = 0$ değerinin de altındadır. Dolayısıyla $z \le \lVert \varphi \rVert$ olur.

*allI.* $\tau$ herhangi bir ad olsun ve onu yeni $x$ değişkeninin yerine koyun. $\Gamma$'nın formülleri $x$'i içermez, bu yüzden değerleri aynı kalır. Tümevarım hipotezi $z \le \lVert \varphi(\tau) \rVert$ verir. Bu yüzden $z$, bütün $\tau$'lar üzerinden alınan infimumun altındadır.

*allE.* $\lVert \forall x\, \varphi(x) \rVert$ infimumu $\lVert \varphi(\tau) \rVert$ değerinin altındadır; burada $\tau$, $y$ değişkenindeki addır.

*eqI.* Bu, @prop:fpax-bvm-equality önermesinin 1 numaralı maddesidir.

*eqE.* $\sigma$ ve $\tau$, $x$ ve $y$'deki adlar olsun. O zaman önermenin 6 numaralı maddesi gereğince $z \le \lVert \sigma = \tau \rVert \wedge \lVert \varphi(\sigma) \rVert \le \lVert \varphi(\tau) \rVert$ olur.
:::

İspat yalnızca eşitliğin yasalarını kullanır, adların hiçbir özelliğini kullanmaz. Çözümlerdeki Lean metni, @chk:fpax-syntax sorularının cevabında, teoremi bu genel biçimde, aynı sekiz durumla içerir.

ZFC'de adlar bir sınıf oluşturur ve tek bir $\varphi \mapsto \lVert \varphi \rVert$ fonksiyonu yoktur. Bu yüzden teorem bir şemadır: yazdığınız her türetim için ZFC iddiayı ispatlar. Tip teorisinde adlar bir sonraki evrende bir *tip* oluşturur ve bütün formüller için tek bir teorem vardır.

::: corollary cor:fpax-independence (Boole değerleriyle bağımsızlık)
$\varphi$ kümeler teorisinin bir cümlesi olsun. ZFC'nin şunu ispatladığını varsayalım: öyle bir $\mathbb{B}$ tam Boole cebiri vardır ki $\lVert \varphi \rVert \ne 1$ bağıntısı $\mathbf{V}^{\mathbb{B}}$ içinde geçerlidir. ZFC tutarlıysa ZFC $\varphi$'yi ispatlamaz.
:::

::: proof
$\varphi$'nin ZFC'den bir türetimi olduğunu varsayalım. Bu türetim sonlu sayıda aksiyom kullanır. ZFC içinde akıl yürütelim. Varsayım gereğince $\lVert \varphi \rVert \ne 1$ olan bir $\mathbb{B}$ vardır. Aşağıdaki @thm:fpax-bvm-zfc gereğince bu sonlu sayıdaki aksiyomun her birinin değeri $1$'dir. @thm:fpax-boolean-soundness gereğince $\lVert \varphi \rVert = 1$ olur. Böylece ZFC bir çelişki ispatlar.
:::

@thm:fnam-consistency içinde sonlu bir aksiyom listesi için bir sayılabilir geçişken model $M$ elde edilir ve yansımaya, çöküşe ve bir jenerik filtreye ihtiyaç duyarız. Burada hiçbir model geçmez, ZFC'nin sonlu bir parçasının modeli bile. Bunun bedeli, bir önermenin artık “doğru” olmamasıdır. Yalnızca bir değeri vardır.

## Kanonik adlar

Bir $x$ kümesi için $\check{x} = \{(\check{y}, 1) : y \in x\}$ olsun. Bu adlar $\mathbf{V}$'nin kümelerini $\mathbf{V}^{\mathbb{B}}$ içine taşır.

::: lemma lem:fpax-check (Kanonik adların değerleri)
$\varphi(x_1, \dots, x_n)$ bir $\Delta_0$ formülü, $x_1, \dots, x_n$ de kümeler olsun. $\varphi(x_1, \dots, x_n)$ doğruysa $\lVert \varphi(\check{x}_1, \dots, \check{x}_n) \rVert = 1$ olur. Yanlışsa değer $0$'dır.
:::

::: proof
$x = y$ için, büyük olan rank üzerinde tümevarım kullanırız. $z \in x$ olsun. $\check{z} \in \check{y}$ formülünün değeri, $\lVert \check{z} = \check{w} \rVert$ değerlerinin $w \in y$ üzerinden alınan supremumudur. Tümevarım hipotezi gereğince bunlar $0$ ya da $1$'dir ve ancak ve ancak $w = z$ ise $1$'dir. Bu yüzden $\check{x} \subseteq \check{y}$ formülünün değeri $x \subseteq y$ ise $1$, değilse $0$'dır. Bu, iddiayı önce $x = y$ için, sonra $x \in y$ için verir. $0$ ve $1$ elemanları $\Rightarrow$ altında kapalıdır ve $\forall u \in \check{x}$ niceleyicisi, @lem:fpax-bounded gereğince, $u \in x$ olmak üzere $\check{u}$ adları üzerinden alınan bir infimumdur.
:::

## Her aksiyomun değeri 1'dir

::: theorem thm:fpax-bvm-zfc (Boole değerli modelde ZFC)
ZFC'nin her $\varphi$ aksiyomu için ZFC şunu ispatlar: $\lVert \varphi \rVert = 1$ eşitliği, $0 \ne 1$ olan her $\mathbb{B}$ tam Boole cebiri için $\mathbf{V}^{\mathbb{B}}$ içinde geçerlidir.
:::

Bu bir şemadır: her aksiyom için bir teorem. “$\psi(x)$ olan bir $x$ vardır” önermesinin değerinin $1$ olduğunu göstermek için $\lVert \psi(\rho) \rVert = 1$ olan bir $\rho$ adı bulmak yeter. “$\varphi$ ise $\psi$” için $\lVert \varphi \rVert \le \lVert \psi \rVert$ olduğunu gösteririz. @thm:fpax-boolean-soundness gereğince, gösterdiklerimizin mantıksal sonuçlarını kullanabiliriz. İlk okumada ayırma, kuvvet kümesi ve yerine koyma aksiyomlarını okuyun.

::: proof
*Genişleme.* $\sigma, \tau$ adlar olsun ve $c = \lVert \forall x\, (x \in \sigma \leftrightarrow x \in \tau) \rVert$ olsun. $(\pi, a) \in \sigma$ için $c \wedge a \le c \wedge \lVert \pi \in \sigma \rVert \le \lVert \pi \in \tau \rVert$ olur. Bu yüzden $c \le \lVert \sigma \subseteq \tau \rVert$ ve aynı yolla $c \le \lVert \tau \subseteq \sigma \rVert$ olur. Dolayısıyla $c \le \lVert \sigma = \tau \rVert$ olur.

*Çiftleme.* $\rho = \{(\sigma, 1), (\tau, 1)\}$ olsun. O zaman $\lVert \xi \in \rho \rVert = \lVert \xi = \sigma \rVert \vee \lVert \xi = \tau \rVert$ eşitliği her $\xi$ adı için geçerlidir.

*Ayırma.* $\sigma$ bir ad, $\varphi(x)$ de içinde adlar bulunabilen bir formül olsun. Şu adı alalım:
$$ \rho = \{(\pi, a \wedge \lVert \varphi(\pi) \rVert) : (\pi, a) \in \sigma\} . $$ {#eq:fpax-separation}
Bu, $\mathbf{V}$'deki yerine koyma aksiyomu gereğince bir kümedir. Her $\xi$ adı için @prop:fpax-bvm-equality önermesinin 6 numaralı maddesi $\lVert \xi = \pi \rVert \wedge \lVert \varphi(\pi) \rVert = \lVert \xi = \pi \rVert \wedge \lVert \varphi(\xi) \rVert$ eşitliğini verir. Bu yüzden $\lVert \xi \in \rho \rVert$, $a \wedge \lVert \xi = \pi \rVert \wedge \lVert \varphi(\xi) \rVert$ değerlerinin supremumudur ve bu da, aksiyomun söylediği gibi, $\lVert \xi \in \sigma \rVert \wedge \lVert \varphi(\xi) \rVert$ değeridir.

*Birleşim.* Ad $\{(\rho, a \wedge b) : (\pi, a) \in \sigma,\ (\rho, b) \in \pi\}$ kümesidir. Hesap @exr:fpax-union alıştırmasındadır.

*Kuvvet kümesi.* $\sigma$ bir ad olsun ve $D = \operatorname{dom}(\sigma)$ olsun. Fikir şudur: $\sigma$'nın bir alt kümesi için, her $\pi \in D$ adını hangi değerle içerdiğini bilmek yeter. Her $\chi: D \to \mathbb{B}$ fonksiyonunun kendisi bir addır, yani $(\pi, \chi(\pi))$ ikililerinin kümesidir. $\Pi$, bütün bu $\chi$'ler için $(\chi, 1)$ ikililerinin kümesi olsun. Bir $\tau$ adı için $\chi_\tau(\pi) = \lVert \pi \in \tau \rVert$ olsun. $c = \lVert \tau \subseteq \sigma \rVert$ değerinin $\lVert \tau = \chi_\tau \rVert$ değerinin altında olduğunu iddia ediyoruz. Girdilerinin seçimi gereğince $\lVert \chi_\tau \subseteq \tau \rVert = 1$ olur. Öbür yön için $(\xi, b) \in \tau$ olsun. O zaman $c \wedge b$, $\xi \in \sigma$ ve $\xi \in \tau$ formüllerinin değerlerinin altındadır. Dolayısıyla şunun da altındadır:
$$ \bigvee_{\pi \in D} \lVert \xi = \pi \rVert \wedge \lVert \xi \in \tau \rVert \le \bigvee_{\pi \in D} \lVert \xi = \pi \rVert \wedge \lVert \pi \in \tau \rVert = \lVert \xi \in \chi_\tau \rVert . $$
Bu yüzden $c \le \lVert \tau \subseteq \chi_\tau \rVert$ olur ve iddia geçerlidir. $(\chi_\tau, 1) \in \Pi$ olduğundan $\lVert \tau \subseteq \sigma \rVert \le \lVert \tau \in \Pi \rVert$ elde ederiz. Böylece $\Pi$, $\sigma$'nın bütün alt kümelerini $1$ değeriyle içerir ve ayırma, elemanları tam olarak bu alt kümeler olan kümeyi verir.

*Sonsuzluk.* “$x$ kümesi tümevarımsaldır” (@def:zfc-inductive) önermesi yalnızca sınırlı niceleyicilerle yazılabilir. @lem:fpax-check gereğince $\check{\omega}$, $1$ değeriyle tümevarımsaldır.

*Yerine koyma.* Daha fazlasını gösteririz. Bir $\sigma$ adı ve bir $\varphi(x, y)$ formülü için şunu sağlayan bir $\kappa$ adı vardır:
$$ \lVert \forall x \in \sigma\, \bigl( \exists y\, \varphi(x, y) \to \exists y \in \kappa\ \varphi(x, y) \bigr) \rVert = 1 . $$
$\pi \in \operatorname{dom}(\sigma)$ olsun. Bütün $\tau$ adları için $\lVert \varphi(\pi, \tau) \rVert$ değerleri, $\mathbb{B}$'nin bir $S_\pi$ alt kümesini oluşturur. Her $v \in S_\pi$ için, düzeyi $\alpha(\pi, v)$ olan bir adın bu değeri verdiği bir en küçük $\alpha(\pi, v)$ ordinali vardır. $\mathbf{V}$'deki yerine koyma aksiyomu gereğince $\alpha(\pi, v)$ ordinalleri bir küme oluşturur. $\alpha^*$ bunların hepsinin üstünde bir ordinal olsun. Düzeyi en çok $\alpha^*$ olan adlar, düzey üzerinde özyineleme gereğince, bir küme oluşturur. $\kappa$, böyle bir $\tau$ ile kurulan bütün $(\tau, 1)$ ikililerinin kümesi olsun. O zaman $S_\pi$ içindeki bütün değerler $\operatorname{dom}(\kappa)$ içindeki adlar için ortaya çıkar. Bu yüzden $\exists y\, \varphi(\pi, y)$ ve $\exists y \in \kappa\ \varphi(\pi, y)$, @lem:fpax-bounded gereğince, aynı $\bigvee S_\pi$ değerini alır ve iddia bundan çıkar. $\varphi$, $\sigma$ üzerinde bir fonksiyon ise değerlerinin kümesi $\kappa$'nın bir alt kümesidir ve ayırma bu kümeyi verir.

*Temel.* $c$'nin, “$\sigma$'nın bir elemanı vardır ve $\sigma$'nın hiçbir elemanı $\sigma$'dan ayrık değildir” önermesinin sıfırdan farklı bir değeri olduğunu varsayalım. $c \wedge \lVert \pi \in \sigma \rVert \ne 0$ olan $\pi$ adları arasında düzeyi en küçük olan bir ad vardır. $\pi$'nin $\sigma$ içindeki bir elemanı, aynı özelliği taşıyan daha küçük düzeyli bir ad verirdi. Ayrıntılar @exr:fpax-foundation alıştırmasındadır.

*Seçim.* $\sigma$ bir ad olsun. $\mathbf{V}$'deki seçim aksiyomu gereğince bir $\lambda$ ordinali ve $\lambda$'dan $\operatorname{dom}(\sigma)$ kümesine örten bir $h$ fonksiyonu vardır; $\sigma$ boşsa yapılacak bir şey yoktur. $\pi, \rho$ adları için $\operatorname{op}(\pi, \rho)$, çiftlemenin üç kez uygulanmasıyla kurulan sıralı ikilinin adı olsun. $f = \{(\operatorname{op}(\check{\alpha}, h(\alpha)), 1) : \alpha < \lambda\}$ olsun. O zaman $f$, $1$ değeriyle $\check{\lambda}$ üzerinde bir fonksiyondur. Gerçekten de @lem:fpax-check gereğince $\lVert \check{\alpha} = \check{\beta} \rVert = 0$ eşitliği $\alpha \ne \beta$ için geçerlidir. Her $\pi \in \operatorname{dom}(\sigma)$ bir $h(\alpha)$'dır, bu yüzden $1$ değeriyle $f$'nin görüntü kümesindedir. Aynı lemma gereğince $\check{\lambda}$, $1$ değeriyle bir ordinaldir. Bu yüzden “her küme, bir ordinalin bir fonksiyon altındaki görüntüsünün içindedir” cümlesinin değeri $1$'dir. Bu cümle, yukarıdaki aksiyomlarla birlikte seçim aksiyomunu gerektirir: $x$ boş olmayan kümelerin bir kümesi olsun ve $f$, bir ordinali $\bigcup x$ kümesini kapsayan bir kümeye götürsün. O zaman her $y \in x$ içinde, $f(\alpha) \in y$ olan en küçük $\alpha$ için $f(\alpha)$ elemanını seçin.
:::

::: example ex:fpax-separation (Ayırmayla oluşturulan bir kümenin adı)
Bu kısmın başında, $x \ne \sigma$ olan bütün $x \in \tau$ elemanlarının kümesi için $\rho = \{(\emptyset, a), (\check{1}, b)\}$ adını bulduk. Bu, @eq:fpax-separation ile verilen addır. Bir deneme olarak $\lVert \sigma \in \rho \rVert = (a \wedge \lVert \sigma = \emptyset \rVert) \vee (b \wedge \lVert \sigma = \check{1} \rVert) = (a \wedge b) \vee (b \wedge a) = 0$ değerini hesaplayın. Ama $\sigma \in \tau$ formülünün değeri $b$'dir. $x \ne \sigma$ formülü $\sigma$'yı çıkarmıştır.
:::

## Her zaman bir tanık var mıdır?

Bir supremum, elemanlarının her birinden büyük olabilir. Bu yüzden $\lVert \exists x\, \varphi(x) \rVert = 1$ eşitliği, bir $\tau$ adı için $\lVert \varphi(\tau) \rVert = 1$ olduğunu hemen söylemez. Bütün adlar birlikte alındığında bu doğrudur.

::: lemma lem:fpax-maximum (Maksimum ilkesi)
İçinde adlar bulunabilen her $\varphi(x)$ formülü için $\lVert \varphi(\tau) \rVert = \lVert \exists x\, \varphi(x) \rVert$ olan bir $\mathbb{B}$-adı $\tau$ vardır.
:::

Fikir, supremumu ayrık parçalara bölmek, her parça için iyi bir ad almak ve adları birbirine yapıştırmaktır. İspat @exr:fpax-maximum alıştırmasındadır ve $\mathbf{V}$'deki seçim aksiyomunu kullanır. Bu lemmaya ZFC için de CH için de ihtiyacımız yoktur. Kısım 5.7'de aynı ilke $\Vdash$ bağıntısı için yer alır.

::: check chk:fpax-bvm-zfc
1. Kalkülüsün hangi kuralı $\lVert \neg \neg \varphi \rVert = \lVert \varphi \rVert$ olmasını kullanır? Bu yasanın geçerli olmadığı bir cebir için ne kaybedilirdi?
2. $\sigma = \{(\emptyset, a)\}$ olsun. $\{0, a, b, 1\}$ cebiri üzerinde dört $\chi: \operatorname{dom}(\sigma) \to \mathbb{B}$ adını listeleyin. Bunların hangileri için $\lVert \chi \subseteq \sigma \rVert = 1$ olur?
3. Yerine koyma aksiyomunun ispatında neden bir ad değil de en küçük ordinali alıyoruz?
4. Bir öğrenci şöyle diyor: “@cor:fpax-independence ZFC'nin tutarlı olduğunu ispatlar, çünkü $\lVert \bot \rVert = 0 \ne 1$.” Yanlış olan nedir?
:::
