---
title: Çözümler
source: content/F2-logic/07-first-order-completeness/solutions.md
source_hash: "71870826"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi kontrol edin

::: answer chk:henk-statement
1. $\forall x \, P(x)$ cümlesinin bir modelinde her eleman $P$ içindedir, bu yüzden $\exists x \, \neg P(x)$ yanlıştır. Teorinin modeli yoktur, bu yüzden (B) biçimi gereğince teori tutarlı değildir.
2. $T$, $\forall x \, \forall y \, (x = y)$ cümlesini türetemez: sağlamlık gereğince bu cümle iki elemanlı modelde doğru olurdu. $T$'nin değillemeyi türetip türetmediği $T$'ye bağlıdır. $\{\exists x \, \exists y \, \neg (x = y)\}$ teorisi onu türetir, bir elemanlı bir modeli olan teori türetmez.
3. Adım 4. Teorinin tanıksız kurulmuş maksimal tutarlı bir genişlemesi, $\exists x \, P(x)$ cümlesini ve her kapalı $t$ terimi için $\neg P(t)$ cümlesini içerir. Onun terim modeli $P$'yi boş yapar, bu yüzden $\exists x \, P(x)$ o modelde yanlıştır.
:::

::: answer chk:henk-witnesses
1. $\exists x \, (x = c_{\exists x \, P(x)})$ cümlesi $\mathcal{L}_1$ içindedir ve $\mathcal{L}_0$ içinde değildir, bu yüzden tanığı $\mathcal{L}_2$ içindedir. $\exists x \, \exists y \, \neg (x = y)$ cümlesi $\mathcal{L}_0$ içindedir, bu yüzden tanığı $\mathcal{L}_1$ içindedir.
2. $S$ tutarlıdır, çünkü $c = 0$ ve $P = \{1\}$ olan $\{0, 1\}$ bir modeldir. $\exists x \, P(x) \to P(c)$ aksiyomuyla ${\to}\mathrm{E}$, $P(c)$ verir ve bu, $\neg P(c)$ ile birlikte $\bot$ verir.
3. İspat $c$ yerine $y$ koyar ve sonra $\varphi[y/x]$ formülünden $\varphi$ formülüne dönmek için $x$ terimiyle ${\forall}\mathrm{E}$ kullanır. $y$, $\varphi$ içinde bağlı olarak bulunuyorsa, örneğin $\exists y \, \neg (x = y)$ içinde, $\varphi[y/x]$ formülü $y$'yi yakalar: $\exists y \, \neg (y = y)$ olurdu ve $y$, $x$ için yerine konabilir değildir.
:::

::: answer chk:henk-maximal
1. Evet. $\neg (a = b) \in T^{*}$ ve simetri $T^{*} \vdash \neg (b = a)$ verir, bu yüzden ${\exists}\mathrm{I}$, $\exists x \, \neg (x = a)$ cümlesini verir. Bu cümle madde 1 gereğince $T^{*}$ içindedir. $t = b$ terimi için $\neg (b = a) \in T^{*}$ olur.
2. Madde 3 gereğince $\sigma \in T^{*}$ ya da $\neg \sigma \in T^{*}$. İki durumda da madde 5, $\sigma \vee \neg \sigma \in T^{*}$ verir.
3. Sağdan sola yön. Bu yön madde 7'yi soldan sağa kullanır ve bunun için tanık gerekir.
:::

::: answer chk:henk-term-model
1. $10 - 1 = 9$ sayısı $3$'e bölünebilir, bu yüzden $f^{10}(c) \in [f(c)]$.
2. Sonsuz çok. Sınıflar $n \geq 0$ için $\{f^n(c), f^n(d)\}$ kümeleridir. Bunlar farklıdır, çünkü $c = d = 0$ ve $f$ dönüşümü $n \mapsto n + 1$ olan $\mathbb{N}$, $T$'nin bir modelidir ve bu modelde $f^n(c)$ teriminin değeri $n$'dir.
3. $f^{\mathfrak{B}}$, her sınıfta tanımlı olmalıdır, $S$'nin hiçbir teriminin değer vermediği yerlerde de. $\{c, f\}$ içinde derinliği $d$ olan $S$ için $v = f^d(c)$ terimi $S$ içindedir ve $f(v)$ değildir, bu yüzden $f^{\mathfrak{B}}([v])$ için bir değer gerekir. $\star$ ile bunun hangi sınıf olduğuna karar vermemiz gerekmez.
:::

