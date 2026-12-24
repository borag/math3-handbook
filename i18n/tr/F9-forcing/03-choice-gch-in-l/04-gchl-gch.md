---
title: Genelleştirilmiş süreklilik hipotezi
source: content/F9-forcing/03-choice-gch-in-l/04-gchl-gch.md
source_hash: "79fe52a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık @sec:gchl-opening kısmındaki soruyu cevaplayabiliriz. Bir $x$ gerçek sayısı, bildiğimiz kadarıyla, sayılamaz bir aşamada ortaya çıkabilir. Onu sayılabilir bir alt modelde yakalarız ve çöküş onu sayılabilir bir aşamaya indirir.

## Bir kardinalin alt kümeleri erken gelir

::: lemma lem:gchl-subsets ($\kappa$'nın alt kümeleri $\kappa^+$'dan önce ortaya çıkar)
$\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. $\kappa$ sonsuz bir kardinal ve $A \subseteq \kappa$ olsun. O zaman $A \in L_{\kappa^+}$ olur.
:::

::: proof
$\mathbf{V} = \mathbf{L}$ gereğince $A$ kümesi bir aşamanın içindedir. @prop:cstr-l-kappa önermesinin 1. maddesi gereğince öyle bir $\delta > \kappa$ limit ordinali vardır ki $A \in L_\delta$ olur ve $\sigma$, $L_\delta$ içinde doğrudur.

*Büyüklüğü $\kappa$ olan bir alt model.* $\kappa \cup \{A\}$ kümesi $L_\delta$'nın bir alt kümesidir ve büyüklüğü $\kappa$'dır. Seçim aksiyomu doğrudur (@thm:gchl-choice). Bu yüzden Löwenheim ve Skolem'in aşağı yönlü teoremini genel biçimiyle kullanabiliriz (@rem:lsk-downward-general). Bu teorem şu koşulları sağlayan bir $X$ kümesi verir:
$$ \kappa \cup \{A\} \subseteq X, \qquad (X, \in) \preccurlyeq (L_\delta, \in), \qquad |X| = \kappa . $$

*Çöküş.* @thm:gchl-condensation gereğince çöküş, bir $\beta$ limit ordinali için bir $\pi : X \to L_\beta$ izomorfizmasıdır. $\kappa$ kümesi $X$'in geçişken bir alt kümesidir. Bu yüzden $\pi(\gamma) = \gamma$ eşitliği her $\gamma < \kappa$ için geçerlidir. $A \subseteq \kappa \subseteq X$ olduğundan şunu elde ederiz:
$$ \pi(A) = \{\pi(\gamma) : \gamma \in A \cap X\} = \{\gamma : \gamma \in A\} = A . $$
Demek ki $A \in L_\beta$ olur.

*Yükseklik.* $\pi$ dönüşümü birebir örtendir, bu yüzden $|L_\beta| = |X| = \kappa$ olur. $\beta$ ordinali sonsuzdur, bu yüzden @prop:cstr-levels gereğince $|\beta| = |L_\beta| = \kappa$ olur. Demek ki $\beta < \kappa^+$ ve $A \in L_\beta \subseteq L_{\kappa^+}$ olur.
:::

@fig:gchl-real, $\kappa = \omega$ durumunu $A$'nın yerinde bir gerçek sayıyla gösteriyor.

::: figure fig:gchl-real {fig=f9-gchl-real width=0.95}
Büyük bir $L_\delta$ aşamasında bulduğumuz bir $x$ gerçek sayısı. Sayılabilir bir $X$ alt modeli bütün doğal sayıları ve $x$'i içerir. Çöküş, $X$'i sayılabilir bir $L_\beta$ aşamasının üzerine taşır ve $x$'i yerinden oynatmaz. Demek ki $x$, $L_\beta$'nın içindedir ve baştan beri $\omega_1$'den önce oradaydı.
:::

İspat, $A$'nın büyük bir aşama üzerindeki tanımının yanlış ya da yararsız olduğunu söylemez. Küçük bir aşama üzerinde ikinci bir tanımın var olduğunu söyler. İlk tanımın $p$ parametreleri başka $\pi(p)$ kümelerine gider ve büyük aşama $p$ hakkında ne söylüyorsa küçük aşama da $\pi(p)$ hakkında onu söyler.

