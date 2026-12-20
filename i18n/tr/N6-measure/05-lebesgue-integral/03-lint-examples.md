---
title: Toplamlar ve nokta kütleleri
source: content/N6-measure/05-lebesgue-integral/03-lint-examples.md
source_hash: "c1cca566"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İntegralin tanımı yalnızca doğru üzerinde değil, her ölçü uzayında işler. $\mathbb{N} = \{1, 2, 3, \dots\}$ kümesinde sayma ölçüsüyle her noktanın ölçüsü $1$'dir. $a : \mathbb{N} \to [0, \infty]$ fonksiyonu bir dizidir ve grafiğinin altındaki alan, @fig:lint-counting içindeki gibi, genişliği $1$ olan sütunlardan oluşan bir sıradır. O hâlde $a$'nın integrali, $\sum a_n$ serisinin toplamı olmalıdır.

::: figure fig:lint-counting {fig=n6-lint-counting width=0.8}
$a_n = 1/n^2$ dizisi, sayma ölçüsüyle $\mathbb{N}$ üzerinde bir fonksiyon olarak. Her $n$ noktası $1$ kütlesi taşır. Bu kütle, $n \le 12$ için genişliği $1$ ve yüksekliği $a_n$ olan bir sütun olarak çizilmiştir. Bütün sütunların toplam alanı $\sum a_n = \pi^2/6 \approx 1.645$'tir.
:::

## Üç durum için tek formül

@ex:salg-measure-examples içindeki $\mu = \sum_k w_k \delta_{x_k}$ ölçüsünü hatırlayın. Burada $x_k \in X$ noktalardır ve $w_k \ge 0$ ağırlıklardır. Bu ölçü bir $E$ kümesine, $E$ içindeki noktaların toplam ağırlığı olan $\sum_{k : x_k \in E} w_k$ değerini verir.

::: proposition prop:lint-counting (Nokta kütlelerine göre integraller)
$X$ kümesi $\mathcal{P}(X)$ σ-cebirini taşısın. $x_1, x_2, \dots \in X$ olsun, $w_1, w_2, \dots \ge 0$ olsun ve $\mu = \sum_k w_k \delta_{x_k}$ olsun. O zaman her $f : X \to [0, \infty]$ için
$$ \int f \, d\mu = \sum_k w_k \, f(x_k) . $$
Özel olarak:

1. $\mathbb{N}$ üzerindeki sayma ölçüsü için $\int a \, d\mu = \sum_{n=1}^\infty a_n$;
2. Dirac ölçüsü $\delta_x$ için $\int f \, d\delta_x = f(x)$.
:::

::: proof
Standart biçimde yazılmış basit bir $\varphi = \sum_i a_i \mathbf{1}_{A_i}$ için $A_i$ kümeleri ayrıktır ve $X$'i örter, bu yüzden
$$ \int \varphi \, d\mu = \sum_i a_i \sum_{k : x_k \in A_i} w_k = \sum_k w_k \, \varphi(x_k) . $$
Şimdi $\varphi_n$, $f$'nin merdivenleri olsun (@thm:mfn-simple-approx). @thm:lint-simple-increasing gereğince $\int f \, d\mu = \lim_n \sum_k w_k \, \varphi_n(x_k)$ olur. $b_{n,k} = w_k \varphi_n(x_k)$ terimleri en az $0$'dır, $n$ ile artar ve $w_k f(x_k)$'ye yakınsar. Böyle terimlerde limit ile toplam yer değiştirebilir, çünkü ikisi de supremumdur:
$$ \lim_n \sum_k b_{n,k} = \sup_n \sup_K \sum_{k \le K} b_{n,k} = \sup_K \sup_n \sum_{k \le K} b_{n,k} = \sup_K \sum_{k \le K} w_k f(x_k) . $$
Son adımda, yakınsak dizilerin sonlu toplamının limitlerin toplamına yakınsadığı bilgisi kullanılır. Sağ taraf $\sum_k w_k f(x_k)$'dir. $\mathbb{N}$ üzerindeki sayma ölçüsü, $x_k = k$ ve $w_k = 1$ olan durumdur. $\delta_x$ ise ağırlığı $1$ olan tek bir noktanın durumudur.
:::

Buradaki her σ-cebir $\mathcal{P}(X)$ olduğundan her fonksiyon ölçülebilirdir. Negatif olmayan terimli bir seri için @thm:lint-additive, $\sum (a_n + b_n) = \sum a_n + \sum b_n$ kuralıdır. @thm:lint-simple-increasing ise $\sum a_n$ serisinin kısmi toplamlarının serinin toplamına ulaştığı bilgisini içerir: bütün $a_n$ sonlu olduğunda $\varphi_N = a \mathbf{1}_{\{1, \dots, N\}}$ alın.

## Örnekler

$\mathbb{N}$ üzerinde $\mu = \sum_{k \ge 1} 2^{-k} \delta_k$ olsun. $\sum 2^{-k} = 1$ olduğundan bu bir olasılık ölçüsüdür. Bu ölçü, hilesiz bir madenî paranın ilk turaya kadar atılış sayısının dağılımıdır. @prop:lint-counting gereğince
$$ \int x \, d\mu(x) = \sum_{k=1}^\infty k \, 2^{-k} = 2 , \qquad \int x^2 \, d\mu(x) = \sum_{k=1}^\infty k^2 \, 2^{-k} = 6 . $$
İlki, tura için ortalama bekleme süresidir. $x \mapsto 2^x$ fonksiyonunun integrali $\sum_k 2^k 2^{-k} = \infty$'dur.

Bir nokta kütlesi ile Lebesgue ölçüsü toplanabilir. $\mathbb{R}$'nin Borel kümeleri üzerinde $\mu = m + 3\delta_0$ için, @def:lint-simple-integral gereğince her basit fonksiyonda $\int \varphi \, d\mu = \int \varphi \, dm + 3 \varphi(0)$ olur. Ana lemma bunu her ölçülebilir $f \ge 0$ için geçerli kılar:
$$ \int f \, d(m + 3 \delta_0) = \int f \, dm + 3 f(0) . $$
$f = \mathbf{1}_{[0, 1]}$ için bu değer $1 + 3 = 4$'tür. Toplamlar, aralıklar üzerindeki integraller ve noktalardaki değerler, tek bir integralin üç durumudur. Olasılık teorisi bu sayede ayrık dağılımları, yoğunluklu dağılımları ve ikisinin karışımlarını tek bir formülle ele alabilir.

::: check chk:lint-examples
1. $\mathbb{N}$ üzerindeki sayma ölçüsü $\mu$ ve $f(n) = 1/(n(n + 1))$ için $\int f \, d\mu$ değerini hesaplayın.
2. $\int (x^2 + 1) \, d(\delta_1 + \delta_2)$ değerini hesaplayın.
3. $\mu$, $\mathcal{P}(\mathbb{R})$ σ-cebiriyle $\mathbb{R}$ üzerindeki sayma ölçüsü olsun. $f$ sayılamaz sayıda noktada $0$'dan büyükse $\int f \, d\mu = \infty$ olduğunu gösterin.
:::