::: answer chk:henk-completeness
1. Madde 1, 3 ve 7 ile @prop:fnd-quantifier-negation önermesinin 1. maddesi.
2. $\mathcal{L}^{+}$ dilinin tanıklarından, örneğin her dilin bir cümlesi olan $\exists x \, (x = x)$ cümlesinin tanığından.
3. $\sigma$ geçerli olmasaydı $\neg \sigma$ bir modele sahip olurdu, bu yüzden @cor:fnd-consistent-if-model gereğince $\{\neg \sigma\}$ tutarlı olurdu. @cor:henk-countable-model gereğince sayılabilir bir modeli olurdu ve bu modelde $\sigma$ yanlış olurdu.
:::

::: answer chk:henk-consequences
1. Sonsuz çok dizgi $\forall$ ile başlar, bu yüzden program, çoğu türetim gibi başka bir sembolle başlayan bir dizgiye hiç ulaşamazdı. Uzunluğa göre sıralamada her dizginin öncesinde sonlu sayıda dizgi vardır.
2. Geçerlidir: bir evren boş değildir, bu yüzden $\exists x \, (x = x)$ her yapıda doğrudur ve koşullu önerme de öyledir. @prop:henk-listable gereğince program onu yazdırır.
3. Programı $T$'nin sonuçları için çalıştırın ve $\sigma$ ya da $\neg \sigma$ yazdırana kadar bekleyin. Biri gelir, çünkü $T$, $\sigma$'ya karar verir. $\sigma$ için evet, $\neg \sigma$ için hayır cevabını verin. Cevap doğrudur, çünkü tutarlı bir $T$ ikisini birden türetmez.
:::

## Alıştırmalar

::: solution exr:henk-closed-terms
1. Derinliği en çok $1$ olanlar: $c$ ve $f(c)$. Derinliği en çok $2$ olanlar: üç terim.
2. Derinliği en çok $1$ olanlar: $a$, $b$, $g(a, a)$, $g(a, b)$, $g(b, a)$ ve $g(b, b)$. Derinliği en çok $2$ olanlar: $2 + 6^2 = 38$ terim.
3. Dilde sabit sembolü yoktur, bu yüzden kapalı terimi yoktur. $\exists x \, P(x)$ cümlesi $\mathcal{L}_0$ içindedir ve $\mathcal{L}_1$ içinde bir $c$ tanığı alır. $\mathcal{L}_1$ dilinin kapalı terimleri, $n \geq 0$ için $f^n(d)$ terimleridir; burada $d$, $\mathcal{L}_1$ dilinin tanıklarından herhangi biridir; $\mathcal{L}$ dilinin her $\exists$ cümlesi için bir tanık vardır.
:::

::: solution exr:henk-two-constants
Kongrüans gereğince her $n$ için $T \vdash f^{n + 1}(a) = f^n(b)$. Sınıflar $\{a\}$ ve $n \geq 0$ için $\{f^n(b), f^{n + 1}(a)\}$ kümeleridir ve $f^{\mathfrak{A}_T}$, $[a]$'yı $[b]$'ye, $[f^n(b)]$'yi $[f^{n + 1}(b)]$'ye gönderir. Sınıflar farklıdır: $a = 0$, $b = 1$ ve $f$ dönüşümü $n \mapsto n + 1$ olan $\mathbb{N}$, $T$'nin bir modelidir ve bu modelde $a$'nın değeri $0$, $f^n(b)$'nin değeri $n + 1$'dir. Aynı model $T \nvdash a = b$ olduğunu da gösterir. $\mathfrak{A}_T$, @prop:henk-well-defined önermesinin 3. maddesi gereğince $T$'nin bir modelidir.
:::

