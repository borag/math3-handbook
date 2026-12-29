---
title: Alıştırmalar
source: content/F13-proof-theory/01-hilberts-program/exercises.md
source_hash: "5df25a92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hilp-one-plus-two {level=1}
@sec:hilp-opening kısmındaki hesapta $S0 + SS0 = SSS0$ eşitliğinin bir türetimini yazın. Her satır için kuralı ve daha önceki satırları belirtin.
:::

::: exercise exr:hilp-six-signs {level=1}
$c_n$, tam olarak $n$ tane $0$, $S$ ve $+$ sembolü içeren kapalı terimlerin sayısı olsun. Neden
$$ c_{n + 1} = c_n + \sum_{i + j = n} c_i c_j \qquad (n \ge 1, \; i, j \ge 1) , $$
eşitliğinin geçerli olduğunu açıklayın ve $c_1, \dots, c_5 = 1, 1, 2, 4, 9$ değerlerinden $c_6$'yı hesaplayın.
:::

::: exercise exr:hilp-which-pi-one {level=1}
Bu cümlelerden hangileri yazıldıkları biçimde $\Pi_1$ cümlesidir? Öbürlerinin her biri için, bulabilirseniz denk bir $\Pi_1$ cümlesi bulun.

1. $\forall x \, \forall y \; x \cdot y = y \cdot x$
2. $\exists x \; x \cdot x = \bar{2}$
3. $\forall x \, \exists y < S(x) \; ( y + y = x \vee S(y + y) = x )$
4. $\forall x \, \exists y \; ( x < y \wedge \mathrm{Prime}(y) )$
5. $\neg \exists x \, \exists y \; ( \bar{0} < y \wedge x \cdot x = \bar{2} \cdot (y \cdot y) )$
:::

::: exercise exr:hilp-multiplication {level=1}
F5 çarpmayı $\operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$ ile tanımlar (@prop:prec-arithmetic).

1. İşin içine giren bütün sembollerin tanımlayıcı eşitliklerini yazın ve $\mathsf{PRA}$'da $x \cdot 0 = 0$ ve $x \cdot S(y) = x \cdot y + x$ eşitliklerini türetin.
2. $\mathsf{PRA}$'da $0 \cdot x = 0$ olduğunu ispatlayın.
:::

::: exercise exr:hilp-new-rule {level=2}
@sec:hilp-opening kısmındaki hesaba tek bir kural ekliyoruz.

1. Yeni kural $t + u = v$'den $t = v$'ye gitsin. $0 = S0$ eşitliğini türetin.
2. Yeni kural, öncülsüz $t + u = u + t$ olsun. $0 = S0$'ın yine türetimi olmadığını gösterin. Yeni eşitlikler elde eder miyiz?
:::

::: exercise exr:hilp-associative {level=2}
$\mathsf{PRA}$'da $(x + y) + z = x + (y + z)$ olduğunu ispatlayın. Tümevarım formülünün ne olduğunu ve hangi değişkenlerin sabit kaldığını söyleyin.
:::

::: exercise exr:hilp-trichotomy {level=2}
Farkın eşitlikleri $\operatorname{pred}(0) = 0$, $\operatorname{pred}(S(x)) = x$, $x \mathbin{\dot -} 0 = x$ ve $x \mathbin{\dot -} S(y) = \operatorname{pred}(x \mathbin{\dot -} y)$'dir. $x < y$'nin $y \mathbin{\dot -} x \ne 0$ demek olduğunu hatırlayın. Her seferinde niceleyicisiz bir formül için tek bir değişken üzerinde tümevarımla, $\mathsf{PRA}$'da şunları ispatlayın:

1. $S(x) \mathbin{\dot -} S(y) = x \mathbin{\dot -} y$ ve $(x + u) \mathbin{\dot -} x = u$;
2. $x \mathbin{\dot -} y = 0 \vee y + (x \mathbin{\dot -} y) = x$;
3. $x \mathbin{\dot -} y = 0 \rightarrow y = x + (y \mathbin{\dot -} x)$;
4. hem $x \mathbin{\dot -} y = 0$ hem $y \mathbin{\dot -} x = 0$ ancak ve ancak $x = y$ ise geçerlidir;
5. $x < y$, $x = y$, $y < x$ bağıntılarından tam olarak biri sağlanır ve $x \mathbin{\dot -} y = 0$ ancak ve ancak $x < y$ ya da $x = y$ ise geçerlidir.
:::

::: exercise exr:hilp-cases {level=2}
$A(\vec{x})$, $\mathsf{PRA}$'nın niceleyicisiz bir formülü, $f$ ve $g$ de fonksiyon sembolleri olsun. Öyle bir $h$ fonksiyon sembolü bulun ki $\mathsf{PRA}$ şunu ispatlasın:
$$ ( A(\vec{x}) \rightarrow h(\vec{x}) = f(\vec{x}) ) \wedge ( \neg A(\vec{x}) \rightarrow h(\vec{x}) = g(\vec{x}) ) . $$
:::

