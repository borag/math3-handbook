---
title: Gizli tanımlar
source: content/F8-model-theory/02-compactness-uses/07-cpct-beth.md
source_hash: "7a4a2ae1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayılar cisminde sıralama gizlidir. $<$ sembolü dilde yoktur, ama onu cismin işlemleri belirler: pozitif sayılar, $0$'dan farklı sayıların kareleridir. Öbür semboller bir yüklemi belirlediğinde her zaman böyle bir formül olmak zorunda mıdır? Beth teoremi evet der ve iki dil üzerine bir teoremden çıkar.

## İki cümle arasında bir cümle

$\sigma$, $\mathcal{L}_1$'in bir cümlesi, $\tau$, $\mathcal{L}_2$'nin bir cümlesi olsun ve $\sigma \models \tau$ olsun. Bir *ara formül*, $\mathcal{L}_0 = \mathcal{L}_1 \cap \mathcal{L}_2$ ortak dilinin $\sigma \models \theta$ ve $\theta \models \tau$ olan bir $\theta$ cümlesidir. Eşitlik mantıksal bir semboldür, dolayısıyla $\mathcal{L}_0$'ın her zaman formülleri vardır.

::: theorem thm:cpct-craig (Craig interpolasyon teoremi)
$\sigma$ bir $\mathcal{L}_1$-cümlesi, $\tau$ bir $\mathcal{L}_2$-cümlesi ve $\sigma \models \tau$ olsun. O zaman $\mathcal{L}_1 \cap \mathcal{L}_2$ dilinde bir $\theta$ ara formülü vardır.
:::

::: proof
$\Theta$, $\sigma \models \theta$ olan bütün $\theta$ $\mathcal{L}_0$-cümlelerinin kümesi olsun. $\Theta \models \tau$ olduğunu öne sürüyoruz. O zaman $\Theta$ içinde sonlu sayıda $\theta_1, \dots, \theta_r$ cümlesi $\tau$'yu gerektirir (@cor:lsk-compactness-consequence) ve bunların tümel evetlemesi bir ara formüldür. $r = 0$ için $\forall x \, (x = x)$'i alın.

İddianın yanlış olduğunu varsayalım. O zaman $\Theta \cup \{\neg \tau\}$'nun bir $\mathfrak{N}$ modeli vardır. $T_0$, $\mathfrak{N}$ içinde doğru olan bütün $\mathcal{L}_0$-cümlelerinin kümesi olsun. Bu, tam bir teoridir. $T_2 = T_0 \cup \{\neg \tau\}$ teorisinin bir modeli $\mathfrak{N}$'dir. $T_1 = T_0 \cup \{\sigma\}$'nın da bir modeli olduğunu gösteriyoruz. Olmasaydı kompaktlık gereğince $T_0$'ın sonlu sayıda cümlesinin bir $\rho$ tümel evetlemesi için $\sigma \models \neg \rho$ olurdu. Demek ki $\neg \rho \in \Theta$ ve $\mathfrak{N} \models \neg \rho$ olurdu; bu $\rho \in T_0$ ile çelişir. @thm:cpct-robinson gereğince $T_1 \cup T_2$ teorisinin bir modeli vardır. Bu modelde $\sigma$ doğru, $\tau$ yanlıştır; bu $\sigma \models \tau$ ile çelişir.
:::

$\sigma$'nın modeli yoksa $\exists x \, (x \neq x)$ bir ara formüldür. $\tau$ her zaman doğruysa $\forall x \, (x = x)$ bir ara formüldür.

::: example ex:cpct-interpolant (Bir sıralama ve bir boyama)
$\mathcal{L}_1 = \{<, P\}$ olsun ve $\sigma$ şunu söylesin: $<$ bir doğrusal sıralamadır ve $\forall x \, \exists y \, (x < y \wedge P(y))$. $\mathcal{L}_2 = \{P, Q\}$ olsun ve $Q$'yu iki renkle bir boyama olarak okuyun: “$Q$ içinde” ve “$Q$ içinde değil”. $\tau$, $P$'nin farklı iki elemanının aynı renkte olduğunu söylesin:
$$ \exists x \, \exists y \, \bigl( x \neq y \wedge P(x) \wedge P(y) \wedge (Q(x) \leftrightarrow Q(y)) \bigr) . $$
$\sigma$ doğruysa $P$ içinde $p_1 < p_2 < p_3$ elemanlarını buluruz ve bunlardan ikisi aynı renktedir. Demek ki $\sigma \models \tau$. Ortak dil $\{P\}$'dir. “$P$'nin en az üç elemanı vardır” cümlesi bir ara formüldür. Sıralama ya da boyama hakkında hiçbir şey söylemez. “En az iki” $\tau$'yu gerektirmek için çok zayıftır. “En az dört” de bir ara formüldür, demek ki birçok ara formül olabilir. @fig:cpct-interpolant dilleri gösterir.
:::

