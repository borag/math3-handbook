---
title: "Cheeger eşitsizliği"
source: content/C5-data-analysis/09-spectral-clustering/07-spc-cheeger.md
source_hash: "2134df44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:spc-cuts kısmı, $\lambda_2(L_{\mathrm{sym}})$'nin her normalleştirilmiş kesimi alttan sınırladığını gösterdi. Bir alt sınır, özvektörün iyi bir kesim bulduğunu söylemez. Bu kısım karşıtını ispatlar: özvektörden okunan bir kümenin iletkenliği en çok $\sqrt{2 \lambda_2}$'dir. İki sınır birlikte Cheeger eşitsizliğini oluşturur; bu eşitsizlik, ikinci özdeğerin bir çizgenin ne kadar iyi ikiye ayrıldığını neden ölçtüğünü açıklar.

## İletkenlik

::: definition def:spc-conductance (İletkenlik)
$W$, bütün dereceleri pozitif olan bir benzerlik çizgesi olsun. $\emptyset \ne S \ne V$ olan bir $S$ kümesi için **iletkenlik** (conductance) şudur:
$$ \varphi(S) = \frac{w(S, \bar S)}{\min(\operatorname{vol} S, \operatorname{vol} \bar S)} , $$
çizgenin iletkenliği ise $\varphi(G) = \min_S \varphi(S)$'dir.
:::

::: lean def:spc-conductance
:::

İletkenlik, yalnızca küçük tarafı sayan bir normalleştirilmiş kesimdir. $a, b > 0$ için $1 / \min(a, b) \le 1/a + 1/b \le 2 / \min(a, b)$ olduğundan $\varphi(S) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$ olur. @sec:spc-laplacians kısmındaki rastgele yürüyüş için $\varphi(S)$, durağan dağılımdan atılan bir adımın, küçük tarafta başladığı bilindiğinde, o taraftan çıkma olasılığıdır. Küçük bir iletkenlik yürüyüş için bir darboğazdır [@sinclair1989].

::: lemma lem:spc-cheeger-easy (Kolay yarı)
$\lambda_2(L_{\mathrm{sym}}) \le 2 \varphi(G)$.
:::

::: proof
Her $S$ için @thm:spc-ncut-relaxation $\lambda_2(L_{\mathrm{sym}}) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$ verir. $\varphi(S) = \varphi(G)$ olan bir $S$ alın.
:::

::: lean lem:spc-cheeger-easy
:::

## Tarama kesimleri

Zor yarı, bir vektörü bir eşikle bir kümeye yuvarlar. Bir $y$ vektörü ve bir $t$ sayısı $\{ i : y_i > t \}$ düzey kümesini verir. $t$ azaldıkça düzey kümeleri, elemanların sırasıyla, her seferinde bir köşe büyür.

::: proposition prop:spc-sweep (İyi bir düzey kümesi) {lean="none: Mathlib has no volume or conductance of a vertex set of a weighted graph, and no sweep over the level sets of a vector"}
$y \in \mathbb{R}^n$ için $y \ge 0$, $y \ne 0$ ve $\operatorname{vol} \{ i : y_i > 0 \} \le \operatorname{vol} V / 2$ olsun. O zaman $0 \le t < \max_i y_i^2$ olan bir $S_t = \{ i : y_i^2 > t \}$ düzey kümesi için $\varphi(S_t) \le \sqrt{2 R(y)}$ olur; burada $R$, @eq:spc-lambda2 içindeki Rayleigh bölümüdür.
:::

