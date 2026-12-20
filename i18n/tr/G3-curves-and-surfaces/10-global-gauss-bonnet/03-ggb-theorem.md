---
title: Global Gauss-Bonnet teoremi
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/03-ggb-theorem.md
source_hash: "67732a93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim küreyi dörtyüzlünün dört üçgenine bölün. Her $T$ üçgeninin kenarları geodeziktir ve @thm:lgb-gauss-bonnet gereğince üç dış açısı $\theta_1, \theta_2, \theta_3$ için $\iint_T K\,dA + \theta_1 + \theta_2 + \theta_3 = 2\pi$ olur. Her köşede üç üçgen buluşur ve her birinin orada iç açısı $\frac{2\pi}{3}$'tür, bu yüzden her dış açı $\frac{\pi}{3}$'tür. Böylece her üçgen için $\iint_T K\,dA = 2\pi - \pi = \pi$ olur ve dört üçgen birlikte kürenin alanı olan $4\pi$'yi verir. Bütün işi köşelerdeki açılar yaptı: her köşenin çevresinde açılar toplamı $2\pi$ eder. Global teoremin ispatı, bu sayımın herhangi bir üçgenleme için yapılmasıdır. @fig:ggb-proof içindeki resim, sayımı işleten iki olguyu gösteriyor.

::: figure fig:ggb-proof {fig=g3-ggb-proof width=1.0}
Bir üçgenlemenin, bir iç köşe $\mathbf{v}$ çevresindeki beş üçgeni, düz çizilmiş. $T_1$ ve $T_2$ üçgenlerinin $\mathbf{v}$'den $\mathbf{p}_1$'e giden ortak bir ayrıtı vardır. Her biri, üçgen solunda kalacak biçimde pozitif yönlendirilmiş sınırını taşır. Ortak ayrıt boyunca iki ok zıt yönleri gösterir, bu yüzden $\kappa_g$'nin bu ayrıt boyunca integralleri birbirini götürür. $\mathbf{v}$'deki yaylar beş üçgenin iç açılarını gösterir ve bu açılar tam dönüş olan $2\pi$'yi doldurur.
:::

## Bir bölge için teorem

$R$, yönlendirilmiş $S$ yüzeyinin, pozitif yönlendirilmiş $C_1, \dots, C_n$ sınır eğrilerine sahip bir regüler bölgesi olsun. $C_i$'nin kenarları üzerinde geodezik eğriliğin integrallerinin toplamını $\int_{C_i} \kappa_g\,ds$ ile, bütün $C_i$ eğrilerinin bütün köşelerindeki dış açıları da $\theta_1, \dots, \theta_m$ ile gösteriyoruz.

