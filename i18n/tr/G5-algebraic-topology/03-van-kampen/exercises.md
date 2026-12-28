---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/03-van-kampen/exercises.md
source_hash: "78bbee47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:svk-reduce-words {level=1}
$a$ ve $b$ üzerindeki $F_2$ serbest grubunun $a b b^{-1} a^{-1} b a$, $a b a^{-1} a b^{-1} b a^{-1}$ ve $b^{-1} a a^{-1} b a b a^{-1} b^{-1}$ kelimelerini indirgeyin. İndirgenmiş kelimelerden hangileri, $a \mapsto (1, 0)$ ve $b \mapsto (0, 1)$ olan $F_2 \to \mathbb{Z}^2$ homomorfizması altında $0$'a gider? Bunlardan hangileri $F_2$'de $1$'dir?
:::

::: exercise exr:svk-theta {level=1}
$\Theta$, iki köşesi $p$ ve $q$ olan ve $p$'den $q$'ya üç $e_1$, $e_2$, $e_3$ ayrıtı bulunan teta çizgesi olsun. $T = e_1$ maksimal ağacını alın ve @thm:svk-graph-free teoremindeki $\gamma_{e_2}$ ve $\gamma_{e_3}$ ilmeklerini ayrıtlar boyunca yollar olarak yazın. $\pi_1(\Theta, p) \cong F_2$ olduğunu gösterin. $e_2$ boyunca gidip $e_3$ boyunca geri dönen ilmeğin sınıfı bu grubun hangi elemanıdır?
:::

::: exercise exr:svk-cube-rank {level=1}
$X$, $8$ köşesi ve $12$ ayrıtı olan, bir küpün ayrıtlarının çizgesi olsun. $X$'in bir maksimal ağacını bulun ve onun dışındaki ayrıtları listeleyin. $\pi_1(X)$'in rankı kaçtır? Yanıtı $E - V + 1$ ile karşılaştırarak kontrol edin.
:::

::: exercise exr:svk-lean-commutator {level=1 lean=true}
İki harf üzerindeki serbest grubun iki üretecinin komütatörünün $1$ olmadığını Lean'de ispatlayın. Mathlib'de `FreeGroup (Fin 2)`, $0$ ve $1$ harfleri üzerindeki serbest gruptur ve `of i`, $i$ harfidir. Bu grupta eşitlik, `FreeGroup.toWord`'ün verdiği indirgenmiş kelimelerle karar verilebilirdir.

```lean
import Mathlib.GroupTheory.FreeGroup.Reduce

open FreeGroup

example : (of 0 * of 1 * (of 0)⁻¹ * (of 1)⁻¹ : FreeGroup (Fin 2)) ≠ 1 := by
  sorry
```
:::

::: lean exr:svk-lean-commutator
:::

::: exercise exr:svk-pseudo-projective {level=2}
$n \ge 2$ olsun ve $X_n$, $D^2$ diskinin, $S^1$'in her $z$ noktasını $e^{2 \pi i / n} z$'ye yapıştıran bölüm uzayı olsun. $X_n$'nin, $z \mapsto z^n$ boyunca bir disk yapıştırılmış çembere homeomorf olduğunu ve $\pi_1(X_n) \cong \mathbb{Z}/n$ olduğunu gösterin. Farklı $n$ sayıları için $X_n$ uzaylarının homotopi tiplerinin farklı olduğu sonucunu çıkarın. Hangi $X_n$ projektif düzlemdir?
:::

::: exercise exr:svk-sphere-wedge-circle {level=2}
$S^2 \vee S^1$'in ve $S^1 \vee S^2 \vee \mathbb{R}P^2$'nin temel gruplarını bulun ve @prop:svk-wedge önermesinin varsayımını kontrol edin. İkinci grup değişmeli midir?
:::

::: exercise exr:svk-two-lines {level=2}
$X$, orijinden geçen farklı iki doğrusu çıkarılmış $\mathbb{R}^3$ olsun. $X$'in, dört noktası çıkarılmış birim küre üzerine bir deformasyon retraksiyonu olduğunu ve $\pi_1(X) \cong F_3$ olduğunu gösterin. İki doğru paralel olduğunda grup nedir?
:::

