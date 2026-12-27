---
title: Alıştırmalar
source: content/G4-manifolds/09-integration-stokes/exercises.md
source_hash: "afd6fcb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:stk-circle-xdy {level=1}
Saat yönünün tersine yönlendirilmiş birim çember için $\int_{S^1} x \, dy$ integralini üç yolla hesaplayın: $c(t) = (\cos t, \sin t)$ haritasıyla, $(0, \pi)$ üzerinde $t \mapsto (\cos 2t, \sin 2t)$ haritasıyla ve @prop:stk-green ile.
:::

::: exercise exr:stk-annulus {level=1}
$\mathbb{R}^2$ içinde standart yönlendirmeyle $A = \{1 \le |x| \le 2\}$ olsun.

1. @def:stk-boundary-orientation ile $\partial A$'nın $(2, 0)$ ve $(1, 0)$ noktalarındaki pozitif birim teğetini bulun.
2. $A$ üzerinde $\omega = x \, dy$ için @thm:stk-stokes teoremini kontrol edin.
:::

::: exercise exr:stk-rp1 {level=1}
$\mathbb{R}P^1$'in yönlendirilebilir olduğunu iki yolla gösterin: @prop:stk-projective ile ve $[\cos t, \sin t] \mapsto (\cos 2t, \sin 2t)$ ile verilen $\mathbb{R}P^1 \to S^1$ difeomorfizmasıyla.
:::

::: exercise exr:stk-preserving {level=1}
Bu dönüşümlerden hangilerinin yönlendirmeyi koruduğuna karar verin: $S^1$'in antipodal dönüşümü; dış yönlendirmeyle $S^2$'nin $(x, y, z) \mapsto (x, y, -z)$ yansıması; $T^2$'nin $(\theta, \varphi) \mapsto (\varphi, \theta)$ dönüşümü; $T^2$'nin $(\theta, \varphi) \mapsto (\theta + \varphi, \varphi)$ dönüşümü.
:::

::: exercise exr:stk-rp2-mobius {level=2}
$\mathbb{R}P^2$'nin yönlendirilemez olduğunun ikinci bir ispatını verin.

1. $\mathbb{R}P^2$ içinde $C = \{[x, y, z] : z^2 \ge 1/2\}$ olsun, yani $S^2$'nin iki kutup kalotunun görüntüsü. $\mathbb{R}P^2 \setminus C$ kümesinin, antipodal noktaları özdeşleştirilmiş $|z| < 1/\sqrt{2}$ kuşağının görüntüsü olduğunu gösterin.
2. Bu açık kümenin, @ex:vbd-mobius-band içindeki açık Möbius şeridi $E_1$ ile difeomorf olduğunu gösterin.
3. @prop:stk-mobius ile sonuca varın.
:::

::: exercise exr:stk-sphere-radius {level=2}
$S_r$, $\mathbb{R}^3$ içinde dış yönlendirmeli, $r$ yarıçaplı küre olsun.

1. $\frac{1}{r}\Phi = \frac{1}{r}(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)$ formunun $S_r$ üzerindeki kısıtlamasının, $S_r$'nin alan formu olduğunu gösterin.
2. 1\. maddeden ve @prop:stk-gauss ile $S_r$'nin alanını hesaplayın, sonra küresel haritada yeniden hesaplayın.
3. $\int_{S_r} \Phi / r^3$ integralini hesaplayın ve $r_1 \le |x| \le r_2$ bölgesinde @thm:stk-stokes ile bunun neden $r$'ye bağlı olmadığını açıklayın.
:::

::: exercise exr:stk-torus-angles {level=2}
@prop:stk-torus-area içindeki simit üzerinde $du$ ve $dv$ açı formları kapalı $1$-formlardır.

1. @lem:stk-null-sets ile, dış yönlendirme için $\int_{T} du \wedge dv = 4\pi^2$ olduğunu gösterin.
2. Alan formu $\mu$'yu $f \, du \wedge dv$ biçiminde yazın ve $\int_T z^2 \mu$ integralini hesaplayın.
3. $du \wedge dv$ formunun tam olmadığını gösterin.
:::

::: exercise exr:stk-green-area {level=2}
@prop:stk-green gereğince, sınırı pürüzsüz olan kompakt bir $D$ bölgesinin alanı $\frac{1}{2} \int_{\partial D} (x \, dy - y \, dx)$ değerine eşittir.

