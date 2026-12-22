---
title: Alt modüller ve bölüm modülleri
source: content/A4-rings/08-modules/02-modh-submodules.md
source_hash: "c6d225d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Alt modüller

::: definition def:modh-submodule (Alt modül)
$M$ bir $R$-modül olsun. $(M, +)$ grubunun, her $r \in R$ ve $n \in N$ için $rn \in N$ koşulunu sağlayan bir $N$ alt grubuna $M$ içinde bir **alt modül** (submodule) denir.
:::

::: lean def:modh-submodule
:::

Bir alt modül, $M$'nin işlemleriyle bir modüldür. Alt uzaylarda ve ideallerde olduğu gibi, tek bir test bütün işi görür.

::: proposition prop:modh-submodule-test (Alt modül testi)
Bir $R$-modül $M$'nin bir $N$ alt kümesi, ancak ve ancak $N$ boş değilse ve her $r \in R$ ile $n, n' \in N$ için $rn + n' \in N$ ise bir alt modüldür.
:::

::: proof
Bir alt modül testi geçer, çünkü $rn$ elemanını içerir ve toplamlar altında kapalıdır. Tersine, $N$ testi geçsin ve $n \in N$ alalım. O zaman @prop:modh-signs gereğince $0 = (-1)n + n \in N$ olur. Böylece her $n, n' \in N$ ve $r \in R$ için $-n' = (-1)n' + 0 \in N$, $n + n' = 1n + n' \in N$ ve $rn = rn + 0 \in N$ elde ederiz.
:::

::: lean prop:modh-submodule-test
:::

::: example ex:modh-submodules (Ailelerde alt modüller)
1. Bir vektör uzayının alt modülleri, onun alt uzaylarıdır.
2. Bir değişmeli grubun, bir $\mathbb{Z}$-modül olarak, alt modülleri onun alt gruplarıdır. Bir alt grup katlar altında kapalıdır, çünkü $na$, $a$'nın ya da $-a$'nın kopyalarının toplamıdır.
3. $R$'nin, bir $R$-modül olarak, alt modülleri onun idealleridir.
4. $V_T$'nin alt modülleri, $V$'nin $T(W) \subseteq W$ olan $W$ alt uzaylarıdır, yani A2'deki $T$-değişmez alt uzaylardır. $x$ altında kapalı bir alt uzay, $x$'in her polinomu altında da kapalıdır.
:::

::: proposition prop:modh-kernel-image (Çekirdek ve görüntü)
$\varphi: M \to N$ bir modül homomorfizması olsun. Çekirdeği $\ker \varphi = \{m \in M : \varphi(m) = 0\}$, $M$'nin bir alt modülüdür ve görüntüsü $\operatorname{im} \varphi = \varphi(M)$, $N$'nin bir alt modülüdür. $\varphi$ dönüşümü ancak ve ancak $\ker \varphi = 0$ ise birebirdir.
:::