::: proof
$y$ ölçeklendiğinde $R$ değişmez, bu yüzden $\max_i y_i^2 = 1$ olsun. $0 < t < 1$ için $S_t$ kümesi boş değildir ve $y$'nin desteğinin içindedir, dolayısıyla $\min(\operatorname{vol} S_t, \operatorname{vol} \bar S_t) = \operatorname{vol} S_t$ olur. $t \in (0, 1)$ üzerinde iki integrali karşılaştırırız. $i$ köşesi $t < y_i^2$ için $S_t$'dedir, dolayısıyla
$$ \int_0^1 \operatorname{vol} S_t \, dt = \sum_i d_i y_i^2 = y^{\mathsf T} D y . $$
$t$, $y_i^2$ ile $y_j^2$ arasında olduğunda $\{i, j\}$ ayrıtı kesilir, dolayısıyla
$$ \int_0^1 w(S_t, \bar S_t) \, dt = \sum_{i < j} w_{ij} \lvert y_i^2 - y_j^2 \rvert = \sum_{i < j} w_{ij} \lvert y_i - y_j \rvert \, (y_i + y_j) . $$
Cauchy-Schwarz eşitsizliği ve $(y_i + y_j)^2 \le 2 y_i^2 + 2 y_j^2$ gereğince son toplam en çok şudur:
$$ \Big( \sum_{i < j} w_{ij} (y_i - y_j)^2 \Big)^{1/2} \Big( 2 \sum_{i < j} w_{ij} (y_i^2 + y_j^2) \Big)^{1/2} = \sqrt{y^{\mathsf T} L y} \, \sqrt{2 \, y^{\mathsf T} D y} = \sqrt{2 R(y)} \; y^{\mathsf T} D y . $$
Demek ki $\int_0^1 \big( w(S_t, \bar S_t) - \sqrt{2 R(y)} \operatorname{vol} S_t \big) \, dt \le 0$ olur. İntegrand, ardışık $y_i^2$ değerleri arasındaki her aralıkta sabittir, dolayısıyla böyle bir aralıkta en çok 0'dır. Oradaki $t$ için $w(S_t, \bar S_t) \le \sqrt{2 R(y)} \operatorname{vol} S_t$'dir; iddia da budur.
:::

## Eşitsizlik

::: theorem thm:spc-cheeger (Cheeger eşitsizliği) {lean="none: this library has only the lower bound, not the upper bound"}
$W$, bütün dereceleri pozitif olan bir benzerlik çizgesi ve $\lambda_2 = \lambda_2(L_{\mathrm{sym}})$ olsun. O zaman
$$ \frac{\lambda_2}{2} \le \varphi(G) \le \sqrt{2 \lambda_2} . $$
Üstelik $g$, $L_{\mathrm{rw}}$'nin $\lambda_2$ için $g^{\mathsf T} D \mathbf{1} = 0$ olan bir özvektörü olsun ve köşeleri $g_{v_1} \le \dots \le g_{v_n}$ olacak biçimde sıralayın. O zaman $1 \le j < n$ olan $\{v_1, \dots, v_j\}$ kümelerinden birinin iletkenliği en çok $\sqrt{2 \lambda_2}$'dir.
:::

::: proof
Soldaki eşitsizlik @lem:spc-cheeger-easy lemmasıdır. Sağdaki, şimdi ispatlayacağımız ikinci iddiadan çıkar.

@thm:spc-laplacians teoreminin 2. maddesi gereğince $L g = \lambda_2 D g$'dir, dolayısıyla $R(g) = \lambda_2$ olur. $g^{\mathsf T} D \mathbf{1} = 0$ ve $g \ne 0$ olduğundan $g$ sabit değildir. $\lambda_2 > 0$ olduğunda $g^{\mathsf T} D \mathbf{1} = 0$ koşulu her özvektör için sağlanır, çünkü $D^{1/2} g$ ve $D^{1/2} \mathbf{1}$, $L_{\mathrm{sym}}$'nin farklı özdeğerler için özvektörleridir. $r$, $\operatorname{vol} \{v_1, \dots, v_r\} \ge \operatorname{vol} V / 2$ olan en küçük indis olmak üzere, $g$'nin ağırlıklı ortancası $m = g_{v_r}$ olsun. O zaman $\{ i : g_i < m \}$ ve $\{ i : g_i > m \}$ kümelerinin ikisinin de hacmi en çok $\operatorname{vol} V / 2$'dir.

$z = g - m \mathbf{1}$ koyun. $R$'nin payı yalnızca farkları kullanır, dolayısıyla değişmez. Paydası büyür: $z^{\mathsf T} D z = g^{\mathsf T} D g - 2 m \, g^{\mathsf T} D \mathbf{1} + m^2 \operatorname{vol} V \ge g^{\mathsf T} D g$. Demek ki $R(z) \le \lambda_2$ ve $z \ne 0$'dır.

