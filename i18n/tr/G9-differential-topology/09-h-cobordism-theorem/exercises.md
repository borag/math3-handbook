---
title: Alıştırmalar
source: content/G9-differential-topology/09-h-cobordism-theorem/exercises.md
source_hash: "27c5e0e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hcob-count {level=1}
$W$, $V$'ye göre $\lambda$ indeksli $c_\lambda$ kulbu olan bir h-kobordizm olsun.

1. $\sum_\lambda (-1)^\lambda c_\lambda = 0$ olduğunu gösterin.
2. $\dim W = 6$ olsun ve bütün indeksler $2$ ile $4$ arasında bulunsun. $D_3$ ve $D_4$'ün rankları kaçtır?
3. Bütün kulpların indeksi $3$ ya da $4$ olsun. $c_3$, $c_4$ ve $D_4$ hakkında ne biliyorsunuz?
:::

::: exercise exr:hcob-one-five {level=1}
İki $\lambda$-kulbun ve iki $(\lambda+1)$-kulbun matrisi $D_{\lambda+1} = \begin{pmatrix} 1 & 5 \\ 0 & 1 \end{pmatrix}$ olsun.

1. Hangi kaydırmalar onu birim matrise getirir?
2. $P$ ve $P^{-1}$'i @eq:hcob-basis eşitliğindeki gibi yazın.
3. Ayrıca $\lambda + 2$ indeksli bir kulp bulunduğunu varsayın. Bu kulbun $D_{\lambda+2}$ içindeki sütunu nedir?
:::

::: exercise exr:hcob-dimensions {level=1}
1. $P$, boyutları $r \leq s$ ve $r + s = 6$ olan iki gömülü küre içeren $6$ boyutlu bir manifold olsun. Hangi $r$ ve $s$ için @thm:hcob-whitney-trick kullanılabilir ve temel gruplar üzerinde hangi koşulla?
2. $\dim W = 6$ ve $\lambda = 2$ olsun. $N_2$ düzeyinin, 3-kulpların yapıştırma kürelerinin ve 2-kulpların kuşak kürelerinin boyutları kaçtır?
3. $\dim W = 6$ ve $\lambda = 3$ için hilenin hangi varsayımı sağlanmaz?
:::

::: exercise exr:hcob-cylinder-pair {level=1}
$V = S^1 \times 0$ ile birlikte $S^1 \times [0, 1]$ dairesel halkasını alın. İndeksleri $0$ ve $1$ olan bir sadeleşen çiftli bir ayrışım ve indeksleri $1$ ve $2$ olan bir çiftli bir ayrışım çizin. Her iki resimde de yapıştırma küresini, kuşak küresini ve ortak noktalarını işaretleyin ve matrisleri yazın.
:::

::: exercise exr:hcob-three-slides {level=2}
1. $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ matrisini, her biri $\pm 1$ işaretlerinden birini taşıyan üç kaydırmayla birim matrise getirin.
2. Hiçbir kaydırma listesinin $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisini birim matrise getirmediğini gösterin. Bunu kaydırmalarla ve bir yönlendirme değişikliğiyle yapın.
3. Madde 1'deki kaydırmalar $C_{\lambda+1}$'in $e_1$, $e_2$ tabanına ne yapar?
:::

::: exercise exr:hcob-other-side {level=2}
$W$, $\partial W = V \sqcup V'$ ve $H_*(W, V) = 0$ olan kompakt yönlendirilmiş bir manifold olsun.