1. $x^2/a^2 + y^2/b^2 \le 1$ elipsinin alanını bulun.
2. Sınırı orijin dışında pürüzsüz olan $r = 1 + \cos t$ kardioidin içindeki alanı bulun. Formülün yine de neden geçerli olduğunu açıklayın.
:::

::: exercise exr:stk-s3-volume {level=2}
$(0, \pi/2) \times (0, 2\pi)^2$ üzerinde $\psi(\eta, a, b) = (\cos\eta \cos a, \cos\eta \sin a, \sin\eta \cos b, \sin\eta \sin b)$ dönüşümü, $S^3$'ün sıfır ölçülü bir kümeyi dışarıda bırakan bir haritasıdır.

1. $\psi_\eta$, $\psi_a$ ve $\psi_b$ vektörlerinin ortogonal olduğunu gösterin ve indüklenmiş metrik için $\sqrt{\det g}$ değerini hesaplayın.
2. $\operatorname{Vol}(S^3) = 2\pi^2$ olduğunu gösterin.
:::

::: exercise exr:stk-green-sphere {level=2}
Birim küre üzerinde $z$ yükseklik olsun; $\Delta z = -2z$'dir (@ex:stk-cap).

1. Küresel haritada $\int_{S^2} z^2 \, dA$ integralini hesaplayın.
2. @prop:stk-green-identities ile $\int_{S^2} |\operatorname{grad} z|^2 \, dA$ integralini bulun ve $\operatorname{grad} z$'nin $\sqrt{1 - z^2}$ uzunluğuyla kontrol edin.
:::

::: exercise exr:stk-square-corners {level=3}
$Q = [0, 1]^2$ karesi köşeli bir manifolddur. $\omega = P \, dx + R \, dy$, $Q$ yakınında pürüzsüz bir $1$-form olsun.

1. $\partial Q$'yu dört kenar olarak yazın ve her kenara iç noktalarında @def:stk-boundary-orientation tanımındaki yönlendirmeyi verin.
2. @thm:stk-stokes ispatının 1. maddesindeki gibi Fubini teoremi ve analizin temel teoremiyle $\int_Q d\omega = \int_{\partial Q} \omega$ eşitliğini ispatlayın.
3. İspatı $[0, 1]^n$ küpüne genişletin.
:::

::: exercise exr:stk-lie-orientable {level=3}
$G$, $n$ boyutlu bir Lie grubu olsun. $E_1, \dots, E_n$, sol ötelemeler $L_g$ için $E_i(gh) = d(L_g)_h E_i(h)$ koşulunu sağlayan ve birim elemanda bir taban oluşturan pürüzsüz vektör alanları olsun.

1. Her $g$ için $E_1(g), \dots, E_n(g)$ vektörlerinin $T_gG$'nin bir tabanı olduğunu gösterin.
2. Dual çatıyı kullanarak bir hacim formu kurun ve $G$'nin yönlendirilebilir olduğu sonucuna varın.
3. $SO(3)$'ün yönlendirilebilir olduğunu yeniden çıkarın ve @thm:smf-so3 ile karşılaştırın.
:::

::: exercise exr:stk-klein-cover {level=3}
$K$ Klein şişesi olsun, yani $\mathbb{R}^2$'nin $a(t, v) = (t + 2\pi, -v)$ ve $b(t, v) = (t, v + 2\pi)$ ile üretilen gruba göre bölümü.

1. Grubun $\det = 1$ olan dönüşümlerinin, $a^2$ ve $b$ ile üretilen, indeksi $2$ olan bir alt grup oluşturduğunu gösterin.
2. $\mathbb{R}^2$'nin bu alt gruba göre bölümünün bir simit olduğunu ve bunun $K$'nin yönlendirme çift örtüsü olduğunu gösterin (@def:stk-orientation-cover).
3. Bağlantılı ve yönlendirilemez bir manifoldun yönlendirme çift örtüsü her zaman bağlantılı mıdır? Cevabınızı ispatlayın.
:::

::: exercise exr:stk-outward-normal {level=3}
Bağlantılı $M$ için @thm:stk-compact-hypersurface teoreminin ikinci bir ispatını, @lem:stk-crossing lemmasının 3. maddesi olmadan, @thm:stk-jordan-brouwer teoreminden verin. Ayırma teoremini kabul edin ve $N(p)$, küçük $t > 0$ için $p + tN(p)$ noktası sınırsız bileşende kalan, $p$ noktasındaki birim normal olsun.

