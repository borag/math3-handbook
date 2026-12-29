---
title: Yalıtılmış tipler
source: content/F8-model-theory/08-omitting-types/02-omty-isolated.md
source_hash: "b6fb2444"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.1'de $x = \bar{5}$ formülü $5$'in tipinin tamamını gerektirdi, $\Sigma$ kümesini ise hiçbir formül gerektirmedi. Bu kısım bu farkı bir tanıma çevirir ve cevabın kolay yarısını ispatlar: bu türden bir tip, tam bir teorinin her modelinde gerçeklenir.

## Tanım

Bu bölümde $T$, bir modeli olan bir $\mathcal{L}$-cümleleri kümesi ve $x = (x_1, \dots, x_n)$, $n \geq 1$ olmak üzere, bir değişken sıralısıdır. $T$'nin tam olmasını istemeyiz. Bölüm 7 tipleri bir yapının içinde, bir küme üzerinde tanımladı. Burada bir teorinin tiplerine ihtiyacımız var ve yeni sabitlerden oluşan bir sıralı için $d = (d_1, \dots, d_n)$ yazarız.

::: definition def:omty-isolated (Yalıtılmış tip, atlanan tip)
$T$, bir modeli olan bir $\mathcal{L}$-cümleleri kümesi olsun.

1. $x$ değişkenlerinde *$T$'nin bir kısmi tipi*, serbest değişkenleri $x$ arasında olan ve $T \cup \Sigma(d)$'nin bir modeli olduğu bir $\Sigma(x)$ $\mathcal{L}$-formülleri kümesidir.
2. $T \cup \{\exists x \, \varphi\}$'nin bir modeli varsa ve her $\sigma \in \Sigma$ için $T \models \forall x \, (\varphi \to \sigma)$ ise bir $\varphi(x)$ $\mathcal{L}$-formülü $\Sigma$'yı $T$ üzerinde *yalıtır*. En az bir formül onu yalıtıyorsa $\Sigma$ kısmi tipi $T$'nin bir **yalıtılmış tip**idir (isolated type).
3. En az bir $b \in M^n$, $\Sigma$'nın her formülünü sağlıyorsa $\mathfrak{M}$ yapısı $\Sigma$'yı *gerçekler*. Aksi hâlde $\mathfrak{M}$, $\Sigma$'yı *atlar* ve $\Sigma$, $\mathfrak{M}$'nin bir **atlanan tip**idir (omitted type).
:::

Kompaktlık gereğince $\Sigma$, ancak ve ancak her sonlu $\Sigma_0 \subseteq \Sigma$ için $T \cup \Sigma_0(d)$'nin bir modeli varsa $T$'nin bir kısmi tipidir. @lem:mstr-new-constants lemmasının 2. maddesi gereğince bu, her sonlu $\Sigma_0$ için $T \cup \{\exists x \, \bigwedge \Sigma_0\}$'ın bir modeli olduğunu söyler. Yalıtan bir formülün $\Sigma$'nın içinde olması gerekmez. Örneğin $x = \bar{5}$, doğru aritmetik üzerinde $\{\bar{4} < x, x < \bar{6}\}$'yı yalıtır. $\Sigma$'yı yalıtan bir formül $\Sigma$'nın her alt kümesini de yalıtır.

$T$ tam ve $\mathfrak{M} \models T$ ise $T$'nin bir kısmi tipi, @def:mtyp-type tanımındaki anlamda, $\mathfrak{M}$ içinde $\emptyset$ üzerinde bir kısmi tiple aynı şeydir. Gerçekten de ikisi de her sonlu parçanın $T$'nin en az bir modelinde bir çözümü olduğunu söyler ve tam bir teorinin bir modelinde doğru olan bir $\exists x \, \bigwedge \Sigma_0$ cümlesi bütün modellerinde doğrudur.

Parametreler üzerindeki tipler aynı çerçeveye uyar. $\mathfrak{M}$ bir yapı ve $A \subseteq M$ olsun. $\mathfrak{M}$ içinde $A$ üzerinde bir tip, $\mathcal{L}(A)$ dilindeki $\operatorname{Th}(\mathfrak{M}_A)$ tam teorisinin bir kısmi tipidir. $a$, $A$ içinde olmak üzere bir $\varphi(x, a)$ formülü tipi $\operatorname{Th}(\mathfrak{M}_A)$ üzerinde yalıtıyorsa, formülün tipi $A$ üzerinde *yalıttığını* söyleriz. Bu, $\varphi(x, a)$'nın $\mathfrak{M}$ içinde bir çözümü olduğu ve tipteki her $\sigma$ için $\mathfrak{M} \models \forall x \, (\varphi(x, a) \to \sigma)$ olduğu anlamına gelir.

