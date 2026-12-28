---
title: "Beck monadiklik teoremi"
source: content/F6-category-theory/08-monads/05-mnd-beck.md
source_hash: "9ff59ac2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K \colon \mathcal{D} \to \mathcal{C}^T$ karşılaştırma funktörü monoidler ve noktalı kümeler için bir izomorfizmadır, uzaylar için ise bir denklik değildir. Bu kısım $K$'nin ne zaman bir denklik olduğunu sorar. Cevabı, özel bir biçimdeki koeşitleyiciler üzerine bir koşulla, **Beck teoremi** (Beck's monadicity theorem) verir.

## Parçalanan koeşitleyiciler

::: definition def:mnd-split-coequalizer (Parçalanan koeşitleyici)
Bir kategoride bir **parçalanan koeşitleyici** (split coequalizer), $f, g \colon A \to B$, $e \colon B \to C$, $s \colon C \to B$ ve $t \colon B \to A$ morfizmalarından oluşan ve şu eşitlikleri sağlayan bir diyagramdır:
$$ e \circ f = e \circ g , \qquad e \circ s = 1_C , \qquad f \circ t = 1_B , \qquad g \circ t = s \circ e . $$
:::

::: lean def:mnd-split-coequalizer
:::

Bu ad yerindedir: $e$, $f$ ile $g$'nin bir [[coequalizer|koeşitleyicisidir]]. $h \colon B \to Z$, $h \circ f = h \circ g$ eşitliğini sağlasın. O zaman şu eşitlikler geçerlidir:
$$ h = h \circ f \circ t = h \circ g \circ t = h \circ s \circ e , $$
yani $h$, $h \circ s$ ile $e$ üzerinden çarpanlara ayrılır. Bu ayrılış tektir, çünkü $e$ bir [[split-epimorphism|parçalanan epimorfizmadır]], dolayısıyla bir epimorfizmadır (@def:cat-split). Dört eşitlik bileşkeler arasındaki eşitliklerdir, bu yüzden her funktör bir parçalanan koeşitleyiciyi bir parçalanan koeşitleyiciye gönderir. Tanımın nedeni budur: parçalanan koeşitleyiciler, her funktörün koruduğu koeşitleyicilerdir. @fig:mnd-split içindeki resim diyagramı ve başlıca örneği çizer.

::: figure fig:mnd-split {fig=f6-mnd-split width=0.9}
Bir parçalanan koeşitleyici ile onun iki kesiti ve bir monadın her cebirinin verdiği parçalanan koeşitleyici. Solda: iki $f, g \colon A \to B$ dönüşümü, bir $e \colon B \to C$ dönüşümü ve $s \colon C \to B$ ile $t \colon B \to A$ kesitleri. Eşitlikler $e \circ f = e \circ g$, $e \circ s = 1$, $f \circ t = 1$ ve $g \circ t = s \circ e$'dir ve bunlar $e$'yi $f$ ile $g$'nin bir koeşitleyicisi yapar. Sağda: bir $T$ monadının bir $(X, a)$ cebiri için, koeşitleyicisi $a$ ve kesitleri $\eta_X$ ile $\eta_{T(X)}$ olan $\mu_X$, $T(a)$ çifti. Program, $1$, $2$ ya da $3$ noktalı kümeler üzerinde belki monadının $6$ cebirinin her biri ve kuvvet kümesi monadının $9$ cebirinin her biri için dört eşitliği kontrol eder.
:::

Üç örnek verelim.

