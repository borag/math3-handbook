---
title: İlk sonuçlar
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/04-ggb-consequences.md
source_hash: "91397d22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kişi aynı simidi üçgenliyor. Biri $40$ üçgenli bir ızgara kullanıyor, öbürü $14$ üçgenli ve yedi köşeli bir kesim kullanıyor. İkisi de aynı $V - E + F$ değerini bulmak zorunda mı? @sec:ggb-euler-characteristic kısmındaki inceltme hareketleri buna cevap vermez. Gauss-Bonnet teoremi tek satırda cevap verir: iki sayım da $\frac{1}{2\pi}\iint K\,dA$ değerine eşittir ve simit hangi üçgenlemeyi seçtiğimizi bilmez.

## Bir bölgenin Euler karakteristiği

::: theorem thm:ggb-chi-invariant (Euler karakteristiği üçgenlemeye bağlı değildir)
$R$, yönlendirilmiş bir yüzeyin regüler bir bölgesi olsun. O zaman $R$'nin bütün üçgenlemeleri aynı Euler karakteristiğine sahiptir. $\varphi$, $R$'yi içeren bir açık kümeden yönlendirilmiş bir yüzeyin bir açık kümesi üzerine bir difeomorfizma ise $\varphi(R)$ de aynı Euler karakteristiğine sahip regüler bir bölgedir.
:::

::: proof
@thm:ggb-gauss-bonnet-region gereğince $2\pi\chi(\mathcal{T})$, @eq:ggb-gauss-bonnet-region denkleminin sol tarafına eşittir. Bu taraf $R$'ye ve $S$'nin yönlendirmesine bağlıdır ama $\mathcal{T}$'ye bağlı değildir. Bu yüzden $\chi(\mathcal{T})$ bütün $\mathcal{T}$ için aynıdır.

İkinci iddia için $\mathcal{T}$, $R$'nin bir üçgenlemesi olsun. $\mathcal{T}$'nin bir $T$ üçgeni, @def:lgb-simple-region tanımındaki gibi, pozitif bir $\mathbf{x}$ haritası ve düzlemin bir $D$ bölgesi için $\mathbf{x}(D)$ biçimindedir. O zaman $\varphi \circ \mathbf{x}$ görüntü yüzeyin bir haritasıdır. Pozitif değilse $u$ ile $v$'yi değiştirip $D$'yi köşegene göre yansıttığımızda pozitif olur. $T$'nin sınırının görüntüsü, kenarları $C^2$ sınıfından ve hızı sıfırdan farklı olan kapalı bir eğridir, çünkü $d\varphi$ bire birdir. Yay uzunluğuna geçtikten sonra bu eğri bir eğrisel çokgendir. Sivri ucu yoktur, çünkü $d\varphi$ birbirine zıt iki vektörü zıt vektörlere, zıt olmayan iki vektörü zıt olmayan vektörlere götürür. Demek ki $\varphi(T)$ bir üçgendir. $\varphi$ bire bir olduğundan @def:ggb-triangulation koşullarını korur ve $\varphi(\mathcal{T})$, aynı $V$, $E$ ve $F$ ile $\varphi(R)$'nin bir üçgenlemesi olur. Aynı biçimde $\varphi$, $R$'nin sınır eğrilerini eğrisel çokgenlere götürür, bu yüzden $\varphi(R)$ regüler bir bölgedir.
:::

Böylece regüler $R$ bölgesinin Euler karakteristiği için $\chi(R)$, kompakt bir yüzey için $\chi(S)$ yazabiliriz. Her yüzeyin bir üçgenlemesi vardır (@thm:ggb-triangulations-exist), bu yüzden $\chi(S)$ her zaman tanımlıdır. Global Gauss-Bonnet teoremi artık şöyle okunur:
$$ \iint_S K\,dA = 2\pi\chi(S) . $$
Aynı $\chi(S)$ sayısı, yalnızca sürekli olan homeomorfizmalar altında da tanımlıdır ve değişmez. Bunun ispatı G5 cildindeki homolojiyi gerektirir ve burada vermiyoruz.

İlk değerler şunlardır. Basit bir bölge için, @thm:ggb-gauss-bonnet-region teoreminden sonraki açıklamaya göre $\chi = 1$'dir. İki enlem arasındaki bir şerit için $\chi = 0$'dır (@ex:ggb-region-worked). Küre için, dörtyüzlü sayesinde $\chi(S^2) = 2$'dir. Elipsoit gibi küreye difeomorf bir yüzey için teoremin ikinci iddiasına göre $\chi = 2$'dir. Dönel simit için, ızgara sayesinde $\chi = 0$'dır.

## Küre ve simit tipindeki yüzeyler

::: proposition prop:ggb-torus-total (Bir simidin toplam eğriliği)
$S$ kompakt ve yönlendirilmiş bir yüzey olsun. $S$ birim küreye difeomorf ise $\iint_S K\,dA = 4\pi$'dir. $S$ dönel simide difeomorf ise $\iint_S K\,dA = 0$'dır ve $S$'nin $K > 0$ olan noktaları ile $K < 0$ olan noktaları vardır.
:::

::: proof
@thm:ggb-chi-invariant gereğince birinci durumda $\chi(S) = 2$, ikinci durumda $\chi(S) = 0$'dır ve @thm:ggb-gauss-bonnet toplamları $4\pi$ ve $0$ olarak verir. İkinci durumda @thm:gcv-compact-elliptic gereğince $S$'nin $K > 0$ olan bir noktası vardır. $K$ sürekli olduğundan bu noktanın bir komşuluğunda $K > 0$'dır. $K \ge 0$ her yerde doğru olsaydı toplam $0$ olmaz, pozitif olurdu. Demek ki bir yerde $K < 0$'dır.
:::