## Topolojiyle uyum

Bölüm 7, $\{p\}$ tip uzayında açıksa bir $p \in S_n(T)$ tam tipine yalıtılmış dedi ve bunun, bir $\varphi$ formülü için $\{p\} = [\varphi]$ demek olduğunu gösterdi. İki anlam uyuşur.

::: proposition prop:omty-isolated-point (Yalıtılmış tipler yalıtılmış noktalardır)
$T$, bir modeli olan bir $\mathcal{L}$-cümleleri kümesi, $p \in S_n(T)$ ve $\varphi(x)$ bir $\mathcal{L}$-formülü olsun. O zaman $\varphi$, ancak ve ancak $\{p\} = [\varphi]$ ise $p$'yi $T$ üzerinde yalıtır.
:::

::: proof
$\varphi$, $p$'yi yalıtsın. $T$'nin en az bir $\mathfrak{M}$ modelinde $\varphi$'nin bir $b$ çözümü vardır ve $\operatorname{tp}^{\mathfrak{M}}(b) \in [\varphi]$ olur. $q \in [\varphi]$ olsun; $q$'yu $T$'nin bir $\mathfrak{K}$ modelinde $c$ gerçeklesin. O zaman $\mathfrak{K} \models \varphi(c)$ olur, dolayısıyla $c$, $p$'nin her formülünü sağlar ve $p \subseteq q$ olur. İki tip de tamdır, dolayısıyla $p$'nin dışındaki bir formülün değillemesi $p \subseteq q$ içindedir ve formül $q$ içinde değildir. Dolayısıyla $p = q$ ve $[\varphi] = \{p\}$ olur.

Tersine, $\{p\} = [\varphi]$ olsun. O zaman $[\varphi]$ boş değildir, dolayısıyla $T \cup \{\exists x \, \varphi\}$'nin bir modeli vardır. $\psi \in p$ olsun ve $T \not\models \forall x \, (\varphi \to \psi)$ olduğunu varsayalım. O zaman $T$'nin en az bir modelinde $\varphi \wedge \neg \psi$'nin bir $c$ çözümü vardır. Bunun tipi $[\varphi]$ içindedir ve $\psi$'yi içermez, dolayısıyla $p$'den farklıdır. Bu, $[\varphi] = \{p\}$ ile çelişir.
:::

Demek ki bir tam tip, @def:omty-isolated anlamında ancak ve ancak $S_n(T)$ uzayının yalıtılmış bir noktasıysa yalıtılmıştır. Bir $p$ tam tipini yalıtan bir $\varphi$ formülü $p$'nin içindedir, çünkü $[\varphi] = \{p\}$ olur.

## Yalıtılmış tipler gerçeklenir

::: proposition prop:omty-isolated-realized (Yalıtılmış tipler gerçeklenir)
$T$ tam bir $\mathcal{L}$-teorisi ve $\Sigma(x)$, $T$'nin, $T$ üzerinde yalıtılmış olan bir kısmi tipi olsun. O zaman $T$'nin her modeli $\Sigma$'yı gerçekler.
:::

::: proof
$\varphi$, $\Sigma$'yı $T$ üzerinde yalıtsın ve $\mathfrak{M} \models T$ olsun. $T \cup \{\exists x \, \varphi\}$'nin bir modeli olduğundan ve $T$ tam olduğundan $\exists x \, \varphi \in T$ olur. Demek ki $\mathfrak{M}$'de $\mathfrak{M} \models \varphi(b)$ olan bir $b$ sıralısı vardır. Her $\sigma \in \Sigma$ için $T \models \forall x \, (\varphi \to \sigma)$, dolayısıyla $\mathfrak{M} \models \sigma(b)$ olur. Demek ki $b$, $\Sigma$'yı gerçekler.
:::

::: pitfall pit:omty-complete (Tamlık gereklidir)
Önerme, tam olmayan teoriler için geçerli olmayabilir. $\mathcal{L} = \{P\}$, $P$ tekli bir bağıntı sembolü, $T = \emptyset$ ve $\Sigma(x) = \{P(x)\}$ olsun. $P(x)$ formülü $\Sigma$'yı yalıtır, çünkü $T \cup \{\exists x \, P(x)\}$'in bir modeli vardır. Tek elemanı olan ve $P$'nin boş olduğu yapı, $T$'nin $\Sigma$'yı atlayan bir modelidir.
:::

Bir $A$ kümesi üzerinde, $a \in A$ olan bir $x_1 = a$ formülünü içeren bir tipi, $n = 1$ ise bu formül yalıtır. Cebirsel kapalı bir cisimde, jenerik tip dışında, cisim üzerindeki $1$-tipler @prop:mtyp-prime-ideals gereğince böyle yalıtılmıştır. Sıradaki örnek hiçbir formülün yalıtmadığı bir tip bulur.