::: solution exr:henk-two-derivations
Birincisi: $[\neg \alpha]^1$ ve $[\alpha]^2$ varsayın. ${\to}\mathrm{E}$, $\bot$ verir; ${\bot}\mathrm{E}$, $\beta$ verir; ${\to}\mathrm{I}^2$, $\alpha \to \beta$ verir. $\neg (\alpha \to \beta)$ ile ${\to}\mathrm{E}$, $\bot$ verir ve RAA$^1$, $\alpha$ verir. İkincisi: $\beta$ formülünden, kapatılmış yaprak olmadan ${\to}\mathrm{I}$, $\alpha \to \beta$ verir ve $\neg (\alpha \to \beta)$ ile ${\to}\mathrm{E}$, $\bot$ verir. Yalnızca birincisi RAA kullanır.
:::

::: solution exr:henk-not-model
Tek kapalı terim $c$'dir, bu yüzden terim modelinin tek elemanı $[c]$'dir. $T \nvdash P(c)$, çünkü $T$, $\neg P(c)$ cümlesini içerir ve tutarlıdır (bir model: $c = 0$ ve $P = \{1\}$ olan $\{0, 1\}$). Bu yüzden $P^{\mathfrak{A}_T}$ boştur ve $\exists x \, P(x)$ yanlıştır. Adım 1 ve 2 atlanmıştır. Adım 1, $P(d)$ olan bir $d$ tanığı eklerdi.
:::

::: solution exr:henk-witness-tree
Sol kısım: $\chi$ cümlesinden, $y$ terimiyle ${\forall}\mathrm{E}$, $\neg (\exists x \, P(x) \to P(y))$ verir ve @exr:henk-two-derivations alıştırmasının birinci türetimi $\exists x \, P(x)$ verir. Sağ kısım: $\chi$ cümlesinden, $x$ terimiyle ${\forall}\mathrm{E}$, $\neg (\exists x \, P(x) \to P(x))$ verir. $[P(x)]^1$ varsayımından, kapatılmış yaprak olmadan ${\to}\mathrm{I}$, $\exists x \, P(x) \to P(x)$ verir ve ${\to}\mathrm{E}$, $\bot$ verir. Kök, sol kısmın ana öncül, sağ kısmın yan öncül olduğu ${\exists}\mathrm{E}^1$ adımıdır ve $\bot$ sonucuna varır. $x$ değişkeni $\bot$ içinde serbest değildir ve yan öncülün öbür açık varsayımı $\chi$ cümlesidir.
:::

::: solution exr:henk-numerals
Kapalı terimler $n \geq 0$ için $S^n(0)$ terimleridir. $m \neq n$ ise $\nvdash S^m(0) = S^n(0)$, çünkü bu eşitlik $\mathbb{N}$ içinde yanlıştır. Bu yüzden her sınıfta tek bir terim vardır ve $[S^n(0)] \mapsto n$ birebir örtendir. Bu dönüşüm $0^{\mathfrak{A}}$ elemanını $0$'a, $S^{\mathfrak{A}}([S^n(0)]) = [S^{n + 1}(0)]$ elemanını $n + 1$'e gönderir, yani bir izomorfizmadır. $\forall x \, \neg (S(x) = 0)$ cümlesi $\mathbb{N}$ içinde doğrudur. $\{S(S(0)) = 0\}$ teorisinin terim modelinde $[S(0)]$ elemanı için $S^{\mathfrak{A}}([S(0)]) = [S(S(0))] = [0]$ olur, bu yüzden cümle yanlıştır.
:::

::: solution exr:henk-witness-semantic
$\mathfrak{B}_0 = \mathfrak{B}$ olsun. $\mathcal{L}_n$ dilindeki bir $\mathfrak{B}_n$ genişlemesi verildiğinde, $\mathcal{L}_n$ dilinin $\sigma = \exists x \, \varphi$ cümlesinin her yeni $c_\sigma$ tanığını yorumlayın. $\mathfrak{B}_n \models \sigma$ ise $\varphi$'nin doğru olduğu bir $a$ elemanı seçin ve $c_\sigma$ onu adlandırsın. Değilse $c_\sigma$ herhangi bir elemanı adlandırsın. Yerine koyma lemması gereğince $\varphi[c_\sigma/x]$, $\mathfrak{B}_{n + 1}$ içinde ancak ve ancak $\varphi$, $c_\sigma$'nın değerinde doğruysa doğrudur. Bu yüzden $\sigma$'nın tanık aksiyomu $\mathfrak{B}_{n + 1}$ içinde doğrudur. Genişlemelerin birleşimi $\mathfrak{B}^{+}$'dır ve her $\mathcal{L}_n$ dilinin cümleleri onda doğruluk değerlerini korur. İspat her tanık için bir eleman seçer ve evren sayılabilir değilse bunun için seçim aksiyomu gerekir. İspat, $T$'nin bir modelinden başlar ve bir modelin varlığı, tamlık teoreminin ispatlaması gereken iddiadır.
:::

