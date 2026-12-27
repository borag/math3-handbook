---
title: L bir modeldir
source: content/F9-forcing/02-constructible-universe/04-cstr-zf.md
source_hash: "94e711a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuvvet kümesi aksiyomu $\mathbf{L}$'de doğru mudur? $\omega$'nın yeni bir alt kümesi $L_{\omega + 1}$'de, bir başkası $L_{\omega + 2}$'de ortaya çıkar ve bunun ne zaman bittiğini bilmeyiz. Ama bunu bilmemiz gerekmez. $\omega$'nın $\mathbf{L}$'de olan alt kümeleri $\mathbf{V}$'de bir küme oluşturur. Her birinin bir ilk aşaması vardır ve yerine koyma gereğince bu aşamaların bir $\gamma$ supremumu vardır. Böylece $L_\gamma$ hepsini içerir ve $L_\gamma$, $\mathbf{L}$'nin bir elemanıdır. Bu kısımdaki ispatların büyük bölümünün kalıbı budur: ihtiyacımız olan her şeyi içeren bir aşama buluruz.

Ayırma aksiyomu ikinci bir fikir gerektirir. $A \in \mathbf{L}$ olsun ve $\varphi(x)$ bir formül olsun. $\{x \in A : \varphi^{\mathbf{L}}(x)\}$ kümesi $\mathbf{L}$'de midir? $\varphi^{\mathbf{L}}$'nin niceleyicileri $\mathbf{L}$'nin tamamı üzerinde gezinir, yeni bir aşama ise yalnızca bir önceki aşama üzerinde tanımlanabilir olan alt kümeleri alır. Bu yüzden $\varphi$'nin $\mathbf{L}$'dekiyle aynı doğruluk değerlerine sahip olduğu bir $L_\beta$ aşaması isteriz.

## L'nin aşamaları için yansıma

F3 bunu $V_\alpha$ aşamaları için ispatlar (@thm:cum-reflection). İspat yalnızca aşamaların büyüdüğünü ve bir limit aşamanın önceki aşamaların birleşimi olduğunu kullanır. İspatı $L_\alpha$ için, ayrıca $\mathbf{Ord}$ yerine bir düzenli kardinal için yineliyoruz, çünkü Kısım 2.6 bu duruma ihtiyaç duyar. $\mathbf{Ord}$ sınıfının kendisi için $L_{\mathbf{Ord}} = \mathbf{L}$ yazarız.

