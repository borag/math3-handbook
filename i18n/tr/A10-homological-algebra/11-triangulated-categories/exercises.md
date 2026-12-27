---
title: "Alıştırmalar"
source: content/A10-homological-algebra/11-triangulated-categories/exercises.md
source_hash: "40ed1658"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tria-rotate {level=1}
Seçkin bir $(u, v, w)$ üçgenini TR2 ile beş kez sağa döndürün. Üçgeni bütün işaretleriyle yazın.
:::

::: exercise exr:tria-iso {level=1}
$u\colon X \to Y$ bir izomorfizma olsun. $X \xrightarrow{u} Y \to 0 \to X[1]$'in seçkin olduğunu gösterin.
:::

::: exercise exr:tria-k0-shift {level=1}
$K_0(\mathcal{T})$'de $[X[n]] = (-1)^n[X]$ ve $[X \oplus Y] = [X] + [Y]$ olduğunu gösterin. $K_0(\mathcal{T})$'nin her elemanının bir $X$ nesnesi için $[X]$ olduğunu gösterin.
:::

::: exercise exr:tria-sum {level=1}
Seçkin iki üçgenin direkt toplamının seçkin olduğunu gösterin. $0\colon X' \to X$'in üçüncü nesnesi nedir?
:::

::: exercise exr:tria-composites {level=2}
@prop:tria-composites önermesini ispatlayın. (İpucu: $1_X$'in üçgeniyle karşılaştırın.)
:::

::: exercise exr:tria-mono-splits {level=2}
@prop:tria-mono-splits önermesini ispatlayın.
:::

::: exercise exr:tria-two-of-three {level=2}
$(a, b, c)$ seçkin üçgenlerin bir morfizması olsun. Üçünden ikisi izomorfizma ise üçüncüsünün de izomorfizma olduğunu gösterin. $X \cong X'$, $Y \cong Y'$, $Z \cong Z'$ izomorfizmalarından oluşan bir üçlü, seçkin iki üçgeni izomorf yapmaya yeter mi?
:::

::: exercise exr:tria-split {level=2}
$(u, v, 0)$ seçkin olsun. Onun, içerme ve izdüşümle birlikte $X \to X \oplus Z \to Z \xrightarrow{0} X[1]$'e izomorf olduğunu gösterin.
:::

::: exercise exr:tria-graded {level=2}
$\mathcal{T}$, $V[1]^i = V^{i+1}$ ile, $\mathbb{Z}$-dereceli vektör uzaylarının kategorisi olsun. Bütün yerlerde tam olan üçgenlerin $\mathcal{T}$'yi üçgenlenmiş yaptığını ve $\mathcal{T}$'nin $\mathsf{K}(\mathsf{Vect}_k)$'ye denk olduğunu gösterin.
:::

::: exercise exr:tria-kernel {level=2}
$H$, $\mathcal{T}$ üzerinde homolojik bir funktör olsun. Her $n$ için $H(X[n]) = 0$ olan $X$ nesnelerinin kalın bir alt kategori oluşturduğunu gösterin. Bir morfizma ne zaman $S_{\mathcal{N}}$'dedir?
:::

::: exercise exr:tria-semisimple {level=3}
$\mathcal{T}$ hem üçgenlenmiş kategori hem Abel kategorisi olsun. $\mathcal{T}$'deki her kısa tam dizinin parçalandığını gösterin. Buradan $\mathsf{K}(\mathsf{Ab})$'nin bir Abel kategorisi olmadığını çıkarın.
:::

::: exercise exr:tria-cone-not-functor {level=3}
@prop:tria-cone-not-functor önermesini ispatlayın. (İpucu: $C = C(u)$ olan bir $(u, v, w)$ üçgeni için, $C[-1] \to 0$'dan $u$'ya ve $u$'dan $0 \to C$'ye kareler, $C$'nin $wc = w$, $ev = v$ ve $ec = 0$ olan iki $c$ ve $e$ endomorfizmasını verir.)
:::

::: exercise exr:tria-nine {level=3}
$bu = u'a$, $\mathcal{T}$'de değişmeli bir kare olsun. Bunun, üç satırı ve üç sütunu seçkin üçgen olan ve $-1$ işareti farkıyla değişmeli olan sonuncu dışında bütün kareleri değişmeli olan bir diyagramın köşesi olduğunu gösterin. (İpucu: $bu = u'a$ üzerinde üç sekizyüzlü kullanın.)
:::

::: exercise exr:tria-idempotent {level=3}
$\mathcal{T}$'nin sayılabilir koçarpımları olsun ve $e\colon X \to X$, $e^2 = e$ eşitliğini sağlasın. $e$, $X_1$'e izdüşüm olacak biçimde $X \cong X_1 \oplus X_2$ olduğunu gösterin. (İpucu: $e$'nin ve $1 - e$'nin teleskoplarını alın.)
:::

::: exercise exr:tria-no-model {level=4 source=muroschwedestrickland2007}
$\mathcal{T}$, $X[1] = X$ ile, $\mathbb{Z}/4$ üzerindeki sonlu üreteçli serbest modüllerin kategorisi olsun. Anılan makale, $\mathcal{T}$'nin, $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$'ün seçkin olduğu yalnız bir üçgenlenmiş yapısı olduğunu gösterir. Bu üçgen için TR2'yi kontrol edin. Her $\mathsf{K}(\mathcal{A})$ kategorisinde $2$ morfizmasının $2\colon X \to X$'in konisi üzerinde $0$ olduğunu gösterin. Buradan $\mathcal{T}$'nin, bir $\mathsf{K}(\mathcal{A})$ kategorisinin üçgenlenmiş bir alt kategorisine denk olmadığını çıkarın.
:::

::: exercise exr:tria-k-theory {level=4 source=schlichting2002}
$K_0$ grubu yalnızca üçgenlenmiş kategoriye bağlıdır. Anılan makale, bunun K-teorisinin yüksek grupları için geçerli olup olmadığı sorusu hakkındadır. $R = \mathbb{Z}/p^2$ ve $R = \mathbb{F}_p[x]/(x^2)$ için, $\mathcal{T}_R$'nin nesneleri sonlu üreteçli $R$-modülleri, morfizmaları ise $R$-doğrusal dönüşümlerin, serbest bir modül üzerinden çarpanlara ayrılanlara göre sınıfları olsun. İki $\mathcal{T}_R$ kategorisinin de $\mathbb{F}_p$ üzerindeki sonlu boyutlu vektör uzaylarına denk olduğunu gösterin. $\mathcal{T}_R$, $R$'nin hangi değişmezlerini unutur?
:::

::: exercise exr:tria-search {level=2 compute=true}
$0$ ve $1$ derecelerinde, terimlerinin boyutu en çok $2$ olan rastgele $\mathbb{F}_2$-vektör uzayı kompleksleri ve rastgele $u$ ve $v$ alın. @alg:tria-octahedron ile $(f, g, h)$'nin kohomolojide bir tam dizi verdiğini kontrol edin. $h$ ne sıklıkla kohomolojide $0$ değildir?
:::

::: exercise exr:tria-lean {level=1 lean=true}
Seçkin bir üçgenin ilk iki morfizmasının bileşkesinin $0$ olduğunu Lean'de Mathlib ile ispatlayın. İddiayı `Pretriangulated.distinguishedTriangles` için ifade edin.
:::

::: lean exr:tria-lean
:::