::: exercise exr:svk-dihedral-index-two {level=2}
$\mathbb{Z}/2 \ast \mathbb{Z}/2 = \langle s, t \mid s^2, t^2 \rangle$ sonsuz dihedral grubunda, indirgenmiş kelimelerinin uzunluğu çift olan elemanların, indeksi $2$ olan bir alt grup oluşturduğunu gösterin. Bu alt grubun $s t$ tarafından üretildiğini ve $\mathbb{Z}$'ye izomorf olduğunu gösterin. @ex:svk-infinite-dihedral örneğini kullanın.
:::

::: exercise exr:svk-rp2-wedge {level=2}
$\mathbb{R}P^2 \vee \mathbb{R}P^2$'nin temel grubunu bulun ve @prop:svk-wedge önermesinin varsayımını kontrol edin. Her $\mathbb{R}P^2$'nin grubunun mertebesi $2$ olmasına karşın bu grubun sonsuz olduğunu gösterin ve mertebesi sonsuz olan bir eleman bulun.
:::

::: exercise exr:svk-abelianize-compute {level=2 compute=true}
`freegroup` Go paketinin `Reduce` ve `Abelianize` fonksiyonlarını kullanın. @exr:svk-reduce-words alıştırmasının kelimelerini indirgeyin. Sonra $\langle a, b \mid a^3 b^{-2} \rangle$, $\langle a, b \mid a^2 b^2 \rangle$, $\langle a, b, c \mid a^2 b^4 c^6 \rangle$, $\langle a, b \mid a b a^{-1} b^{-2} \rangle$ ve $\langle a, b, c \mid a b a^{-1} b^{-1}, a^2 c^{-3} \rangle$ gruplarının değişmelileştirmelerini hesaplayın. İlk ikisini elle kontrol edin.
:::

::: exercise exr:svk-klein-mobius {level=2}
$x = a b$, $y = b^{-1}$ yerine koymasının $\langle a, b \mid a b a b^{-1} \rangle$'den $\langle x, y \mid x^2 y^2 \rangle$'ye bir izomorfizma verdiğini gösterin. Demek ki $K$ Klein şişesinin ve @prop:svk-surfaces önermesindeki $N_2$ yüzeyinin grupları izomorftur. (Ters yerine koymayı bulun ve @thm:pres-dyck teoremini iki yönde kullanın.)
:::

::: exercise exr:svk-arcs-circle {level=2}
$S^1$'i, taban noktası $i$ olmak üzere $U = S^1 \setminus \{ -1 \}$ ve $V = S^1 \setminus \{ 1 \}$ açık yaylarıyla örtün. $\pi_1(U) \ast \pi_1(V) \to \pi_1(S^1)$ dönüşümünün örten olmadığını gösterin. @thm:svk-van-kampen ispatının bozulan adımını bulun ve bir kez dolanan ilmeğin neden $i$'de $U$'daki ve $V$'deki ilmeklerin bir çarpımı olarak yazılamayacağını açıklayın.
:::

::: exercise exr:svk-universal-proof {level=3}
@thm:svk-free-product-universal teoremini ispatlayın. $\varphi$'nin indirgenmiş kelimeler üzerindeki formülünün bir homomorfizma olduğunu, @prop:svk-reduced-words önermesindeki etkiyle ya da kelimelerin uzunluğu üzerinden tümevarımla gösterin. Bunun, $\varphi_\alpha$ dönüşümlerini genişleten tek homomorfizma olduğunu gösterin.
:::

