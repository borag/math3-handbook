---
title: "Sonsuz ranklı kesmeler"
source: content/F13-proof-theory/11-predicativity/06-pdic-elimination.md
source_hash: "1ed6cf20"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4'te bir türetimin kesmelerinin rankları sonluydu ve hepsi için ortak bir $\rho$ sınırı vardı. En büyük ranklı kesmeleri kaldırdık, sonra bir küçük ranklıları, ve $\rho$ adımdan sonra hiç kesme kalmadı. Şimdi $\forall X^1$ içeren bir formül üzerindeki bir kesmenin rankı en az $\omega$'dır. Kesme rankları $0, 1, 2, \dots$ sayılarının hepsiyse, başlanacak bir en büyük rank yoktur. Nasıl başlarız?

## Ordinal kesme ranklı hesap

$\vdash^{\alpha}_{\rho} \Gamma$'yı @def:gent-omega-rule içindeki gibi, ama şimdi @def:pdic-ramified kurallarıyla ve bir $\rho$ ordinaliyle yazarız: Yükseklik en çok $\alpha$'dır ve her kesme formülünün rankı $\rho$'nun altındadır. $\rho = 0$ ile kesme yoktur. @lem:gent-inversion aynı ispatla geçerlidir ve yeni niceleyicinin terslenmesi de elimizdedir:

$$ \text{eğer } \vdash^{\alpha}_{\rho} \Gamma, \forall X^{\beta} F(X^{\beta}) , \ \text{o zaman } \vdash^{\alpha}_{\rho} \Gamma, F(A) \text{, her küme için: } A \text{, düzeyi şunun altında: } \beta . $$ {#eq:pdic-inversion}

İspat, sayıların yerinde kümelerle, $\forall x$ için olan ispattır.

Yükseklikler artık $\varepsilon_0$'ın altında kalmaz. Bu yüzden $\alpha \oplus \beta$ doğal toplamına bütün ordinaller için ihtiyacımız vardır. Bu toplam @def:onot-natural-sum içindeki gibi tanımlanır: İki ordinali de Cantor normal biçiminde yazın ve bütün terimleri büyüklüğe göre sıralayın. @prop:onot-natural-sum ispatı böyle biçimleri karşılaştırır ve üslerin $\varepsilon_0$'ın altında olmasını kullanmaz. Demek ki doğal toplam değişmelidir, bir parçası büyürse büyür ve $\alpha, \beta < \omega^{\gamma}$ ise $\alpha \oplus \beta < \omega^{\gamma}$ olur.

::: lemma lem:pdic-reduction (Kümelerle indirgeme) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$C$, $\operatorname{rk}(C) = \rho$ olan bir formül olsun. $\vdash^{\alpha}_{\rho} \Gamma, C$ ve $\vdash^{\beta}_{\rho} \Gamma, \neg C$ ise $\vdash^{\alpha \oplus \beta}_{\rho} \Gamma$ olur.
:::

::: proof
@lem:gent-reduction ispatını, $\beta$ üzerinde tümevarımla izleriz. Oradaki son durumda yeni kesme formülünün rankı $\rho - 1$'di. İhtiyacımız olan tek şey bu rankın $\rho$'nun altında olmasıdır. Tek yeni durum, ikinci türetimin son kuralının esas formülü $\neg C = \exists X^{\delta} \, \neg F(X^{\delta})$ olmak üzere, $C = \forall X^{\delta} F(X^{\delta})$ durumu ya da $C$ ile $\neg C$'nin yer değiştirdiği aynı durumdur.

Bu kuralın öncülü, düzeyi $\delta$'nın altında olan bir $A$ kümesi için $\Gamma, \neg C, \neg F(A)$'dır ve yüksekliği bir $\beta' < \beta$'dır. Tümevarım hipotezi $\neg C$'yi kaldırır ve $\vdash^{\alpha \oplus \beta'}_{\rho} \Gamma, \neg F(A)$ verir. @eq:pdic-inversion gereğince birinci türetim $\vdash^{\alpha}_{\rho} \Gamma, F(A)$ verir. Şimdi $F(A)$ üzerinde bir kesme yapın. @lem:pdic-instance-rank gereğince rankı $\rho$'nun altındadır, dolayısıyla kesmeye izin vardır. İki yükseklik de $\alpha \oplus \beta$'dan küçüktür.

Son kuralın esas formülü başka bir formülse kural, oradaki Durum 2 gibi, hipotezden sonra uygulanır. Bu, çok sayıda öncülü olan $\forall X^{\delta}$ kuralını da kapsar.
:::