Dönel bir simidi tümsekli ve çukurlu, yumru yumru bir çöreğe dönüşecek biçimde bükün. Tümsekler pozitif eğrilik, çukurlar negatif eğrilik ekler ama toplam $0$ kalır. Dönel simidin kendisinde dış yarıda $K > 0$, iç yarıda $K < 0$'dır ve toplamları $4\pi$ ile $-4\pi$'dir.

Aynı akıl yürütme daha fazlasını ispatlar. Kompakt bir yüzeyde $K$ her yerde $\le 0$ olamaz (@thm:gcv-compact-elliptic). Bu yüzden $\chi(S) \le 0$ ise $2\pi\chi(S) \le 0$ toplam eğriliği, $K < 0$ olan noktaları zorunlu kılar. Her yerde $K > 0$ ise $2\pi\chi(S) > 0$ olur, yani $\chi(S) \ge 1$'dir. @sec:ggb-genus kısmında $\chi(S)$'nin çift ve en çok $2$ olduğunu göreceğiz, o zaman $\chi(S) = 2$ olur.

## Sınırları geodezik olan bölgeler

Bir bölge için olan teorem, kapalı geodeziklerle ilgili sonuçlar verir. Kapalı bir geodezik, $\kappa_g = 0$ olan pürüzsüz kapalı bir $\boldsymbol{\gamma}$ eğrisidir, bu yüzden @eq:ggb-gauss-bonnet-region denklemine bir şey katmaz.

::: example ex:ggb-geodesic-regions (Geodeziklerle sınırlanan bölgeler)
1. Köşesiz bir kapalı geodezikle sınırlanan basit bir bölge için $\iint_R K\,dA = 2\pi$'dir. Birim kürede bu, bir büyük çemberle sınırlanan yarım küredir.
2. Köşesiz iki kapalı geodezikle sınırlanan bir şerit için $\chi = 0$'dır, yani $\iint_R K\,dA = 0$'dır. $x^2 + y^2 = 1$ silindirinde iki yatay çember arasındaki şerit böyle bir şerittir ve $K = 0$'dır. Her yerde $K < 0$ olan bir yüzeyde böyle bir şerit yoktur.
3. $k$ köşeli bir geodezik çokgenle sınırlanan basit bir bölge için $\iint_R K\,dA = 2\pi - \sum \theta_l$'dir. $k = 2$ için çokgen bir ikigendir ve $K \le 0$ olan bir yüzeyde bu imkânsızdır, çünkü $\theta_1 + \theta_2 < 2\pi$'dir. Bu, önceki bölümdeki @prop:lgb-no-digon önermesidir.
:::

::: pitfall pit:ggb-region-not-simple
Tek sınır eğrisi olan regüler bir bölge basit bir bölge olmak zorunda değildir ve o zaman @ex:ggb-geodesic-regions örneğinin 1. maddesi geçersiz olur. $D$, dönel simidin pürüzsüz sınırlı küçük bir basit bölgesi olsun ve $R$, simidin geri kalanı ile $D$'nin sınırının birleşimi olsun. O zaman $R$'nin tek bir sınır eğrisi vardır: $D$'nin sınırının ters yönde dolaşılmış hâli. @eq:ggb-gauss-bonnet-region denklemini $R$ ve $D$ için toplayın: $\kappa_g$ integralleri birbirini götürür, $K$ integralleri ise toplamda $0$ verir. Böylece $2\pi\chi(R) + 2\pi = 0$ olur ve $\chi(R) = -1$'dir. @eq:ggb-gauss-bonnet-region denkleminin $R$ için sol tarafı $2\pi$ değil, $-2\pi$'dir. Her zaman $\chi(R)$ ile yazılan genel kuralı kullanın.
:::

@sec:ggb-genus kısmında bu sonuçlar, yüzeylerin sınıflandırılmasıyla birlikte, $K > 0$ olan kompakt bir yüzeydeki iki kapalı geodeziğin her zaman kesiştiğini gösterir.

::: example ex:ggb-annulus-disc (Düzlemde bir daire ve bir dairesel halka)
Düzlemde $K = 0$'dır. $x^2 + y^2 \le r^2$ dairesinin sınırında $\kappa_g = 1/r$ ve uzunluk $2\pi r$'dir, bu yüzden @eq:ggb-gauss-bonnet-region denkleminin sol tarafı $2\pi$'dir ve $\chi = 1$'dir. $r_1^2 \le x^2 + y^2 \le r_2^2$ dairesel halkası için dış çember saat yönünün tersine dolaşılır ve $\kappa_g = 1/r_2$'dir. İç çember saat yönünde dolaşılır ve $\kappa_g = -1/r_1$'dir. Sol taraf $2\pi - 2\pi = 0$ olur, yani $\chi = 0$'dır. $k$ delikli bir dairenin Euler karakteristiği, aynı sayımla $\chi = 1 - k$'dir.
:::

::: check chk:ggb-consequences
1. Kompakt bir $S$ yüzeyi için $\iint_S K\,dA = 4\pi$'dir. $\chi(S)$ kaçtır?
2. Birim kürenin regüler bir bölgesi için $\chi = 0$'dır, köşesiz iki sınır eğrisi vardır ve iki eğri birlikte $\int \kappa_g\,ds = -\pi$ verir. Bölgenin alanını bulun.
3. $\chi(S) \le 0$ için yapılan akıl yürütme, $\chi(S) = 2$ olduğunda neden bir yerde $K < 0$ olduğunu göstermez?
:::