1. *Cebirler.* $(X, a)$, $T$'nin bir cebiri olsun. $f = \mu_X$, $g = T(a)$, $e = a$, $s = \eta_X$ ve $t = \eta_{T(X)}$ alın. Dört eşitlik sırasıyla cebirin birleşme yasası, birim yasası, monadın sol birim yasası ve $T(a) \circ \eta_{T(X)} = \eta_X \circ a$ doğallığıdır.
2. *Örten fonksiyonlar.* $\mathsf{Set}$'te $e \colon B \to C$, $s$ kesiti olan örten bir fonksiyon olsun. $A = \{(b, b') : e(b) = e(b')\}$ kümesinin iki izdüşümü $f$ ve $g$ olsun ve $t(b) = (b, s(e(b)))$ olsun. O zaman $f \circ t = 1$ ve $g \circ t = s \circ e$ olur.
3. *Parçalanan idempotentler.* $e \circ s = 1_C$ olsun ve $p = s \circ e$ alın. O zaman $1_B, p \colon B \to B$, $e$, $s$ ve $t = 1_B$ bir parçalanan koeşitleyici oluşturur, çünkü $e \circ p = e \circ s \circ e = e$.

$G \colon \mathcal{D} \to \mathcal{C}$ bir funktör olsun. $G(f)$ ile $G(g)$, $\mathcal{C}$'deki bir parçalanan koeşitleyicinin parçası olduğunda $\mathcal{D}$'deki $f, g \colon A \to B$ çiftine $G$-parçalanan çift deriz. Böyle bir çiftin koeşitleyicisini yaratmak, bir limiti yaratmanın dualidir (@def:lim-preserves).

## Monadik funktörler

::: definition def:mnd-monadic (Monadik funktör)
Bir $G \colon \mathcal{D} \to \mathcal{C}$ funktörünün bir $F$ sol eşleniği varsa ve $T = G F$ monadının $K \colon \mathcal{D} \to \mathcal{C}^T$ karşılaştırma funktörü bir [[equivalence-of-categories|kategorilerin denkliği]] ise $G$'ye **monadik funktör** (monadic functor) denir.
:::

::: lean def:mnd-monadic
:::

Yani $\mathcal{D}$'nin nesneleri, denklik farkıyla, $T$'nin cebirleridir. Üç örnek verelim.

1. $\mathsf{Mon} \to \mathsf{Set}$ unutkan funktörü monadiktir ve $K$ bir izomorfizmadır (@thm:mnd-list-monoids).
2. Noktalı kümelerden $\mathsf{Set}$'e unutkan funktör, belki monadıyla monadiktir.
3. Her $T$ monadı için $U^T \colon \mathcal{C}^T \to \mathcal{C}$ funktörü monadiktir, çünkü @thm:mnd-initial-terminal içindeki teklik gereğince karşılaştırma funktörü $\mathcal{C}^T$'nin birim funktörüdür.

::: theorem thm:mnd-beck (Beck monadiklik teoremi)
$G \colon \mathcal{D} \to \mathcal{C}$ funktörünün bir $F$ sol eşleniği olsun. O zaman $G$, ancak ve ancak $G$-parçalanan çiftlerin koeşitleyicilerini yaratıyorsa monadiktir.
:::

::: proof
Koşulun $G$'yi monadik yaptığını ispatlarız, karşıtını ise @exr:mnd-beck ispatlar. $\eta$ ve $\varepsilon$ birim ve kobirim, $T = G F$ ve $K$ karşılaştırma funktörü olsun.

1. *Serbest sunumlar $G$-parçalanandır.* $(X, a)$ bir cebir olsun. $\mathcal{D}$'deki $F(a), \varepsilon_{F(X)} \colon F T(X) \to F(X)$ çifti $G$ altında $T(a)$ ve $\mu_X$'e gider. Yukarıdaki birinci örnek gereğince $a$, $s = \eta_X$ ve $t = \eta_{T(X)}$ ile bu çiftin bir parçalanan koeşitleyicisidir.
2. *$K$ [[essentially-surjective-functor|özünde örtendir]].* Varsayım gereğince adım 1, çiftin bir $q \colon F(X) \to Y$ koeşitleyicisini ve $\varphi \circ G(q) = a$ olan bir $\varphi \colon G(Y) \to X$ izomorfizmasını verir. $\varphi$'nin bir $K(Y) \to (X, a)$ cebir morfizması olduğunu, yani $\varphi \circ G(\varepsilon_Y) = a \circ T(\varphi)$ olduğunu gösterelim. $G(q) = \varphi^{-1} \circ a$ bir parçalanan epimorfizmadır, $T(G(q))$ da öyledir. Bu yüzden iki tarafı $T(G(q))$'dan sonra karşılaştırmak yeter. $\varepsilon$'nun $q$'daki doğallığı $\varphi \circ G(\varepsilon_Y) \circ T(G(q)) = \varphi \circ G(q) \circ \mu_X = a \circ \mu_X$ verir. Öbür taraf $a \circ T(\varphi \circ G(q)) = a \circ T(a)$'dır. $(X, a)$'nın birleşme yasası gereğince bunlar eşittir. Bir cebir morfizması $\mathcal{C}$'de bir izomorfizma ise tersi de bir cebir morfizmasıdır. Demek ki $K(Y) \cong (X, a)$ olur.
3. *Her $\varepsilon_Y$ bir koeşitleyicidir.* $F G(\varepsilon_Y), \varepsilon_{F G(Y)} \colon F G F G(Y) \to F G(Y)$ çifti $G$ altında $T(G(\varepsilon_Y))$ ve $\mu_{G(Y)}$'ye gider. Bunların, $K(Y)$ cebirinden gelen $G(\varepsilon_Y)$ parçalanan koeşitleyicisi vardır. $\varepsilon$'nun $\varepsilon_Y$'deki doğallığı, $\varepsilon_Y$'nin çifti eşitlediğini gösterir. $G$ koeşitleyiciyi yansıttığından $\varepsilon_Y$ bir koeşitleyicidir, dolayısıyla bir epimorfizmadır. Demek ki $G$ sadıktır: $G(h) = G(h')$ eşitliğinden $h \circ \varepsilon_Y = \varepsilon_{Y'} \circ F G(h) = h' \circ \varepsilon_Y$ elde ederiz. O zaman $K$ da sadıktır, çünkü $K(h) = G(h)$.
4. *$K$ tamdır.* $u \colon K(Y) \to K(Y')$ bir cebir morfizması, yani $u \circ G(\varepsilon_Y) = G(\varepsilon_{Y'}) \circ T(u)$ olsun. $k = \varepsilon_{Y'} \circ F(u) \colon F G(Y) \to Y'$ alın. $\varepsilon$'nun $F(u)$'daki ve $\varepsilon_{Y'}$'deki doğallığı şunu verir:
$$ k \circ \varepsilon_{F G(Y)} = \varepsilon_{Y'} \circ F G(\varepsilon_{Y'}) \circ F T(u) = \varepsilon_{Y'} \circ F(u \circ G(\varepsilon_Y)) = k \circ F G(\varepsilon_Y) . $$
Adım 3 gereğince bir $h \colon Y \to Y'$ için $k = h \circ \varepsilon_Y$ olur. O zaman üçgen özdeşliği ve $\eta$'nın doğallığı gereğince $G(h) = G(h) \circ G(\varepsilon_Y) \circ \eta_{G(Y)} = G(k) \circ \eta_{G(Y)} = G(\varepsilon_{Y'}) \circ \eta_{G(Y')} \circ u = u$ olur.
5. *Sonuç.* $K$ tam sadık ve [[essentially-surjective-functor|özünde örten]] olduğundan bir denkliktir (@thm:eqv-criterion).
:::

::: lean thm:mnd-beck
:::

## Cebirsel kategoriler monadiktir

::: proposition prop:mnd-grp-monadic (Gruplar, halkalar ve modüller monadiktir) {lean="none: Mathlib has the theorem of Beck but not its hypotheses for groups, rings and modules, and each case needs the creation of split coequalizers, which is long"}
$\mathsf{Grp}$, $\mathsf{CRing}$ ve $\mathsf{Mod}_R$'den $\mathsf{Set}$'e unutkan funktörler monadiktir.
:::

::: proof
İspatı $\mathsf{Grp}$ için verelim. Serbest grup bir sol eşleniktir (@prop:adj-free-group). $f, g \colon A \to B$ homomorfizmalar, $e \colon B \to C$, $s$ ve $t$ de alttaki fonksiyonların bir parçalanan koeşitleyicisi olsun. $C$ üzerinde $c \cdot c' = e(s(c) s(c'))$ alın. $b, b' \in B$ için $s(e(b)) = g(t(b))$ ve $b = f(t(b))$ olur, dolayısıyla şu bulunur:
$$ e(b) \cdot e(b') = e(g(t(b) \, t(b'))) = e(f(t(b) \, t(b'))) = e(b b') . $$
Demek ki $e$ çarpımları korur ve aynı biçimde birimi ve tersleri de korur. $e$ örten olduğundan $B$'nin grup yasaları $C$'ye geçer ve bu, $e$'yi bir homomorfizma yapan, $C$ üzerindeki tek grup yapısıdır. $h \colon B \to H$, $h \circ f = h \circ g$ olan bir homomorfizma ise $h = (h \circ s) \circ e$ olur ve $h \circ s$ bir homomorfizmadır, çünkü aynı hesapla $h(s(e(b)) s(e(b'))) = h(b b')$ olur. Demek ki $e$, $\mathsf{Grp}$'de bir koeşitleyicidir. Bir $q \colon B \to Y$ homomorfizması için $U(q)$ bir koeşitleyici ise $\varphi \circ q = e$ olan $\varphi$ birebir örten fonksiyonu bir homomorfizmadır, dolayısıyla $q$ da bir koeşitleyicidir. Böylece $U$ bu koeşitleyicileri yaratır ve @thm:mnd-beck uygulanır.

Aynı hesap her işlem için geçerlidir: halkalar için toplama ve çarpma, modüller için toplama ve her bir skalerle çarpma. Sol eşlenikler polinom halkaları ve serbest modüllerdir (@ex:adj-free-three).
:::

Aynı argüman $\mathsf{Ring}$'e de uygulanır; onun sol eşleniği (@thm:aft-general gereğince ya da açıkça), birbiriyle değişmeli olmayan değişkenlerdeki polinomların halkasıdır. Her durumda $\mathsf{Set}^T$, denklik farkıyla, verilen işlemleri ve yasaları olan yapıların kategorisidir.

## Uzaylar monadik değildir

::: proposition prop:mnd-top-not-monadic (Uzaylar monadik değildir) {lean="none: this library has only the left adjoint, not the claim that the functor is not monadic"}
$U \colon \mathsf{Top} \to \mathsf{Set}$ unutkan funktörünün bir sol eşleniği vardır ve bu funktör monadik değildir.
:::

::: proof
Sol eşlenik, $D$ ayrık uzay funktörüdür (@prop:adj-discrete-indiscrete). Eşlenikliğin birebir örten fonksiyonu bir fonksiyonu kendisine gönderir, bu yüzden birim ve kobirim birim fonksiyonlardır. Demek ki $U D$ monadı birim monaddır. @thm:mnd-initial-terminal ardındaki üçüncü örnek gereğince $K = U$ olur ve bu tam değildir. Demek ki $K$ bir denklik değildir.

@thm:mnd-beck diliyle, $U$, $U$-parçalanan çiftlerin koeşitleyicilerini yansıtmaz. $Y$, $\{0, 1\}$ üzerindeki ayrık uzay, $Y'$ de aşikâr uzay olsun. $q \colon Y \to Y'$ birim fonksiyonu $1_Y, 1_Y$ çiftini eşitler ve $U(q)$, $\mathsf{Set}$'te $1, 1$ çiftinin bir parçalanan koeşitleyicisidir. Ama $1_Y$, $q$ üzerinden çarpanlara ayrılmaz, çünkü $Y' \to Y$ birim fonksiyonu sürekli değildir.
:::

Demek ki bir unutkan funktörün monadının cebirleri yalnızca işlemleri ve eşitlikleri görür. Bir topoloji bu biçimde değildir. @sec:mnd-ultrafilter kısmı, kompakt Hausdorff uzaylarının, listelerin yerine ultrafiltreler konarak, bu biçimde olduğunu gösterir.

::: check chk:mnd-beck
1. Belki monadının bir $(X, x_0)$ noktalı kümesi üzerindeki cebirinin parçalanan koeşitleyicisinde, $T(T(X))$'in iki yeni noktasında $T(a)$ nedir?
2. Koeşitleyicileri her funktör korumaz; peki parçalanan koeşitleyicileri neden her funktör korur?
3. $\mathsf{Haus} \to \mathsf{Set}$ unutkan funktörü monadik midir? Ayrık uzayların Hausdorff olduğunu kullanın.
:::