Düzeyler işlerini burada yapar. Bir $F(A)$ örneğinin rankı $C$'nin rankından büyük olabilseydi, bir kesmenin yerine yalnızca daha kötüsünü koymuş olurduk.

Elemenin bir adımı artık eskisi gibi yürür ve $2^{\alpha}$ yerine $\omega^{\alpha}$ kullanırız:

$$ \text{eğer } \vdash^{\alpha}_{\beta + 1} \Gamma , \ \text{o zaman } \vdash^{\omega^{\alpha}}_{\beta} \Gamma . $$ {#eq:pdic-one-step}

İspat $\alpha$ üzerinde bir tümevarımdır. Yalnızca, rankı $\beta$ olan bir son kesme ilginçtir. $\gamma < \alpha$, onun üstündeki iki yüksekliğin büyüğü olsun. Hipotez ve @lem:pdic-reduction, $\omega^{\gamma} \oplus \omega^{\gamma} = \omega^{\gamma} \cdot 2 < \omega^{\gamma + 1} \le \omega^{\alpha}$ yüksekliğini verir.

## Sonsuz sayıda rank birden

$\varphi_0$ fonksiyonu bir ranka karşılık gelir. $\varphi_1$'in $\omega$ ranka, $\varphi_2$'nin $\omega^2$ ranka karşılık geldiğini ve bunun böyle sürdüğünü göreceğiz.

::: theorem thm:pdic-predicative-elimination (Yüklemsel kesme elemesi) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\alpha$, $\beta$ ve $\gamma$ ordinal olsun. $\vdash^{\alpha}_{\beta + \omega^{\gamma}} \Gamma$ ise $\vdash^{\varphi_{\gamma}(\alpha)}_{\beta} \Gamma$ olur.
:::

*Fikir.* Aksiyomlardan başlayarak ilerleyin ve her kesmeyi, karşınıza çıkar çıkmaz temizleyin. Bir kesmeye geldiğimizde onun üstündeki iki türetim zaten temizdir. Bu bir kesmenin tek bir $\beta + \sigma$ rankı vardır ve $\sigma < \omega^{\gamma}$'dır. Demek ki teoremin yalnızca daha küçük bir $\delta < \gamma$ durumuna, sonlu kez ihtiyacımız vardır. $\varphi_{\delta}$ ise $\varphi_{\gamma}(\alpha)$'yı yerinden oynatmaz, dolayısıyla bunların hepsi onun altına sığar.

::: proof
$\gamma$ üzerinde, bütün $\alpha$, $\beta$ ve $\Gamma$ için tümevarım kullanırız. $\gamma = 0$ durumu @eq:pdic-one-step ifadesidir. $\gamma > 0$ olsun ve teorem bütün $\delta < \gamma$ için geçerli olsun. Şimdi $\alpha$ üzerinde tümevarım kullanırız. Bir aksiyomun her yüksekliği vardır.

*Son kural bir kesme değildir ya da kesme formülünün rankı $\beta$'nın altındadır.* Öncüllerinin yükseklikleri $\alpha_i < \alpha$'dır. $\alpha$ üzerindeki hipotez gereğince öncüllerin, yükseklikleri $\varphi_{\gamma}(\alpha_i)$ olan ve kesmelerinin rankı $\beta$'nın altında olan türetimleri vardır. $\varphi_{\gamma}(\alpha_i) < \varphi_{\gamma}(\alpha)$ olduğundan aynı kural iddiayı verir.

*Son kural, $\operatorname{rk}(C) = \beta + \sigma$ olan bir $C$ üzerinde bir kesmedir; burada $\sigma < \omega^{\gamma}$'dır.* $\alpha_0 < \alpha$, iki öncülün yüksekliklerinin büyüğü olsun. $\alpha$ üzerindeki hipotez gereğince iki öncülün de, yüksekliği $\varphi_{\gamma}(\alpha_0)$ olan ve kesmelerinin rankı $\beta$'nın altında olan türetimleri vardır. $C$ üzerindeki kesmeyi yeniden yapar ve şunu elde ederiz:
$$ \vdash^{\eta}_{\beta + \sigma + 1} \Gamma \qquad \text{burada } \eta = \varphi_{\gamma}(\alpha_0) + 1 . $$
$\gamma > 0$ olduğundan $\sigma + 1 < \omega^{\gamma}$ da geçerlidir. Demek ki Cantor normal biçimi gereğince $\sigma + 1 \le \omega^{\delta} \cdot n$ olan bir $\delta < \gamma$ ve bir $n$ sayısı vardır. Dolayısıyla kesmelerin rankları $\beta + \omega^{\delta} \cdot n$'nin altındadır. Teorem $\delta$ için, $\beta$'nın yerinde $\beta + \omega^{\delta} \cdot (n - 1)$ ile, $\varphi_{\delta}(\eta)$ yüksekliğini ve $\beta + \omega^{\delta} \cdot (n - 1)$'in altında kesmeler verir. Böyle $n$ adımdan sonra kesmelerin rankları $\beta$'nın altındadır ve yükseklik $\varphi_{\delta}(\varphi_{\delta}(\dots \varphi_{\delta}(\eta) \dots))$'dır.

Geriye bu yüksekliğin $\varphi_{\gamma}(\alpha)$'nın altında olduğunu görmek kalır. Önce, $\varphi_{\gamma}(\alpha_0) < \varphi_{\gamma}(\alpha)$'dır ve $\varphi_{\gamma}(\alpha)$ bir limittir, dolayısıyla $\eta < \varphi_{\gamma}(\alpha)$ olur. Ayrıca $\xi < \varphi_{\gamma}(\alpha)$ ise $\varphi_{\delta}(\xi) < \varphi_{\delta}(\varphi_{\gamma}(\alpha)) = \varphi_{\gamma}(\alpha)$ olur. Demek ki $n$ adımın her birinde onun altında kalırız.
:::

::: example ex:pdic-heights (Yüksekliği $\omega$ olan bir türetim)
$\vdash^{\omega}_{\rho} \Gamma$ olsun. Teorem, $\beta = 0$ ile, kesmesiz türetimler verir. Yükseklikler @sec:pdic-veblen kısmındaki tablonun değerleridir.

| $\rho$: kesme rankları bunun altında | $\gamma$ | kesme formülleri | kesmesiz yükseklik |
| --- | --- | --- | --- |
| $1 = \omega^0$ | 0 | literaller | $\varphi_0(\omega) = \omega^{\omega}$ |
| $\omega = \omega^1$ | 1 | düzeyi 0 olan formüller | $\varphi_1(\omega) = \varepsilon_{\omega}$ |
| $\omega^2$ | 2 | bütün sonlu düzeylerin formülleri | $\varphi_2(\omega)$ |

@fig:pdic-elimination bu tablonun üç satırını gösterir. Başka $\rho$ sınırları için $\rho$'yu Cantor normal biçiminde yazın ve önce son terimi kaldırın. $\rho = \omega + 1$ için birinci adım $\omega^{\omega}$ yüksekliğini ve $\omega$'nın altında kesme rankları verir, ikinci adım ise $\varphi_1(\omega^{\omega}) = \varepsilon_{\omega^{\omega}}$ yüksekliğini verir.
:::

::: figure fig:pdic-elimination {fig=f13-pdic-elimination width=0.98}
Yüksekliği $\omega$ olan bir türetimden aşağı inen üç yol. Resim ölçekli değildir. Solda, kesme ranklarının ne kadar büyük olabileceği vardır. Bir ok, teoremin bir kullanımında hangi kesmelerin kaldırıldığını gösterir ve ucundaki kutuda yeni yükseklik vardır.
:::

$\mathsf{PA}$ için bu teorem Bölüm 4'ten daha azını verir. Orada bir türetimin bir $\omega + m$ yüksekliği ve kesme rankları için ortak bir *sonlu* sınırı vardır ve sonlu sayıda adım $\varepsilon_0$'ın altında bir yüksekliğe götürür. Yalnızca bütün rankların $\omega$'nın altında olduğunu söylersek teorem $\varepsilon_{\omega + m}$ verir. $\varphi_1$ fonksiyonu, sonlu rankların ortak bir sonlu sınırının olmadığı türetimler içindir. Bunlar $\forall X^1$ içeren formüller üzerinde kesme yapıldığında ortaya çıkar, çünkü bir $\forall X^1$ adımının üstünde bütün sonlu ranklarda örnekler vardır.

::: check chk:pdic-elimination

1. Bir türetimin yüksekliği $\varepsilon_0$'dır ve kesmelerinin rankı $\omega \cdot 2$'nin altındadır. Teorem kesmesiz hangi yüksekliği verir?
2. Teoremin ispatı, $\varphi_{\gamma}(\alpha)$'nın önceki fonksiyonların *ortak* bir sabit noktası olduğunu nerede kullanır?
3. $X^{\delta}$'nın yerine düzeyi $\delta$ olan kümelere izin verilirse @lem:pdic-reduction ispatında ne yanlış gider?
:::