::: solution exr:henk-no-witness
$T^{*}$ tutarlıdır, çünkü $\mathfrak{B}$ bir modeldir (@cor:fnd-consistent-if-model). $\sigma \notin T^{*}$ ise $\neg \sigma$, $\mathfrak{B}$ içinde doğrudur, bu yüzden $\neg \sigma \in T^{*}$ olur ve $T^{*} \cup \{\sigma\}$ tutarsızdır. $\exists x \, P(x)$, $\mathfrak{B}$ içinde doğrudur, çünkü $1 \in P^{\mathfrak{B}}$. Tek kapalı terim $c$'dir ve $P(c)$, $\mathfrak{B}$ içinde yanlıştır. Olası tek tanık $c$'dir ve $\exists x \, P(x) \to P(c)$, $\mathfrak{B}$ içinde yanlıştır, bu yüzden $T^{*}$ onu türetmez.
:::

::: solution exr:henk-equational
$E$'nin her $t = u$ denklemi için $E \vdash t = u$, bu yüzden @prop:henk-well-defined önermesinin 3. maddesi gereğince $\mathfrak{A}_E \models t = u$. Yani $\mathfrak{A}_E \models E$. $E \models t = u$ ise $\mathfrak{A}_E \models t = u$ olur ve madde 3, $E \vdash t = u$ verir. Atomik olmayan bir $\sigma$ cümlesi için $\mathfrak{A}_E$ içindeki doğruluk $E \vdash \sigma$ vermek zorunda değildir. $\{c\}$ dilinde $E = \varnothing$ için terim modelinin tek bir elemanı vardır, bu yüzden $\forall x \, \forall y \, (x = y)$ onda doğrudur. Ama sağlamlık ve iki elemanlı bir model gereğince $\nvdash \forall x \, \forall y \, (x = y)$.
:::

::: solution exr:henk-compute
Birinci küme için $3$ derinliği çok küçüktür: $f^5(c)$ terimi $5$ derinliğindedir ve `Closure` bir hata döndürür. $5$ derinliğinde tek bir sınıf vardır: $f^5(c) = f^2(f^3(c))$ ve $f^3(c) = c$ eşitlikleri $f^2(c) = c$ verir ve bu, $f^3(c) = c$ ile birlikte $f(c) = c$ verir. İkinci küme için $1$ derinliğinde dört sınıf vardır: $\{a, g(a, b)\}$, $\{b, g(a, a)\}$, $\{g(b, a)\}$ ve $\{g(b, b)\}$. $3$ derinliğinde $1446$ terim $256$ sınıfa ayrılır. Karar fonksiyonu $d$'yi $t$, $u$ ve $E$'nin terimlerinin en büyük derinliği olarak alır, `Closure` ve `Same` fonksiyonlarını çağırır. Olumsuz cevap için `Structure` döndürür ve `Value`, $E$'nin her denkleminin iki tarafına eşit değerler, $t$ ve $u$'ya farklı değerler verir.
:::

::: solution exr:henk-truth-lemma-fails
Tek kapalı terim $c$'dir, bu yüzden $\mathfrak{A}_{T^{*}}$ yapısının tek elemanı $[c]$'dir ve $P(c) \notin T^{*}$ olduğundan $P^{\mathfrak{A}}$ boştur. $\exists$ durumu bozulur, çünkü @prop:henk-maximal-properties önermesinin 7. maddesi soldan sağa bozulur. $\sigma = \exists x \, P(x)$ cümlesi $T^{*}$ içindedir ve terim modelinde yanlıştır. $\tau = \forall x \, \forall y \, (x = y)$ cümlesi terim modelinde doğrudur ve $T^{*}$ içinde değildir, çünkü $\mathfrak{B}$ iki elemanlıdır.
:::

