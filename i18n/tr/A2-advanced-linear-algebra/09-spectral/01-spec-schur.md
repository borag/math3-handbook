---
title: Schur teoremi
source: content/A2-advanced-linear-algebra/09-spectral/01-spec-schur.md
source_hash: "62b7ed23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, her karmaşık operatörü üst üçgen biçime getirdi (@thm:inv-triangularization), ama verdiği taban ortonormal olmaktan çok uzak olabilir. Bir iç çarpım uzayında üçgen biçimi ortonormal bir tabanda istiyoruz. O zaman taban değişimi, uzunlukları ve açıları koruyan bir üniter matris olur. Issai Schur 1909'da ikisinin birden her zaman elde edilebileceğini gösterdi [@schur1909].

## Teorem

::: definition def:spec-schur-form (Schur biçimi)
$A$, $n \times n$ boyutlu bir karmaşık matris olsun. Bir $Q$ üniter matrisi için $A = QTQ^*$ eşitliğini sağlayan üst üçgen bir $T$ matrisine $A$'nın bir **Schur biçimi** (Schur form) denir. $A = QTQ^*$ çarpanlara ayrılışı, $A$'nın bir [Schur ayrışımı]{.idx}dır.
:::

::: lean def:spec-schur-form
:::

Bir Schur biçiminin köşegeninde $A$'nın özdeğerleri bulunur ve her özdeğer cebirsel katlılığı kadar yer alır, çünkü $T$, $A$'ya benzerdir.

::: theorem thm:spec-schur (Schur teoremi)
$T$, sonlu boyutlu bir karmaşık iç çarpım uzayı $V$ üzerinde bir operatör olsun. O zaman $V$'nin, $T$'nin matrisinin üst üçgen olduğu ortonormal bir tabanı vardır. Her karmaşık kare matrisin bir Schur biçimi vardır.
:::

::: proof
@thm:inv-triangularization gereğince $V$'nin, $T$'nin matrisinin üst üçgen olduğu bir $v_1, \dots, v_n$ tabanı vardır. Bu, her $V_j = \operatorname{span}(v_1, \dots, v_j)$ alt uzayının $T$ altında değişmez olduğu anlamına gelir. $v_1, \dots, v_n$ üzerine Gram-Schmidt yöntemini uygulayın (@alg:cip-gram-schmidt). Bu, her $j$ için $\operatorname{span}(e_1, \dots, e_j) = V_j$ olan ortonormal bir $e_1, \dots, e_n$ tabanı verir. O zaman $Te_j$, $TV_j \subseteq V_j$ içinde yer alır, yani $Te_j$, $e_1, \dots, e_j$ vektörlerinin bir doğrusal bileşimidir. Böylece $T$'nin $e$ tabanındaki matrisi üst üçgendir. Bir $A$ matrisi için $T$'yi $\mathbb{C}^n$ üzerindeki $x \mapsto Ax$ dönüşümü alın ve $Q$'nun sütunları $e_1, \dots, e_n$ olsun. O zaman $Q$ üniterdir ve $Q^*AQ$ üst üçgendir.
:::

::: lean thm:spec-schur
:::

İspat yalnızca @def:inv-flag içindeki $V_1 \subset \dots \subset V_n$ bayrağını kullanır. Gram-Schmidt bayrağın her alt uzayını korur ve değişmez bir bayrak, ona uyan her tabanda üçgen bir matris verir.

::: example ex:spec-schur-2 (Mertebesi 2 olan bir Schur biçimi)
$A = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}$ olsun. Karakteristik polinomu $\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2$'dir ve $A - 2I = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix}$ matrisinin $(1, 1)$ özvektörü vardır. $q_1 = (1, 1)/\sqrt2$ alın ve onu $q_2 = (-1, 1)/\sqrt2$ ile tamamlayın. O zaman $Aq_1 = 2q_1$, $Aq_2 = (0, 4)/\sqrt2$ olur ve
$$ Q^*AQ = \begin{pmatrix} \langle q_1, Aq_1 \rangle & \langle q_1, Aq_2 \rangle \\ \langle q_2, Aq_1 \rangle & \langle q_2, Aq_2 \rangle \end{pmatrix} = \begin{pmatrix} 2 & 2 \\ 0 & 2 \end{pmatrix} . $$
$A$ matrisi köşegenleştirilebilir değildir, ama yine de bir Schur biçimi vardır.
:::

Mertebesi 2 olan bir matris için yöntemin tamamı budur: bir birim özvektör alın ve onu ortonormal bir tabana tamamlayın. Daha büyük matrisler için ispat bu adımı yineler. Bir $q_1$ birim özvektörü alın, onu bir $Q_1$ üniter matrisine tamamlayın ve $Q_1^*AQ_1 = \begin{pmatrix} \lambda_1 & * \\ 0 & A_1 \end{pmatrix}$ elde edin. Sonra mertebesi $n - 1$ olan $A_1$ bloğu ile devam edin.

## Schur biçiminin koruduğu şey

Üniter bir taban değişimi Frobenius normunu korur. $\lVert A \rVert_F^2 = \operatorname{tr}(A^*A)$ ve $(QTQ^*)^*(QTQ^*) = QT^*TQ^*$ olduğundan, $A^*A$'nın izi $A$ ve $T$ için aynıdır. Dolayısıyla
$$ \lVert A \rVert_F^2 = \sum_{j} |\lambda_j|^2 + \sum_{j < k} |t_{jk}|^2 . $$ {#eq:spec-schur-norm}
Köşegen özdeğerleri taşır, köşegenin üstündeki kısım ise $A$'nın ortonormal bir tabanda köşegen bir matristen ne kadar uzak olduğunu ölçer. @fig:spec-schur içindeki resim rastgele bir matrisi ve onun Schur biçimini gösterir.

::: figure fig:spec-schur {fig=a2-spec-schur width=0.9}
Mertebesi 6 olan rastgele bir karmaşık $A$ matrisi ve onun Schur biçimi $T$. Bir hücrenin tonu, her iki matris için aynı ölçekte, elemanın modülünü gösterir. $T$'nin köşegeninin altındaki hücreler sıfırdır ve köşegen (çerçeveli) özdeğerleri, en büyük modülden en küçüğe doğru taşır. Modüllerin karelerinin toplamı her iki ızgarada da aynıdır.
:::

Sayısal doğrusal cebirin QR algoritması Schur biçimlerini hesaplar ve özdeğer bulan programlar onu kullanır. C1 bunu inceler. Gerçek özdeğerleri olan gerçek bir matrisin, aynı ispatla $\mathbb{R}$ üzerinde, ortogonal bir $Q$ ile gerçek bir Schur biçimi vardır. Özdeğerleri gerçek eksenin dışında olan gerçek bir matrisin ise gerçek bir üçgen biçimi hiç yoktur. @sec:spec-real-normal bu durumu normal matrisler için ele alır.

::: check chk:spec-schur
$A = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ matrisinin bir Schur biçimini bulun.
:::
