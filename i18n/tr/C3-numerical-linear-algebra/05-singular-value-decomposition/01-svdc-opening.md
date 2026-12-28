---
title: Rankın bir resmi
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/01-svdc-opening.md
source_hash: "119ab856"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bulanık bir fotoğraf, bir matrisin içinden bakılan keskin bir fotoğraftır. Tek boyutta, bir $x$ sinyalinin $t_j = (j - \tfrac12)/64$ noktalarında 64 değeri olsun. Bulanık değerlerin her biri, komşularının Gauss ağırlıklarıyla alınmış ağırlıklı ortalamasıdır:
$$ b = A x , \qquad a_{ij} = \frac{1}{s \sqrt{2 \pi}} \exp\Bigl( -\frac{(i - j)^{2}}{2 s^{2}} \Bigr) , \qquad s = 3 . $$ {#eq:svdc-blur}
`Blur(64, 3)` fonksiyonu bu matrisi oluşturur. Matris simetrik ve pozitif tanımlıdır, bu yüzden kesin aritmetikte rankı 64'tür. @fig:svdc-opening içindeki resim, matrisin çift duyarlıkta hesaplanan tekil değerlerini gösterir.

En büyük değer $\sigma_1 = 0.9903$'tür. $\sigma_{30}$'dan itibaren her değer bir öncekinden küçüktür; öncekinin sonrakine oranı yaklaşık 1.8'den neredeyse 4'e kadar büyür. $\sigma_{61} \approx 2 \cdot 10^{-16}$ civarında düşüş durur ve son değerler $5 \cdot 10^{-17}$ civarında düzleşir. Hesaplanan değerler yuvarlama düzeyine ulaşmıştır: matrisin elemanlarında bir yuvarlama hatası büyüklüğünde bir değişiklik, bunlardan bazılarını yüzde birkaç ya da daha fazla oynatır.

Peki bu matrisin rankı nedir? Üç cevap makuldür.

- 64, kesin rank. Hiçbir program bunu doğrulayamaz, çünkü hesaplanan en küçük değerler gürültüdür.
- 57, $64 \varepsilon_{\mathrm{mach}} \sigma_1$ değerinin üzerinde kalan değerlerin sayısı. Burada $\varepsilon_{\mathrm{mach}} = 2^{-52} = 2u$ makine epsilonudur. Bu tolerans, NumPy'deki `matrix_rank` fonksiyonunun varsayılanıdır ve MATLAB'daki `rank` da aynı türden bir tolerans kullanır.
- 44, $10^{-8}$ değerinin üzerinde kalan değerlerin sayısı. $A$'nın elemanları sekiz doğru basamaklı ölçümlerden geliyorsa, matris rankı 44 olan bir matristen ayırt edilemez.

Hesaplanmış ya da ölçülmüş bir matrisin rankı, matrisin kendisinin ve bir toleransın birlikte taşıdığı bir özelliktir. @sec:svdc-rank kısmı bunu sayısal rank olarak kesinleştirir. Tolerans, @thm:svdc-perturbation sayesinde anlamlıdır: $A$ matrisi $E$ kadar değiştiğinde hiçbir tekil değer $\lVert E \rVert_2$'den çok kaymaz.

Aynı matris zor bir problem de oluşturur. Bulanık ve gürültülü bir $b$ verildiğinde $x$'i geri kazanmak, koşul sayısı $10^{16}$'nın üstünde olan bir matrisle $A x = b$ denklemini çözmek demektir. @sec:svdc-regularization kısmı bunu tekil değer ayrışımını filtreleyerek çözer.

::: check chk:svdc-opening
1. @eq:svdc-blur içindeki matris kesin aritmetikte neden tekil değildir?
2. Tekil değerlerinden kaç tanesi $10^{-8}$'in üzerindedir ve bu sayı ne anlama gelir?
3. $64 \varepsilon_{\mathrm{mach}}$, $u$ birim yuvarlaması cinsinden nedir?
:::