::: solution exr:henk-compactness
1. $T$'den $\bot$'un bir türetimi sonlu sayıda açık varsayıma sahiptir ve bunlar, $T$'nin $\bot$'u türeten sonlu bir alt kümesini oluşturur.
2. Her sonlu alt kümenin bir modeli vardır, bu yüzden @cor:fnd-consistent-if-model gereğince tutarlıdır. Madde 1 gereğince $T$ tutarlıdır ve @thm:henk-model-existence gereğince bir modeli vardır.
3. $T' = T \cup \{\lambda_n : n \geq 1\}$ olsun. $T'$'nin sonlu bir alt kümesi, bir $N$ için $T \cup \{\lambda_1, \dots, \lambda_N\}$ kümesi içindedir ve en az $N$ elemanlı bir $T$ modeli, @prop:fol-at-least-n önermesi gereğince onun da modelidir. Madde 2 gereğince $T'$'nin bir modeli vardır ve @prop:fol-at-least-n önermesinin 3. maddesi gereğince bu model sonsuzdur.
:::

::: solution exr:henk-no-equality
$T^{*}$ maksimal tutarlı bir Henkin teorisi olsun. Evren, $\mathcal{L}^{+}$ dilinin kapalı terimlerinin kümesidir; $c^{\mathfrak{A}} = c$, $f^{\mathfrak{A}}(t_1, \dots, t_n) = f(t_1, \dots, t_n)$ ve $R^{\mathfrak{A}}$, $R(t_1, \dots, t_n) \in T^{*}$ olan demetlerin kümesidir. Hiçbir şeyin iyi tanımlı olduğunu göstermek gerekmez, bu yüzden @prop:henk-congruence gerekmez, $t^{\mathfrak{A}} = t$ doğrudan elde edilir ve doğruluk lemması eşitlik durumunu kaybeder. $\mathcal{L}^{+}$ dilinin, $\exists x \, P(x)$, $\exists x \, (P(x) \wedge P(x))$ vb. cümleler için sonsuz çok tanığı vardır ve her tanık farklı bir elemandır. Bu yüzden evren sonsuzdur. Bir $\mathfrak{B}$ yapısı verildiğinde, $\mathfrak{B}'$ yapısı her elemanın iki kopyasına sahip olsun ve her bağıntı, asıllar için doğru olduğunda doğru olsun. Formüller üzerinde tümevarımla, $\mathfrak{B}$ ve $\mathfrak{B}'$ yapıları, kopyaları asıllarla eşleyen atamalar altında aynı eşitliksiz formülleri sağlar. $\mathfrak{B}'$ yapısının hiçbir zaman tek bir elemanı olmaz, bu yüzden eşitliksiz hiçbir cümle “en çok bir eleman var” demez.
:::

::: solution exr:henk-free-variables
$\Gamma$ ya da $\varphi$ içinde serbest olan her $x$ değişkeni için yeni bir $c_x$ sabiti alın ve $\psi'$, her serbest $x$ yerine $c_x$ konmuş $\psi$ olsun. O zaman $\Gamma' \models \varphi'$. $\Gamma'$'yi sağlayan, daha büyük dilin bir yapısı, yerine koyma lemması gereğince $s(x) = c_x^{\mathfrak{A}}$ ataması altında $\Gamma$'yı sağlar, bu yüzden $s$ altında $\varphi$'yi ve dolayısıyla $\varphi'$'yü sağlar. Daha büyük dil sayılabilirdir, bu yüzden @thm:henk-completeness, $\varphi'$ formülünün $\Gamma'$ içindeki sonlu sayıda $\gamma'_1, \dots, \gamma'_k$ formülünden bir türetimini verir. ${\to}\mathrm{I}$ ile $\vdash \gamma'_1 \to (\cdots \to (\gamma'_k \to \varphi') \cdots)$. @lem:henk-new-constant gereğince her $c_x$ yerine, türetimin hiçbir yerinde bulunmayan bir $z_x$ değişkeni koyun. Sonra her $z_x$ üzerinde ${\forall}\mathrm{I}$ ve $x$ terimiyle ${\forall}\mathrm{E}$, $\vdash \gamma_1 \to (\cdots \to \varphi)$ sonucuna geri götürür. $x$ terimi yerine konabilirdir, çünkü $z_x$ yalnızca $x$'in serbest olduğu yerde durur. Son olarak $\gamma_1, \dots, \gamma_k$ ile ${\to}\mathrm{E}$, $\Gamma \vdash \varphi$ verir.
:::