$z^+_i = \max(z_i, 0)$ ve $z^-_i = \max(-z_i, 0)$ ile $z = z^+ - z^-$ olarak ayırın. Her ayrıt için
$$ (z_i - z_j)^2 \ge (z^+_i - z^+_j)^2 + (z^-_i - z^-_j)^2 . $$
$z_i$ ile $z_j$'nin işareti aynı olduğunda sağdaki terimlerden biri 0, öteki sol taraftır. $z_i > 0 > z_j$ olduğunda sol taraf $(z_i + \lvert z_j \rvert)^2 \ge z_i^2 + z_j^2$'dir; bu son toplam eşitsizliğin sağ tarafıdır. Ayrıtlar üzerinden toplamak $z^{\mathsf T} L z \ge (z^+)^{\mathsf T} L z^+ + (z^-)^{\mathsf T} L z^-$ verir. $z^+$ ve $z^-$'nin destekleri ayrıktır, dolayısıyla $z^{\mathsf T} D z = (z^+)^{\mathsf T} D z^+ + (z^-)^{\mathsf T} D z^-$'dir. $a_1, a_2 \ge 0$ ve $b_1, b_2 > 0$ için $(a_1 + a_2) / (b_1 + b_2) \ge \min(a_1 / b_1, a_2 / b_2)$'dir. Demek ki $z^+$ ve $z^-$'den biri sıfır değildir ve Rayleigh bölümü en çok $R(z) \le \lambda_2$'dir. Bunlardan biri sıfırsa öteki $\pm z$'ye eşittir.

Bu vektöre $y$ deyin. Desteğinin hacmi en çok $\operatorname{vol} V / 2$'dir, dolayısıyla @prop:spc-sweep uygulanır ve $\varphi(S) \le \sqrt{2 \lambda_2}$ olan bir $S$ düzey kümesi verir. $y = z^+$ için düzey kümeleri $\{ i : g_i > m + \sqrt t \}$, yani sıralamadaki son köşelerdir. $y = z^-$ için $\{ i : g_i < m - \sqrt t \}$, yani ilk köşelerdir. $\varphi(S) = \varphi(\bar S)$ olduğundan iki durumda da bir $\{v_1, \dots, v_j\}$ kümesinin iletkenliği en çok $\sqrt{2 \lambda_2}$'dir.
:::

Eşitsizliğin iki tarafı da sabit çarpanlar farkıyla keskindir. $Q_d$ hiperküpü için sol tarafa ulaşılır: $\lambda_2 = 2/d$ ve $\varphi = 1/d$'dir. $n$ çift sayı olmak üzere $C_n$ döngüsü için $\lambda_2 = 1 - \cos(2\pi/n)$ yaklaşık $2 \pi^2 / n^2$'dir, $\varphi = 2/n$ ise yaklaşık $\sqrt{2 \lambda_2} / \pi$'dir. Demek ki karekök kaldırılamaz (@exr:spc-cheeger-tight).

Ağırlıksız, $k$-düzenli bir çizge için $L_{\mathrm{sym}} = L / k$ ve $\operatorname{vol} S = k \lvert S \rvert$'dir. Dolayısıyla, D3'ün $\mu_2$ cebirsel bağlantılılığı ve $h(G)$ ayrıt genişlemesiyle, $\lambda_2(L_{\mathrm{sym}}) = \mu_2 / k$ ve $\varphi(G) = h(G) / k$ olur. Teorem $\mu_2 / 2 \le h(G) \le \sqrt{2 k \mu_2}$ biçimini alır; bu, @thm:gmx-cheeger teoreminin $k$-düzenli durumudur. Birinci yarısı her çizge için geçerlidir.

## Tarama

İspat bir algoritma verir; buna **tarama kesimi** (sweep cut) denir. Algoritma, $u$ $L_{\mathrm{sym}}$'nin bir özvektörü olmak üzere $g = D^{-1/2} u$'yu ve her $\{v_1, \dots, v_j\}$ kümesinin iletkenliğini gerektirir.

::: algorithm alg:spc-sweep (Tarama kesimi)
1. $u \leftarrow$ $L_{\mathrm{sym}}$'nin $\lambda_2$ için bir özvektörü ve $g_i \leftarrow u_i / \sqrt{d_i}$
2. köşeleri $g_{v_1} \le \dots \le g_{v_n}$ olacak biçimde sıralayın
3. $\mathit{cut} \leftarrow 0$, $\mathit{vol} \leftarrow 0$
4. $j = 1, \dots, n - 1$ için:
5. | $\mathit{cut} \leftarrow \mathit{cut} + d_{v_j} - 2 w(v_j, \{v_1, \dots, v_{j - 1}\})$, $\mathit{vol} \leftarrow \mathit{vol} + d_{v_j}$
6. | $\varphi_j \leftarrow \mathit{cut} / \min(\mathit{vol}, \operatorname{vol} V - \mathit{vol})$
7. $\varphi_j$'si en küçük olan $\{v_1, \dots, v_j\}$ kümesini döndürün
:::