::: figure fig:cpct-interpolant {fig=f8-cpct-interpolant width=0.85}
Örneğin iki dili ve bunların $\{P\}$ ortak kısmı. $\sigma$ cümlesi soldaki dili, $\tau$ sağdakini, $\theta$ ara formülü ise yalnızca ortak kısmı kullanır. Resim, üç dilin hepsine ait olan eşitliği göstermez.
:::

## İki çeşit tanım

$\mathcal{L}$ bir dil, $R$, $\mathcal{L}$ içinde olmayan, $n \geq 1$ yerli bir yüklem ve $T$, $\mathcal{L} \cup \{R\}$ dilinde bir teori olsun.

::: definition def:cpct-definitions (Açık ve örtük tanımlar)
$T$ içinde $R$'nin bir **açık tanım**ı (explicit definition), $T \models \forall x \, (R(x) \leftrightarrow \varphi(x))$ olan bir $\varphi(x)$ $\mathcal{L}$-formülüdür. Her $\mathcal{L}$-yapısının $T$'nin bir modeline en çok bir zenginleştirmesi varsa $T$ teorisi $R$'nin bir **örtük tanım**ıdır (implicit definition). $T$ *$R$'yi örtük olarak tanımlar* da deriz.
:::

$\varphi$ formülü parametresiz bir $\mathcal{L}$-formülüdür. $T$'nin bütün modellerinde aynı anda işlemesi gerekir. Örtük bir tanım yalnızca, evreni ve $\mathcal{L}$'nin sembollerinin anlamı aynı olan iki $T$ modelinde $R$'nin aynı olduğunu söyler.

::: theorem thm:cpct-beth (Beth tanımlanabilirlik teoremi)
$T$ ancak ve ancak $T$ içinde $R$'nin bir açık tanımı varsa $R$'yi örtük olarak tanımlar.
:::

Bu, **Beth tanımlanabilirlik teoremi**dir (Beth definability theorem).

::: proof
Bir $\varphi$ açık tanımı varsa $\mathcal{L}$'ye indirgeme $\varphi(\mathfrak{M})$ kümesini belirler ve bu küme $R$'dir. Tersine, $T$, $R$'yi örtük olarak tanımlasın. $R'$, $n$ yerli yeni bir yüklem olsun ve $T'$, $R$'nin yerine $R'$ konan $T$ teorisi olsun. $c$, $n$ tane yeni sabitin bir sıralısı olsun. $T \cup T'$'nün bir modeli, bir $\mathcal{L}$-yapısının $T$'nin modellerine iki zenginleştirmesini verir. Bunlar eşittir, dolayısıyla
$$ T \cup T' \models R(c) \to R'(c) . $$
Kompaktlık gereğince $T \cup T'$'nün sonlu sayıda cümlesi yeter. $\chi(R)$, $T$'nin bunların arasında $R$ ile ya da $R'$ ile geçen bütün cümlelerinin tümel evetlemesi olsun. O zaman
$$ \chi(R) \wedge R(c) \; \models \; \chi(R') \to R'(c) . $$
Sol yan $\mathcal{L} \cup \{R, c\}$'nin, sağ yan $\mathcal{L} \cup \{R', c\}$'nin bir cümlesidir. @thm:cpct-craig gereğince, $\varphi(x)$ bir $\mathcal{L}$-formülü olmak üzere, bir $\varphi(c)$ ara formülü vardır. Birinci yarı $T \models R(c) \to \varphi(c)$ verir. İkinci yarı $T' \models \varphi(c) \to R'(c)$ verir; $R'$ yerine yeniden $R$ yazarsak $T \models \varphi(c) \to R(c)$ olur. Demek ki $T \models R(c) \leftrightarrow \varphi(c)$ ve @lem:mstr-new-constants iddiayı bütün $x$ için verir.
:::

Bir $f$ fonksiyon sembolü için teoremi onun $R(x, y)$ grafiğine, yani $f(x) = y$ bağıntısına uygulayın.

::: example ex:cpct-real-order (Cisimlerin sıralamaları)
$\mathcal{L}$ cisimlerin dili olsun. $T$; $<$'nin bir cismin, toplamanın ve pozitif elemanlarla çarpmanın koruduğu bir sıralaması olduğunu ve her pozitif elemanın bir kare olduğunu söylesin. $0$'dan farklı bir kare her sıralı cisimde pozitiftir. Demek ki $T$'nin bir modelinde pozitif elemanlar $0$'dan farklı karelerdir ve $T$, $<$'yi örtük olarak tanımlar. Açık tanım, @ex:dfn-reals örneğindeki gibi, $\exists z \, (z \neq 0 \wedge x + z \cdot z = y)$'dir.