::: exercise exr:hilp-twin-primes {level=2}
İkiz asal sanısı, $y + 2$ de asal olacak biçimde sonsuz sayıda $y$ asalının bulunduğunu söyler.

1. Sanıyı $\mathrm{Prime}$ formülüyle $\mathcal{L}_A$'nın bir cümlesi olarak yazın. Bu cümle neden $\Pi_1$ biçiminde değildir?
2. Birinin şunu ispatladığını varsayın: Her $x$ için $x < y \le (x + 10) \cdot (x + 10)$ olan böyle bir $y$ vardır. O zaman hangi $\Pi_1$ cümlesi ispatlanmıştır?
3. @prop:hilp-real-statements, sanının kümeler teorisindeki bir ispatı hakkında neden hiçbir şey söylemez? Kümeler teorisi tutarlıysa ve sanıyı ispatlıyorsa ne yanlış olabilir?
:::

::: exercise exr:hilp-from-lob {level=2}
Löb teoremi (@thm:ginc-lob), F5'in $\mathsf{PA}$'yı içeren $T$ teorileri için şunu söyler: $T \vdash \Box_T A \rightarrow A$ ise $T \vdash A$. Böyle bir teorinin, tutarlıysa $\mathrm{Con}_T$'yi ispatlamadığını bundan türetin.
:::

::: exercise exr:hilp-compose {level=2}
$\iota$, $S$'nin $T$'de tanım kümesi $\delta$ olan bir yorumu, $\kappa$ da $T$'nin $U$'da tanım kümesi $\varepsilon$ olan bir yorumu olsun. Bu teorilerin her birinin dilinde sonlu sayıda sembol vardır.

1. $S$'nin $U$'da bir yorumunu tanımlayın. Tanım kümesi nedir?
2. $U$'nun, $S$'nin her aksiyomunun çevirisini ispatladığını gösterin.
3. $\iota$ ve $\kappa$'nın @thm:hilp-relative teoreminin koşullarından birini sağladığını varsayın. $\mathsf{PRA}$, $S$ ve $U$ hakkında ne ispatlar?
:::

::: exercise exr:hilp-finite-extension {level=2}
$T$ tutarlı bir teori, $A$ da onun dilinde bir cümle olsun.

1. Şunu gösterin: $T$, $A$'yı ispatlamıyorsa $\neg A$ aksiyomu eklenmiş $T$ tutarlıdır.
2. $A$, $T$'den bağımsız olsun: $T$, $A$'yı da $\neg A$'yı da ispatlamasın. $T$'nin, her biri tek bir aksiyomla yapılan ve birbiriyle çelişen iki tutarlı genişlemesinin olduğu sonucunu çıkarın.
3. $\mathsf{PA}$'yı içeren ve yanlış bir $\Sigma_1$ cümlesi ispatlayan tutarlı bir teori bulun. Bu neden @prop:hilp-real-statements ile çelişmez?
:::

::: exercise exr:hilp-bare-interpretation {level=3}
$\mathsf{PA}^{+}$, $\mathrm{Con}_{\mathsf{PA}}$ aksiyomu eklenmiş $\mathsf{PA}$ olsun. $\alpha_n$, $n$ sayısı $0 = 1$'in $\mathsf{PA}^{+}$'da bir ispatını kodluyorsa $0 = 1$ cümlesi, kodlamıyorsa $0 = 0$ cümlesi olsun. $S$ teorisinin aksiyomları $\mathsf{PA}$'nın aksiyomları ve bütün $\alpha_n$ cümleleridir.

1. $S$'nin aksiyomlarının ilkel özyinelemeli bir listesi olduğunu ve $S$'nin teoremlerinin $\mathsf{PA}$'nınkilerle aynı olduğunu gösterin. Demek ki hiçbir şeyi değiştirmeyen çeviri, $S$'nin $\mathsf{PA}$'daki bir yorumudur.
2. $\mathsf{PRA} \vdash \mathrm{Con}_S \rightarrow \mathrm{Con}_{\mathsf{PA}^{+}}$ olduğunu gösterin.
3. $\mathsf{PRA}$'nın $\mathrm{Con}_{\mathsf{PA}} \rightarrow \mathrm{Con}_S$'yi ispatlamadığı sonucunu çıkarın. @thm:hilp-relative teoreminin hangi koşulu sağlanmaz?
:::

::: exercise exr:hilp-strange-axioms {level=3}
$\alpha$, $\mathsf{PA}$'nın aksiyomlarının ilkel özyinelemeli bir listesi olsun. $\mathrm{Ax}^{*}(y)$ şunu söylesin: “$y = \alpha(n)$ olan ve $0 = 1$'in yalnızca $\alpha(0), \dots, \alpha(n)$ aksiyomlarını kullanan hiçbir türetiminin bulunmadığı bir $n$ sayısı vardır.”

