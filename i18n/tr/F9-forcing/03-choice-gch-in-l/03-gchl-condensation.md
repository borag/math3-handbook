---
title: Yoğunlaşma
source: content/F9-forcing/03-choice-gch-in-l/03-gchl-condensation.md
source_hash: "dfbdb095"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük bir $L_\delta$ aşaması alın ve elemanlarından sayılabilir sayıda seçin; seçim öyle olsun ki seçilen $X$ parçası aynı cümleleri sağlasın. $X$ kümesi boşluklarla doludur. $\omega_1$'i içerir ama sayılabilir ordinallerin büyük bölümünü içermez. Şimdi boşlukları kapatın. Ne elde ederiz?

$V_\delta$'nın ya da $H(\theta)$'nın bir alt modeli için cevap “sayılabilir geçişken bir küme”dir (@prop:absm-submodels). Bu kümede hangi cümlelerin doğru olduğunu öğreniriz ama onun hangi küme olduğunu öğrenmeyiz. $\mathbf{L}$ için cevap çok daha iyidir. Sonuç, bir $\beta$ ordinali için $L_\beta$'dır. Her yükseklikte yalnız bir inşa edilebilir dünya vardır.

## Lemma

Üzerinde genişleme aksiyomunun doğru olduğu bir $X$ kümesinin çöküşünü hatırlayın (@lem:absm-collapse). Bu, $(X, \in)$'den geçişken bir küme üzerine giden $\pi$ izomorfizmasıdır ve şöyle verilir:
$$ \pi(x) = \{\pi(y) : y \in x \cap X\} . $$ {#eq:gchl-collapse}

::: theorem thm:gchl-condensation (Yoğunlaşma lemması)
ZF şunu ispatlar. $\delta$, $\sigma$'nın $L_\delta$'da doğru olduğu bir ordinal olsun ve $(X, \in) \preccurlyeq (L_\delta, \in)$ olsun. $\pi : X \to M$, $X$'in çöküşü olsun. O zaman:

1. bir $\beta \le \delta$ limit ordinali için $M = L_\beta$'dır ve $\beta$, $X \cap \delta$'nın sıra tipidir;
2. $T \subseteq X$ geçişken bir küme ise her $x \in T$ için $\pi(x) = x$ olur;
3. $x, y \in X$ için $x <_{\mathbf{L}} y$, ancak ve ancak $\pi(x) <_{\mathbf{L}} \pi(y)$ ise doğrudur.
:::

Bu teoreme **yoğunlaşma lemması** (condensation lemma) deriz. @fig:gchl-condensation onu gösteriyor.

::: figure fig:gchl-condensation {fig=f9-gchl-condensation width=0.95}
Yoğunlaşma lemması. Solda $L_\delta$'nın boşlukları olan bir $X$ alt modeli. Alttaki $T$ parçası geçişkendir ve boşluğu yoktur. $\pi$ çöküşü boşlukları kapatır. Sonuç, $\beta \le \delta$ olan bir $L_\beta$ aşamasıdır ve $T$ olduğu yerde kalır.
:::

::: proof
$L_\delta$ aşaması geçişkendir, bu yüzden genişleme aksiyomu onda, dolayısıyla $X$'te de doğrudur. Çöküş vardır. Görüntüsü $M$ geçişken bir kümedir ve $\pi$, $(X, \in)$'den $(M, \in)$ üzerine bir izomorfizmadır.

*Madde 1.* $\sigma$ cümlesi $L_\delta$'da doğrudur. $X$ elemanter bir alt model olduğundan bu cümle $X$'te de doğrudur. İzomorf yapılar aynı cümleleri sağlar (@thm:fol-isomorphism-invariance), bu yüzden $\sigma$, $M$'de doğrudur. @thm:cstr-recognition gereğince, $M = L_\beta$ olur; burada $\beta = M \cap \mathbf{Ord}$ limit ordinalidir.

“$x$ bir ordinaldir” formülü $\Delta_0$'dır. $x \in X$ olsun. O zaman $x$, ancak ve ancak formül $L_\delta$'da $x$ için geçerliyse bir ordinaldir; bu da ancak ve ancak formül $X$'te $x$ için geçerliyse olur. Bu, ancak ve ancak formül $M$'de $\pi(x)$ için geçerliyse, yani ancak ve ancak $\pi(x)$ bir ordinal ise olur. Demek ki $\pi$, $X \cap \delta$'yı $\beta$ üzerine götürür ve sırayı korur. Bu, $\beta$'nın $X \cap \delta$'nın sıra tipi olduğunu söyler. Ters dönüşüm $j : \beta \to \delta$ artandır. $\delta < \beta$ olduğunu varsayalım. O zaman $j$, $\beta$'yı $\delta \subseteq \beta$ içine götürür, bu yüzden @lem:wo-increasing gereğince $j(\delta) \ge \delta$ olur. Ama $j$'nin bütün değerleri $\delta$'dan küçüktür. Demek ki $\beta \le \delta$ olur.

*Madde 2.* Bu, @lem:absm-collapse içindeki Madde 2'dir.

*Madde 3.* $\sigma$ cümlesi $L_\delta$'da ve $L_\beta$'da doğrudur. Bu yüzden @prop:gchl-order-absolute içindeki $\vartheta$ formülü, her ikisinde de $<_{\mathbf{L}}$ sıralamasını tanımlar. $x, y \in X$ ise $\vartheta(x, y)$, ancak ve ancak $X$'te doğruysa $L_\delta$'da doğrudur; bu da ancak ve ancak $\vartheta(\pi(x), \pi(y))$, $L_\beta$'da doğruysa olur.
:::

İspatın $X \preccurlyeq L_\delta$ koşulundan ne kullandığına bakın. İspat, $X$ ile $L_\delta$'nın dört formülde uyuşmasını gerektirir: genişleme aksiyomu, $\sigma$, “$x$ bir ordinaldir” ve $\vartheta$. Biz tam anlamıyla elemanter alt modeller kullanıyoruz, çünkü Löwenheim ve Skolem teoremi bunları ek bir bedel olmadan verir.

$X$ kümesinin kendisi genel olarak geçişken değildir ve bir aşama değildir. Yalnızca çöküşü öyledir. Ayrıca $\pi$, $X$'in birçok elemanını yerinden oynatır. Bir $x$ elemanı, $X$'in alt kümesi olan geçişken bir kümenin içindeyse $\pi$ onu yerinde tutar. $x$'in $X$'te olması yetmez.

::: remark rem:gchl-condensation-all
$M = L_\beta$ sonucu, $\sigma$ olsun ya da olmasın, her $\delta$ limit ordinali için doğrudur [@devlin1984]. Bunun için bütün limit aşamalarda doğru olan bir cümle yazılır ve bu cümlenin aksiyomları $\sigma$'nınkilerden çok daha zayıftır. Buna ihtiyacımız yok. Her ordinalin üstünde, $\sigma$'nın $L_\delta$'da doğru olduğu bir $\delta$ vardır ve her zaman böyle bir $\delta$ seçebiliriz.
:::

## ω₁'e ne olur

::: example ex:gchl-collapse-omega-two ($L_{\omega_2}$'nin sayılabilir bir alt modeli)
$\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. $\omega_2$ kardinali düzenlidir, bu yüzden $\sigma$, $L_{\omega_2}$'de doğrudur (@prop:cstr-l-kappa). $X \preccurlyeq L_{\omega_2}$ sayılabilir olsun.

*Sayılar.* Tarski ve Vaught testi gereğince (@thm:lsk-tarski-vaught), $L_{\omega_2}$'nin, $L_{\omega_2}$'de $X$'in elemanlarından tanımlanabilen her elemanı $X$'tedir. Demek ki $\omega \subseteq X$ ve $\omega \in X$ olur.

*Sayılabilir ordinaller.* $\gamma \in X$ sayılabilir bir ordinal, $\gamma > 0$ olsun. $\omega$'dan $\gamma$ üzerine bir $f$ fonksiyonu vardır. Bu fonksiyon $H(\omega_1)$'dedir ve @exr:cstr-h-omega-one gereğince $H(\omega_1) = L_{\omega_1}$ olur. Demek ki $L_{\omega_2}$, “$\omega$'dan $\gamma$ üzerine bir fonksiyon vardır” cümlesini sağlar. O zaman böyle bir $f$, $X$'tedir ve bütün $f(n)$ değerleri $X$'tedir. Demek ki $\gamma \subseteq X$ olur.

Bu, $X \cap \omega_1$'in geçişken olduğunu gösterir. Demek ki o bir $\alpha$ ordinalidir. $X$ sayılabilir olduğundan o da sayılabilirdir ve bir limit ordinaldir, çünkü $\gamma \in X$ olması $\gamma + 1 \in X$ verir.

*$\omega_1$ ordinali.* $\omega$'dan $\omega_1$ üzerine hiçbir fonksiyon yoktur, daha küçük $\gamma > 0$ ordinalleri için ise $L_{\omega_2}$'de böyle bir fonksiyon vardır. Demek ki $\omega_1$, $L_{\omega_2}$'de tanımlanabilir ve $\omega_1 \in X$ olur.

*Çöküş.* @thm:gchl-condensation gereğince çöküş $\pi : X \to L_\beta$'dır ve $\beta$ sayılabilir bir limit ordinaldir. $\alpha$ ordinali $X$'in geçişken bir alt kümesidir, bu yüzden $\gamma < \alpha$ için $\pi(\gamma) = \gamma$ olur. Şimdi @eq:gchl-collapse şunu verir:
$$ \pi(\omega_1) = \{\pi(\gamma) : \gamma \in X \cap \omega_1\} = \{\gamma : \gamma < \alpha\} = \alpha . $$
$L_\beta$'da $\alpha$ ordinali ilk sayılamaz ordinaldir. Dışarıdan ise onun sayılabilir olduğunu görürüz.

*$\omega_1$'in alt kümeleri.* $A \in X$ ve $A \subseteq \omega_1$ olsun. Aynı yolla şunu buluruz:
$$ \pi(A) = \{\pi(\gamma) : \gamma \in A \cap X\} = A \cap \alpha . $$ {#eq:gchl-restrict}
Çöküş, $A$'yı $\alpha$'da keser. Bir $x \in X$ gerçek sayısı için hiçbir şey kesilmez: $\pi(x) = x$ olur, çünkü $x \subseteq \omega \subseteq X$'tir.
:::

Bu örneğin son iki satırı tekrar tekrar kullanılır. *Sınırlı bir küme yerinde kalır, $\omega_1$'in bir alt kümesi ise $\alpha$'da kesilir.* İlk önerme, sonraki kısımda GCH'yi verir. İkincisi, @sec:gchl-diamond kısmında Jensen ilkesini verir.

::: pitfall
$\beta$ ordinali $\alpha$'dan çok daha büyük olabilir. Örnekte $\alpha$, $L_\beta$'nın $\omega_1$'idir ve $L_\beta$'nın birçok ordinali onun üstündedir, örneğin $\alpha + \alpha$. İki harf farklı işler yapar: $\alpha$, $X$'te boşlukların başladığı yerdir, $\beta$ ise küçük dünyanın yüksekliğidir.
:::

::: check chk:gchl-condensation
1. $\mathbf{V} = \mathbf{L}$ altında $X \preccurlyeq L_{\omega_2}$ sayılabilir olsun. $\pi(\omega_1 + 5)$ nedir? $\pi(\omega_1 \cdot 2)$ nedir?
2. $\{\omega_1\} \subseteq X$, $X$'in geçişken bir alt kümesi midir? @thm:gchl-condensation içindeki Madde 2, $\omega_1$ hakkında ne söyler?
3. $\mathbf{V} = \mathbf{L}$ ise sayılabilir bir $X \preccurlyeq L_{\omega_1}$'in çöküşü hangi kümedir?
4. $X \preccurlyeq V_{\omega + \omega}$ sayılabilir olsun. Çöküşünün bir $V_\beta$ olduğunu söyleyebilir miyiz?
:::
