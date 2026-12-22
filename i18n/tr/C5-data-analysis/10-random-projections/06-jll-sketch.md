---
title: "Taslakla ve çöz"
source: content/C5-data-analysis/10-random-projections/06-jll-sketch.md
source_hash: "f5a3aee0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Satırları sütunlarından çok daha fazla olan bir en küçük kareler problemi daha küçük bir problemle değiştirilebilir: matrisi ve yanıtı az satırlı rastgele bir matrisle çarpın. Bir alt uzay gömmesi, optimale yakın bir cevabı garanti eder.

## Yöntem ve garantisi

::: definition def:jll-sketch (Taslakla ve çöz)
$X$, rankı $p$ olan $n \times p$ boyutlu bir matris, $y \in \mathbb{R}^n$ olsun ve $\hat b$, $\lVert Xb - y \rVert$'yi minimize etsin (@thm:normal-equations). $S$, $p \le m \le n$ olan $m \times n$ boyutlu rastgele bir matris olsun. Aşağıdaki ifadenin bir $\tilde b$ minimum noktasını döndüren yönteme **taslakla ve çöz** (sketch-and-solve) denir:
$$ \lVert S(Xb - y) \rVert = \lVert (SX) b - Sy \rVert , $$
Bu, $m$ satırlı bir en küçük kareler problemidir. $SX$ matrisine ve $Sy$ vektörüne problemin taslağı denir.
:::

::: lean def:jll-sketch
:::

