---
title: Eşitleyiciler ve koeşitleyiciler
source: content/F6-category-theory/05-limits/02-lim-equalizers.md
source_hash: "7d14f16f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çarpım, nesneleri yan yana koyar. Sıradaki yapı, $f, g \colon X \to Y$ gibi iki paralel morfizmadan başlar ve onları en iyi biçimde eşit yapar. $X$ tarafında bu, $f$ ile $g$'nin uyuştuğu alt nesneyi verir. $Y$ tarafında ise $f$ ile $g$'yi uyuşmaya zorlayan bölüm nesnesini verir.

## Eşitleyiciler

::: definition def:lim-equalizer (Eşitleyici ve koeşitleyici)
$f, g \colon X \to Y$, bir $\mathcal{C}$ kategorisinin morfizmaları olsun. $f \circ e = g \circ e$ olan bir $e \colon E \to X$ morfizması şu özelliği sağlıyorsa, ona $f$ ile $g$'nin bir **eşitleyici**si (equalizer) denir: $f \circ h = g \circ h$ olan her $h \colon T \to X$ morfizması için, $e \circ u = h$ olan tek bir $u \colon T \to E$ vardır.

$q \circ f = q \circ g$ olan bir $q \colon Y \to Q$ morfizması şu özelliği sağlıyorsa, ona $f$ ile $g$'nin bir **koeşitleyici**si (coequalizer) denir: $k \circ f = k \circ g$ olan her $k \colon Y \to Z$ için, $v \circ q = k$ olan tek bir $v \colon Q \to Z$ vardır.
:::

::: lean def:lim-equalizer
:::

$\mathcal{C}$ içindeki bir koeşitleyici, $\mathcal{C}^{\mathrm{op}}$ içinde bir eşitleyicidir. @fig:lim-equalizer içindeki resim, sonlu kümeler arasındaki bir fonksiyon çifti için her iki özelliği de çizer.

::: figure fig:lim-equalizer {fig=f6-lim-equalizer width=0.95}
Solda: $f, g \colon X \to Y$ fonksiyonlarının $e \colon E \to X$ eşitleyicisi ve $f h = g h$ olan bir $h \colon T \to X$ fonksiyonu; bu fonksiyon $E$ üzerinden tek bir fonksiyonla (kesikli) çarpanlara ayrılır. Sağda: aynı çiftin $q \colon Y \to Q$ koeşitleyicisi ve $k f = k g$ olan bir $k \colon Y \to Z$ fonksiyonu; bu fonksiyon $Q$ üzerinden çarpanlara ayrılır. Program, $f(x) = x \bmod 4$ ve $g(x) = 3x \bmod 4$ olan $f, g \colon \{0, \dots, 5\} \to \{0, \dots, 3\}$ fonksiyonlarını alır. $E = \{0, 2, 4\}$ bulur ve $Q$ için $\{0\}$, $\{1, 3\}$, $\{2\}$ olmak üzere üç sınıf bulur. Her iki özelliği, en çok iki elemanlı bütün $T$ kümeleri ve en çok üç elemanlı bütün $Z$ kümeleri için kontrol eder.
:::

Bir eşitleyici her zaman bir monomorfizmadır (@def:cat-mono-epi). $u, u' \colon T \to E$ için $e \circ u = e \circ u'$ olsun. Hem $u$ hem $u'$, $h = e \circ u$ morfizmasının $e$ üzerinden çarpanlara ayrılışıdır ve böyle bir ayrılış tektir. Demek ki $u = u'$. Aynı biçimde bir koeşitleyici bir epimorfizmadır.

::: example ex:lim-equalizers (Üç kategoride eşitleyiciler)
1. *Kümeler.* $E = \{x \in X : f(x) = g(x)\}$ olsun ve $e$ içerme fonksiyonu olsun. O zaman $f \circ e = g \circ e$ olur. $f \circ h = g \circ h$ ise her $h(t)$, $E$ içinde yer alır. Böylece $u(t) = h(t)$, $e \circ u = h$ olan bir $T \to E$ fonksiyonudur ve $e$ birebir olduğu için tek olan odur.
2. *Gruplar.* $f, g \colon G \to H$ homomorfizmaları için aynı $E$ kümesi bir alt gruptur: $x, y \in E$ için $f(xy^{-1}) = f(x) f(y)^{-1} = g(x) g(y)^{-1} = g(x y^{-1})$. $h$ bir homomorfizma olduğu için kümeler arasındaki $u$ fonksiyonu da bir homomorfizmadır. Böylece $E$ alt grubu, $\mathsf{Grp}$ içinde bir eşitleyicidir. Aynısı $\mathsf{Ab}$, $\mathsf{Ring}$ ve $\mathsf{Vect}_K$ için de geçerlidir.
3. *Uzaylar.* $f, g \colon X \to Y$ sürekli dönüşümleri için $E$'ye [[subspace-topology|alt uzay topolojisi]] verin. $E$'ye giden bir fonksiyon, ancak ve ancak içerme ile bileşkesi sürekli ise süreklidir (G1, @thm:spq-subspace-universal). Demek ki $u$ süreklidir ve $E$, $\mathsf{Top}$ içinde bir eşitleyicidir.
:::