::: proof
$\varphi(m) = \varphi(m') = 0$ ise $\varphi(rm + m') = r\varphi(m) + \varphi(m') = 0$ olur. Böylece çekirdek alt modül testini geçer ve $0$'ı içerir. Görüntü de testi geçer, çünkü $r\varphi(m) + \varphi(m') = \varphi(rm + m')$. Son önerme, değişmeli grupların her homomorfizması için geçerlidir (A3, @prop:hom-injective-kernel).
:::

::: lean prop:modh-kernel-image
:::

## Üretilen alt modüller

$m_1, \dots, m_k$, $M$'nin elemanları olsun. Şu bileşimlerin kümesi
$$ Rm_1 + \dots + Rm_k = \{ r_1 m_1 + \dots + r_k m_k : r_1, \dots, r_k \in R \} $$
alt modül testini geçer. Her $m_i$ elemanını içerir ve hepsini içeren her alt modül onu da içerir. Bu küme, $m_1, \dots, m_k$ tarafından *üretilen* alt modüldür. Bazı elemanlar için $M = Rm_1 + \dots + Rm_k$ ise $M$ modülü *sonlu üreteçli*dir. İki alt modülün $N + N'$ toplamı, bütün $n + n'$ elemanlarının kümesidir ve $N \cap N'$ kesişimi de bir alt modüldür.

::: definition def:modh-cyclic (Devirli modül)
Bir $R$-modül $M$, bir $m$ elemanı için $M = Rm$ ise **devirli modül** (cyclic module) olarak adlandırılır. $m$'ye üreteç denir.
:::

::: lean def:modh-cyclic
:::

Devirli $\mathbb{Z}$-modüller, devirli gruplardır. $R$'nin devirli alt modülleri onun esas idealleridir. Bir $T$ operatörü için $V_T$'nin $v$ tarafından üretilen devirli alt modülü, A2, Bölüm 7'deki $v, Tv, T^2 v, \dots$ vektörlerinin gerdiği devirli alt uzaydır.

@fig:modh-z-module içindeki resim, $\mathbb{Z}^2$'nin bir alt modülünü gösteriyor. Bu, iki vektör tarafından üretilen $N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$ alt modülüdür. Noktalardan oluşan bir kafestir ve ötelemeleri düzlemi döşer.

::: figure fig:modh-z-module {fig=a4-modh-z-module width=0.6}
$\mathbb{Z}^2$'nin $(2, 0)$ ve $(1, 3)$ tarafından üretilen $N$ alt modülü, $\mathbb{Z}^2$'nin noktaları arasında büyük noktalarla çizilmiş. Kenarları $(2, 0)$ ve $(1, 3)$ olan boyalı paralelkenar $\mathbb{Z}^2$'nin $6$ noktasını içerir ve $N$'nin elemanlarıyla ötelenmişleri düzlemi döşer.
:::

## Bölüm modülleri

$N$, $M$'nin bir alt modülü olsun. $(M, +)$ değişmeli olduğundan $N$ bir normal alt gruptur ve $m + N$ yan kümelerinin $M/N$ bölüm grubu bir değişmeli gruptur (A3, @def:hom-quotient-group). İki yan küme ancak ve ancak $m - m' \in N$ ise eşittir: $m + N = m' + N$.

::: definition def:modh-quotient (Bölüm modülü)
$N$, bir $R$-modül $M$'nin bir alt modülü olsun. $m + N$ yan kümelerinin bölüm grubuna, $r(m + N) = rm + N$ çarpımıyla birlikte **bölüm modülü** (quotient module) denir ve bu modül $M/N$ ile gösterilir. $\pi(m) = m + N$ ile tanımlanan $\pi: M \to M/N$ dönüşümüne bölüm dönüşümü denir.
:::

::: lean def:modh-quotient
:::

Çarpım iyi tanımlıdır: $m + N = m' + N$ ise $rm - rm' = r(m - m') \in N$ olur, yani $rm + N = rm' + N$. Burada $N$'nin yalnızca toplamlar altında değil, skalerler altında da kapalı olduğunu kullanıyoruz. Modül aksiyomları $M$'de sağlandığı için $M/N$'de de sağlanır. $\pi$ bölüm dönüşümü, çekirdeği $N$ olan örten bir homomorfizmadır.

A2'deki bölüm uzayları, A3'teki değişmeli grupların bölüm grupları ve $R$-modül olarak $R/I$ bölüm halkaları, bu tanımın özel durumlarıdır.

::: example ex:modh-quotient (Düzlem kafesinin bir bölüm modülü)
@fig:modh-z-module içindeki gibi $\mathbb{Z}^2$ içinde $N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$ olsun. $\varphi: \mathbb{Z}^2 \to \mathbb{Z}/6$ dönüşümünü $6$ modülünde $\varphi(a, b) = 3a - b$ ile tanımlayın. Bu bir homomorfizmadır. $\varphi(0, -1) = 1$ olduğundan örtendir. Çekirdeği $N$'dir. Birincisi, $\varphi(2, 0) = 6 = 0$ ve $\varphi(1, 3) = 0$ olduğundan $N \subseteq \ker \varphi$. İkincisi, $3a - b = 6t$ olsun. O zaman $b = 3(a - 2t)$ ve
$$ (a, b) = t(2, 0) + (a - 2t)(1, 3) \in N . $$
Böylece $\mathbb{Z}^2 / N$'nin altı elemanı vardır. $(0, 0), (0, 1), \dots, (0, 5)$ sınıfları farklıdır, çünkü $\varphi$ onları $0, -1, \dots, -5$ değerlerine götürür. Demek ki bölüm modülü devirlidir ve $(0, 1)$ sınıfı tarafından üretilir. Sonraki teorem $\mathbb{Z}^2/N \cong \mathbb{Z}/6$ sonucunu verir. @fig:modh-quotient içindeki resim altı sınıfı gösteriyor.
:::

::: figure fig:modh-quotient {fig=a4-modh-quotient width=0.6}
$\mathbb{Z}^2$'nin $N = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 3)$ alt modülüne göre altı sınıfı. $\mathbb{Z}^2$'nin her noktası kendi sınıfının, yani $(0, j)$ sınıfının $j$ sayısını taşır. $j = 0$ olan noktalar $N$'yi oluşturur.
:::

## İzomorfizma teoremleri

Gruplar (A3, Bölüm 3), vektör uzayları (A2, Bölüm 2) ve halkalar (Bölüm 2) için izomorfizma teoremlerinin modüller için tek bir biçimi vardır.

::: theorem thm:modh-isomorphism-theorems (Modüller için izomorfizma teoremleri)
$M$ bir $R$-modül olsun.

1. (Birinci.) $\varphi: M \to N$ bir homomorfizma olsun. O zaman $\bar\varphi(m + \ker\varphi) = \varphi(m)$ iyi tanımlı bir $M / \ker \varphi \to \operatorname{im} \varphi$ izomorfizmasıdır.
2. (İkinci.) $A$ ve $B$, $M$'nin alt modülleri olsun. O zaman $A \cap B$, $A$'nın bir alt modülüdür ve $(A + B)/B \cong A/(A \cap B)$.
3. (Üçüncü.) $N \subseteq L$, $M$'nin alt modülleri olsun. O zaman $L/N$, $M/N$'nin bir alt modülüdür ve $(M/N)/(L/N) \cong M/L$.
4. (Karşılık.) $N$, $M$'nin bir alt modülü ve $\pi: M \to M/N$ bölüm dönüşümü olsun. O zaman $L \mapsto L/N = \pi(L)$, $M$'nin $N$'yi içeren $L$ alt modüllerinden $M/N$'nin alt modüllerine birebir örten bir dönüşümdür ve tersi $L' \mapsto \pi^{-1}(L')$'dür. Bu dönüşüm kapsamaları korur.
:::

::: proof
1. Gruplar için birinci izomorfizma teoremi (A3, @thm:hom-first-isomorphism), $\bar\varphi$'nin $\operatorname{im}\varphi$'ye giden iyi tanımlı bir grup izomorfizması olduğunu söyler. Bu dönüşüm $R$-doğrusaldır: $\bar\varphi(r(m + \ker\varphi)) = \bar\varphi(rm + \ker\varphi) = \varphi(rm) = r\varphi(m)$.
2. $\psi: A \to (A + B)/B$, $\psi(a) = a + B$ dönüşümü bir homomorfizmadır. $(a + b) + B = a + B$ olduğundan örtendir. Çekirdeği $A \cap B$'dir. 1. maddeyi $\psi$'ye uygulayın.
3. $\psi: M/N \to M/L$, $\psi(m + N) = m + L$ dönüşümü, $N \subseteq L$ olduğundan iyi tanımlıdır. Bu, örten bir homomorfizmadır ve çekirdeği, $m \in L$ olan $m + N$ yan kümelerinin kümesidir, yani $L/N$'dir. 1. maddeyi $\psi$'ye uygulayın.
4. Gruplar için karşılık teoremi (A3, @thm:hom-correspondence) alt gruplar arasında birebir örten dönüşümü verir ve bu dönüşüm kapsamaları korur. $L$ bir alt modülse $\pi(L)$ bir görüntü olduğu için alt modüldür. $L'$, $M/N$'nin bir alt modülüyse $\pi^{-1}(L')$ de bir alt modüldür: $m, m' \in \pi^{-1}(L')$ için $\pi(rm + m') = r\pi(m) + \pi(m') \in L'$. Böylece bu dönüşüm alt modülleri alt modüllerle eşleştirir.
:::

::: lean thm:modh-isomorphism-theorems
:::

$R = \mathbb{Z}$ için teorem, A3'ün değişmeli durumudur. Bir cisim için A2'nin teoremidir. $R$'nin bir $I$ ideali ve $R/I$ halkası için 1. madde, halkalar için birinci izomorfizma teoreminin toplamsal ve $R$-doğrusal kısmını verir ve çarpım, @thm:rquo-first-isomorphism teoremindeki gibi taşınır.

::: example ex:modh-correspondence (Devirli bir grubun alt modülleri)
$\mathbb{Z}/12$'nin alt modülleri, $\mathbb{Z}$'nin $12\mathbb{Z}$'yi içeren $d\mathbb{Z}$ alt gruplarına, yani $12$'nin pozitif bölenleri $d$'ye karşılık gelir. Altı tane vardır: $d = 1, 2, 3, 4, 6, 12$ için $d\mathbb{Z}/12\mathbb{Z}$ alt modülleri. Üçüncü teorem gereğince $(\mathbb{Z}/12)/(d\mathbb{Z}/12\mathbb{Z}) \cong \mathbb{Z}/d$.
:::

::: check chk:modh-submodules
1. $\{(a, b) \in \mathbb{Z}^2 : a + b \text{ çift}\}$ kümesi $\mathbb{Z}^2$'nin bir alt modülü müdür? $\{(a, b) : ab = 0\}$ kümesi?
2. $\mathbb{R}^2$ üzerinde $T(a, b) = (a, 2b)$ olsun. $V_T$'nin bütün alt modüllerini bulun.
3. @ex:modh-quotient örneğinde $(5, 7)$ hangi $(0, j)$ sınıfına aittir?
:::
