---
title: "Temel bileşenlerin kararlılığı"
source: content/C5-data-analysis/03-pca/05-eym-stability.md
source_hash: "80cabe58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

342 penguen daha büyük bir evrenden alınmış bir örneklemdir, 1797 rakam da öyle. Başka bir örneklem başka yükler verirdi. Bu kısım, örneklem doğrultularının evrenin doğrultularından ne kadar uzak olabileceğini sorar.

$x_1, \dots, x_n$ satırları, $\mathbb{R}^p$ üzerinde beklenen değeri $\mu$ ve kovaryans matrisi $\Sigma$ olan bir dağılımdan bağımsız çekilmiş olsun. Bu kısımda $\Sigma$, P2'deki gibi, satırların dağılımının kovaryans matrisidir, tekil değerlerden oluşan bir matris değildir. Dağılımın dördüncü momentlerinin sonlu olduğunu varsayarız. $S$ örneklem kovaryansı $\Sigma$'yı kestirir ve büyük sayılar yasası gereğince $n \to \infty$ iken $S \to \Sigma$ olur. Bu yüzden $S$'yi $\Sigma$'nın bir pertürbasyonu olarak ele alırız:
$$ S = \Sigma + E , \qquad E = S - \Sigma . $$
$\lambda_j(\Sigma)$ ve $\lambda_j(S)$ azalan sırada özdeğerler olsun. $\Gamma_k$, $\Sigma$'nın ilk $k$ ortonormal özvektörünü, yani gerçek temel doğrultuları, $V_k$ ise örneklemin ilk $k$ yükünü tutsun.

## Özdeğerler ve alt uzaylar

Özdeğerler kararlıdır. @cor:man-weyl Weyl teoremi gereğince her $j$ için $\lvert \lambda_j(S) - \lambda_j(\Sigma) \rvert \le \lVert E \rVert_2$ olur. Doğrultularda ise, C3'ün gösterdiği gibi, durum farklıdır. $\lambda_1(\Sigma) = \lambda_2(\Sigma)$ ise $\gamma_1$ ve $\gamma_2$'nin düzlemindeki her birim vektör bir birinci doğrultudur. O zaman küçük bir $E$, $v_1$'i bu düzlemde herhangi bir yere döndürebilir. Bir pertürbasyonun koruduğu şey, özdeğerleri geri kalanlardan ayrılmış olan bir alt uzaydır.

C3, aynı boyutlu iki alt uzay arasındaki uzaklığı $\theta_1, \dots, \theta_k$ [[canonical-angles|kanonik açılarıyla]] ölçer (@def:ept-canonical-angles). $\sin \Theta$ matrisi, elemanları $\sin \theta_i$ olan köşegen matristir ve $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 = \sin \theta_{\max}$'tır (@eq:ept-sin-theta). $k = 1$ için bu açı, $\gamma_1$ ve $v_1$'in doğruları arasındaki, $[0, \pi/2]$ içindeki açıdır. Vektörler değil doğrular karşılaştırılır, çünkü bir yükün işareti keyfîdir.

