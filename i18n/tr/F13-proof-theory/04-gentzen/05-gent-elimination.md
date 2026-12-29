---
title: Yeniden kesme elemesi
source: content/F13-proof-theory/04-gentzen/05-gent-elimination.md
source_hash: "eba518ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PA}(X)$'in her teoreminin artık sonsuz dallı bir türetimi vardır ve tümevarım kuralı ortadan kalkmıştır. Demek ki Bölüm 2'nin yöntemi yeniden işe yarar. İspatını, sayıların yerine ordinaller koyarak bir kez daha baştan sona izliyor ve ispatın ordinaller üzerinde hangi işlemlere ihtiyaç duyduğuna bakıyoruz.

## Hangi toplam?

@lem:focl-reduction içinde yükseklikleri $a$ ve $b$ olan iki türetim birleştirilmişti ve sonucun yüksekliği $a + b$'ydi. İspat iki olgu kullanıyordu: $b' < b$ için $a + b' < a + b$ ve $b > 0$ için $a < a + b$. Bölüm 2'de sağ ve sol türetim yer de değiştirebiliyordu. Demek ki değişmeli olan ve iki argümanda da kesin artan bir ordinal toplamına ihtiyacımız vardır. Olağan toplam böyle değildir, çünkü $1 + \omega = \omega$'dır. @sec:onot-natural-sum kısmındaki doğal toplam bunun için yapılmıştır.

Bundan sonra yükseklikler $\varepsilon_0$'ın altındaki ordinallerdir ve onları kod olarak yazarız. İspatlar bütün ordinaller için geçerlidir, ama daha fazlasına ihtiyacımız yoktur.

::: lemma lem:gent-reduction (İndirgeme) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$C$, $\operatorname{rk}(C) = \rho$ olan bir formül olsun. $\vdash^{\alpha}_{\rho} \Gamma, C$ ve $\vdash^{\beta}_{\rho} \Gamma, \neg C$ ise $\vdash^{\alpha \oplus \beta}_{\rho} \Gamma$ olur.
:::

::: proof
$C$, $X$'siz bir literalse $C$ ya da $\neg C$ yanlıştır. @lem:gent-inversion içindeki madde 5 onu kaldırır ve $\Gamma$'nın, yüksekliği $\alpha$ ya da $\beta$ olan bir türetimi vardır. İkisi de en çok $\alpha \oplus \beta$'dır.

Öbür durumlarda lemma $C$ ve $\neg C$'ye göre simetriktir, çünkü $\alpha \oplus \beta = \beta \oplus \alpha$'dır. Demek ki $\neg C$'nin bir $\neg X(n)$ formülü, bir tikel evetleme ya da bir $\exists x \, \neg B(x)$ formülü olduğunu varsayabiliriz. Aynı anda bütün $\Gamma$'lar için, $\beta$ üzerinde tümevarım kullanırız.

*Durum 1: $\Gamma, \neg C$ bir aksiyomdur.* Bunun için $\neg C$'ye gerek yoksa $\Gamma$ bir aksiyomdur. Gerek varsa $\neg C = \neg X(n)$'dir ve $X(n)$, $\Gamma$ içindedir. Bu, $C$ formülüdür. Demek ki $\Gamma, C$, $\Gamma$ sekuentidir ve yüksekliği $\alpha \le \alpha \oplus \beta$'dır.

*Durum 2: son kuralın esas formülü $\neg C$ değildir ya da son kural bir kesmedir.* Zayıflatma sayesinde öncüllerini $\Gamma, \Delta_i, \neg C$ olarak yazabiliriz. Burada $\Delta_i$'de yardımcı formül ya da kesme formülü vardır. Öncüllerin yükseklikleri $\beta_i < \beta$'dır. Öbür türetimin zayıflatılmasıyla $\vdash^{\alpha}_{\rho} \Gamma, \Delta_i, C$ olur. Hipotez $\vdash^{\alpha \oplus \beta_i}_{\rho} \Gamma, \Delta_i$ verir. Şimdi aynı kuralı kullanın. Sonuç $\Gamma$'dır. Yükseklik $\alpha \oplus \beta$'dır, çünkü her $i$ için $\alpha \oplus \beta_i < \alpha \oplus \beta$'dır (@prop:onot-natural-sum içindeki madde 2). Kural ω-kuralıysa sonsuz sayıda öncül vardır ve bu argüman her biri için geçerlidir.