::: theorem thm:ggb-gauss-bonnet-region (Bir bölge için Gauss-Bonnet teoremi)
$R$, yönlendirilmiş bir $S$ yüzeyinin, pozitif yönlendirilmiş $C_1, \dots, C_n$ sınır eğrilerine ve bunların köşelerinde $\theta_1, \dots, \theta_m$ dış açılarına sahip bir regüler bölgesi olsun. $\mathcal{T}$, $R$'nin bir üçgenlemesi olsun. O zaman
$$ \sum_{i=1}^{n} \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + \sum_{l=1}^{m} \theta_l = 2\pi\chi(\mathcal{T}) . $$ {#eq:ggb-gauss-bonnet-region}
:::

::: proof
$T_1, \dots, T_F$ üçgenler olsun. Her $T_j$ basit bir bölgedir ve üç dış açısı $\theta_{j1}, \theta_{j2}, \theta_{j3}$'tür. @thm:lgb-gauss-bonnet gereğince şu eşitlik geçerlidir:
$$ \int_{\partial T_j} \kappa_g\,ds + \iint_{T_j} K\,dA + \sum_{k=1}^{3} \theta_{jk} = 2\pi , $$
Burada $\partial T_j$, $T_j$'nin pozitif yönlendirilmiş sınırıdır. Bu $F$ denklemi toplarız ve soldaki üç toplamı birer birer inceleriz.

$K$'nin integralleri. İki üçgen en çok bir ayrıtta buluşur ve bir ayrıtın alanı $0$'dır. Bu yüzden $\sum_j \iint_{T_j} K\,dA = \iint_R K\,dA$.

$\kappa_g$'nin integralleri. $e$, $R$'nin sınırında yer almayan bir ayrıt olsun. @def:ggb-triangulation tanımının 3. koşulu gereğince $e$ tam iki üçgenin ayrıtıdır ve bu üçgenler ondan zıt yönlerde geçer (@sec:ggb-triangulations). $\boldsymbol{\alpha}(s)$, $e$ boyunca $s \in [0, \ell]$ yay uzunluğuyla gidiyorsa, $\tilde{\boldsymbol{\alpha}}(s) = \boldsymbol{\alpha}(\ell - s)$ geri gider ve $\tilde{\boldsymbol{\alpha}}' = -\boldsymbol{\alpha}'$, $\tilde{\boldsymbol{\alpha}}'' = \boldsymbol{\alpha}''$ olur. @eq:lgb-algebraic gereğince $\boldsymbol{\alpha}'' \cdot (\mathbf{N} \times \boldsymbol{\alpha}')$ geodezik eğriliği işaret değiştirir. Böylece $e$ boyunca iki integral birbirini götürür. $R$'nin sınırındaki bir ayrıt tek bir üçgenin ayrıtıdır. Bu üçgen $R$'nin içindedir ve kendi sınırının solunda kalır, bu yüzden ayrıttan $R$'nin pozitif yönlendirilmiş sınırının yönünde geçer. Bu ayrıtlar $C_i$ eğrilerini oluşturur, dolayısıyla $\kappa_g$'nin bütün integrallerinin toplamı $\sum_i \int_{C_i} \kappa_g\,ds$ olur.

Açılar. $\iota_{jk} = \pi - \theta_{jk}$ üçgenlerin iç açıları olsun ve bunları köşelerine göre gruplayın. $R$'nin içindeki bir köşeye iç köşe, bir $C_i$ eğrisi üzerindeki bir köşeye sınır köşesi diyelim. Sayıları $V_i$ ve $V_b$ olsun. Bir $\mathbf{p}$ iç köşesinde, köşesi $\mathbf{p}$ olan üçgenler $\mathbf{p}$'nin bir komşuluğunu örter ve ayrıtları $\mathbf{p}$'den $T_{\mathbf{p}}S$'nin farklı doğrultularında çıkar, bu yüzden bunların $\mathbf{p}$'deki iç açılarının toplamı $2\pi$ eder. Bir sınır köşesinde üçgenler, $R$ tarafında iki sınır ayrıtı arasındaki açıyı doldurur. Bu açı $\pi - \theta$'dır; burada $\theta$ sınır eğrisinin orada dış açısıdır ve nokta sınır eğrisinin bir köşesi değilse $\theta = 0$'dır. Bir $C_i$ eğrisinin köşesi her zaman $\mathcal{T}$'nin de köşesidir, çünkü bir üçgenin kenarı $C^2$ sınıfındadır ve bir köşeden geçemez. Böylece şunu elde ederiz:
$$ \sum_{j, k} \iota_{jk} = 2\pi V_i + \pi V_b - \sum_{l=1}^{m} \theta_l , \qquad \sum_{j, k} \theta_{jk} = 3\pi F - 2\pi V_i - \pi V_b + \sum_{l=1}^{m} \theta_l . $$
Şimdi bir üçgen ile bir ayrıtından oluşan ikilileri sayalım. Bunların sayısı $3F$'dir ve koşul 3 gereğince aynı zamanda $2E_i + E_b$'dir; burada $E_i$ ve $E_b$ iç ayrıtların ve sınır ayrıtlarının sayılarıdır. Her kapalı $C_i$ eğrisi üzerinde köşeler ve ayrıtlar dönüşümlü sıralanır, bu yüzden $E_b = V_b$. Buradan şunu elde ederiz:
$$ 3\pi F = 2\pi E_i + \pi E_b = 2\pi E - \pi E_b = 2\pi E - \pi V_b , $$
ve
$$ \sum_{j, k} \theta_{jk} = 2\pi E - 2\pi V_b - 2\pi V_i + \sum_{l=1}^{m} \theta_l = 2\pi E - 2\pi V + \sum_{l=1}^{m} \theta_l . $$

Bu yüzden $F$ denklemin toplamı şudur:
$$ \sum_{i=1}^{n} \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + 2\pi E - 2\pi V + \sum_{l=1}^{m} \theta_l = 2\pi F , $$
Bu da @eq:ggb-gauss-bonnet-region eşitliğidir.
:::

@eq:ggb-gauss-bonnet-region denkleminin sol tarafı $\mathcal{T}$'den söz etmez. @sec:ggb-consequences bu gözlemi tekrar tekrar kullanır. $R$ basit bir bölgeyse sol taraf, yerel teorem gereğince $2\pi$ eder, bu yüzden basit bir bölgenin her üçgenlemesinde $\chi = 1$ olur.

## Kompakt bir yüzey için teorem

Kompakt bir $S$ yüzeyi, sınır eğrisi olmayan, kendisinin bir regüler bölgesidir. O zaman @eq:ggb-gauss-bonnet-region eşitliğindeki ilk ve son toplamlar boştur.

::: theorem thm:ggb-gauss-bonnet (Global Gauss-Bonnet teoremi)
$S$ kompakt, yönlendirilmiş bir yüzey ve $\mathcal{T}$, $S$'nin bir üçgenlemesi olsun. O zaman
$$ \iint_S K\,dA = 2\pi\chi(\mathcal{T}) . $$ {#eq:ggb-gauss-bonnet}
:::

::: proof
Bu, $R = S$ için @thm:ggb-gauss-bonnet-region teoremidir; $S$'nin $n = 0$ sınır eğrisi ve bunların üzerinde $m = 0$ köşe vardır.
:::

@eq:ggb-gauss-bonnet önermesine **global Gauss-Bonnet teoremi** (global Gauss-Bonnet theorem) denir. Sol tarafı, @def:gcv-total-curvature tanımındaki toplam eğriliktir, yani $S$'nin biçiminden hesaplanan bir sayıdır. Sağ tarafı, sayarak bulduğumuz bir tam sayının $2\pi$ katıdır. $S$'yi bükersek eğrilik yerden yere kayar ama toplamı aynı kalır.

::: example ex:ggb-ellipsoid (Elipsoit)
$S$, $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ elipsoidi olsun. $\mathbf{p} \mapsto \mathbf{p}/\lVert \mathbf{p} \rVert$ ışınsal izdüşümü $S$'yi birim küreye gönderir. Tersi ise $S^2$ üzerindeki dörtyüzlünün dört üçgenini, $\chi = 2$ olan bir üçgenleme oluşturan $S$ üzerindeki dört üçgene gönderir. Bu yüzden her $a, b, c > 0$ için $\iint_S K\,dA = 4\pi$ olur. Uzun ve ince bir elipsoidin iki ucuna yakın yerlerde $K$ büyük, orta kısmı boyunca küçüktür ve iki kısım her zaman toplam $4\pi$ eder.
:::

::: example ex:ggb-torus-check (Simit)
Dönel simit için @sec:ggb-triangulations kısmındaki ızgara için $\chi = 0$'dır, bu yüzden $\iint K\,dA = 0$ olur. Bu, Bölüm 6'nın $\int_0^{2\pi} \cos v\,dv = 0$ integralinden bulduğu @prop:gcv-torus-total önermesidir. Simidin $K > 0$ olan dış yarısının ve $K < 0$ olan iç yarısının toplam eğrilikleri $4\pi$ ve $-4\pi$'dir.
:::

::: example ex:ggb-region-worked (Çözümlü örnek: bir şerit ve bir kalot)
$S^2$, dış normalli birim küre olsun ve enlem $v$ cinsinden $R$, $-\frac{\pi}{2} < v_1 < v_2 < \frac{\pi}{2}$ için $v_1 \le v \le v_2$ şeridi olsun. Sınır eğrilerinin köşesi yoktur. Şerit alt enlemin kuzeyinde yer alır, bu yüzden alt enlem doğuya doğru gider (@sec:ggb-triangulations), ve @ex:lgb-latitude gereğince $\kappa_g = \tan v_1$ ve uzunluğu $2\pi\cos v_1$'dir. Üst enlem batıya doğru gider, bu da işareti değiştirir: $\kappa_g = -\tan v_2$, uzunluk $2\pi\cos v_2$. Şeridin alanı $2\pi(\sin v_2 - \sin v_1)$'dir. @eq:ggb-gauss-bonnet-region denkleminin sol tarafı şudur:
$$ 2\pi\sin v_1 - 2\pi\sin v_2 + 2\pi(\sin v_2 - \sin v_1) = 0 , $$
Yani şeridin her üçgenlemesinde $\chi = 0$'dır; bu, @ex:ggb-chi-values örneğinin 4. maddesindeki gibidir. $v \ge v_1$ kalotu basit bir bölgedir ve sol tarafı $2\pi\sin v_1 + 2\pi(1 - \sin v_1) = 2\pi$ olduğundan $\chi = 1$ çıkar. Küre, $v \ge v_1$ kalotu ile $v \le v_1$ kalotunun birleşimidir ve iki sınırları aynı enlemdir, zıt yönlerde gidilir. $\kappa_g$'li terimler birbirini götürür ve $1 + 1 = 2$ olur.
:::

::: pitfall pit:ggb-orientation-boundary
Her $\kappa_g$ integralinin işareti, sınır eğrisinin gidildiği yöne bağlıdır ve iki sınır eğrisi olan bir bölgede bu eğrilere, dışarıdan bakıldığında zıt yönlerde gidilir. Şeridin iki enlemine de doğuya doğru gidersek sol taraf $4\pi\sin v_2$ olur ve bu, çoğu $v_2$ için $2\pi$'nin katı değildir. Kural @def:ggb-regular-region tanımındaki kuraldır: bölge, her sınır eğrisinin solunda kalır.
:::

::: check chk:ggb-theorem
1. Birim kürenin üst yarısı, dört noktada bölünmüş ekvator ve kuzey kutbundan inen dört çeyrek meridyen ile dört üçgene bölünüyor. $V$, $E$ ve $F$ değerlerini bulun ve @eq:ggb-gauss-bonnet-region denklemini kontrol edin.
2. Kompakt bir $S$ yüzeyinin $V = 10$, $E = 30$ ve $F = 20$ olan bir üçgenlemesi var. $\iint_S K\,dA$ kaçtır?
3. $K = 0$ olan bir yüzey üzerindeki bir regüler $R$ bölgesinin sınır eğrileri geodeziktir ve köşeleri yoktur. $\chi(\mathcal{T})$ ne olabilir?
:::
