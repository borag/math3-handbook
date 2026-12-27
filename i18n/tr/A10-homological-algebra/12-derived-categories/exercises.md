---
title: "Alıştırmalar"
source: content/A10-homological-algebra/12-derived-categories/exercises.md
source_hash: "0a10fdfa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dcat-vector-spaces {level=1}
$k$ bir cisim olsun. Hangi vektör uzayı kompleksleri $\mathsf{D}(k)$'de sıfır nesnesidir ve bunlardan hangileri $\mathsf{K}(k)$'de sıfır nesnesidir? Her $n$ için $\operatorname{Hom}_{\mathsf{D}(k)}(k, k[n])$'yi bulun.
:::

::: exercise exr:dcat-order-three {level=1}
Her $n$ için $\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(\mathbb{Z}/3, \mathbb{Z}/3[n])$'yi bulun. $n = 1$ için elemanları çatı olarak yazın ve konilerini bulun.
:::

::: exercise exr:dcat-resolution {level=1}
$\varepsilon\colon P \to A$ bir projektif çözülüm olsun. $Q(\varepsilon)$'nun tersini bir çatı olarak yazın. Hangi $A$ için bu ters, komplekslerin bir $g\colon A \to P$ morfizması için $Q(g)$'dir?
:::

::: exercise exr:dcat-truncation {level=1}
$X$, $0$ ve $1$ derecelerindeki $A \xrightarrow{f} B$ kompleksi olsun. $X$'in @eq:dcat-truncation üçgenini $n = 0$ için yazın. $f$ mono ise $\mathsf{D}(\mathcal{A})$'da $X$ nedir, $f$ epi ise nedir?
:::

::: exercise exr:dcat-semisimple {level=2}
$\mathcal{A}$ Abel kategorisinde her kısa tam dizi parçalansın. $X \cong \bigoplus_i H^i(X)[-i]$ izomorfizmasının zaten $\mathsf{K}(\mathcal{A})$'da geçerli olduğunu ve $X \mapsto (H^i(X))_i$'nin, $\mathsf{D}^b(\mathcal{A})$'dan, yalnızca sonlu sayıdası $0$ olmayan $(A^i)_{i \in \mathbb{Z}}$ nesne ailelerinin kategorisine bir denklik olduğunu gösterin.
:::

::: exercise exr:dcat-invisible {level=2}
$\mathsf{D}(k[x])$'te $0$ olmayan, ama kohomolojide $0$ olan bir morfizma bulun. Onu bir çatı olarak yazın ve konisini bulun.
:::

::: exercise exr:dcat-k-projective-lift {level=2}
$P$ K-projektif bir kompleks, $s\colon X \to Y$ de bir kuazi izomorfizma olsun. $\mathsf{K}(R)$'deki her $f\colon P \to Y$ için, $\mathsf{K}(R)$'de $sg = f$ olan yalnız bir $g\colon P \to X$ bulunduğunu gösterin. Bütün $s$'ler için bu özelliğin K-projektif kompleksleri karakterize ettiğini de gösterin.
:::

::: exercise exr:dcat-perfect-groups {level=2}
$X$, $H^0(X) = \mathbb{Z} \oplus \mathbb{Z}/6$, $H^3(X) = \mathbb{Z}/4$ olan ve başka kohomolojisi olmayan bir değişmeli grup kompleksi olsun. $\mathsf{D}(\mathsf{Ab})$'de $X$'e izomorf olan, sonlu üreteçli serbest grupların sınırlı bir kompleksini verin. $n = 3$ ve $n = 4$ için $\operatorname{Hom}(X, X[n])$'yi bulun.
:::

::: exercise exr:dcat-projectives {level=2}
$\mathcal{A}$'nın yeterince projektif nesnesi olsun. @thm:dcat-injectives teoreminin $\mathsf{D}^-(\mathcal{A})$ için dualini ifade edin ve onu teoremden ya da doğrudan ispatlayın.
:::

::: exercise exr:dcat-extension-sign {level=2}
$\xi$, $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ genişlemesi olsun. Onun $h\colon \mathbb{Z}/n \to \mathbb{Z}[1]$ morfizmasını serbest bir çözülümle bir sol çatı olarak ve $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ ile bir sağ çatı olarak yazın. İkisini de $c(\xi)$ ile karşılaştırın.
:::

::: exercise exr:dcat-not-abelian {level=3}
$\mathsf{D}(\mathsf{Ab})$'nin bir Abel kategorisi olmadığını gösterin. (İpucu: bir Abel kategorisinde $2\colon \mathbb{Z} \to \mathbb{Z}$ morfizması bir epi ile onun ardından gelen bir mononun bileşkesidir. @prop:tria-mono-splits önermesini kullanın.)
:::

::: exercise exr:dcat-one-variable {level=3}
$k$ bir cisim ve $R = k[x]$ olsun.

1. $\mathsf{D}^b(R)$'nin kohomolojisi sonlu üreteçli olan her nesnesinin, kaydırılmış $R/(f)[n]$ devirli modüllerinin sonlu bir direkt toplamı olduğunu gösterin.
2. $a, b \geq 1$ ve her $n$ için $\operatorname{Hom}(R/(x^a), R/(x^b)[n])$'yi bulun.
3. $x$, $k$ üzerinde $0$ olarak etki etmek üzere, bütün $k \to R/(x^2)[1]$ morfizmalarının konilerini bulun.
:::

