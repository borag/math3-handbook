---
title: "Kolmogorov'dan Ionescu-Tulcea'ya"
source: content/P4-stochastic-processes/01-kolmogorov-extension/07-kext-ionescu.md
source_hash: "41a66e2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok dizi adım adım verilir; her terimin, önceki terimler verildiğindeki dağılımı bilinir. P3, böyle bir kuralın diziler üzerinde yalnız bir dağılım tanımladığını ifade etti (@thm:mkv-ionescu-tulcea) ve bunu sayılabilir bir durum uzayı için ispatladı. Burada bunu Polonya uzayları için, genişleme teoremiyle ispatlıyoruz.

Her adımın kuralı, $E^{n+1}$'den $E$'ye bir $P_n$ olasılık çekirdeğidir (@def:cexp-kernel): $x = (x_0, \ldots, x_n)$ geçmişi verildiğinde sonraki terimin dağılımı $P_n(x, \cdot)$'dur. @fig:kext-ionescu içindeki resim ilk adımları bir ağaç olarak gösterir.

::: figure fig:kext-ionescu {fig=p4-kext-ionescu width=1.0 panels=2}
Bir kırmızı ve bir siyah topla başlayan Pólya torbasının çekirdekleri; kırmızı için $1$ yazılır. (a) İlk üç çekilişin ağacı ve geçmiş verildiğinde her adımın olasılığı. (b) Sekiz yaprağın olasılıkları: $111$ ve $000$ için $\frac14$, öteki altısının her biri için $\frac{1}{12}$.
:::

::: theorem thm:kext-ionescu-tulcea (Polonya uzayları için Ionescu-Tulcea teoremi)
$E$ bir Polonya uzayı, $\mu$, $E$ üzerinde bir dağılım ve her $n \ge 0$ için $P_n$, $E^{n+1}$'den $E$'ye bir olasılık çekirdeği olsun. $\mathbb{N} = \{0, 1, 2, \ldots\}$ olmak üzere $X_n$, $E^{\mathbb{N}}$'nin koordinatları ve $\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$ olsun.