::: solution exr:henk-henkin
Her adım en çok iki cümle ekler, bu yüzden $T_n$ sonlu sayıda $d_k$ kullanır. $\varphi$ formülü de sonludur, bu yüzden kullanılmamış bir $d_k$ vardır. $T_n \cup \{\exists x \, \varphi\}$ tutarlıysa, @lem:henk-one-witness gereğince $T_n \cup \{\exists x \, \varphi, \exists x \, \varphi \to \varphi[d_k/x]\}$ de tutarlıdır ve bu küme $\varphi[d_k/x]$ türetir. Böylece $T_{n + 1}$ tutarlıdır. Birleşim, @thm:psc-lindenbaum teoremindeki gibi tutarlı ve maksimaldir. Bu bir Henkin teorisidir: bir $\exists x \, \varphi$ cümlesi bir $\sigma_n$'dir. Eklendiyse bir $d_k$ için $\varphi[d_k/x]$ de onunla birlikte eklenmiştir. Eklenmediyse $\neg \exists x \, \varphi \in T^{*}$ olur ve o zaman $T^{*} \vdash \exists x \, \varphi \to \varphi[d_0/x]$. Bu çeşitte tanıklar önceden cümlelere bağlanmaz ve dil, kurulum başlamadan önce sabitlenir.
:::

::: solution exr:henk-godel
$A$, $i \geq 0$ için $\varphi(t_i, t_{i + 1})$ cümlelerinin kümesi olsun ve bunlar, atomik cümleler değişken sayılarak önerme formülleri olarak okunsun. $A$'nın sonlu bir alt kümesi, bir $n$ için sağlanabilir olan tümel evetlemenin bileşenleri arasındadır, bu yüzden @thm:psc-compactness gereğince bir $v$ ataması $A$'nın tamamını doğru yapar. $\mathfrak{A}$ yapısının evreni $\mathbb{N}$ olsun, $t_i$ sabiti $i$'yi, $c = t_0$ ise $0$'ı adlandırsın ve $R^{\mathfrak{A}}$, $v$'nin $R(t_{i_1}, \dots, t_{i_m})$ cümlesini doğru yaptığı $(i_1, \dots, i_m)$ demetleri olsun. O zaman $t_i$ terimlerindeki her atomik cümle, $v$'nin ona verdiği doğruluk değerine sahiptir ve tümevarımla niceleyicisiz her cümle de öyledir. Her $i$ için $\varphi(t_i, t_{i + 1})$ doğrudur, bu yüzden $i + 1$ elemanı, $\exists y$ için $i$'nin tanığıdır ve $\mathfrak{A} \models \sigma$.
:::

::: solution exr:henk-hintikka
Evren kapalı terimlerin kümesi olsun, her terim kendini adlandırsın ve $R^{\mathfrak{A}}$, $R(t_1, \dots, t_n) \in H$ olan demetlerin kümesi olsun. Bağlaçların ve niceleyicilerin sayısı üzerinde tümevarımla ispatlayın: $\sigma \in H$ ise $\mathfrak{A} \models \sigma$ ve $\neg \sigma \in H$ ise $\mathfrak{A} \not\models \sigma$. Her durum tanımın bir koşulunu kullanır. Doğruluk lemması, @prop:henk-maximal-properties önermesinin 1. maddesini, yani $\vdash$ altında kapalılığı, ve $T^{*}$'nin her cümleye karar verdiğini söyleyen 3. maddesini kullanır. Bir Hintikka kümesi bu özelliklerin hiçbirine sahip değildir. Bu yüzden onun lemmasında $\sigma$ için bir yön, $\neg \sigma$ için bir yön vardır ve “ancak ve ancak” yoktur.
:::
