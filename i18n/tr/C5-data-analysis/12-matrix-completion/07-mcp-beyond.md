---
title: "Tamamlamanın ötesi"
source: content/C5-data-analysis/12-matrix-completion/07-mcp-beyond.md
source_hash: "59745296"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nükleer norm, düşük ranklı bir matrisi kaba hatalardan da ayırır. Bu kısım o sonucu ifade eder ve daha ileri giden yöntemleri ve ciltleri anar.

## Düşük rank artı seyrek

Bozulan bir algılayıcı ya da doygunluğa ulaşan bir piksel, büyük bir miktarda yanlış olan bir eleman verir. @sec:eym-beyond kısmının gösterdiği gibi, böyle tek bir eleman temel bileşenleri çok döndürebilir. $L_0$ düşük ranklı ve $S_0$ seyrek olmak üzere $M = L_0 + S_0$ olduğunu ve hataların konumlarını da değerlerini de bilmediğimizi varsayalım. $L_0$ ve $S_0$'ı $M$'den geri kazanmaya **dayanıklı temel bileşenler analizi** (robust principal component analysis) ya da **dayanıklı PCA** denir. Temel bileşen takibi şunu çözer:
$$ \text{minimize edin: } \lVert L \rVert_* + \lambda \lVert S \rVert_1 \quad \text{kısıtlar:} \quad L + S = M , $$ {#eq:mcp-pcp}
burada $\lVert S \rVert_1 = \sum_{ij} |S_{ij}|$'dir. İki norm, rankın ve sıfırdan farklı elemanların sayısının dışbükey vekilleridir.

Problem tamamlamadan fazlasını ister: tamamlama hangi elemanların eksik olduğunu bilir, burada ise yanlış elemanlar bilinmez. $e_1 e_1^{\mathsf T}$ gibi hem düşük ranklı hem seyrek olan bir matris iki yolla ayrılabilir, dolayısıyla eşevresizlik yine gerekir. Sıradaki sonuç Candès, Li, Ma ve Wright'a aittir. Onu ispatsız veriyoruz.

::: proposition prop:mcp-rpca (Temel bileşen takibiyle tam geri kazanma) {lean="none: the proof of Candes, Li, Ma and Wright builds a dual certificate by golfing with concentration inequalities for random matrices, which Mathlib does not have"}
$L_0 \in \mathbb{R}^{n \times n}$'nin rankı $r$, indirgenmiş tekil değer ayrışımı $U \Sigma V^{\mathsf T}$ olsun; sütun ve satır uzaylarının eşevreliliği en çok $\mu$ ve $\lVert U V^{\mathsf T} \rVert_\infty \le \sqrt{\mu r} / n$ olsun. $S_0$'ın desteği, $s$ konumluk kümeler arasından düzgün dağılımla seçilsin; işaretleri önceden sabitlenmiş ya da rastgele olsun. Öyle $c, \rho_r, \rho_s > 0$ sabitleri vardır ki $r \le \rho_r n \mu^{-1} (\log n)^{-2}$ ve $s \le \rho_s n^2$ ise en az $1 - c n^{-10}$ olasılıkla @eq:mcp-pcp probleminin $\lambda = 1 / \sqrt n$ ile tek çözümü $(L_0, S_0)$'dır [@candes2011].
:::

$\lambda$'nın değeri ayar gerektirmez ve elemanların sabit bir kesri yanlış olabilir. Problem, @def:prox-admm tanımındaki çarpanların alternatif yön yöntemiyle çözülür. $W$ çarpanı ve bir $\rho > 0$ adımıyla bir tur şudur:
$$ L \leftarrow \mathcal{D}_{1/\rho}(M - S + W / \rho) , \qquad S \leftarrow S_{\lambda / \rho}(M - L + W / \rho) , \qquad W \leftarrow W + \rho (M - L - S) , $$
$L$ için tekil değerler, $S$ için elemanlar eşiklenir. `complete` paketinin `RPCA` fonksiyonu $\rho = n^2 / (4 \lVert M \rVert_1)$ kullanır ve $\lVert M - L - S \rVert_F \le 10^{-7} \lVert M \rVert_F$ olduğunda durur.

@fig:mcp-rpca içindeki resim simüle edilmiş bir örneği gösterir. $L_0 = A B^{\mathsf T}$, $30 \times 30$ boyutlu ve 2 ranklıdır; $A$ ve $B$'nin standart normal elemanlarının tohumu 21'dir. $S_0$'ın her elemanı, 22 tohumunun düzgün dağılımlı sayılarıyla, $0.1$ olasılıkla $\pm 10$'dur ve 86 eleman yanlıştır. 41 turdan sonra iki parçanın da bağıl hatası $10^{-6}$'nın altındadır, $L$'nin rankı 2'dir ve $S$'nin desteği $S_0$'ınkidir. $0.15$ olasılığıyla 143 eleman yanlıştır. Yöntem iki parçayı yine $10^{-5}$'in altında bağıl hatalarla bulur, ama 629 tur gerektirir.

::: figure fig:mcp-rpca {fig=c5-mcp-rpca width=0.95}
Simüle edilmiş dayanıklı PCA: $L_0$'ın rankı 2 ve $S_0$'ın 86 elemanı $\pm 10$ olmak üzere $M = L_0 + S_0$ ve temel bileşen takibinin $L$ ve $S$ parçaları. Mavi pozitif, turuncu negatiftir.
:::

## Başka yönler

Bu bölümün maskeleri elemanları tamamen rastgele gizler. Bir film hizmetinin puanları öyle değildir, çünkü kullanıcılar beğenmeyi bekledikleri filmleri puanlar. O zaman puanlar, @def:dmx-missing-mechanisms tanımındaki anlamda rastgele olmayan biçimde eksiktir ve @thm:mcp-recovery teoreminin düzgün modeli geçerli değildir. Bir elemanın gözlenme olasılığının bir modeli, örnekleri ağırlıklandırıp yanlılığın bir kısmını düzeltebilir.

Negatif olmayan matris çarpanlara ayırması, elemanları negatif olmayan bir matrisi, eleman eleman $W \ge 0$ ve $H \ge 0$ olmak üzere $W H$ olarak yazar. Görüntülerde $W$'nin sütunları, temel bileşenlerdeki gibi işaretli desenler değil, çizgi darbeleri gibi parçalardır. Kısıt problemi zorlaştırır ve bu bölümün hiçbir dışbükey gevşetmesi uygulanmaz.

Makine Öğreniminin Matematiği cildi, çarpanlara ayırmaları öğrenen modeller olarak ele alır ve $U V^{\mathsf T}$ üzerindeki gradyan inişinin ne zaman, hiç ceza olmadan, nükleer normu düşük olan çözümleri yeğlediğini sorar. Rastgele Sayısal Doğrusal Cebir cildi, soft-impute'un her adımındaki tam tekil değer ayrışımının yerine @prop:svdc-randomized önermesindeki rastgele tekil değer ayrışımını koyar [@halko2011]. O yöntem yalnızca $P_\Omega(Y) + P_{\Omega^\perp}(Z) = P_\Omega(Y - Z) + Z$ ile çarpımları gerektirir; bu, seyrek bir matris ile $Z$'nin çarpanlarının toplamıdır.

::: check chk:mcp-beyond
1. Temel bileşen takibi neden $L_0 = e_1 e_1^{\mathsf T}$, $S_0 = 0$'ı $L_0 = 0$, $S_0 = e_1 e_1^{\mathsf T}$'den ayırt edemez?
2. $S$ adımı, $M - L + W / \rho$'nun mutlak değeri $\lambda / \rho$'nun altında olan bir elemanına ne yapar?
3. @fig:mcp-rpca içindeki $S_0$'ın her elemanı $0.1$ olasılıkla yanlıştır. Kaç yanlış eleman beklersiniz ve kaç tane vardır?
:::