@fig:lim-equalizer içindeki fonksiyonlar için $f(x) = g(x)$, $x \equiv 3x \pmod 4$ demektir, yani $2x \equiv 0 \pmod 4$. Demek ki $E$, çift elemanların kümesidir: $\{0, 2, 4\}$.

Bir homomorfizmanın çekirdeği özel bir eşitleyicidir. $\mathsf{Grp}$ içinde, her elemanı $1$'e gönderen aşikâr homomorfizmayı $1 \colon G \to H$ ile yazın.

::: proposition prop:lim-kernel-equalizer (Çekirdek bir eşitleyicidir)
$f \colon G \to H$ bir grup homomorfizması olsun. $\ker f \to G$ içermesi, $f$ ile aşikâr homomorfizma $1 \colon G \to H$'nin bir eşitleyicisidir. Değişmeli grupların $f, g \colon A \to B$ homomorfizmaları için $\ker(f - g)$'nin içermesi, $f$ ile $g$'nin bir eşitleyicisidir.
:::

::: proof
@ex:lim-equalizers gereğince $f$ ile $1$'in eşitleyicisi $\{x \in G : f(x) = 1\}$ alt grubudur ve bu, $f$'nin [[group-kernel|çekirdeği]]dir. Değişmeli gruplarda ancak ve ancak $(f - g)(x) = 0$ ise $f(x) = g(x)$ olur. Bu yüzden $f$ ile $g$'nin eşitleyicisi $\ker(f - g)$'dir ve bu da $f - g$ ile $0$'ın eşitleyicisidir.
:::

::: lean prop:lim-kernel-equalizer
:::

Böylece $\mathsf{Ab}$ içinde her eşitleyici bir çekirdektir. Bölüm 9, çekirdekleri ve koçekirdekleri Abel kategorilerinin temeli yapar.

## Koeşitleyiciler

Bir koeşitleyici bir bölüm nesnesidir. Kategorilerimizin her birinde, bütün $x$ için $f(x)$ ile $g(x)$'i özdeşleştiren, uygun türden en küçük bağıntıya göre alınan bölüm nesnesidir.

::: example ex:lim-coequalizers (Üç kategoride koeşitleyiciler)
1. *Kümeler.* $\sim$, $x \in X$ için $f(x) \sim g(x)$ ile üretilen, $Y$ üzerindeki denklik bağıntısı olsun. Yani $\sim$, bu çiftleri içeren bütün denklik bağıntılarının kesişimidir. $q \colon Y \to Y/{\sim}$, her [[quotient-set|bölüm kümesi]]nde olduğu gibi $y$'yi sınıfına göndersin. O zaman $q \circ f = q \circ g$ olur. $k \colon Y \to Z$, $k \circ f = k \circ g$ koşulunu sağlasın. $k(y) = k(y')$ bağıntısı, $(f(x), g(x))$ çiftlerini içeren bir denklik bağıntısıdır, bu yüzden $\sim$'yi içerir. Böylece $v([y]) = k(y)$ iyi tanımlıdır ve $q$ örten olduğu için $v \circ q = k$ olan tek fonksiyondur.
2. *Gruplar.* $f, g \colon G \to H$ homomorfizmaları için $N$, $f(x) g(x)^{-1}$ elemanlarının $H$ içindeki normal kapanışı olsun (A3, @def:pres-normal-closure) ve $q \colon H \to H/N$ bölüm dönüşümü olsun. $k \circ f = k \circ g$ ise $k$'nin çekirdeği, her $f(x) g(x)^{-1}$ elemanını içeren bir normal alt gruptur, dolayısıyla $N$'yi içerir. A3, @prop:hom-universal gereğince $k$, $H/N$ üzerinden tek bir biçimde çarpanlara ayrılır.
3. *Uzaylar.* $f, g \colon X \to Y$ sürekli dönüşümleri için $Y/{\sim}$'ya [[quotient-topology|bölüm topolojisi]] verin. Bölüm uzayından çıkan bir fonksiyon, ancak ve ancak $q$ ile bileşkesi sürekli ise süreklidir (G1, @thm:spq-quotient-universal). Demek ki kümelerin koeşitleyicisi bu topolojiyle $\mathsf{Top}$ içinde bir koeşitleyicidir.
:::