1. @thm:hndl-duality ile $H_*(W, V') = 0$ olduğunu gösterin.
2. Aynısını bir kulp ayrışımının ve onun dualinin matrisleriyle gösterin.
3. @prop:hcob-homology-form içindeki 2 ve 3 koşullarının denkliğinin ispatını tamamlayın.
:::

::: exercise exr:hcob-contractible {level=2}
$M$, bir noktanın homolojisine sahip kompakt yönlendirilmiş bir $n$-manifold olsun, $n \geq 2$.

1. $\partial M$'nin boş olmadığını gösterin.
2. $\partial M$'nin $S^{n-1}$'in homolojisine sahip olduğunu gösterin.
3. $n = 3$ olsun. $\partial M$'nin her bileşeninin bir küre olduğunu ve yalnız bir bileşen bulunduğunu gösterin.
:::

::: exercise exr:hcob-minus-disc {level=2}
$\Sigma$, $n \geq 3$ boyutlu bir homotopi küresi ve $f \colon D^n \to \Sigma$ pürüzsüz bir gömme olsun. $M = \Sigma \setminus f(\operatorname{int} D^n)$ manifoldunun basit bağlantılı olduğunu ve bir noktanın homolojisine sahip olduğunu gösterin.
:::

::: exercise exr:hcob-linear-gluing {level=2}
İki diski, $S^{n-1}$'in bir $\varphi$ difeomorfizmasıyla sınırları boyunca yapıştırın.

1. $\varphi$ ortogonal bir dönüşümün kısıtlaması olsun. $D^n \cup_\varphi D^n$'nin $S^n$'ye difeomorf olduğunu gösterin.
2. $\varphi$, $D^n$'nin bir difeomorfizmasının kısıtlaması ise aynısını gösterin.
3. $\varphi$ ve $\psi$, $S^{n-1}$'in difeomorfizmaları olsun ve $\psi$ özdeşliğe izotop olsun. $D^n \cup_{\varphi\psi} D^n \cong D^n \cup_\varphi D^n$ olduğunu gösterin.
:::

::: exercise exr:hcob-four-handles {level=3}
$M$, homoloji grupları $S^3 \times S^3$'ün homoloji grupları olan kapalı basit bağlantılı bir 6-manifold olsun. $M$'nin, indeksleri $0$, $3$, $3$ ve $6$ olan dört kulplu bir kulp ayrışımı olduğunu gösterin.

*İpucu.* İki disk çıkarın. h-kobordizm teoreminin ispatı, yok ettiği her indeks için yalnızca bir homoloji grubunu kullanır.
:::

::: exercise exr:hcob-slice-exterior {level=3}
$\Delta \subset D^{n+3}$, $S^{n+2} = \partial D^{n+3}$ ile transversal olarak ve tam olarak kendi sınırı $K \cong S^n$ boyunca kesişen, $n + 1$ boyutlu pürüzsüz bir disk olsun, $n \geq 1$. $X$, $\Delta$'nın çevresindeki ince bir açık tüpün $D^{n+3}$ içindeki tümleyeni, $Y = X \cap S^{n+2}$ de $K$'nin çevresindeki tüpün tümleyeni olsun.

1. $X$'in bir çemberin homolojisine sahip olduğunu gösterin. Hangi çember $H_1(X)$'i üretir?
2. $Y$'nin de bir çemberin homolojisine sahip olduğunu ve $H_*(X, Y) = 0$ olduğunu gösterin.

*İpucu.* $H_*(D^{n+3}, X)$'i eksizyonla hesaplayın. Bir diskin normal demeti aşikârdır.
:::

::: exercise exr:hcob-surface-curves {level=3}
$F$, cinsi $2$ olan kapalı yönlendirilmiş bir yüzey ve $M \subset F$, onu cinsi $1$ olan $F_1$ ve $F_2$ parçalarına ayıran bir çember olsun. $M$ ile zıt işaretli iki noktada transversal olarak kesişen ve $F$'nin hiçbir izotopisinin $M$'yi $N$'den ayıramadığı bir $N \subset F$ çemberi bulun. Boyutlara ek olarak Whitney hilesinin hangi varsayımı eksiktir?

*İpucu.* $N$'nin $H_1(F) = H_1(F_1) \oplus H_1(F_2)$ içindeki sınıfına bakın.
:::

::: exercise exr:hcob-schoenflies {level=3}
$S \subset S^n$, $S^{n-1}$'e difeomorf olan pürüzsüz bir altmanifold ve $n \geq 6$ olsun. $S$'nin $S^n$'yi iki parçaya ayırdığını ve her parçanın kapanışının $D^n$'ye difeomorf olduğunu gösterin.

*İpucu.* İki parça için van Kampen teoremini ve Mayer-Vietoris dizisini, sonra @thm:hcob-disc sonucunu kullanın.
:::

::: exercise exr:hcob-no-one-handles {level=3}
$M$, $n \geq 5$ boyutlu kapalı basit bağlantılı bir manifold olsun.

1. $M$'nin, bir 0-kulbu ve bir $n$-kulbu olan, diğer bütün indeksleri $2$ ile $n - 2$ arasında bulunan bir kulp ayrışımı olduğunu gösterin.
2. $n = 5$ olsun. Bu ayrışımdaki 2-kulpların ve 3-kulpların sayılarının eşit olduğunu ve $H_2(M)$'nin bir kare matrisin koçekirdeği olduğunu gösterin.
3. Tersine, madde 1'deki gibi bir ayrışımı olan kapalı bir manifoldun basit bağlantılı olduğunu gösterin.

*İpucu.* İki disk çıkarın ve @prop:hcob-index-0-1 sonucunu kullanın.
:::

::: exercise exr:hcob-with-boundary {level=4 source=kosinski1993}
Bir h-kobordizmin uçlarının sınırı olabilir. $W$, sınırı $V \cup Q \cup V'$ olan köşeli kompakt bir manifold olsun. Burada $Q \cong \partial V \times [0, 1]$, $V$ ile $\partial V \times 0$ boyunca, $V'$ ile de $\partial V' = \partial V \times 1$ boyunca kesişir. $W$, $V$ ve $V'$ basit bağlantılı, $H_*(W, V) = 0$ ve $\dim W \geq 6$ olsun. $Q \cong \partial V \times [0, 1]$ difeomorfizmasının bir $W \cong V \times [0, 1]$ difeomorfizmasına genişlediğini gösterin. Bu bölümün ispatını baştan sona izleyin ve neyin değiştiğini söyleyin. $\partial V$ sınırının bağlantılı olması gerekir mi?
:::

::: exercise exr:hcob-mazur {level=4 source=mazur1961}
$K$, $S^1 \times S^2 = \partial(S^1 \times D^3)$ içinde $S^1 \times \mathrm{pt}$'ye homotop olan bir çember olsun. $S^1 \times D^3$'e $K$ boyunca bir çatılamayla bir 2-kulp yapıştırın ve sonuca $M$ deyin.

1. $M$'nin büzülebilir olduğunu ve $\partial M$'nin $S^3$'ün homolojisine sahip olduğunu gösterin.
2. $K = S^1 \times \mathrm{pt}$ ise her çatılama için $M \cong D^4$ olduğunu gösterin.
3. Mazur, $\pi_1(\partial M)$ aşikâr olmayacak şekilde bir $K$ çemberi bulur. Onun inşasını okuyun ve $K$'yi çizin. $M$'nin $D^4$'e homeomorf olmadığı sonucuna varın.
4. Her $K$ için $M \times [0, 1] \cong D^5$ olduğunu gösterin.
:::

::: exercise exr:hcob-random-matrices {level=2 compute=true}
Determinantı $1$ olan ve boyutları $2$ ile $8$ arasında değişen 500 rastgele matris alın. $c$ boyutlu her matrisi, $I \pm E_{ij}$ biçimindeki $6c$ rastgele elemanter matrisin çarpımı olarak oluşturun. Onları @alg:hcob-reduce ile birim matrise getirin ve listeleri @alg:hcob-check ile kontrol edin. Listelerdeki satır sayısı boyuta nasıl bağlıdır? Elemanlar bu sırada ne kadar büyür?
:::

::: exercise exr:hcob-lean-matrices {level=2 lean=true}
$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ elemanter matrislerinin, determinantı $1$ olan tam sayı elemanlı $2 \times 2$ matrislerin grubunu ürettiğini Lean'de ispatlayın. Demek ki $2$ boyutu için kaydırmalar yeterlidir. Mathlib, `S` ve `T` matrislerinin bu grubu ürettiğini bilir.

```lean
import Mathlib.LinearAlgebra.Matrix.FixedDetMatrices

open Matrix ModularGroup Subgroup
open scoped MatrixGroups

def upper (m : ℤ) : SL(2, ℤ) := ⟨!![1, m; 0, 1], by simp [Matrix.det_fin_two]⟩

def lower (m : ℤ) : SL(2, ℤ) := ⟨!![1, 0; m, 1], by simp [Matrix.det_fin_two]⟩

theorem S_eq : S = upper (-1) * lower 1 * upper (-1) := by
  sorry

theorem slides_generate :
    closure {upper 1, lower 1} = (⊤ : Subgroup SL(2, ℤ)) := by
  sorry
```
:::

## Konuşalım

- h-kobordizm teoremi manifoldun bir silindir olduğunu söyler. Bunu hangi kaydırmaların gösterdiğini söylemez. İspatın hangi adımlarını bir bilgisayar yapabilir, hangileri matrislerden fazlasını gerektirir?
- Poincaré sanısının zor durumu $3$ boyuttu, yüksek boyutlarda ise sanı bundan kırk yıl daha önce çözüldü. Daha çok boyutun bir problemi neden kolaylaştırabildiğini bir arkadaşınıza açıklayın.
- “Basit bağlantılı manifoldlar için her şeyi homoloji belirler.” Doğru olan kesin ifadeyi ve cümlenin bu hâline karşı bir örnek bulun.

*Proje.* Milnor'un ders notlarının 5 ile 9 arasındaki kısımlarını okuyun [@milnor1965b]. Onun adımlarını bu bölümün adımlarıyla yan yana gösteren bir tablo yapın. O nerede gradyan benzeri bir alan kullanıyor, biz nerede bir yapıştırma dönüşümü kullanıyoruz?