::: theorem thm:eym-direction-stability (Temel alt uzayın kararlılığı) {lean="none: Mathlib has the eigenvalues of a Hermitian matrix, but not the canonical angles between two subspaces or the Davis-Kahan bound"}
$\Sigma$ ve $S$ simetrik $p \times p$ matrisler, $1 \le k < p$ olsun ve şu geçerli olsun:
$$ \delta = \lambda_k(S) - \lambda_{k+1}(\Sigma) > 0 . $$
O zaman
$$ \lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \frac{\lVert S - \Sigma \rVert_2}{\delta} . $$ {#eq:eym-stability}
$g = \lambda_k(\Sigma) - \lambda_{k+1}(\Sigma) > 0$ ve $\lVert S - \Sigma \rVert_2 \le g / 2$ ise $\delta \ge g / 2$ ve $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le 2 \lVert S - \Sigma \rVert_2 / g$ olur.
:::

::: proof
Davis ve Kahan teoremini C3'teki biçimiyle (@thm:ept-davis-kahan), $A = \Sigma$, $E = S - \Sigma$ ve $A + E = S$ ile uygularız. $\hat X = V_k$ alın; o zaman $\hat \Lambda_1 = \operatorname{diag}(\lambda_1(S), \dots, \lambda_k(S))$ ile $S V_k = V_k \hat \Lambda_1$ olur. Bunun elemanları, $a = \lambda_k(S)$ ve $b = \lambda_1(S)$ olmak üzere, $[a, b]$ içindedir. $\Lambda_2 = \operatorname{diag}(\lambda_{k+1}(\Sigma), \dots, \lambda_p(\Sigma))$ ile $\Sigma = [\Gamma_k, \Gamma'] \operatorname{diag}(\Lambda_1, \Lambda_2) [\Gamma_k, \Gamma']^{\mathsf T}$ olarak ayırın. $\Lambda_2$'deki her özdeğer en çok $\lambda_{k+1}(\Sigma) = a - \delta$'dır, dolayısıyla $(a - \delta, b + \delta)$'nın dışındadır. Teorem $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \lVert E V_k \rVert_2 / \delta \le \lVert E \rVert_2 / \delta$ verir.

İkinci iddia Weyl teoremini kullanır ve @exr:eym-direction-stability onu ister.
:::

@eq:eym-stability sınırının $\delta$ boşluğunda örneklemin $\lambda_k(S)$ özdeğeri bulunur. İkinci biçimde ise gerçek $g$ boşluğu vardır. Bu dördüncü momentlerle, P2'nin merkezî limit teoremi $S - \Sigma$'nın elemanlarını $1 / \sqrt n$ mertebesinde yapar. O zaman açı $1 / (g \sqrt n)$ mertebesindedir: örneklemin büyüklüğüyle yavaş, boşlukla hızlı düşer. Birbirine yakın özdeğerlerden oluşan bir kümede tek tek doğrultular kararsızdır, ama küme geri kalanlardan ayrılmışsa bütün kümenin alt uzayı kararlıdır.

## Simüle örneklemler

@fig:eym-stability boşluğun etkisini simüle veri üzerinde gösterir. Her panel, $\mathbb{R}^2$ üzerinde beklenen değeri 0 olan bir normal dağılımdan $n = 50$ büyüklüğünde 200 örneklem çeker (tohum 20260302). Solda $\Sigma = \operatorname{diag}(4, 1)$ ve boşluk $g = 3$, sağda $\Sigma = \operatorname{diag}(1.2, 1)$ ve $g = 0.2$'dir. Gerçek birinci doğrultu ikisinde de $e_1$'dir.

::: figure fig:eym-stability {fig=c5-eym-stability width=0.95}
Beklenen değeri 0 ve kovaryansı $\operatorname{diag}(4, 1)$ (solda) ve $\operatorname{diag}(1.2, 1)$ (sağda) olan bir normal dağılımdan alınan $n = 50$ büyüklüğünde 200 simüle örneklemin birinci temel doğrultuları; her biri orijinden geçen bir doğru parçası olarak çizilmiştir (tohum 20260302). Gerçek birinci doğrultu yatay eksendir. Onunla yapılan açının ortancası solda 3.8 derece, sağda 28.3 derecedir; en büyük açılar 14.6 ve 89.8 derecedir.
:::

Büyük boşlukta her örneklem doğrultusu $e_1$'in 15 derece yakınındadır. Küçük boşlukta doğrultular bütün yarım çemberde dolaşır; açının ortancası 28.3 derece, en büyüğü 89.8 derecedir. Program @eq:eym-stability sınırını $\delta > 0$ olan her örneklem için kontrol eder: solda 200 örneklemin hepsi, sağda 194'ü. Sağda sınır çoğu zaman 1'den büyüktür ve hiçbir şey söylemez; boşluk küçük olduğunda dürüst cevap da budur.

## Penguenlerin bootstrap'ı

Gerçek veride $\Sigma$ bilinmez ve bunun yerine P2'nin bootstrap'ı [@efron1979] doğrultuların yayılımını kestirir. 342 penguenden geri koyarak 342 kuş çekin, yeniden örneklemi yeniden standartlaştırın ve onun birinci yükünü hesaplayın. Sonra onun doğrusu ile $v_1$'in doğrusu arasındaki açıyı kaydedin. 1000 yeniden örneklemle (tohum 20260303) açının ortancası 1.8 derece, 95. yüzdeliği 4.3 derecedir.

Demek ki penguenlerin birinci yükü $v_1 = (0.455, -0.400, 0.576, 0.548)$ iyi belirlenmiştir. Bu, @thm:eym-direction-stability ile uyuşur: $\lambda_1 - \lambda_2 = 2.754 - 0.773$ boşluğu, 342 kuşun korelasyon matrisinin örnekleme hatasına göre büyüktür. Rakamlarda $\lambda_9 = 40.31$ ve $\lambda_{10} = 37.01$ gibi komşular arasındaki boşluklar küçüktür. İlk birkaçından sonraki tek tek yükler kırılgandır ve yalnızca birkaçının birlikte gerdiği uzaylara güvenilebilir.

::: check chk:eym-stability
1. Neden vektörler arasındaki değil de iki yükün doğruları arasındaki açıyı ölçeriz?
2. $g = 1$ ve $\lVert S - \Sigma \rVert_2 = 0.1$ olsun. @thm:eym-direction-stability, $\sin \theta_{\max}$ için hangi sınırı verir?
3. $\lambda_1(\Sigma) = \lambda_2(\Sigma) > \lambda_3(\Sigma)$ ise $S$'den hesaplanan hangi nesne kararlıdır?
:::