1. $\mathrm{Ax}^{*}(y)$'nin tam olarak $\mathsf{PA}$'nın aksiyomlarının kodları için doğru olduğunu gösterin.
2. $\mathrm{Con}^{*}$, açık varsayımlarının hepsi $\mathrm{Ax}^{*}$'ı sağlayan hiçbir türetimin $0 = 1$ ile bitmediğini söylesin. $\mathsf{PA}$'nın $\mathrm{Con}^{*}$'ı ispatladığını gösterin. $\mathsf{PA}$'nın, açık varsayımı olmayan hiçbir türetimin $0 = 1$ ile bitmediğini ispatladığını kullanabilirsiniz.
3. Bu neden @thm:hilp-second ile çelişmez?
:::

::: exercise exr:hilp-least-number {level=3}
$A(y)$, $\mathsf{PRA}$'nın niceleyicisiz bir formülü olsun. Sabit kalan başka değişkenler içerebilir. $b$ fonksiyonunun özyinelemesi şöyledir: $b(0) = 1$; $b(z) = 1$ ve $\neg A(z)$ ise $b(S(z)) = 1$, aksi hâlde $b(S(z)) = 0$.

1. $b(z) = 0$ olduğunda $c(z)$ değeri $A(y)$'yi sağlayan en küçük $y$ olacak biçimde bir $c$ fonksiyonu tanımlayın. Özyinelemesini yazın.
2. $\mathsf{PRA}$'da şunu ispatlayın: $b(z) = 1$ ya da hem $c(z) < z$ hem $A(c(z))$ hem $b(c(z)) = 1$.
3. $\mathsf{PRA}$'da şunu ispatlayın: $b(z) = 1$ ve $v < z$ ise $\neg A(v)$. $b(z) = 1$'in $\forall v < z \, \neg A(v)$'ye denk olduğu sonucunu çıkarın.
4. $\mathsf{PRA}$'da en küçük sayı ilkesini ispatlayın: $A(z) \rightarrow \exists y \, ( A(y) \wedge \forall v < y \, \neg A(v) )$.
:::

::: exercise exr:hilp-pi-one-reflection {level=4 source=zach2007}
$T$, $\mathsf{PRA}$'yı içersin ve aksiyomlarının ilkel özyinelemeli bir listesi olsun. Bu alıştırma Hilbert'in 1928'de söylediğini ispatlar: Tutarlılığın sonlucu bir ispatı, gerçek önermelerin ideal ispatlarını sonlucu kılar. $\theta(x)$, $\mathsf{PRA}$'nın niceleyicisiz bir formülü olsun ve $T \vdash \theta^{\circ}(x)$ olduğunu varsayın.

1. $\mathsf{PRA}$'nın, $k(x)$'in $\theta^{\circ}(\dot{x})$'in $T$'de bir ispatı olduğunu ispatladığı bir $k$ fonksiyonu bulun.
2. $\mathsf{PRA}$'nın şunu ispatladığını gösterin: $\neg \theta(x)$ ise $T$'de $\neg \theta^{\circ}(\dot{x})$'in bir ispatı vardır.
3. $\mathsf{PRA} \vdash \mathrm{Con}_T \rightarrow \theta(x)$ sonucunu çıkarın.
4. $T$, $\neg \mathrm{Con}_{\mathsf{PA}}$ aksiyomu eklenmiş $\mathsf{PA}$ olsun. $T$'nin ispatladığı ve $\mathrm{Con}_T$ aksiyomu eklenmiş $\mathsf{PRA}$'nın ispatlamadığı bir $\Sigma_1$ cümlesi verin. $\mathsf{PRA}$ ve $\mathrm{Con}_T$'nin doğal sayılarda doğru olduğunu kullanabilirsiniz.
:::

::: exercise exr:hilp-seven-signs {level=2 compute=true}
En çok $n$ sembollü kapalı terimleri listeleyen ve bu terimler arasında yeni bir eşitlik çıkmayana kadar @sec:hilp-opening kısmındaki kuralları uygulayan bir program yazın. $n = 6$ ve $n = 7$ için kaç eşitlik bulur? Bunu, $S$ sembollerinin sayısı aynı olan terim ikililerinin sayısıyla karşılaştırın.
:::

::: exercise exr:hilp-lean-invariant {level=3 lean=true}
@sec:hilp-opening kısmındaki hesabı Lean'de yazın: kapalı terimler için tümevarımsal bir `Tm` tipi ve sekiz kuralın her biri için bir kurucusu olan tümevarımsal bir `Der : Tm → Tm → Prop` ailesi. Bir terimin $S$ sembollerinin sayısını tanımlayın, türetilebilir bir eşitliğin iki yanında bu sayının aynı olduğunu ispatlayın ve `Der zero (succ zero)` önermesinin yanlış olduğu sonucunu çıkarın.
:::
