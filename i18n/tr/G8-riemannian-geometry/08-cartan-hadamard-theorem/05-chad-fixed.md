---
title: "Sabit noktalar"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/05-chad-fixed.md
source_hash: "2c5221c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemin sonlu bir izometri grubunun bir sabit noktası vardır, örneğin bir yörüngenin ortalaması. Bir manifoldda noktaların toplamı yoktur, ama bir en küçük yuvar vardır.

::: proposition prop:chad-ball (En küçük yuvar)
$A \subseteq H$ sınırlı olsun ve boş olmasın. $z \in H$ için $F(z) = \sup_{a \in A} d(z, a)^2$ olsun ve $r \ge 0$, $r^2 = \inf F$ olan sayı olsun. $F(c) = r^2$ olan tam olarak bir $c \in H$ noktası vardır. Bütün $z \in H$ için
$$ F(z) \ge r^2 + d(z, c)^2 . $$ {#eq:chad-centre}
:::

Demek ki $c$ çevresinde $r$ yarıçaplı kapalı yuvar $A$'yı içerir ve yarıçapı en çok $r$ olan başka hiçbir yuvar onu içermez. $c$'ye $A$'nın *merkezi* deriz. Bu bölüm yalnızca bu merkezi kullanır. Bölüm 11 bir başkasını, uzaklıkların karelerinin ortalamasının en küçük olduğu noktayı inceler. İki nokta genel olarak farklıdır (@exr:chad-finite-motions).

::: proof
$\sqrt{F}$ fonksiyonu sonludur ve $|\sqrt{F(z)} - \sqrt{F(w)}| \le d(z, w)$'dir. Dolayısıyla $F$ süreklidir. $z, w \in H$'nin orta noktası $m$ olsun. Her $a \in A$ için @eq:chad-cat0 eşitsizliğini $t = \frac{1}{2}$ ile kullanıyor, sonra supremum alıyoruz:
$$ r^2 \le F(m) \le \tfrac{1}{2} F(z) + \tfrac{1}{2} F(w) - \tfrac{1}{4} d(z, w)^2 . $$
$F(z_i) \to r^2$ olsun. O zaman $d(z_i, z_j)^2 \le 2(F(z_i) - r^2) + 2(F(z_j) - r^2)$'dir, dolayısıyla $(z_i)$ bir Cauchy dizisidir. Limiti $c$ için $F(c) = r^2$'dir. Aynı eşitsizlik $c$'nin biricik olduğunu gösterir. Şimdi $c_z$, $c$'den $z$'ye giden jeodezik olsun. Aynı biçimde, $0 < t < 1$ için
$$ r^2 \le F(c_z(t)) \le (1 - t) r^2 + t F(z) - t(1 - t) \, d(c, z)^2 . $$
$(1 - t)r^2$'yi çıkarın, $t$'ye bölün ve $t \to 0$ alın.
:::

@fig:chad-centre içinde $A$'nın üç noktası yuvarı belirler.

::: figure fig:chad-centre {fig=g8-chad-centre width=1.0}
(a) $\mathbb{H}^2$'nin beş noktası, onları içeren en küçük yuvar ve onun $c$ merkezi. Noktaların üçü sınırdadır. Yol, Kısım 8.9'daki en uzak nokta kuralının ilk $40$ adımını gösterir. (b) Bu kural için $d(c_i, c)$ uzaklığı ve $r = 1.797$ ile $r/\sqrt{i}$ sınırı. İki ölçek de logaritmiktir.
:::

::: theorem thm:chad-cartan-fixed-point (Cartan sabit nokta teoremi)
Bir $G$ grubu bir $H$ Hadamard manifoldu üzerinde izometrilerle etki etsin ve $G$'nin bir yörüngesi sınırlı olsun. O zaman öyle bir $c \in H$ noktası vardır ki bütün $g \in G$ için $gc = c$'dir. Özel olarak bu, $G$ kompakt ise ve sürekli olarak etki ediyorsa geçerlidir.
:::

::: proof
$A = Gx$, merkezi $c$ olan sınırlı bir yörünge olsun. $g \in G$ için $gA = A$'dır. $g$ izometrisi $A$'nın en küçük yuvarını $gA = A$'nın en küçük yuvarına götürür. Bu yuvar biriciktir, dolayısıyla $gc = c$'dir. $G$ kompakt ise ve sürekli olarak etki ediyorsa $Gx$ yörüngesi, $G$'nin $g \mapsto gx$ altındaki görüntüsüdür. Dolayısıyla kompakttır ve bu nedenle sınırlıdır.
:::

Bu, **Cartan sabit nokta teoremi**dir (Cartan's fixed point theorem).

::: corollary cor:chad-torsion-free (Sonlu mertebe yoktur)
$M$, $K \le 0$ ile tam ve bağlantılı olsun. $\pi_1(M)$'nin $1$ dışındaki her elemanının mertebesi sonsuzdur.
:::

::: proof
$\pi_1(M)$ grubu, bir Hadamard manifoldu olan evrensel örtü üzerinde, izometri olan güverte dönüşümleriyle etki eder. Mertebesi sonlu olan bir eleman sonlu bir grup üretir. @thm:chad-cartan-fixed-point gereğince bu grubun bir sabit noktası vardır. Ama sabit noktası olan bir güverte dönüşümü birim dönüşümdür.
:::

::: example ex:chad-compact-subgroups (Kompakt matris grupları)
$G \subset \mathrm{SL}(2, \mathbb{R})$ kompakt bir alt grup olsun. $\mathbb{H}^2$ üst yarı düzlemi üzerinde $z \mapsto \frac{az + b}{cz + d}$ ile, izometrilerle etki eder. Demek ki $G$'nin sabit bıraktığı bir $z_0$ noktası vardır. $h z_0 = i$ olan bir $h \in \mathrm{SL}(2, \mathbb{R})$ seçin. O zaman $hGh^{-1}$, $i$'yi sabit bırakır ve $i$'yi sabit bırakan matrisler $\mathrm{SO}(2)$'nin matrisleridir. Demek ki $\mathrm{SL}(2, \mathbb{R})$'nin her kompakt alt grubu, $\mathrm{SO}(2)$'nin bir alt grubuna eşleniktir. Bölüm 11 bunu $\mathrm{SL}(n, \mathbb{R})$ için yapar.
:::

::: pitfall pit:chad-sphere-fixed (Pozitif eğrilik)
$S^n$ üzerinde $\mathrm{id}$ ve $-\mathrm{id}$ elemanlarından oluşan iki elemanlı grubun sabit noktası yoktur. İspat en küçük yuvarda bozulur. Antipodal iki noktadan oluşan bir kümenin yarıçapı $\frac{\pi}{2}$'dir ve aralarındaki $S^{n-1}$ küresinin her noktası bir merkezdir.
:::

::: check chk:chad-fixed
1. İki $x, y \in H$ noktasından oluşan bir kümenin merkezi ve yarıçapı nedir?
2. $\mathbb{Z}$ grubu $\mathbb{R}$ üzerinde ötelemelerle etki eder. @thm:chad-cartan-fixed-point teoreminin hangi varsayımı sağlanmaz?
3. Bir noktası çıkarılmış $\mathbb{R}P^3$'ün $K \le 0$ olan tam bir metriği olabilir mi?
:::