::: theorem thm:gchl-gch (Gödel: GCH, L'de geçerlidir)
$\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. O zaman $2^\kappa = \kappa^+$ eşitliği her sonsuz $\kappa$ kardinali için geçerlidir.
:::

::: proof
@lem:gchl-subsets gereğince $\mathcal{P}(\kappa) \subseteq L_{\kappa^+}$ olur. $L_{\kappa^+}$'nın büyüklüğü $\kappa^+$'dır (@prop:cstr-levels). Bu yüzden $2^\kappa = |\mathcal{P}(\kappa)| \le \kappa^+$ olur. Cantor teoremi gereğince $2^\kappa > \kappa$, dolayısıyla $2^\kappa \ge \kappa^+$ olur.
:::

Her iki önerme de $\mathbf{V} = \mathbf{L}$ aksiyomu eklenmiş ZF'nin teoremidir. Seçim aksiyomu ek bir varsayım değildir, çünkü @thm:gchl-choice onu ispatlar.

## Sorunun cevabı

$\kappa = \omega$ olsun. $\mathbf{V} = \mathbf{L}$ altında her gerçek sayı $L_{\omega_1}$'in içindedir, bu yüzden her gerçek sayı sayılabilir bir aşamada ortaya çıkar. $\omega_1$'de ya da daha sonra yeni bir gerçek sayı gelmez ve $\mathfrak{c} = \aleph_1$ olur. Bu, @sec:gchl-opening kısmındaki 1. durumdur.

Her sayılabilir aşamada en az bir gerçek sayı eksiktir ve bu gerçek sayı daha sonraki bir sayılabilir aşamada gelir. Bu yüzden $L_{\alpha + 1}$'in yeni bir gerçek sayı içerdiği sayılabilir $\alpha$'lar $\omega_1$ içinde sınırsızdır. Yeni gerçek sayılar her adımda gelmez. $\alpha$ ve $L_\beta$'yı @ex:gchl-collapse-omega-two örneğindeki gibi alalım. $L_{\omega_2}$ içinde her gerçek sayının $L_{\omega_1}$'de olduğu doğrudur. Bu yüzden $L_\beta$ içinde her gerçek sayının $L_\alpha$'da olduğu doğrudur ve $\alpha$ ile $\beta$ aşamaları arasında yeni bir gerçek sayı gelmez. Gerçek sayılar dalgalar hâlinde gelir ve $\omega_1$'in altında son bir dalga yoktur.

::: example ex:gchl-powers (Bütün kuvvetler bilinir)
$\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. Gerçek sayıların sayısı $\aleph_1$, $\omega_1$'in alt kümelerinin sayısı $\aleph_2$, $\omega_\omega$'nın alt kümelerinin sayısı $\aleph_{\omega + 1}$'dir. GCH başka tabanlı kuvvetleri de hesaplar (@prop:cof-gch-powers): $\aleph_1^{\aleph_0} = \aleph_1$ tane $\omega$'dan $\omega_1$'e fonksiyon ve $\aleph_\omega^{\aleph_0} = \aleph_{\omega + 1}$ tane $\omega$'dan $\omega_\omega$'ya fonksiyon vardır. Kardinal aritmetiğinde hiçbir şey açık kalmaz.

Gerçek sayı kümelerinin sayısı $2^{\aleph_1} = \aleph_2$'dir. Bunlar hangi aşamada ortaya çıkar? $S \subseteq \mathcal{P}(\omega)$ olsun. @lem:gchl-subsets gereğince $\mathcal{P}(\omega) \subseteq L_{\omega_1}$ olur. Bu yüzden $S$, $L_{\omega_1}$'in bir alt kümesidir ve bu, büyüklüğü $\aleph_1$ olan geçişken bir kümedir. Lemmanın ispatı, $L_{\omega_1}$ kümesi $\kappa$'nın yerine konduğunda da yürür. Bu ispat $S \in L_{\omega_2}$ sonucunu verir.
:::

Örnekteki akıl yürütme geneldir. $T$, büyüklüğü $\kappa$ olan geçişken bir küme ve $A \subseteq T$ ise, $\mathbf{V} = \mathbf{L}$ altında hem $T$ hem $A$, $L_{\kappa^+}$'nın içindedir. Bu yüzden $L_{\kappa^+}$'nın elemanları, geçişken kapanışı en çok $\kappa$ elemanlı olan kümelerdir, başkası değildir; yani $H(\kappa^+) = L_{\kappa^+}$ olur.

*Ya $\mathbf{V} \ne \mathbf{L}$ ise?* O zaman teorem iç model hakkında konuşur. $\mathbf{L}$'de AC ve GCH cümleleri doğrudur ve $\mathbf{L}$'nin kendi kardinalleri vardır. $\mathbf{L}$'nin bütün gerçek sayıları, $\gamma = \omega_1^{\mathbf{L}}$ olmak üzere $L_\gamma$'nın içindedir ve bu ordinal sayılabilir olabilir (@ex:cstr-cardinals). $\mathbf{V}$'de daha fazla gerçek sayı bulunabilir ve teorem bunların sayısı hakkında hiçbir şey söylemez.

::: pitfall
İspat, $\omega_1$'in bir $B$ alt kümesi ve sayılabilir bir alt model için yürümez. Burada @eq:gchl-restrict gereğince $\pi(B) = B \cap \alpha$ olur ve $B$, $\omega_1$ içinde sınırsızsa bu başka bir kümedir. $\kappa$'nın bir alt kümesini yerinde tutmak için $\kappa \subseteq X$ olması gerekir, bu yüzden $X$'in en az $\kappa$ elemanı vardır. Sınırın daha küçük değil de $\kappa^+$ olmasının nedeni budur.
:::

::: check chk:gchl-gch
1. @lem:gchl-subsets için verilen ispat, $\kappa$'nın $\omega + \omega$ gibi bir ordinal değil de bir kardinal olduğunu nerede kullanır?
2. İspatta $A \in X$ alırız. $\kappa \subseteq X$ ama $A \notin X$ ise ne ters gider?
3. $\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. $\omega$'dan $\omega$'ya bütün fonksiyonları hangi aşamada buluruz?
4. İspattaki $\delta$ neden genel olarak bir kardinal değildir?
:::
