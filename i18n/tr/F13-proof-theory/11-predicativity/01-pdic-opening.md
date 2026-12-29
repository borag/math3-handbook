---
title: "ε₀'dan sonra"
source: content/F13-proof-theory/11-predicativity/01-pdic-opening.md
source_hash: "66b590ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4'te Peano aritmetiği $\varepsilon_0$'ın altındaki her ordinale ulaşır, $\varepsilon_0$'a ise ulaşmaz (@thm:gent-lower, @thm:gent-ordinal). Ama ordinaller sürer. $\varepsilon_0$'dan sonra ne gelir ve onu nasıl yazarız?

## Sıradaki durak

Tek bir yeni sözcükle, $\varepsilon_0$ ile, eski işlemler yeniden işe yarar. $\varepsilon_0$'dan sonra $\varepsilon_0 + 1$, $\varepsilon_0 + \omega$, $\varepsilon_0 \cdot 2$, sonra $\varepsilon_0 \cdot \omega = \omega^{\varepsilon_0 + 1}$, sonra $\varepsilon_0^2 = \omega^{\varepsilon_0 \cdot 2}$ gelir ve bu böyle sürer. Bu nerede biter?

::: example ex:pdic-epsilon-one ($\varepsilon_0 + 1$ üzerindeki kuleler)
$\alpha_0 = \varepsilon_0 + 1$ ile başlayın ve kuvvet alın: $\alpha_{n + 1} = \omega^{\alpha_n}$. $\omega^{\varepsilon_0} = \varepsilon_0$ olduğundan kuvvet yasaları (@prop:oar-exp-laws) şunu verir:

$$ \alpha_1 = \omega^{\varepsilon_0} \cdot \omega = \varepsilon_0 \cdot \omega , \qquad \alpha_2 = \omega^{\varepsilon_0 \cdot \omega} = \varepsilon_0^{\omega} , \qquad \alpha_3 = \omega^{\varepsilon_0^{\omega}} = \varepsilon_0^{\varepsilon_0^{\omega}} . $$

Son adım için $\varepsilon_0^{\omega} = \varepsilon_0^{1 + \omega} = \varepsilon_0 \cdot \varepsilon_0^{\omega}$'dır, dolayısıyla $\omega^{\varepsilon_0^{\omega}} = (\omega^{\varepsilon_0})^{\varepsilon_0^{\omega}}$ olur. Dizi yükselir, çünkü $\alpha_0 < \alpha_1$'dir ve daha büyük üsler daha büyük kuvvetler verir. @thm:tfr-fixed-point gereğince limiti, $\alpha \ge \varepsilon_0 + 1$ ve $\omega^{\alpha} = \alpha$ olan en küçük $\alpha$'dır. Demek ki limit, $\omega$'nın kuvvetini almanın yerinden oynatmadığı ikinci ordinaldir. Ona $\varepsilon_1$ deriz.
:::

Aynı biçimde $\varepsilon_{\alpha + 1}$, $\varepsilon_{\alpha} + 1$ üzerindeki kulelerin limitidir. Bir $\lambda$ limitinde $\varepsilon_{\lambda} = \sup_{\alpha < \lambda} \varepsilon_{\alpha}$ alırız. Demek ki $\omega^{\alpha} = \alpha$ olan ordinaller sıralarıyla şöyle listelenir: $\varepsilon_0, \varepsilon_1, \dots, \varepsilon_{\omega}, \dots, \varepsilon_{\varepsilon_0}, \dots$

## Liste de takılır

$\alpha \mapsto \varepsilon_{\alpha}$ fonksiyonu hızlı büyür. Yine de yerinden oynatmadığı ordinaller vardır. $0$, $\varepsilon_0$, $\varepsilon_{\varepsilon_0}$ ve devamını alın. Bu dizinin $\kappa$ limiti için $\varepsilon_{\kappa} = \kappa$'dır. $\kappa$'nın altındaki ordinallere ad verir ve yalnızca toplamları, $\omega$'nın kuvvetlerini ve $\varepsilon$ fonksiyonunu kullanırsanız $\kappa$'nın altında kalırsınız.

Demek ki $\varepsilon_{\alpha} = \alpha$ olan $\alpha$ ordinallerini listeleyen başka bir fonksiyona ihtiyacımız vardır. O da takılır. Aşağıdaki tablo fonksiyonları, bütün bölümde yapacağımız gibi, 0'dan başlayarak sayar.

