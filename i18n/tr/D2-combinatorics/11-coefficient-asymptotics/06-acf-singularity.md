---
title: Tekillik analizi
source: content/D2-combinatorics/11-coefficient-asymptotics/06-acf-singularity.md
source_hash: "715bff64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Standart ölçek {#sec:acf-singularity-link link=N1}

Bu kısım, bölümü N1'deki [[binomial-series|binom serisine]] ve [[gamma-function|gama fonksiyonuna]] bağlar. Catalan serisinin $1/4$ noktasındaki baskın tekilliği bir kutup değil, bir kareköktür. Katsayıları $n^{-3/2}$ çarpanını taşır. $m$ mertebeli bir kutup ise $n^{m-1}$ verir. İki durum da tek bir ailenin, yani $(1 - z)^{-\alpha}$ kuvvetlerinin üyesidir. N1'deki binom serisine (@thm:binomial-series) göre, $\lvert z \rvert < 1$ için şu eşitlik geçerlidir:
$$ (1 - z)^{-\alpha} = \sum_{n \ge 0} \binom{n + \alpha - 1}{n} z^n , \qquad \binom{n + \alpha - 1}{n} = \frac{\alpha (\alpha + 1) \cdots (\alpha + n - 1)}{n!} . $$ {#eq:acf-scale-coefficients}

::: theorem thm:acf-standard-scale (Standart ölçek)
$\alpha$, $0, -1, -2, \dots$ dışında bir gerçek sayı olsun. O zaman şu bağıntı geçerlidir:
$$ [z^n] \, (1 - z)^{-\alpha} \sim \frac{n^{\alpha - 1}}{\Gamma(\alpha)} . $$ {#eq:acf-standard-scale}
$\alpha = 0, -1, -2, \dots$ için fonksiyon bir polinomdur ve katsayıları $n > -\alpha$ için 0'dır.
:::

::: proof
Teoremi, bu bölümün kullandığı durumlar olan tam sayılar ve tek tam sayıların yarıları için ispatlayalım. Katsayıya $c_n(\alpha)$ deyin. @eq:acf-scale-coefficients eşitliğinden şu çıkar:
$$ \frac{c_n(\alpha + 1)}{c_n(\alpha)} = \frac{\alpha + n}{\alpha} \sim \frac{n}{\alpha} . $$
$\Gamma(\alpha + 1) = \alpha \Gamma(\alpha)$ olduğundan, teorem $\alpha$ için doğruysa $\alpha + 1$ için de doğrudur, $\alpha \ne 0$ için ters yönde de doğrudur. $\alpha = 1$ için katsayılar 1'dir ve $\Gamma(1) = 1$'dir. Demek ki teorem $\alpha = 1, 2, 3, \dots$ için doğrudur. $\alpha = \tfrac12$ için katsayı $\binom{2n}{n}/4^n$ olur ve Stirling formülü (@thm:stirling) şunu verir:
$$ \binom{2n}{n} = \frac{(2n)!}{(n!)^2} \sim \frac{\sqrt{4\pi n} \, (2n/e)^{2n}}{2\pi n \, (n/e)^{2n}} = \frac{4^n}{\sqrt{\pi n}} . $$
Böylece $c_n(\tfrac12) \sim n^{-1/2}/\sqrt\pi$ olur ve N1'e göre $\Gamma(\tfrac12) = \sqrt\pi$'dir. $\alpha$ değerini 1'er artırıp azaltarak, $k$ bir tam sayı olmak üzere bütün $\alpha = \tfrac12 + k$ değerleri elde edilir. Genel durum, gama fonksiyonunun bir özelliğini kullanır: $\Gamma(n + \alpha)/\Gamma(n + 1) \sim n^{\alpha - 1}$ ve $c_n(\alpha) = \Gamma(n + \alpha)/\bigl(\Gamma(\alpha) \, \Gamma(n + 1)\bigr)$.
:::

::: lean thm:acf-standard-scale
:::

En çok kullanılan durum $\alpha = -\tfrac12$'dir. Burada $\Gamma(-\tfrac12) = \Gamma(\tfrac12)/(-\tfrac12) = -2\sqrt\pi$ olduğundan şu bağıntı geçerlidir:
$$ [z^n] \sqrt{1 - z} \sim -\frac{1}{2\sqrt\pi \, n^{3/2}} . $$ {#eq:acf-sqrt}
@fig:acf-scale içindeki resim bu ölçeği gösterir. $n$ ve katsayı için logaritmik ölçekte her $\alpha$, eğimi $\alpha - 1$ olan bir doğru verir. 1 yerine $\rho$ noktasındaki bir tekillik katsayıları $\rho^{-n}$ ile çarpar, çünkü $[z^n] f(z/\rho) = \rho^{-n} [z^n] f(z)$.

::: figure fig:acf-scale {fig=d2-acf-scale width=0.9}
$\alpha = -\tfrac12, \tfrac12, 1, 2, 3$ için $(1 - z)^{-\alpha}$ fonksiyonunun katsayılarının mutlak değerleri, $n$ 1'den 1000'e kadar, logaritmik ölçeklerde. Her biri eğimi $\alpha - 1$ olan bir doğruya yakındır. Kesikli doğrular $n^{\alpha - 1}/\lvert \Gamma(\alpha) \rvert$ doğrularıdır. $\alpha = -\tfrac12$ için katsayılar negatiftir ve $n^{-3/2}$ gibi azalır.
:::

::: proposition prop:acf-catalan (Catalan sayıları)
$C_n \sim 4^n / \bigl(\sqrt\pi \, n^{3/2}\bigr)$.
:::

::: proof
D1'e göre $C(z) = \bigl(1 - \sqrt{1 - 4z}\bigr)/(2z)$ olduğundan $C_n = -\tfrac12 [z^{n+1}] \sqrt{1 - 4z}$ olur. @eq:acf-sqrt denkleminde $z$ yerine $4z$ yazılırsa şu sonuç çıkar:
$$ C_n \sim \frac12 \cdot \frac{4^{n+1}}{2\sqrt\pi \, (n + 1)^{3/2}} \sim \frac{4^n}{\sqrt\pi \, n^{3/2}} . $$
:::

::: lean prop:acf-catalan
:::

$C_n$ sayısının formüle oranı, @fig:acf-catalan içindeki resimde görüldüğü gibi, $n = 5$ için $0.81$, $n = 10$ için $0.90$ ve $n = 100$ için $0.99$'dur. Oran $1 - \frac{9}{8n}$ gibi 1'e yaklaşır, yani hata binom katsayılarında olduğu gibi göreli $O(1/n)$'dir.

## Transfer

Catalan fonksiyonu tam bir karekök içerir. Motzkin fonksiyonu öyle değildir: $\sqrt{1 - 2z - 3z^2} = \sqrt{1 + z} \sqrt{1 - 3z}$ ve $\sqrt{1 + z}$ çarpanı $z = 1/3$ yakınında analitiktir ama sabit değildir. Tekilliğin yakınında bu türden bir fonksiyonun açılımı şöyledir:
$$ A(z) = c_0 + c_1 (1 - z/\rho)^{1/2} + c_2 (1 - z/\rho) + c_3 (1 - z/\rho)^{3/2} + \cdots , $$
ve her terimin katsayıları @thm:acf-standard-scale ile bulunur. Tam sayı kuvvetleri polinomdur ve büyük $n$ için bir şey eklemez. Terim terim okumayı doğrulayan teorem, P. Flajolet ve A. Odlyzko'nun **transfer teoremi**dir (transfer theorem) [@flajoletodlyzko1990]. Bu teorem, $A$ fonksiyonunun diskten biraz daha geniş bir bölgede, bir [Delta bölgesi]{.idx}nde analitik olmasını ister: bu bölge, $R > \rho$ olmak üzere $\lvert z \rvert < R$ diskinden, $\rho$ noktasından dışarı doğru uzanan yarı doğru çevresindeki ince bir dilimin çıkarılmasıyla elde edilir. Böyle bir bölgede karekök tek değerlidir.

::: theorem thm:acf-transfer (Karekökler için transfer) {lean="none: Delta domains and Hankel contours, long"}
$A$, $\rho > 0$ noktasında bir Delta bölgesinde analitik olsun ve bu bölgede $z \to \rho$ iken şu bağıntının geçerli olduğunu varsayın:
$$ A(z) = c_0 + c_1 \sqrt{1 - z/\rho} + O(1 - z/\rho) . $$
O zaman şu bağıntı geçerlidir:
$$ [z^n] A(z) = -\frac{c_1}{2\sqrt\pi} \, \rho^{-n} n^{-3/2} \bigl(1 + O(n^{-1/2})\bigr) . $$ {#eq:acf-transfer}
$O$ teriminin $\sqrt{1 - z/\rho}$ kuvvetleri cinsinden bir açılımı daha varsa hata $O(1/n)$'dir.
:::

Teoremi ispatsız veriyoruz. Bu, Flajolet ve Odlyzko teoreminin $\alpha = -\tfrac12$ durumudur; o teorem, $\rho$ yakınında $(1 - z/\rho)$ kuvvetlerindeki bir açılımın her terimini katsayıların açılımındaki bir terime aktarır. İspatında Delta bölgesinin sınırını izleyen bir kontur üzerinde integral alınır ve bu ispat karmaşık analize (N5) aittir. Bu yönteme **tekillik analizi** (singularity analysis) denir: baskın tekillikleri bulun, fonksiyonu her birinin yakınında açın ve katsayıları @thm:acf-standard-scale ile terim terim okuyun.

::: example ex:acf-motzkin (Motzkin sayıları)
@eq:smb-motzkin gereğince $M(z) = \bigl(1 - z - \sqrt{1 + z} \sqrt{1 - 3z}\bigr)/(2z^2)$ olur. Tekillikler $1/3$ ve $-1$'dir, yani $\rho = 1/3$ ve büyüme hızı 3'tür. $1/3$ yakınında $\sqrt{1 + z} \to 2/\sqrt3$ ve $1/(2z^2) \to 9/2$ olduğundan şu bağıntı geçerlidir:
$$ M(z) = c_0 - 3\sqrt3 \, \sqrt{1 - 3z} + O(1 - 3z) , $$
ve @thm:acf-transfer $M_n \sim \dfrac{3\sqrt3}{2\sqrt\pi} \, 3^n n^{-3/2}$ sonucunu verir. $M_n$ sayısının bu biçime oranı $n = 10$ için $0.80$, $n = 100$ için $0.98$'dir.
:::

Aynı adımlar, @eq:smb-schroeder denklemindeki Schröder sayılarını $\rho = 3 - 2\sqrt2$ ve $3 + 2\sqrt2 \approx 5.83$ büyüme hızıyla verir (@exr:acf-schroeder alıştırmasında). @fig:acf-catalan içindeki resim üç diziyi kendi biçimleriyle karşılaştırır.

::: figure fig:acf-catalan {fig=d2-acf-catalan width=0.9}
Catalan, Motzkin ve Schröder sayıları için, her sayımın $C \rho^{-n} n^{-3/2}$ asimptotik biçimine oranı, $n$ 200'e kadar, $n$ için logaritmik ölçekte. Renkli çizilen üç oran, $1/n$ mertebesinde hatalarla aşağıdan 1'e yakınsar. Catalan ve Schröder sayılarının eğrileri neredeyse üst üste biner.
:::

Bölüm 7'deki [[unlabelled-rooted-tree|etiketsiz köklü ağaçlar]] için kapalı bir formül yoktur. @eq:smb-rooted-trees gereğince serileri $H(z)$, $H = z \exp\bigl(H(z) + \sum_{k \ge 2} H(z^k)/k\bigr)$ denklemini sağlar ve $k \ge 2$ olan terimler daha büyük bir diskte analitiktir. Tekillik, $H = z e^{H} \cdot E(z)$ denkleminin çözümünden gelir; bu çözümün, kapalı fonksiyon teoreminin geçersiz olduğu $\rho$ noktasında bir karekök tekilliği vardır. G. Pólya 1937'de $h_n \sim C \rho^{-n} n^{-3/2}$ olduğunu ispatladı [@polya1937] ve R. Otter 1948'de sabitleri buldu [@otter1948]:
$$ \frac1\rho \approx 2.955765 , \qquad C \approx 0.439924 . $$
$h_n$ sayısının bu biçime oranı $n = 10$ için $1.015$, $n = 100$ için $1.001$'dir. Bölüm 12 bu tür denklemleri Lagrange ters çevirmesiyle inceler.

::: check chk:acf-singularity-link
1. $\binom{2n}{n}$ için asimptotik biçimi $(1 - 4z)^{-1/2}$ fonksiyonundan, $[z^n](1 - z)^{-3/2}$ için de asimptotik biçimi bulun.
2. $\sqrt{1 - 2z}/(1 - z)$ fonksiyonunun katsayılarının asimptotik biçimini bulun. Hangi tekillik baskındır?
3. $\Gamma(-\tfrac12) = -2\sqrt\pi$ olduğunu gösterin ve $[z^n](1 - z)^{3/2}$ ifadesini asimptotik olarak bulun.
:::