1. $(E^{\mathbb{N}}, \mathcal{B}(E)^{\otimes \mathbb{N}})$ üzerinde, şu eşitliği bütün $n$'ler ve bütün $B_0, \ldots, B_n$ Borel kümeleri için sağlayan yalnız bir $\mathbb{P}$ olasılığı vardır:
$$ \mathbb{P}(X_0 \in B_0, \ldots, X_n \in B_n) = \int_{B_0} \mu(dx_0) \int_{B_1} P_0(x_0, dx_1) \cdots \int_{B_n} P_{n-1}(x_0, \ldots, x_{n-1}, dx_n) . $$ {#eq:kext-it-fdd}
2. $\mathbb{P}$ altında $X_0$'ın dağılımı $\mu$'dür ve her $n$ ve her $B$ Borel kümesi için, hemen hemen kesin olarak, $\mathbb{P}(X_{n+1} \in B \mid \mathcal{F}_n) = P_n(X_0, \ldots, X_n, B)$'dir.
3. $E$ üzerindeki bir $P$ Markov çekirdeği için $P_n(x_0, \ldots, x_n, \cdot) = P(x_n, \cdot)$ ise $\mathbb{P}$, kanonik zincirin $\mathbb{P}_\mu$ dağılımıdır (@def:mkv-canonical) ve $(X_n)$, çekirdeği $P$ ve başlangıç dağılımı $\mu$ olan bir Markov zinciridir.
:::

::: proof
*Adım 1: ilk terimlerin dağılımları.* $E$ üzerinde $\lambda_0 = \mu$ olsun. $E^{n+1}$ üzerinde bir $\lambda_n$ olasılığı verildiğinde, $C \in \mathcal{B}(E^{n+2})$ için
$$ \lambda_{n+1}(C) = \int_{E^{n+1}} P_n(x, C_x) \, \lambda_n(dx) , \qquad C_x = \{ y \in E : (x, y) \in C \} , $$ {#eq:kext-it-step}
alalım. $x \mapsto P_n(x, C_x)$ dönüşümü ölçülebilirdir. Gerçekten de $C = A \times B$ için bu dönüşüm $\mathbf{1}_A(x) P_n(x, B)$'dir. Bu dönüşümü ölçülebilir yapan $C$ kümeleri, her $P_n(x, \cdot)$'nun toplamsallığı ve sürekliliği nedeniyle, bir Dynkin sistemi oluşturur. Dolayısıyla π-λ teoremi (@thm:salg-pi-lambda) gereğince her $C$ için ölçülebilirdir. Monoton yakınsaklıkla $\lambda_{n+1}$ bir olasılıktır. Basit fonksiyonlar ve monoton yakınsaklıkla, $E^{n+2}$ üzerindeki ölçülebilir her $g \ge 0$ için $x \mapsto \int_E g(x, y) \, P_n(x, dy)$ dönüşümü ölçülebilirdir ve $\int g \, d\lambda_{n+1} = \int_{E^{n+1}} \int_E g(x, y) \, P_n(x, dy) \, \lambda_n(dx)$'tir. Kutular için @eq:kext-it-step, @eq:kext-it-fdd eşitliğinin $n$ yerine $n + 1$ konmuş sağ tarafını verir.

*Adım 2: tutarlılık.* $P_n(x, E) = 1$ olduğundan $\lambda_{n+1}(C \times E) = \lambda_n(C)$ elde ederiz. Sonlu bir $J \subseteq \mathbb{N}$ ve $n \ge \max J$ için $\nu_J$, $\lambda_n$'nin $\{0, \ldots, n\}$'den $J$'ye kısıtlama altındaki görüntüsü olsun. Son özdeşlik gereğince $\nu_J$, $n$'ye bağlı değildir ve $(\nu_J)$ ailesi @eq:kext-proj-compose gereğince projektiftir. @thm:kext-extension gereğince $E^{\mathbb{N}}$ üzerinde görüntüleri $\nu_J$'ler olan bir $\mathbb{P}$ olasılığı vardır ve bu olasılık @eq:kext-it-fdd eşitliğini sağlar. $\{0, \ldots, n\}$ üzerindeki kutular, çarpım σ-cebirini üreten bir π-sistemi oluşturur, dolayısıyla $\mathbb{P}$, @thm:pspace-law-unique gereğince biriciktir.

*Adım 3: koşullu dağılım.* Kuruluş gereğince $(X_0, \ldots, X_n)$'nin dağılımı $\lambda_n$'dir. Her $A' \in \mathcal{F}_n$, bir $A \subseteq E^{n+1}$ Borel kümesi için $\{(X_0, \ldots, X_n) \in A\}$'dır. $C = A \times B$ ile @eq:kext-it-step gereğince
$$ \mathbb{P}(A' \cap \{X_{n+1} \in B\}) = \int_A P_n(x, B) \, \lambda_n(dx) = \mathbb{E}\big[\mathbf{1}_{A'} \, P_n(X_0, \ldots, X_n, B)\big] . $$
Bu, madde 2'dir.

*Adım 4: zincirler.* $P_n(x, \cdot) = P(x_n, \cdot)$ ile @eq:kext-it-fdd, @eq:mkv-fdd eşitliğidir ve madde 2, @eq:mkv-chain eşitliğini verir.
:::

::: lean thm:kext-ionescu-tulcea
:::

Ionescu-Tulcea bu teoremi $E$ üzerinde hiçbir koşul olmadan [@ionescutulcea1949], kompakt kümeler yerine her seferinde bir koordinat üzerinden integral alarak ispatladı. P3 bu genel biçimi ifade etti. Polonya uzayı durumu, Bölüm 2'nin sayılabilir kümelerini, gerçek sayı doğrusunu ve $\mathbb{R}^d$'yi kapsar. Tersine, $S = \mathbb{R}$ ve $T = \mathbb{N}$ için teorem, genişleme teoremini verir, çünkü her $\lambda_{n+1}$, @thm:cexp-regular-exists gereğince, $\lambda_n$ ile bir $P_n$ çekirdeğine ayrılır (@exr:kext-extension-from-it). Bu ayrılma her Polonya uzayında geçerlidir, ama P3 bunu ispatlamaz.

::: example ex:kext-polya-kernels (Çekirdeklerle Pólya torbası)
Bir kırmızı ve bir siyah top bulunan bir torbadan top çekin ve her topu, kendi renginden bir top daha ekleyerek geri koyun. Kırmızı için $1$ ile, ilk çekilişin dağılımı $\mu = (\frac12, \frac12)$'dir. $x_0, \ldots, x_n$ çekilişlerinden sonra torbada $n + 3$ top vardır ve bunların $1 + x_0 + \cdots + x_n$ tanesi kırmızıdır. Dolayısıyla
$$ P_n(x_0, \ldots, x_n, \{1\}) = \frac{1 + x_0 + \cdots + x_n}{n + 3} . $$
Bu çekirdek yalnızca son çekilişi değil, bütün geçmişi kullanır. @thm:kext-ionescu-tulcea gereğince çekilişler tek bir rastgele dizi oluşturur. @fig:kext-ionescu içindeki ağaç $110$ dizisine $\frac12 \cdot \frac23 \cdot \frac14 = \frac{1}{12}$ olasılığını verir; $101$ ve $011$ de aynı değeri alır. Go fonksiyonu `PolyaSequenceProb` bu çarpımları hesaplar.
:::

::: check chk:kext-ionescu
1. @eq:kext-it-fdd eşitliğini $n = 1$ için, $P_0(x, \cdot) = \mathcal{N}(x, 1)$ çekirdeği ve $\mu = \mathcal{N}(0, 1)$ ile yazın ve $(X_0, X_1)$'in dağılımını bulun.
2. Pólya torbasında $\mathbb{P}(X_0 = 1, X_1 = 1, X_2 = 1, X_3 = 1)$ değerini bulun.
3. İspat, $E$'nin bir Polonya uzayı olduğunu nerede kullanır?
:::