::: exercise exr:dcat-standard {level=3}
Standart çiftin $\mathsf{D}(\mathcal{A})$ üzerinde bir t-yapısı olduğunu ispatlayın. (İpucu: 1\. özellik için bir $X \leftarrow W \to Y$ çatısı alın ve $W$ ile $Y$'nin kesmelerini kullanın.)
:::

::: exercise exr:dcat-tilt {level=3}
@prop:dcat-tilt önermesini ispatlayın. (İpucu: 3\. özellik için, $i < 0$ olduğunda $A^i = X^i$, $A^0$ olarak $tH^0(X)$'in $Z^0(X)$'teki ters görüntüsü ve $i > 0$ olduğunda $A^i = 0$ olan $A \subseteq X$ alt kompleksini alın.)
:::

::: exercise exr:dcat-reconstruction {level=4 source=bondalorlov2001}
Türetilmiş bir kategori uzayı ne zaman belirler? $\mathcal{T}$, morfizma grupları sonlu boyutlu olan, $k$-doğrusal üçgenlenmiş bir kategori olsun. Bir *Serre funktörü*, $\mathcal{T}$'nin, doğal $\operatorname{Hom}(A, B) \cong \operatorname{Hom}(B, SA)^\ast$ izomorfizmaları olan bir $S$ denkliğidir.

1. Bir Serre funktörünün izomorfizma farkıyla biricik olduğunu ve izomorfizma farkıyla her $k$-doğrusal denklikle değişmeli olduğunu gösterin.
2. $\mathcal{T}$, $k[x]$ üzerindeki, toplam kohomolojisinin boyutu sonlu olan komplekslerin kategorisi olsun. $1$ kadar kaydırma onun üzerinde bir Serre funktörüdür. $\operatorname{Hom}(P, P)$'nin bir cisim olduğu $P$ nesnelerinin, $p$ indirgenemez olmak üzere $k[x]/(p)$ modüllerinin kaydırmaları olduğunu gösterin.
3. Proje. Bondal ve Orlov, kanonik ya da antikanonik sınıfı ample olan pürüzsüz projektif bir varyetenin, koherent demetlerin türetilmiş kategorisinden yeniden kurulabildiğini ispatlar. Noktaları Serre funktörüyle nasıl bulduklarını okuyun. Yöntem bir eliptik eğri için neden başarısız olur?
:::

::: exercise exr:dcat-generators {level=4 source=bondalvandenbergh2003}
Kaç koni gerekir? $\mathcal{T}$ üçgenlenmiş bir kategori olsun. Bir $G$ nesnesi için $\langle G \rangle_1$, $G$'nin kaydırmalarının sonlu toplamlarının direkt toplam terimlerinden oluşsun. $\langle G \rangle_{n+1}$, $A \in \langle G \rangle_n$ ve $B \in \langle G \rangle_1$ olan seçkin $A \to X \to B \to A[1]$ üçgenlerindeki $X$ nesnelerinin direkt toplam terimlerinden oluşsun. Bir $n$ için $\langle G \rangle_n = \mathcal{T}$ ise $G$ nesnesi bir *güçlü üreteçtir*.

1. $R$'nin, @def:tria-compact anlamında, $\mathsf{D}(R)$'yi ürettiğini gösterin.
2. $R$ kalıtsal ve sol Noether olsun. $\langle R \rangle_2 = \mathsf{D}^b(\mathsf{mod}_R)$ olduğunu gösterin.
3. Proje. Bondal ve Van den Bergh, pürüzsüz bir varyete üzerindeki koherent demetlerin sınırlı türetilmiş kategorisinin bir güçlü üreteci olduğunu gösterir. Kohomolojik funktörler için ne sonuç çıkardıklarını okuyun. @thm:tria-brown ile karşılaştırın.
:::

::: exercise exr:dcat-two-terms {level=2 compute=true}
$\mathbb{Z}/4$ üzerindeki serbest modüllerin, $0$ ve $1$ derecelerindeki, rankları en çok $2$ olan $P^0 \to P^1$ komplekslerini ele alın. $\mathsf{D}(\mathbb{Z}/4)$'teki izomorfizma sınıflarını, her matrisi bir normal biçime getiren bir programla bulun. Kaç sınıf vardır? Kaçında $P^0$ ve $P^1$'in ikisinin de rankı $2$'dir?
:::

::: exercise exr:dcat-lean-localization {level=1 lean=true}
Mathlib'de bir `C` Abel kategorisinin türetilmiş kategorisi, komplekslerden gelen `DerivedCategory.Q` funktörüyle birlikte, `DerivedCategory C` olarak vardır. Onun bir kuazi izomorfizmayı bir izomorfizmaya gönderdiğini ispatlayın.

```lean
import Mathlib

open CategoryTheory

universe w v u

example {C : Type u} [Category.{v} C] [Abelian C] [HasDerivedCategory.{w} C]
    {K L : CochainComplex C ℤ} (f : K ⟶ L) [QuasiIso f] :
    IsIso (DerivedCategory.Q.map f) := by
  sorry
```
:::

::: lean exr:dcat-lean-localization
:::