::: lemma lem:cstr-reflection (L'nin aşamaları için yansıma)
$\theta$, $\mathbf{Ord}$ ya da sayılamaz bir düzenli kardinal olsun ve $\varphi_1, \dots, \varphi_k$ formüller olsun. Her $\alpha < \theta$ için öyle bir $\beta$ limit ordinali vardır ki $\alpha < \beta < \theta$ olur ve her $i$ ile bütün $\bar{a} \in L_\beta$ için şu sağlanır:
$$ \varphi_i^{L_\beta}(\bar{a}) \iff \varphi_i^{L_\theta}(\bar{a}) . $$ {#eq:cstr-reflection}
:::

$\theta = \mathbf{Ord}$ için bu, ZF'nin teoremlerinden oluşan bir şemadır: her formül listesi için bir teorem.

::: proof
Formülleri yalnızca $\neg$, $\wedge$ ve $\exists$ ile yazarız ve bütün alt formüllerini listeye ekleriz. Listedeki her $\exists y\, \psi(y, \bar{x})$ formülü ve her $\bar{a} \in L_\theta$ için $w_\psi(\bar{a})$, en az bir $b \in L_\gamma$ için $\psi^{L_\theta}(b, \bar{a})$ sağlanacak şekildeki en küçük $\gamma < \theta$ olsun. Böyle bir $b$ yoksa $w_\psi(\bar{a}) = 0$ olsun.

$\beta < \theta$ olsun. $L_\beta$'daki sonlu dizilerin topluluğu bir kümedir, bu yüzden yerine koyma gereğince $\bar{a} \in L_\beta$ olan $w_\psi(\bar{a})$ değerlerinin, listedeki bütün $\psi$'ler üzerinden alınan bir $h(\beta)$ supremumu vardır. $h(\beta) < \theta$ olması gerekir. $\theta = \mathbf{Ord}$ için bu açıktır. Bir $\theta$ kardinali için @prop:cstr-levels, madde 4 gereğince $|L_\beta| < \theta$ olur ve $L_\beta$'daki sonlu dizilerin kümesinin büyüklüğü de $\theta$'nın altındadır. $\theta$ düzenli olduğundan supremum $\theta$'nın altındadır.

$\beta_0 = \alpha + 1$ olsun ve $\beta_{n+1}$, $\beta_n + 1$ ile $h(\beta_n)$'nin büyük olanı olsun. $\beta = \sup_n \beta_n$ olsun. Bu bir limit ordinaldir ve $\beta < \theta$ olur, çünkü $\theta$ ya düzenli ve sayılamazdır ya da $\mathbf{Ord}$'dur. Kuruluş gereğince, $\bar{a} \in L_\beta$ ise ve bir $b \in L_\theta$ için $\psi^{L_\theta}(b, \bar{a})$ sağlanıyorsa, bir $b \in L_\beta$ için de sağlanır. Gerçekten de sonlu sayıdaki $\bar{a}$ elemanları ortak bir $L_{\beta_n}$'dedir ve o zaman $b$, $L_{\beta_{n+1}}$'de bulunabilir.

Şimdi @eq:cstr-reflection denkliğini formül üzerinde tümevarımla ispatlayalım. Atomik formüller için bu açıktır ve $\neg$ ile $\wedge$ altında korunur. $\bar{a} \in L_\beta$ ile $\exists y\, \psi$ formülünü ele alalım: formül $L_\beta$'da doğruysa $b \in L_\beta$ tanığı için $\psi^{L_\beta}(b, \bar{a})$ sağlanır, dolayısıyla tümevarım gereğince $\psi^{L_\theta}(b, \bar{a})$ sağlanır. Formül $L_\theta$'da doğruysa $L_\beta$'da bir tanık vardır ve tümevarımı öbür yönde kullanırız.
:::

@fig:cstr-reflection ispatın adımlarını gösterir.

::: figure fig:cstr-reflection {fig=f9-cstr-reflection width=0.85}
Bir $\exists y\, \psi(y, a)$ formülünü yansıtan bir $L_\beta$ aşaması. $\mathbf{L}$'de bir tanığı olan her $a \in L_{\beta_n}$ için $L_{\beta_{n+1}}$'de bir tanık vardır. Bu aşamaların birleşimi olan $L_\beta$, herhangi bir tanığı olan her elemanı için bir tanık içerir.
:::

Hiçbir seçim yapılmadı: tanığı olan en küçük ordinali aldık, hiçbir zaman bir tanık seçmedik.

## Aksiyomlar

::: theorem thm:cstr-zf (L, ZF'nin bir modelidir)
$\varphi$, ZF'nin bir aksiyomu olsun. O zaman ZF, $\varphi^{\mathbf{L}}$'yi ispatlar.
:::

Bu bir şemadır: her aksiyom için bir teorem. $\mathbf{L}$ geçişken olduğundan ve bütün ordinalleri içerdiğinden, teorem $\mathbf{L}$'nin bir [[inner-model|iç model]] olduğunu söyler.

::: proof
$\mathbf{L}$ geçişkendir ve boş değildir, bu yüzden neyi göstermemiz gerektiğini @prop:absm-axiom-tests söyler.

*Genişleme ve temel aksiyomları* her geçişken sınıfta doğrudur.

*Çiftleme.* $a, b \in \mathbf{L}$ olsun. Aşamalar büyüdüğünden, her ikisi de ortak bir $L_\alpha$'dadır. O zaman @prop:cstr-def-basic, madde 3 gereğince $\{a, b\} \in \operatorname{Def}(L_\alpha) = L_{\alpha + 1}$ olur.

*Birleşim.* $A \in L_\alpha$ olsun. $L_\alpha$ geçişken olduğundan $A$'nın elemanlarının elemanları $L_\alpha$'dadır. Buna göre şu sağlanır:
$$ \bigcup A = \{x \in L_\alpha : (L_\alpha, \in) \models \exists y\ (y \in A \wedge x \in y)\} \in L_{\alpha + 1} . $$

*Sonsuzluk.* $\omega \in L_{\omega + 1}$.

*Ayırma.* $A, \bar{p} \in \mathbf{L}$ olsun ve $\varphi(x, \bar{z})$ bir formül olsun. $A, \bar{p} \in L_\alpha$ olan bir $\alpha$ alalım. @lem:cstr-reflection gereğince öyle bir $\beta > \alpha$ vardır ki $\varphi^{L_\beta}(x, \bar{p})$ ile $\varphi^{\mathbf{L}}(x, \bar{p})$ her $x \in L_\beta$ için denktir. $A \subseteq L_\beta$ olur. O hâlde @lem:absm-two-readings gereğince şu sağlanır:
$$ \{x \in A : \varphi^{\mathbf{L}}(x, \bar{p})\} = \{x \in L_\beta : (L_\beta, \in) \models x \in A \wedge \varphi(x, \bar{p})\} \in L_{\beta + 1} . $$

*Kuvvet kümesi.* $A \in \mathbf{L}$ olsun. $\mathbf{V}$'de $\mathcal{P}(A) \cap \mathbf{L}$ kümesi vardır. Bu kümedeki her $x$ için $s(x)$, $x \in L_\gamma$ olan en küçük $\gamma$ olsun. $\mathbf{V}$'deki yerine koyma gereğince öyle bir $\gamma$ ordinali vardır ki bütün bu $x$'ler için $s(x) \le \gamma$ olur. Böylece $\mathcal{P}(A) \cap \mathbf{L} \subseteq L_\gamma$ ve $L_\gamma \in \mathbf{L}$ olur.

*Yerine koyma.* $A, \bar{p} \in \mathbf{L}$ olsun ve her $x \in A$ için $\psi^{\mathbf{L}}(x, y, \bar{p})$ sağlayan tek bir $y \in \mathbf{L}$ bulunduğunu varsayalım. $\mathbf{V}$'deki yerine koyma gereğince öyle bir $\gamma$ vardır ki bütün bu $y$'ler $L_\gamma$'dadır ve $L_\gamma \in \mathbf{L}$ olur.
:::

::: remark rem:cstr-power-set (Kuvvet kümesi aksiyomunun kullanıldığı yer)
$\mathbf{V}$'deki kuvvet kümesi aksiyomu yalnızca bir aksiyom için, $\mathbf{L}$'deki kuvvet kümesi aksiyomu için kullanılır. Seçim aksiyomu hiçbir yerde kullanılmaz. Dolayısıyla kuvvet kümesi aksiyomu olmadan ZF, $\mathbf{L}$'nin kuvvet kümesi aksiyomu dışındaki ZF aksiyomlarını sağladığını ispatlar.
:::

::: example ex:cstr-separation (Bir aşama neden yetmez)
$\varphi(x)$ şunu söylesin: “$x$ bir doğal sayılar kümesidir ve bir $\alpha$ ordinali için $x \in L_\alpha$ ve $x \notin L_{\omega + 1}$ olur”. $x = \mathrm{Tr}$ için bu, $\mathbf{L}$'de doğrudur. Bunu görmek için $\omega + 1$'in üstünde bir ordinale ve ona kadar olan aşamaların dizisine ihtiyacımız vardır. Bu yüzden $\mathrm{Tr}$'yi içeren $L_{\omega + 2}$ gibi bir aşama, $\varphi(\mathrm{Tr})$'nin doğru olduğunu göremez: bu aşamada $\omega + 1$'in üstünde bir ordinal yoktur. Lemmadaki $L_\beta$ aşaması formüldeki kümelerin çok üstündedir, böylece soruyu yanıtlayabilir.
:::

Bu ispatta iki farklı şeye “yansıma” denir ve bunlardan biri elimizde yoktur. Lemma, her formül için bu formülü yansıtan bir aşama verir. Bütün formüller için aynı anda geçerli olan bir aşama vermez. Böyle bir aşama ZF'nin bir modeli olurdu ve ZF, tutarlıysa, böyle bir modelin var olduğunu ispatlayamaz (@thm:inc-second).

::: check chk:cstr-zf
1. $a, b \in L_\alpha$ olsun. $(a, b)$ sıralı ikilisini içeren bir aşama bulun.
2. Kuvvet kümesi durumunda $\mathcal{P}(A) \cap \mathbf{L}$ neden bir kümedir? Bu küme $\mathcal{P}(A)$'ya eşit midir?
3. @lem:cstr-reflection ispatında neden bir adım değil de sonsuz sayıda $\beta_0 < \beta_1 < \dots$ adımı atarız?
4. ZF'nin hangi aksiyomları $L_{\omega + \omega}$'da doğrudur? Çiftleme, birleşim, sonsuzluk ve kuvvet kümesi aksiyomlarını deneyin.
:::