::: exercise exr:svk-tree-contractible {level=3}
Sonlu ya da sonsuz sayıda ayrıtı olan her $T$ ağacının büzülebilir olduğunu ispatlayın. Bir $x_0$ köşesini sabitleyin ve $d(v)$, $x_0$'dan $v$ köşesine giden bir yürüyüşün en küçük ayrıt sayısı olsun. Her ayrıtın, $d(w) = d(v) + 1$ olan $v$ ve $w$ köşelerini birleştirdiğini ve her $v \neq x_0$ köşesinden, $x_0$'a daha yakın bir köşeye giden tek bir $e_v$ ayrıtı çıktığını gösterin. Uzunluğu pozitif olan ve hiçbir zaman son ayrıtı boyunca geri dönmeyen kapalı bir yürüyüşün, farklı ayrıtlardan geçen kapalı bir yürüyüş içerdiğini kullanın. $[2^{-n-1}, 2^{-n}]$ zaman aralığında $d(v) = n + 1$ olan her $e_v$ ayrıtını alt ucuna kaydırın. Bunun $T$'yi bir noktaya büzen bir homotopi verdiğini @lem:htpy-quotient-product ile gösterin.
:::

::: exercise exr:svk-genus-onto-free {level=3}
$g \ge 2$ olsun. $a_1 \mapsto a$, $a_2 \mapsto b$ ve öteki bütün üreteçler $\mapsto 1$ olan homomorfizmanın, $M_g$'nin grubundan $F_2$ serbest grubu üzerine iyi tanımlı olduğunu gösterin. $M_g$'nin grubunun değişmeli olmadığı sonucunu çıkarın. Bu homomorfizmayı indükleyen bir $M_g \to S^1 \vee S^1$ dönüşümü bulun.
:::

::: exercise exr:svk-torus-knot {level=3}
$p, q \ge 1$ aralarında asal olsun ve $k_{p, q}$, $S^3$'teki $\theta \mapsto (e^{i p \theta}, e^{i q \theta}) / \sqrt{2}$ eğrisi olsun. @prop:svk-trefoil ispatını uyarlayarak $S^3 \setminus k_{p, q}$'nun grubunun $\langle x, y \mid x^p = y^q \rangle$ olduğunu gösterin. Bu grubun $p = 1$ olduğunda $\mathbb{Z}$ olduğunu, $p, q \ge 2$ olduğunda ise değişmeli olmadığını gösterin.
:::

::: exercise exr:svk-seifert {level=4 source=seifert1931}
Seifert, basit parçaları sınırları boyunca yapıştırarak $3$ boyutlu uzaylar kurdu ve gruplarını hesapladı. $p \ge 0$ ve $q$ aralarında asal tam sayılar olsun. İki $S^1 \times D^2$ dolu simidini sınır simitleri boyunca bir $h$ homeomorfizmasıyla yapıştırın. $h$, ikincinin $\{ 1 \} \times S^1$ çemberini, birincinin üzerinde $S^1 \times \{ 1 \}$ boyunca $p$ kez ve $\{ 1 \} \times S^1$ boyunca $q$ kez dolanan bir eğriye göndersin. $\mathbb{Z}/0 = \mathbb{Z}$ olmak üzere, sonucun grubunun $\mathbb{Z}/p$ olduğunu gösterin. @prop:svk-trefoil içindeki gibi iki dolu simit olarak görülen $S^3$'ün grubunu $p$'nin hangi değeri verir? (İkinci dolu simidi önce bir disk, sonra bir yuvar olarak yapıştırın.)
:::

::: exercise exr:svk-van-kampen {level=4 source=vankampen1933}
Van Kampen, kesişimi bağlantılı olmayan örtüleri de ele aldı. $U$ ve $V$ açık ve yol bağlantılı olmak üzere $X = U \cup V$ olsun ve $U \cap V$'nin tam olarak iki yol bileşeni, $A$ ve $B$ bulunsun. $a \in A$ ve $b \in B$ olsun ve $\gamma$, $U$'da $a$'dan $b$'ye bir yolun ardından $V$'de $b$'den $a$'ya bir yol olsun. $\pi_1(X, a)$'nın $[\gamma]$ ve $\pi_1(U, a)$ ile $\pi_1(V, a)$'nın görüntüleri tarafından üretildiğini gösterin. Bunu, kesişimi iki dairesel halka olan iki açık dairesel halkayla örtülen simide uygulayın. $U$ ve $V$ basit bağlantılıysa $\pi_1(X, a)$'nın devirli olduğunu gösterin.
:::