::: theorem thm:jll-sketch (Sarlós)
$S$, $[X \ y]$'nin sütun uzayı için bir $\varepsilon$-alt uzay gömmesi olsun. O zaman $SX$'in rankı $p$'dir, dolayısıyla $\tilde b$ tektir ve şu geçerlidir:
$$ \lVert X \tilde b - y \rVert^2 \le \frac{1 + \varepsilon}{1 - \varepsilon} \, \lVert X \hat b - y \rVert^2 . $$ {#eq:jll-sketch}
:::

::: proof
$V$, $[X \ y]$'nin sütun uzayı olsun. Her $b$ için $Xb - y = [X \ y] \begin{bmatrix} b \\ -1 \end{bmatrix}$ artığı $V$ içindedir; her $c$ için $Xc$ de öyledir. $SXc = 0$ ise @eq:jll-embedding gereğince $(1 - \varepsilon) \lVert Xc \rVert^2 \le \lVert SXc \rVert^2 = 0$ olur, dolayısıyla $Xc = 0$ ve $X$'in rankı $p$ olduğundan $c = 0$'dır. Demek ki $SX$'in rankı $p$'dir. Şimdi
$$ (1 - \varepsilon) \lVert X \tilde b - y \rVert^2 \le \lVert S(X \tilde b - y) \rVert^2 \le \lVert S(X \hat b - y) \rVert^2 \le (1 + \varepsilon) \lVert X \hat b - y \rVert^2 . $$
olur. Birinci ve son adım @eq:jll-embedding koşuludur; ortadaki adım, $\tilde b$ taslaktaki artığı minimize ettiği için geçerlidir.
:::

::: lean thm:jll-sketch
:::

T. Sarlós bu türden sınırlar ispatladı [@sarlos2006]. $d = p + 1$ ile @thm:jll-subspace gereğince, satır sayısı
$$ m \ge \frac{24}{\varepsilon^2} \Big( (p + 1) \ln 9 + \ln \frac{2}{\delta} \Big) $$
olan bir Gauss taslağı, $n$ ne olursa olsun, en az $1 - \delta$ olasılıkla @eq:jll-sketch eşitsizliğini verir. Normlarla söylersek, $\tilde b$'nin artığı en küçük artığın en çok $\sqrt{(1 + \varepsilon)/(1 - \varepsilon)}$ katıdır.

::: algorithm alg:jll-sketch-ls (Taslakla en küçük kareler)
1. bağımsız işaretlerden oluşan $m \times n$ boyutlu bir $S$ matrisi çekin
2. $SX$ ve $Sy$'yi hesaplayın
3. $\tilde b \leftarrow$ $(SX) b \approx Sy$'nin QR ayrışımıyla bulunan en küçük kareler çözümü (@thm:least-squares-qr)
4. $\tilde b$'yi döndürün
:::

`examples/C5/sketch/ls.go` içindeki `SketchRatios` fonksiyonu bir işaret matrisi çeker, bir listedeki her $m$ için onun ilk $m$ satırını kullanır ve artık normlarının oranlarını döndürür. $\tilde b$'yi değiştirmeyen $1/\sqrt{m}$ çarpanını dışarıda bırakır.

## İki problem

Birinci problem simüle edilmiştir; bağımsız standart normal sayılardan oluşan $n = 5000$ satırı ve $p = 10$ sütunu vardır. Her satırın yanıtı, elemanlarının toplamı artı standart normal bir gürültüdür (tohum 13). İkinci problem @sec:jll-subspace kısmındaki şaraplardır; $[\mathbf{1} \ X]$'in $p = 12$ sütunu vardır ve en küçük artık $\lVert X \hat b - y \rVert = 25.815$'tir. @fig:jll-sketch içindeki resim her biri için 20 işaret taslağı gösterir.

::: figure fig:jll-sketch {fig=c5-jll-sketch width=1}
İşaret matrisleriyle taslak üzerinde en küçük kareler. Her nokta, 20 taslaktan biri için $\lVert X \tilde b - y \rVert / \lVert X \hat b - y \rVert$ oranıdır; $m$ logaritmik ölçektedir. Çizgi, 20 oranın 11.si olan orta değerleri birleştirir. Solda: simüle edilmiş problem (tohumu 14 olan taslaklar). Sağda: şaraplar (tohumu 16 olan taslaklar).
:::

$m = 100$ için orta oran, simüle edilmiş problemde 1.052, şaraplarda 1.059'dur ve simüle edilmiş 20 oranın hepsi en çok 1.088'dir. Oranlar 1'e teoremin vaat ettiğinden çok daha yakındır, çünkü teorem taslağın $V$'nin her vektörünü korumasını ister.

## Maliyet ve bir ön koşullandırıcı

Yoğun bir işaret taslağı $mnp$ toplamaya mal olur; bu, $m > 2p$ olduğunda bir QR ayrışımının $2np^2$ işleminden çoktur. Demek ki taslaklama, hızlı ya da seyrek bir taslakla [@ailon2009] ya da satırlar bir akış olarak geldiğinde kazandırır.

$S$, $X$'in sütun uzayı için bir $\varepsilon$-alt uzay gömmesi ve $SX = QR$ olsun. O zaman $\lVert c \rVert^2 = \lVert SXR^{-1}c \rVert^2$, $\lVert XR^{-1}c \rVert^2$'nin $1 \pm \varepsilon$ çarpanları içindedir. Demek ki $R^{\mathsf T} R$, $X^{\mathsf T} X$ için bir ön koşullandırıcıdır (@def:itm-preconditioner) ve $XR^{-1}$'in koşul sayısı (@def:condition-number) en çok $\sqrt{(1 + \varepsilon)/(1 - \varepsilon)}$'dur. Bu durumda eşlenik gradyanlar kesin $\hat b$'ye, yalnızca $\varepsilon$'a ve doğruluğa bağlı sayıda adımda ulaşır.

::: check chk:jll-sketch
1. Her $Xb - y$ artığı neden $[X \ y]$'nin sütun uzayındadır?
2. Bir taslağın $1/\sqrt{m}$ çarpanı $\tilde b$'yi neden değiştirmez?
3. $\varepsilon = 0.5$ için @eq:jll-sketch, artık normlarının oranı için hangi sınırı verir?
:::