1. $N$'nin iyi tanımlı olduğunu gösterin.
2. @lem:stk-crossing ispatındaki silindirlerle $N$'nin sürekli olduğunu gösterin.
3. Bu ispatın bu bölümde neden döngüsel olduğunu ve argümanın hangi kısmının döngüyü kırabileceğini açıklayın.
:::

::: exercise exr:stk-katz1979 {level=4 source=katz1979}
Katz, Stokes teoreminin tarihini Green ve Ostrogradsky'den Cartan'a kadar izler [@katz1979].

1. Stokes, teoremi Şubat 1854 tarihli Smith Ödülü sınavının 8. sorusu olarak sordu [@stokes1905]. Sorunun ifadesini @prop:stk-classical-stokes önermesinin diliyle yazın.
2. Teorem ilk olarak 1850'de Thomson'dan Stokes'a yazılan bir mektupta göründü. Klasik ifadeler yüzey ve kenarı hakkındaki hangi varsayımları açıkça söylemeden bıraktı ve @thm:stk-stokes bunlardan hangilerini açıkça belirtir?
3. Ostrogradsky diverjans teoremini 1826 ve 1827'de Paris'te sundu ve 1831'de ısı akışı üzerine bir makalede yayımladı [@ostrogradsky1831]. Formülünü @lem:stk-dictionary sözlüğüyle yazın.
:::

::: exercise exr:stk-samelson1969 {level=4 source=samelson1969}
Samelson'ın notu, $\mathbb{R}^n$'nin kapalı alt küme olan her hiperyüzeyinin yönlendirilebilir olduğunu ispatlar [@samelson1969]. Bu bölüm kompakt durumu onun fikriyle ispatlar.

1. @thm:stk-compact-hypersurface ispatının hangi adımı kompaktlığı kullanır? $\mathbb{R}^n$'nin kapalı alt kümesi olan ama kompakt olmayan bir hiperyüzey için, o adımdaki $s_0$ sabitinin yerine sürekli ve pozitif bir $s_0(p)$ fonksiyonunun nasıl geçebileceğini gösterin.
2. $\mathbb{R}^3$'ün bir hiperyüzeyi olan N2'deki açık Möbius şeridinin, $\mathbb{R}^3$'ün kapalı alt kümesi olmadığını gösterin.
3. $\mathbb{R}^3$'ün hiçbir kapalı alt kümesinin hem $\mathbb{R}P^2$ ile difeomorf hem de gömülü bir altmanifold olamayacağını gösterin.
:::

::: exercise exr:stk-compute {level=2 compute=true}
`examples/G4/integrate` paketi formların haritalarda integralini alır (@alg:stk-integrate, @alg:stk-stokes-check).

1. $\mathbf{F} = (x^3, 0, 0)$ için `SphereIntegral` ile $\int_{S^2} \Phi_{\mathbf{F}}$ değerini hesaplayın ve @prop:stk-gauss ile karşılaştırın.
2. Üst yarım küre üzerinde `RandomField` ile üretilen $20$ rastgele alanla `HemisphereStokes` kullanın ve iki tarafın en büyük farkını bildirin.
3. $R = 2$, $r = 3/4$ olan simit üzerinde ve açı haritasından yarıçapı $1$ olan bir disk çıkarılarak `PuncturedTorusStokes` kullanın. Sınır integralinin işaretini açıklayın.
4. @ex:stk-so3-volume içindeki $\operatorname{Vol}(SO(3)) = 16\sqrt{2}\pi^2$ eşitliğini `SO3Volume` ile kontrol edin ve düğüm sayısı arttıkça hatanın nasıl düştüğünü bildirin.
:::

::: exercise exr:stk-lean {level=2 lean=true}
$1$ boyutta Stokes teoremi, analizin temel teoremidir. Mathlib'de bu, `intervalIntegral.integral_eq_sub_of_hasDerivAt` ile verilir. Aşağıdaki ifadeyi onunla ispatlayın.

```lean
example (f f' : ℝ → ℝ) (a b : ℝ) (hf : ∀ x ∈ Set.uIcc a b, HasDerivAt f (f' x) x)
    (hint : IntervalIntegrable f' MeasureTheory.volume a b) :
    ∫ x in a..b, f' x = f b - f a := by
  sorry
```
:::

::: lean exr:stk-lean
:::