@fig:lim-equalizer içinde üreten çiftler $x = 0, \dots, 5$ için $f(x) \sim g(x)$ çiftleridir: bunlar $0 \sim 0$, $1 \sim 3$, $2 \sim 2$, $3 \sim 1$, $0 \sim 0$ ve $1 \sim 3$'tür. Böylece sınıflar $\{0\}$, $\{1, 3\}$ ve $\{2\}$'dir ve $Q$'nun üç elemanı vardır.

İşte başka koeşitleyiciler. $\mathsf{Ab}$ içinde $f, g \colon A \to B$ homomorfizmalarının koeşitleyicisi $B \to B / \operatorname{im}(f - g)$ bölüm dönüşümüdür, çünkü değişmeli bir grubun her alt grubu normaldir. Örneğin $n \mapsto m n$ homomorfizması ile sıfır homomorfizmasının, yani iki $\mathbb{Z} \to \mathbb{Z}$ homomorfizmasının koeşitleyicisi, $\mathbb{Z} \to \mathbb{Z}/m$ bölüm dönüşümüdür. $\mathsf{Top}$ içinde $f, g \colon \{\ast\} \to [0, 1]$ fonksiyonları $0$ ve $1$ noktalarını seçsin. Koeşitleyicileri aralığın iki ucunu yapıştırır ve çemberi verir. Bir kısmi sıralı kümenin kategorisinde iki paralel morfizma her zaman eşittir. Bu yüzden $f = g \colon x \to y$ çiftinin koeşitleyicisi $1_y$, eşitleyicisi $1_x$'tir. Kısmi sıralı kümedeki koeşitleyiciler bize yeni bir şey söylemez.

## Birleştir-bul ile koeşitleyiciler

Sonlu kümeler için $(f(x), g(x))$ çiftlerinin ürettiği denklik bağıntısı bir hesaplamadır. `finlim` paketi, $\{0, \dots, m - 1\}$ kümesini Tarjan'ın birleştir-bul yapısıyla bir bölüntü olarak saklar. Her sınıfın bir kökü vardır, `Find` bir elemanın sınıfının kökünü döndürür ve `Union` iki sınıfı birleştirir.

::: algorithm alg:lim-coeq (Sonlu kümeler arasındaki iki fonksiyonun koeşitleyicisi)
1. $\{0, \dots, m - 1\}$ kümesinin tek elemanlı sınıflara bölüntüsüyle başlayın
2. kaynaktaki her $x$ için:
3. | $f(x)$ ile $g(x)$'in sınıflarını birleştirin
4. sınıfları en küçük elemanlarının sırasına göre numaralandırın ve her elemanın sınıfını döndürün
:::

::: lean alg:lim-coeq
:::

```go file=examples/F6/finlim/finlim.go region=coequalizer
u := NewUnionFind(m)
for a := range f {
    u.Union(f[a], g[a]) // f(a) and g(a) must have the same image
}
return u.Classes()
```

Sondaki bölüntü, çiftlerin ürettiği denklik bağıntısıdır. Her birleştirme bir üreten çifti aynı sınıfa koyar, bu yüzden son bağıntı çiftleri içerir. Her birleştirme, üretilen bağıntının da birleştirmesi gereken iki sınıfı birleştirir, bu yüzden son bağıntı en küçük olandır. `TestCoequalizer` testi, $0 \mapsto 0$, $1 \mapsto 1$ ile verilen ve $0 \mapsto 1$, $1 \mapsto 2$ ile verilen iki $\{0, 1\} \to \{0, 1, 2\}$ fonksiyonunu alır. Tek bir sınıf bulur: üreten $0 \sim 1$ ve $1 \sim 2$ çiftleri üç elemanı birbirine zincirler. Aynı test, bu fonksiyonların eşitleyicisinin boş olduğunu da kontrol eder, çünkü $x \ne x + 1$.

@sec:lim-pullbacks kısmındaki `Pushout` fonksiyonu aynı döngüyü bir ayrık birleşim üzerinde çalıştırır. @sec:lim-general kısmındaki `Colimit` fonksiyonu ise bir diyagramın bütün kümelerinin ayrık birleşimi üzerinde çalıştırır.

::: check chk:lim-equalizers
1. $\mathbb{R} \to \mathbb{R}$ fonksiyonları olarak $f(x) = x^2$ ve $g(x) = x$'in $\mathsf{Set}$ içindeki eşitleyicisini bulun.
2. $\mathbb{Z}$'den $\mathbb{Z}$'ye giden $n \mapsto 2n$ ve $n \mapsto 5n$ dönüşümlerinin $\mathsf{Ab}$ içindeki koeşitleyicisini bulun.
3. $f, g \colon \{0, 1, 2\} \to \{0, \dots, 5\}$ için $f(x) = x$ ve $g(x) = x + 3$ olsun. Koeşitleyicinin kaç sınıfı vardır?
:::