5\. satır $v_j$'yi kümeye ekler. Kümeye giden ayrıtları artık kesilmez, öteki ayrıtları kesilmeye başlar. Her ayrıt iki kez okunur, dolayısıyla 3-7. satırların maliyeti, sıralamadan sonra, $O(n + \lvert E \rvert)$ işlemdir. `spectral` paketinin `Sweep` fonksiyonu 2-7. satırları yapar.

```go file=examples/C5/spectral/cuts.go region=spc-sweep
in := make([]bool, g.N)
cut, vol := 0.0, 0.0
phi = make([]float64, g.N-1)
for j, v := range order[:g.N-1] {
    inside := 0.0
    for t, u := range g.Nbr[v] {
        if in[u] {
            inside += g.Wt[v][t]
        }
    }
    in[v] = true
    cut += d[v] - 2*inside
    vol += d[v]
    phi[j] = cut / math.Min(vol, total-vol)
    if phi[j] < phi[best] {
        best = j
    }
}
```

@fig:spc-cheeger taramayı karate kulübünde ve 100 rastgele çizgede çalıştırır. Kulüpte en iyi tarama kümesinin 18 üyesi vardır; bunlar yöneticinin kulübünün 17 üyesi ve üye 9'dur ve kümenin iletkenliği $10/76 = 0.1316$'dır. Teoremin sınırları $\lambda_2 / 2 = 0.0661$ ve $\sqrt{2 \lambda_2} = 0.5143$'tür. Tarama kümesi, iletkenliği $0.1515$ olan işarete göre ayrımdan ve iletkenliği $0.1467$ olan, üyelerin seçtiği ayrımdan daha iyidir. @fig:spc-cuts içindeki çizgede tarama, iletkenliği $1/11 = \varphi(G)$ olan iki grubu bulur.

::: figure fig:spc-cheeger {fig=c5-spc-cheeger width=0.95}
Solda: karate kulübündeki taramanın $\{v_1, \dots, v_j\}$ kümelerinin iletkenliği; en küçük değer olan $0.1316$, 18 üyeli kümededir ve $0.0661$ ile $0.5143$ Cheeger sınırları kesikli çizgilerdir. Sağda: 10 köşeli, bağlantılı 100 simüle çizge; her çift, 0.4 olasılıkla, ağırlığı $[0.1, 1]$ üzerinde düzgün dağılmış bir ayrıtla birleştirilmiştir (tohum 20261909). $\lambda_2$'ye karşı $\varphi(G)$ iletkenliği (dolu) ve en iyi tarama kümesininki (içi boş), $\lambda / 2$ ve $\sqrt{2 \lambda}$ eğrileri arasında. Tarama 62 çizgede $\varphi(G)$'yi bulur ve hepsinde en çok $\varphi(G)$'nin $1.5055$ katıdır.
:::

Rastgele çizgeler sınırların epeyce içinde kalır. Aralarında $\varphi(G)$'nin $\lambda_2 / 2$'ye en küçük oranı $1.1385$'tir ve tarama $\sqrt{2 \lambda_2}$'nin çok altındadır. Teorem bir en kötü durum sınırıdır. Kümelemenin kullanıldığı çizgelerde tarama çoğu zaman en iyi kümeye yakındır ve bir özvektör ile bir sıralamaya mal olur; $\varphi(G)$'yi aramak ise NP-zordur.

Bu bölüm üç soruyu ele almadı: çizgenin teoriye dayanarak nasıl seçileceği, noktaların sayısı büyürken spektral kümelemenin nasıl davrandığı ve Cheeger eşitsizliğinin $k$ gruba nasıl genişlediği. Von Luxburg'un öğretici makalesi [@vonluxburg2007] ilk ikisini tarar. Chung'un kitabı [@chung1997] çizgelerin iletkenliğini ve özdeğerlerini derinlemesine ele alır.

::: check chk:spc-cheeger
1. $\varphi(S) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$ olduğunu gösterin.
2. @thm:spc-cheeger ispatı, $g$'yi $z^+$ ve $z^-$ olarak ayırmadan önce neden $m$ ağırlıklı ortancası kadar kaydırmak zorundadır?
3. Bir çizge için $\lambda_2(L_{\mathrm{sym}}) = 0.02$'dir. Cheeger eşitsizliği $\varphi(G)$ hakkında ne söyler?
:::
