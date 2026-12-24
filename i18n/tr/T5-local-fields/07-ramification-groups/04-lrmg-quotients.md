---
title: "Bölüm grupları"
source: content/T5-local-fields/07-ramification-groups/04-lrmg-quotients.md
source_hash: "0dcdf1cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dallanma gruplarının zinciri, $L$'nin birimlerinin filtrasyonunun bir parçasının bir kopyasıdır. Dönüşüm $\sigma \mapsto \frac{\sigma(\Pi)}\Pi$'dir. @prop:lunr-tame-group önermesinde onu uysal genişlemeler için kullandık ve orada $\Pi$ modülündeki sınıfa bakmak yetti. Şimdi bütün düzeylerden geçiyoruz. $U_L^{(0)} = U_L$, $U_L/U_L^{(1)} \cong \ell^\times$ ve $i \geq 1$ için $U_L^{(i)}/U_L^{(i + 1)} \cong \ell$ olduğunu hatırlayın (@prop:lcdv-filtration).

::: theorem thm:lrmg-quotients (Zincirin bölüm grupları) {lean="none: the proof is long and is left to a later pass"}
Her $i \geq 0$ için
$$ \theta_i \colon G_i/G_{i + 1} \to U_L^{(i)}/U_L^{(i + 1)} , \qquad \sigma \mapsto \frac{\sigma(\Pi)}\Pi , $$ {#eq:lrmg-theta}
dönüşümü birebir bir homomorfizmadır. $\Pi$ yerel üretecinin seçimine bağlı değildir. Demek ki $G_0/G_1$, $\ell^\times$'in bir alt grubuna izomorftur ve $i \geq 1$ için $G_i/G_{i + 1}$ grubu, toplamsal $\ell$ grubunun bir alt grubuna izomorftur.
:::

::: proof
$i \geq 0$ ile $\sigma \in G_i$ olsun. @prop:lrmg-lower önermesinin 6. maddesi gereğince $\frac{\sigma(\Pi)}\Pi$ oranı $U_L^{(i)}$'dedir ve ancak ve ancak $\sigma \in G_{i + 1}$ ise $U_L^{(i + 1)}$'dedir.

*Başka bir yerel üreteç.* Bu, $L$'nin bir $u$ birimiyle $u\Pi$ biçimindedir. Şu geçerlidir:
$$ \frac{\sigma(u\Pi)}{u\Pi} = \frac{\sigma(u)}u \cdot \frac{\sigma(\Pi)}\Pi . $$
Burada $\sigma(u) - u$, $\Pi^{i + 1}$'e bölünür, çünkü $\sigma \in G_i$'dir. Demek ki $\frac{\sigma(u)}u \in U_L^{(i + 1)}$'dir ve sınıf değişmez.

*Bir homomorfizma.* $\sigma, \tau \in G_i$ olsun. O zaman
$$ \frac{\sigma\tau(\Pi)}\Pi = \frac{\sigma(\tau(\Pi))}{\tau(\Pi)} \cdot \frac{\tau(\Pi)}\Pi . $$
$\tau(\Pi)$ elemanı bir yerel üreteçtir. Demek ki birinci çarpanın sınıfı $\frac{\sigma(\Pi)}\Pi$'ninkiyle aynıdır. İlk gözlem gereğince $G_i \to U_L^{(i)}/U_L^{(i + 1)}$'in çekirdeği $G_{i + 1}$'dir.
:::

$i \geq 1$ için $U_L^{(i)}/U_L^{(i + 1)} \cong \ell$ izomorfizması $1 + a\Pi^i$'nin sınıfını $a$'nın sınıfına gönderir. Bu, $\Pi$'ye bağlıdır. $\theta_i(\sigma) \in \ell$ yazdığımızda bir yerel üreteç seçmiş oluruz.

::: corollary cor:lrmg-structure (Mertebeler) {lean="none: the proof needs the injections of the quotients of the chain into the unit groups, which this library has not stated yet"}
$p$, $k$'nin karakteristiği olsun.

1. $p = 0$ ise $G_1 = 1$'dir ve $G_0$ devirlidir.
2. $p > 0$ ise $G_0/G_1$ devirlidir ve mertebesi $p$ ile aralarında asaldır. $i \geq 1$ için $G_i/G_{i + 1}$ grubu, mertebesi $p$ olan devirli grupların bir çarpımıdır. $G_1$ grubu bir $p$-gruptur ve $G_0$'ın biricik Sylow $p$-alt grubudur.
3. $k$, $q$ elemanlı bir sonlu cisim ise $\lvert G_0/G_1 \rvert$, $q^f - 1$'i böler. $G$ değişmeli ise $q - 1$'i böler.
:::

::: proof
Bir cismin çarpımsal grubunun sonlu bir alt grubu devirlidir (@prop:fab-field-cyclic). $p > 0$ karakteristiğinde $\ell^\times$'in hiçbir elemanının mertebesi $p$ değildir, çünkü $x^p - 1 = (x - 1)^p$'dir. Demek ki 2. maddede $G_0/G_1$ devirlidir ve mertebesi $p$ ile aralarında asaldır, 1. maddede ise devirlidir.

$p = 0$ ise toplamsal $\ell$ grubunun $0$'dan başka sonlu alt grubu yoktur. Demek ki $G_1 = G_2 = \dots = 1$'dir. $p > 0$ ise bütün $x \in \ell$ için $px = 0$'dır. Demek ki $i \geq 1$ olan her $G_i/G_{i + 1}$, $\mathbb{F}_p$ üzerinde sonlu bir vektör uzayıdır. $G_1$'in mertebesi bu bölüm gruplarının mertebelerinin çarpımıdır, yani $p$'nin bir kuvvetidir. $G_1$'in $G_0$ içindeki indeksi $p$ ile aralarında asaldır, dolayısıyla $G_1$ bir Sylow alt grubudur. Normaldir, dolayısıyla biriciktir.

3\. madde için $\ell^\times$ grubunun $q^f - 1$ elemanı vardır. $G$ değişmeli olsun, $\sigma \in G_0$ olsun ve $\varphi \in G$, $\ell$ üzerinde $\alpha \mapsto \alpha^q$ olarak etki etsin. O zaman $\varphi\sigma\varphi^{-1} = \sigma$'dır. @eq:lunr-tame-relation ispatındaki gibi bu, $\theta_0(\sigma)^q = \theta_0(\sigma)$'yı verir. Demek ki $\theta_0(\sigma) \in \mathbb{F}_q^\times$'dir.
:::

O hâlde $G_0/G_1$'in mertebesi $e$'nin $p$ ile aralarında asal olan kısmıdır, $G_1$'in mertebesi ise $e$'deki $p$ kuvvetidir.

::: corollary cor:lrmg-solvable (Bir yerel cisim üzerindeki Galois grupları çözülebilirdir) {lean="none: the proof needs the structure of the ramification groups, which this library has not stated yet"}
$K$ bir yerel cisim olsun. O zaman $K$'nin her sonlu Galois genişlemesinin Galois grubu bir [[solvable-group|çözülebilir gruptur]].
:::

::: proof
Normal alt gruplardan oluşan $G \supseteq G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = 1$ zincirini düşünün. $G/G_0 \cong \operatorname{Gal}(\ell/k)$ bölüm grubu devirlidir, çünkü $k$ sonludur. Öteki bütün bölüm grupları @thm:lrmg-quotients gereğince değişmelidir. Demek ki $G$, @thm:solv-closure teoreminin $n + 1$ kez kullanılan 3. maddesi gereğince çözülebilirdir.
:::

Bu sonuçtan denklemler hakkında bir sonuç çıkar. Bir $g(x)$ polinomunun $\mathbb{Q}_p$ üzerindeki parçalanma cisminin grubu çözülebilirdir. Demek ki $\mathbb{Q}_p$ üzerinde her denklem köklü ifadelerle çözülebilir (@thm:kumm-criterion). Özel olarak $\mathbb{Q}_p$ üzerindeki hiçbir polinomun grubu $S_5$ değildir; $\mathbb{Q}$ üzerinde ise grubu bu olan beşinci dereceden polinomlar vardır.

::: example ex:lrmg-reduction-five (Bir ayrışma grubu hiçbir zaman $S_5$ değildir)
$g(x) = x^5 - 4x + 2$ polinomunun $\mathbb{Q}$ üzerindeki grubu $S_5$'tir (@thm:quin-example). $L$, onun $\mathbb{Q}$ üzerindeki parçalanma cismi ve $w$, $L$'nin $p$'nin üstündeki bir yeri olsun. @thm:lext-decomposition gereğince $L_w/\mathbb{Q}_p$'nin grubu, $S_5$'in $D_w$ alt grubudur. Çözülebilirdir. $S_5$'in çözülebilir alt gruplarının en çok $24$ elemanı vardır, dolayısıyla her $p$ asalının üstünde $L$'nin en az $5$ yeri vardır.

$p = 2$ alın. O zaman $g(x)$ bir Eisenstein polinomudur. Kökü, $\mathbb{Q}_2$'nin derecesi $5$ olan, tam dallanan uysal bir genişlemesini üretir; bu, $\mathbb{Q}_2$'nin bir $\pi'$ yerel üreteci için $\mathbb{Q}_2(\sqrt[5]{\pi'})$'dür (@thm:lunr-tame). Parçalanma cismi $\zeta_5$'i de içerir ve $2$'nin $5$ modülündeki mertebesi $4$'tür. Demek ki $L_w/\mathbb{Q}_2$ için $e = 5$ ve $f = 4$'tür, $D_w$ grubunun $20$ elemanı vardır ve $2$'nin üstünde $L$'nin $6$ yeri vardır.
:::