::: example ex:omty-successor (Ardıl fonksiyonuyla tam sayıların yalıtılmış tipleri)
$S(k) = k + 1$ olmak üzere $\mathfrak{Z} = (\mathbb{Z}, S)$ olsun ve $k$ tane $S$ sembolü olan $S(S(\cdots S(x)))$ terimi için $S^k(x)$ yazın. @exr:mtyp-successor gereğince $S_1(\{0\})$, $k \in \mathbb{Z}$ olan ve ikişer ikişer farklı $\operatorname{tp}(k/\{0\})$ tiplerinden ve bir tip daha olan $p_\infty$'dan oluşur. $p_\infty$ tipi bütün $k \geq 0$ için $x \neq S^k(0)$ ve $S^k(x) \neq 0$ formüllerini içerir.

*Her $\operatorname{tp}(k/\{0\})$ yalıtılmıştır.* $k \geq 0$ için $x = S^k(0)$ formülünün $\mathbb{Z}$ içindeki tek çözümü $k$'dir, dolayısıyla formül $k$'nin tipini yalıtır. $k < 0$ için aynısını $S^{-k}(x) = 0$ formülü yapar.

*$p_\infty$ tipi yalıtılmış değildir.* $\varphi(x, 0) \in p_\infty$ ve $D \subseteq \mathbb{Z}$ onun tanımladığı küme olsun. $D$'nin sonlu olduğunu varsayalım; demek ki bir $m$ için $D \subseteq \{-m, \dots, m\}$ olur. O zaman $\mathfrak{Z}_{\{0\}}$ şunu sağlar:
$$ \forall x \, \Big( \varphi(x, 0) \to \bigvee_{k=0}^{m} x = S^k(0) \vee \bigvee_{k=1}^{m} S^k(x) = 0 \Big) , $$
dolayısıyla bu tikel evetleme $p_\infty$ içindedir. Bir tikel evetlemeyi içeren bir tam tip onun bileşenlerinden birini içerir, $p_\infty$ ise bunların hiçbirini içermez. Demek ki $D$ sonsuzdur. $k \in D$ için $\operatorname{tp}(k/\{0\})$ tipi $[\varphi]$ içindedir ve $p_\infty$'dan farklıdır. Demek ki hiçbir $[\varphi]$ temel kümesi $\{p_\infty\}$ değildir. $\mathbb{Z}$ modeli $p_\infty$'u atlar, çünkü her $k \in \mathbb{Z}$, $\operatorname{tp}(k/\{0\})$ tipini gerçekler.
:::

@fig:omty-isolated bu örneğin $S_1(\{0\})$ uzayını çizer.

::: figure fig:omty-isolated {fig=f8-omty-isolated width=0.85}
$(\mathbb{Z}, S)$'nin $S_1(\{0\})$ uzayı. $k$ tam sayılarının tipleri yalıtılmış noktalardır. $\mathbb{Z}$'nin iki ucundan, yalıtılmış olmayan tek tip olan $p_\infty$'a yaklaşırlar. $p_\infty$'u içeren her temel açık küme, $|k|$ büyük olmak üzere bütün $k$ tam sayılarının tiplerini içerir.
:::

$\mathfrak{Z}$'nin her has elemanter genişlemesi $p_\infty$'u gerçekler. Gerçekten de yeni bir $b$ elemanı hiçbir $x = S^k(0)$ ya da $S^k(x) = 0$ formülünün çözümü değildir, çünkü bu formüllerin her birinin $\mathbb{Z}$ içinde, dolayısıyla genişlemede de tam olarak bir çözümü vardır. Dolayısıyla $b$'nin $\{0\}$ üzerindeki tipi $p_\infty$'dur. Kısım 8.3'te sayılabilir bir dilde, yalıtılmış olmayan bir tipi atlayan bir modelin her zaman bulunduğunu gösteririz.

::: check chk:omty-isolated

1. $(\mathbb{Q}, <)$ içinde $A = \{0\}$ üzerindeki hangi tipler yalıtılmıştır?
2. $T$ tam ve $\Sigma$, $T$'nin her modelinin gerçeklediği bir kısmi tipi olsun. $\Sigma$'nın yalıtılmış olduğu sonucu çıkar mı? Kısım 8.3'ün cevabınıza ne eklediğini söyleyin.
3. $\{x \neq \bar{n} : n \in \mathbb{N}\}$'nin doğru aritmetik üzerinde yalıtılmış olmadığını gösterin.
:::