*Durum 3: esas formül $\neg C$'dir.* $\neg C = \exists x \, \neg B(x)$, dolayısıyla $C = \forall x \, B(x)$ olsun. Zayıflatma sayesinde öncül, bir $n$ için $\Gamma, \neg C, \neg B(n)$'dir ve yüksekliği bir $\beta' < \beta$'dır. Hipotez şunu verir:
$$ \vdash^{\alpha \oplus \beta'}_{\rho} \Gamma, \neg B(n) . $$
@lem:gent-inversion içindeki madde 3 gereğince $\vdash^{\alpha}_{\rho} \Gamma, B(n)$ elimizdedir. $B(n)$ üzerinde bir kesme $\Gamma$'yı verir. $B(n)$'nin rankı $\rho - 1$'dir, dolayısıyla kesmeye izin vardır. $0 \le \beta' < \beta$ olduğundan $\alpha$ ve $\alpha \oplus \beta'$ yüksekliklerinin ikisi de $\alpha \oplus \beta$'dan küçüktür. $\neg C$, bir $\neg B_0 \vee \neg B_1$ tikel evetlemesiyse öncülde $\neg B_0$ ya da $\neg B_1$ vardır ve terslenmede madde 3'ün yerini madde 2 alır.
:::

::: example ex:gent-one-cut ($\forall x \, X(x)$ üzerinde bir kesme)
$C = \forall x \, X(x)$ ve $E = \exists x \, (X(x) \wedge \neg X(S(x)))$ olsun. Kesmenin sol öncülü @ex:gent-teeth içindeki taraktır, sağ öncül ise $C$'yi bir kez, 3 sayısı için kullanır.

| Satır | Sekuent | Kural | Yükseklik |
| --- | --- | --- | --- |
| 1 | $\neg X(0), \ E, \ \forall x \, X(x)$ | ω-kuralı, dişlerden | $\omega$ |
| 2 | $X(3), \ \exists x \, \neg X(x)$ | vardır, $X(3), \neg X(3)$ aksiyomundan | $1$ |
| 3 | $\neg X(0), \ E, \ X(3)$ | $\forall x \, X(x)$ üzerinde kesme, satır 1 ve 2'den | $\omega + 1$ |

İndirgeme Durum 3'tür. Satır 1'in terslenmesi $\neg X(0), E, X(3)$ dişini verir. $X(3), \neg X(3)$ aksiyomuyla $X(3)$ üzerinde kesme $\neg X(0), E, X(3)$'ü verir. Demek ki niceleyicili bir formül üzerindeki bir kesme, $X(3)$ üzerinde bir kesmeye dönüşür. Öbür sonsuz sayıdaki diş kullanılmaz.

Bu son kesmenin kesme formülü bir literaldir ve onu Durum 1 kaldırır: Sonuç, sol öncüldür. Geriye yüksekliği 6 olan diş kalır. Lemma ise birinci adımdan sonra yalnızca en çok $\omega \oplus 1 = \omega + 1$ olan bir yükseklik vaat eder.
:::

## Bir adımın bedeli bir üstel ifadedir

::: theorem thm:gent-cut-elimination (Sonsuz dallı hesap için kesme elemesi) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\alpha < \varepsilon_0$ ve $\rho$ bir doğal sayı olsun.

1. $\vdash^{\alpha}_{\rho + 1} \Gamma$ ise $\vdash^{2^\alpha}_{\rho} \Gamma$ olur.
2. $2_0(\alpha) = \alpha$ ve $2_{k + 1}(\alpha) = 2^{2_k(\alpha)}$ olmak üzere, $\vdash^{\alpha}_{\rho} \Gamma$ ise $\vdash^{2_\rho(\alpha)}_{0} \Gamma$ olur.
:::

::: proof
*Madde 1.* $\alpha$ üzerinde tümevarım kullanırız. Bir aksiyom olduğu gibi kalır. Önce son kuralın, rankı $\rho$ olan bir formül üzerinde bir kesme olmadığını varsayalım. Hipotez gereğince öncüllerinin, yükseklikleri $2^{\alpha_i}$ ve kesme rankı $\rho$ olan türetimleri vardır. Aynı kural $\Gamma$'yı verir ve $2^{\alpha_i} < 2^\alpha$'dır (@prop:oar-exp-laws). Şimdi son kural, $\operatorname{rk}(C) = \rho$ olan bir $C$ üzerinde bir kesme olsun ve $\gamma < \alpha$, onun üstündeki iki yüksekliğin büyüğü olsun. Hipotez ve zayıflatma $\vdash^{2^\gamma}_{\rho} \Gamma, C$ ve $\vdash^{2^\gamma}_{\rho} \Gamma, \neg C$ verir. @lem:gent-reduction gereğince $\Gamma$'nın şu yükseklikte bir türetimi vardır:
$$ 2^\gamma \oplus 2^\gamma = 2^{\gamma + 1} \le 2^\alpha . $$ {#eq:gent-double}
Eşitlik, @exr:onot-two-power içindeki madde 2'dir: $2^\gamma$ kodu, bir $\gamma'$ ve bir $n$ için $\omega^{\gamma'} \cdot 2^n$'dir ve iki kopyanın doğal toplamında $2^{n + 1}$ tane $\omega^{\gamma'}$ terimi vardır.

*Madde 2.* Madde 1'i sırayla $\rho, \rho - 1, \dots, 1$ kesme rankları için kullanın.
:::

::: example ex:gent-heights ($\omega + 5$'ten iki adım)
Bir türetimin yüksekliği $\omega + 5$, kesme rankı 2 olsun. Birinci adım, kesme rankı 1 olmak üzere şu yüksekliği verir:
$$ 2^{\omega + 5} = 2^\omega \cdot 2^5 = \omega \cdot 32 $$
İkinci adım, kesme rankı 0 olmak üzere şu yüksekliği verir:
$$ 2^{\omega \cdot 32} = (2^\omega)^{32} = \omega^{32} . $$
Sonsuz ordinaller için 2'nin bir kuvveti çoğu zaman beklenenden küçüktür, çünkü $2^\omega = \omega$'dır. Ama üçüncü bir adım $2^{\omega^{32}} = \omega^{\omega^{31}}$ verirdi ve ondan sonra kuleler büyür. @fig:gent-elimination, $\omega + 5$'ten başlayan ilk adımları ordinal doğrusu üzerinde gösterir.
:::

::: figure fig:gent-elimination {fig=f13-gent-elimination width=1.0}
Yüksekliği $\omega + 5$ olan bir türetim için kesmelerin elenmesindeki yükseklikler. Her ok en büyük ranklı kesmeleri kaldırır ve $\alpha$'nın yerine $2^\alpha$ koyar. Resim ölçekli değildir. Her adım $\varepsilon_0$'ın altında biter ve sonlu sayıda adım ona hiçbir zaman ulaşmaz.
:::

::: corollary cor:gent-below-epsilon ($\varepsilon_0$'ın altında kesmesiz türetimler) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\mathsf{PA}(X)$ bir $A$ cümlesini ispatlarsa $\vdash^{\alpha}_{0} A$ olan bir $\alpha < \varepsilon_0$ vardır. $\mathsf{PA}(X)$ teorisi tutarlıdır, dolayısıyla $\mathsf{PA}$ tutarlıdır.
:::

::: proof
@thm:gent-embedding gereğince $\vdash^{\omega + m}_{\rho} A$ elimizdedir. @thm:gent-cut-elimination gereğince $\alpha = 2_\rho(\omega + m)$ alabiliriz. $\gamma < \varepsilon_0$ ise $2^\gamma \le \omega^\gamma < \omega^{\varepsilon_0} = \varepsilon_0$ olur (@prop:oar-exp-laws ve @prop:oar-epsilon-zero). Demek ki $\alpha < \varepsilon_0$.

$\mathsf{PA}(X)$ tutarlı değilse $0 = 1$'i ispatlar. O zaman $0 = 1$'in kesmesiz bir türetimi vardır. Ama bu sekuent bir aksiyom değildir, çünkü $\bar{0} = \bar{1}$ yanlış bir literaldir. Bir kuralın sonucu da değildir: Kesmeye izin yoktur ve öbür her kuralın sonucunda, literal olmayan bir esas formül vardır.
:::

Ne kullandık? Son argüman bir türetimin yalnızca son kuralına bakar. Niceleyicili bir formülün doğruluğu onda geçmez. @lem:gent-reduction ve @thm:gent-cut-elimination ispatlarında da geçmez. Gömmede $\mathsf{Q}$'nun doğru cümleleri geçer ve bunlar basittir. Demek ki elemanter olmayan iki şey kalır. Türetimler sonsuz nesnelerdir ve $\varepsilon_0$'a kadar ordinaller boyunca tümevarım kullanırız. Kısım 4.8 sonsuz nesneleri kaldırır. Tümevarım kalır ve kalması da gerekir.

::: pitfall pit:gent-shorter (Daha kısa bir ispat değil)
Kümeler teorisinde bir ispat olarak @cor:gent-below-epsilon, kısa ispatı olan bir olguya giden uzun bir yoldur. @prop:gent-omega-sound, $\mathsf{PA}(X)$'in tutarlılığını zaten vermişti. Kazanç, $\alpha < \varepsilon_0$ sınırı ve argümanın biçimidir. Sınır, sonraki kısmın teoremlerini verir; biçim ise zayıf bir teoride gerçekleştirilebilir.
:::

::: check chk:gent-elimination

1. Bir türetimin yüksekliği $\omega + 1$, kesme rankı 3'tür. @thm:gent-cut-elimination kesmesiz bir türetim için hangi yüksekliği verir?
2. Durum 3'te $B(n)$ üzerindeki kesmenin sol yüksekliği $\alpha$'dır. Neden $\alpha < \alpha \oplus \beta$'dır?
3. $\alpha \oplus \beta$'nın yerine $\alpha + \beta$ yazar ve yine $C$ ile $\neg C$'nin yer değiştirebildiğini kullanırsak @lem:gent-reduction ispatının hangi adımı geçersiz olur?
4. $\varepsilon_0$'ın kendisi neden $2_\rho(\omega + m)$ yüksekliği olamaz?
:::