| Fonksiyon | Listelediği | İlk takıldığı yer |
| --- | --- | --- |
| $\varphi_0(\alpha) = \omega^{\alpha}$ | $\omega$'nın kuvvetleri | $\varphi_1(0) = \varepsilon_0$ |
| $\varphi_1(\alpha) = \varepsilon_{\alpha}$ | $\varphi_0(\alpha) = \alpha$ olan $\alpha$'lar | $\varphi_2(0) = \kappa$ |
| $\varphi_2(\alpha)$ | $\varphi_1(\alpha) = \alpha$ olan $\alpha$'lar | $\varphi_3(0)$ |
| $\varphi_3(\alpha)$ | $\varphi_2(\alpha) = \alpha$ olan $\alpha$'lar | $\varphi_4(0)$ |

Sözcükler bitince sonraki sayıyı alırız. Ama daha fazlasını da yapabiliriz: $n$ sonlu olmak üzere bütün $\varphi_n$'lerden sonra, bu fonksiyonların *hiçbirinin* yerinden oynatmadığı ordinaller vardır ve onları $\varphi_{\omega}$ listeler. Ardından $\varphi_{\omega + 1}$ gelir. Fonksiyonları ordinaller sayar ve birçok ordinal için adımız vardır: $\varphi_{\varepsilon_0}(0)$ iyi bir addır, $\varphi_{\varphi_2(0)}(0)$ da öyle.

Bu yolla, bir fonksiyon bitince takılmayız. Yalnızca *sayma* takılınca takılırız. Bu, $\varphi_{\alpha}(0) = \alpha$ olan bir $\alpha$ ordinalinde olur. Böyle bir ordinali bir $\varphi_{\alpha}$ fonksiyonuyla yazmak için fonksiyonun numarası olarak $\alpha$ gerekirdi, yani aradığımız adın kendisi gerekirdi. Bu türden ilk ordinal $\Gamma_0$'dır.

$\Gamma_0$'a yeni bir ad verip sürdürebilirdik; Bölüm 12'nin böyle adlara ihtiyacı vardır. Ama $\Gamma_0$'daki son, $\varepsilon_0$'daki ya da $\varepsilon_1$'deki sondan başka türdendir. Daha önceki *bütün* sonların nasıl geçileceğini söyleyen bir kuralın sonudur.

## Ordinalin yeniden ortaya çıktığı yerler

$\Gamma_0$ yalnızca adlarla oynanan bir oyunun sonu olsaydı ona bir bölüm gerekmezdi. Onunla başka üç yerde karşılaşacağız.

1. *Düzeylere konmuş kümeler.* Biri, bir kümenin bir tanımını yalnızca daha alt düzeylerdeki kümelerden söz ediyorsa kabul eder ve bir düzeyi yalnızca ondan önceki düzeylerin iyi sıralı olduğu ispatlanmışsa kabul eder. @sec:pdic-gamma kısmında bu adımlar $\Gamma_0$'ın altındaki ordinallere götürür, başka hiçbirine götürmez.
2. *Bölüm 10'un bir teorisi.* $\mathsf{ATR}_0$'ın, @def:gent-proof-theoretic-ordinal anlamında, ispat teorisi ordinali $\Gamma_0$'dır (@thm:pdic-atr).
3. *Sonlu ağaçlar.* J. B. Kruskal 1960'ta, sonsuz sayıda sonlu ağaç arasında her zaman, sonraki bir ağaca gömülebilen bir ağaç olduğunu ispatladı [@kruskal1960]. @sec:pdic-kruskal kısmında $\Gamma_0$'ın altındaki her ordinal böyle bir ağaca dönüşür.

Üç yerde de bir türetim ya da bir ağaç, $\varphi_{\alpha}$ fonksiyonlarıyla bir ordinale dönüştürülür. Bu yüzden onlarla başlıyoruz.

::: check chk:pdic-opening

1. $\omega^{\varepsilon_0 \cdot 2 + 1}$'i $\varepsilon_0$ ve $\omega$'nın bir çarpımı olarak yazın.
2. $\varepsilon_0, \omega^{\varepsilon_0}, \omega^{\omega^{\varepsilon_0}}, \dots$ dizisi neden $\varepsilon_1$'e götürmez?
3. $\varepsilon_0 \cdot 2$'nin $\varepsilon_{\alpha}$ ordinallerinden biri olmadığını gösterin.
:::