Hangi gruplar olabilir? Yapı güçlüdür: bir normal $p$-grup $G_1$, mertebesi $p$ ile aralarında asal olan bir devirli grup $G_0/G_1$ ve en üstte bir devirli grup.

::: example ex:lrmg-a4 ($A_4$ grubu)
Bir $K$ yerel cismi için $G = A_4$ olduğunu varsayalım. $A_4$'ün normal alt grupları $1$, mertebesi $4$ olan $V$ grubu ve $A_4$'tür. $A_4$ grubunun mertebesi $3$'ten büyük olan bir devirli bölüm grubu yoktur ve $V$ devirli değildir. $G_1 = 1$ ise $G_0$ devirli bir normal alt gruptur, dolayısıyla $G_0 = 1$'dir ve $G$ devirlidir. Bu yanlıştır. Demek ki $G_1 = V$ ya da $G_1 = A_4$'tür. İkincisi bir $p$-grup değildir. O hâlde $G_1 = V$ ve $p = 2$'dir. Tek sayı olan $p$ için $\mathbb{Q}_p$ cisminin, grubu $A_4$ olan bir genişlemesi yoktur. $p = 2$ için ya $f = 3$ ile $G_0 = V$ ya da $e = 12$ ile $G_0 = A_4$'tür. İkinci durumda $3$, $f = 1$ ile $q^f - 1$'i böler. Demek ki $q \equiv 1 \pmod 3$'tür ve $K = \mathbb{Q}_2$ olamaz.
:::

::: pitfall pit:lrmg-wild (Vahşi, değişmeli demek değildir)
$G_i/G_{i + 1}$ bölüm grupları değişmelidir, ama $G_1$ değişmeli olmayan bir $p$-grup olabilir. @exr:lrmg-quaternion, mertebesi $8$ olan kuaterniyon grubunun durumunu inceler. $G_0$'ın da değişmeli olması gerekmez; $\mathbb{Q}_3$ üzerindeki $S_3$ grubu bunu gösterir. @prop:lunr-tame-group önermesinde eylemsizlik grubu devirliydi, çünkü orada $G_1 = 1$'dir.
:::

::: check chk:lrmg-quotients
1. $\mathbb{Q}_3(\zeta_9)$ ve $\Pi = \zeta - 1$ için $\theta_2(\sigma_4)$'ü $\mathbb{F}_3$'ün bir elemanı olarak hesaplayın.
2. $L/\mathbb{Q}_5$, derecesi $20$ olan tam dallanan bir Galois genişlemesi olsun. $G_0$ ve $G_1$'in mertebeleri nedir?
3. $\mathbb{Q}_2$'nin, grubunun mertebesi tek sayı olan bir Galois genişlemesinin uysal olduğunu gösterin.
:::
