---
title: Bir σ-cebire göre koşullu olasılık
source: content/P3-probability-theory/09-conditional-expectations/04-cexp-probability.md
source_hash: "15ed6346"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir olay, $0$ ve $1$ değerlerini alan bir değişkendir. Bu yüzden olayların koşullu olasılığı, değişkenlerin koşullu beklenen değerinin özel bir durumudur. Yeni nokta, bütün olaylar hakkında aynı anda sorulan bir sorudur: sabit bir $\omega$ için $A \mapsto \mathbb{P}(A \mid \mathcal{G})(\omega)$ bir olasılık mıdır?

::: definition def:cexp-conditional-probability (Bir σ-cebire göre koşullu olasılık)
$A \in \mathcal{F}$ ve bir $\mathcal{G}$ σ-cebiri için $\mathbb{P}(A \mid \mathcal{G}) = \mathbb{E}[\mathbf{1}_A \mid \mathcal{G}]$ değişkenine **bir σ-cebire göre koşullu olasılık** (conditional probability given a σ-algebra) denir. Bir $Z$ rastgele elemanı için $\mathbb{P}(A \mid Z) = \mathbb{P}(A \mid \sigma(Z))$ yazarız.
:::

Demek ki $\mathbb{P}(A \mid \mathcal{G})$, her $G \in \mathcal{G}$ için $\mathbb{P}(A \cap G) = \mathbb{E}[\mathbb{P}(A \mid \mathcal{G}) \mathbf{1}_G]$ eşitliğini sağlayan, $\mathcal{G}$-ölçülebilir bir değişkendir. Hücreleri $B_i$ olan ve her hücresinin olasılığı pozitif olan bir bölüntü için @prop:cexp-partition temel formülü verir: $B_i$ üzerinde $\mathbb{P}(A \mid \mathcal{G}) = \mathbb{P}(A \cap B_i)/\mathbb{P}(B_i)$ olur. Zar örneğinde, tek ve çift sonuçlara bölüntü için $\mathbb{P}(X \le 2 \mid \mathcal{G})$ her hücrede $\frac13$'dir.

@thm:cexp-properties ve @prop:cexp-convergence içindeki kurallar, her biri hemen hemen kesin olarak geçerli olmak üzere, olasılığın aksiyomlarını verir:

1. $0 \le \mathbb{P}(A \mid \mathcal{G}) \le 1$ ve $\mathbb{P}(\Omega \mid \mathcal{G}) = 1$, $\mathbb{P}(\emptyset \mid \mathcal{G}) = 0$;
2. $A_1, A_2, \ldots$ ayrık ise $\mathbb{P}\big(\bigcup_n A_n \bigm| \mathcal{G}\big) = \sum_n \mathbb{P}(A_n \mid \mathcal{G})$.

2\. madde için, $A_1 \cup \cdots \cup A_n$ kümelerinin gösterge fonksiyonları birleşimin gösterge fonksiyonuna doğru artar ve koşullu monoton yakınsaklık uygulanır.

## Sıfır ölçülü kümeler birbirine uymaz

Yukarıdaki her ifade sıfır ölçülü bir kümenin dışında geçerlidir ve 2. maddedeki sıfır ölçülü küme $(A_n)$ dizisine bağlıdır. Genel olarak sayılamaz çoklukta dizi vardır, bu yüzden istisna kümeleri $\Omega$'nın tamamını örtebilir. Bu, açık cevabın $\mathbf{1}_A$ olduğu $\mathcal{G} = \mathcal{F}$ durumunda bile olur.

::: example ex:cexp-bad-versions (Hiçbir zaman olasılık olmayan sürümler)
$\Omega = [0, 1)$ olsun; Borel kümeleri ve düzgün olasılık alınsın, $\mathcal{G} = \mathcal{F}$ olsun. O zaman her $A$ için $\mathbf{1}_A$, $\mathbb{P}(A \mid \mathcal{G})$'nin bir sürümüdür. Hemen hemen kesin olarak $\mathbf{1}_A$'ya eşit olan her değişken başka bir sürümdür. Her tek noktalı $A = \{x\}$ kümesi için $0$ sürümünü, her diğer $A$ için $\mathbf{1}_A$ sürümünü seçin. $\omega$'yı sabitleyin ve $\{\omega\}$ ile $(\omega, 1)$ ayrık kümelerine bakın. Birleşimleri olan $[\omega, 1)$ kümesinin $\omega$'daki sürümü $1$'dir, iki parçanın $\omega$'daki sürümleri ise $0$ ve $0$'dır. Demek ki hiçbir $\omega$ için $A \mapsto \mathbb{P}(A \mid \mathcal{G})(\omega)$ toplamsal değildir.
:::

Örnekteki her sürüm doğrudur, yalnızca ortak seçim kötüdür. İyi bir ortak seçim, bütün $A$ için $\mathbb{P}(A \mid \mathcal{G})(\omega) = \mathbf{1}_A(\omega)$ seçimidir ve bu, $\omega$'daki nokta kütlesidir. @sec:cexp-regular kısmı, gerçek rastgele değişkenler için iyi bir ortak seçimin her zaman var olduğunu gösterir. Büyük uzaylarda, böyle bir seçimin hiç bulunmadığı σ-cebirler vardır, ama bunlar bu kitapta ortaya çıkmaz.

## Olasılığı sıfır olan bir olaya göre koşullama

$\mathcal{G}$'ye göre koşullu olasılık $\mathbb{P}(G)$'ye bölmez, bu yüzden $\mathcal{G}$ içindeki olayların olasılığının $0$ olup olmamasına aldırmaz. Gücü buradadır. P1 bunun bedelini Borel ve Kolmogorov paradoksunda gördü (@rem:ce-borel-kolmogorov). Küre üzerinde düzgün seçilen ve bir büyük çember üzerinde bulunma koşuluyla koşullanan bir nokta, çemberin farklı betimlemeleri için çember üzerinde farklı dağılımlara sahiptir. Bugünkü dille $\mathbb{P}(\cdot \mid \Phi)$ ve $\mathbb{P}(\cdot \mid \Lambda)$ iki farklı koşullu olasılıktır. Büyük çemberin sıfır olasılıklı olayı üzerindeki değerleri istenildiği gibi değiştirilebilir. Hangi değerlerin doğal olduğunu @sec:cexp-regular kısmı gösterir.

::: check chk:cexp-probability
1. Zar için, $\{1, 2\}, \{3, 4, 5, 6\}$ bölüntüsüne göre $\mathbb{P}(X \ge 4 \mid \mathcal{G})$ değerini bulun.
2. $\mathbb{E}\big[\mathbb{P}(A \mid \mathcal{G})\big] = \mathbb{P}(A)$ olduğunu gösterin.
3. $A$, $\mathcal{G}$'den bağımsız olsun. $\mathbb{P}(A \mid \mathcal{G})$ değerini bulun.
:::