Karelerle ilgili aksiyomu çıkarın. $\mathbb{Q}(\sqrt{2})$ cisminin, birinde $\sqrt{2} > 0$ ve birinde $\sqrt{2} < 0$ olan iki sıralaması vardır, çünkü $a + b\sqrt{2} \mapsto a - b\sqrt{2}$ bir otomorfizmadır. Demek ki sıralı cisimlerin teorisi sıralamayı örtük olarak tanımlamaz ve cisim işlemleriyle yazılmış hiçbir formül sıralamayı bütün sıralı cisimlerde tanımlamaz.
:::

## Başarısız olan bir tanım

$S(x) = x + 1$ olmak üzere $(\mathbb{N}, <, S)$ içinde toplama belirlenmiş gibi görünür. Bütün $x, y \in \mathbb{N}$ için $x + 0 = x$ ve $x + S(y) = S(x + y)$ olan tek bir fonksiyon vardır. $<$ ve $S$ ile yazılmış, $x + y = z$ bağıntısını tanımlayan bir formül var mıdır?

::: example ex:cpct-sum (Toplam, ardıl ve sıralamadan tanımlanamaz)
$T$, $(\mathbb{N}, <, S, +)$'nın teorisi olsun. $T$'nin $+$'yı örtük olarak tanımlamadığını gösteriyoruz. Kompaktlık gereğince, $\mathbb{N}$ içindeki her sayıdan büyük bir $e$ elemanı olan bir $\mathfrak{M}$ elemanter genişlemesi vardır. $E$, $e$'den $S$'nin ileri ya da geri sonlu sayıda adımıyla ulaşılan bütün elemanların kümesi olsun. Geri adımlar her zaman olanaklıdır, çünkü $0$ dışında her elemanın bir öncülü vardır. Demek ki $E$, $\mathbb{Z}$'nin bir kopyasıdır ve $E$ dışındaki hiçbir eleman $E$'nin iki elemanı arasında değildir. $x \in E$ için $\alpha(x) = S(x)$, $x \notin E$ için $\alpha(x) = x$ olsun. Bu, $<$ ve $S$'yi koruyan, birebir örten bir $M \to M$ dönüşümüdür.

$d = e + e$ olsun. $d$, $E$ içinde olsaydı bir $n \in \mathbb{N}$ için $e + e = e + n$ ya da $e + e + n = e$ olurdu. Birincisi $e = n$, ikincisi $e = 0$ verir, çünkü bu kurallar $\mathbb{N}$ içinde doğrudur. Demek ki $d \notin E$ ve $\alpha(d) = d$ olur. Toplamı $\alpha$ ile taşıyın: $\alpha(x) \oplus \alpha(y) = \alpha(x + y)$ olsun. O zaman $\alpha$ bir izomorfizmadır, dolayısıyla $(M, <, S, \oplus)$, $T$'nin bir modelidir. Ama $S(e) \oplus S(e) = \alpha(d) = d$, $S(e) + S(e) = S(S(d))$'dir. Demek ki aynı $(M, <, S)$ yapısının $T$'nin modellerine iki zenginleştirmesi vardır.
:::

@thm:cpct-beth teoreminin kolay yarısı gereğince $T$ içinde toplamın açık tanımı yoktur. $\mathbb{N}$ içinde toplamı tanımlayan, $<$ ve $S$ ile yazılmış bir formül böyle bir tanım olurdu, çünkü $T$, $\mathbb{N}$ içinde doğru olan bütün cümleleri içerir. Demek ki böyle bir formül yoktur. Parametreler yardımcı olmaz, çünkü $\mathbb{N}$ içindeki her sayı $<$ ve $S$'den tanımlanabilirdir.

Özyineleme $\mathbb{N}$ üzerinde toplamı gerçekten belirler. Ama örtük bir tanım $T$'nin bütün modellerinden söz eder ve $\mathfrak{M}$ içinde özyineleme $e + e$'ye sonlu sayıda adımda ulaşmaz.

::: check chk:cpct-beth

1. $\sigma$ “$P$ boştur”, $\tau$ da “$Q$, $P$'nin bir alt kümesiyse $Q$ boştur” ise bir ara formül verin.
2. Beth teoreminin ispatında Craig teoremi hangi dilleri kullanır? Ortak kısım nedir?
3. $0$, $(\mathbb{N}, <)$'nin teorisinde açık olarak tanımlı mıdır? Ya $\{<\}$ dili üzerinde $(\mathbb{Z}, <, 0)$'ın teorisinde?
:::
