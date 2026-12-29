---
title: "Aynı anda iki büyüklük"
source: content/F8-model-theory/11-morley-theorem/05-mcat-vaughtian.md
source_hash: "43971825"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki sonsuz sınıfı olan $\aleph_1$ büyüklüğünde bir modelde sınıflardan biri sayılabilir olabilir. O zaman bir sonsuz tanımlanabilir küme modelden küçüktür. Bu özelliği taşıyan bir teori $\aleph_1$ büyüklüğünde kategorik olamaz, çünkü bütün sonsuz tanımlanabilir kümelerin büyük olduğu bir modeli de vardır. Bu kısım ve sıradaki kısım bu gözlemi her sayılamaz büyüklük için bir ispata dönüştürür. İlk adım “daha küçük” sözünün yerine büyüklük içermeyen bir koşul koyar.

::: definition def:mcat-vaughtian-pair (Vaught çifti)
$T$ tam bir teori olsun. $T$'nin bir **Vaught çifti** (Vaughtian pair), $T$'nin $M \neq N$ olan ve $n \geq 1$ değişkenli en az bir $\varphi(x)$ $\mathcal{L}(M)$-formülü için $\varphi(\mathfrak{M})$ kümesi sonsuz ve $\varphi(\mathfrak{N}) = \varphi(\mathfrak{M})$ olan $\mathfrak{M} \preccurlyeq \mathfrak{N}$ modellerinden oluşur.
:::

Demek ki model $\mathfrak{M}$'den $\mathfrak{N}$'ye büyür ve $\varphi$'nin tanımladığı sonsuz küme hiçbir yeni eleman almaz. Sonlu bir tanımlanabilir küme hiçbir zaman büyümez, çünkü eleman sayısı, adlarla birlikte $\mathfrak{M}$'nin teorisinin bir parçasıdır. $\varphi(\mathfrak{M})$'nin sonsuz olmasının gerekmesinin nedeni budur.

::: example ex:mcat-pair-classes (İki sınıf için bir çift)
$\mathfrak{M}$, $C_0$ ve $C_1$ olmak üzere iki sonsuz sınıfı olan sayılabilir model, $\mathfrak{N}$ de $\mathfrak{M}$'ye $C_1$ sınıfında yeni bir $c$ noktası eklenerek elde edilen yapı olsun. $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olduğunu Tarski ile Vaught'un testiyle gösteririz. $b$ $M$ içinde olmak üzere $\mathfrak{N} \models \psi(c, b)$ ise $b$'nin bir bileşeni olmayan bir $c' \in C_1$ alın. $c$ ile $c'$'nün transpozisyonu, $\mathfrak{N}$'nin $b$'yi sabit bırakan bir otomorfizmasıdır, dolayısıyla $\mathfrak{N} \models \psi(c', b)$ olur. Şimdi $a \in C_0$ olsun. $x \mathrel{E} a$ formülü iki modelde de $C_0$'ı tanımlar. Demek ki $\mathfrak{M} \preccurlyeq \mathfrak{N}$, @fig:mcat-vaughtian içindeki gibi, bir Vaught çiftidir.
:::

::: figure fig:mcat-vaughtian {fig=f8-mcat-vaughtian width=0.95}
Solda örnekteki çift: $C_1$ sınıfı yeni $c$ noktasını alır, $C_0$ sınıfı aynı kalır. Sağda genel olarak bir çift: $\mathfrak{N}$, $\mathfrak{M}$'den büyüktür, ama $\varphi$'nin tanımladığı sonsuz küme $\mathfrak{M}$'nin içindedir. Sınıflar sonsuzdur ve resim her birinin beş noktasını gösterir.
:::

$\operatorname{ACF}_0$ için böyle bir çift yoktur. $K^n$'nin sonsuz bir tanımlanabilir alt kümesinin en az bir koordinata izdüşümü sonsuzdur. Bu izdüşüm $K$ içinde sonlu tümleyenlidir, dolayısıyla cismin her yeni elemanını alır ve küme yeni bir sıralı alır.

::: theorem thm:mcat-two-cardinal (Sayılabilir sonsuz bir tanımlanabilir kümesi olan büyük bir model)
$T$, sayılabilir bir dilde sonsuz modelleri olan ve bir Vaught çifti bulunan tam bir teori olsun. O zaman $T$'nin $\aleph_1$ büyüklüğünde bir $\mathfrak{K}$ modeli ve $\varphi(\mathfrak{K})$ sayılabilir sonsuz olacak biçimde bir $\varphi$ $\mathcal{L}(K)$-formülü vardır.
:::

Bir hazırlıktan sonra ispatın dört adımı vardır. Çifti sayılabilir yaparız. İki modeli de aynı tiplerle homojen yaparız; böylece izomorf olurlar. O zaman çiftin bir kopyasını $\omega_1$ kez kendi üstüne koyabiliriz.

::: proof
$\mathfrak{M} \preccurlyeq \mathfrak{N}$, $\varphi(x, a)$ formülüyle ve $M$ içindeki sonlu $a$ sıralısıyla bir Vaught çifti olsun.

**Adım 0: parametreler için adlar.** Dile $a$'nın bileşenleri için sabitler ekleyin ve $T$'nin yerine $\operatorname{Th}(\mathfrak{M}_a)$'yı koyun. Bu teori tamdır, dil hâlâ sayılabilirdir ve $\mathfrak{M}_a \preccurlyeq \mathfrak{N}_a$ onun bir Vaught çiftidir. Demek ki $\varphi(x)$'in bir $\mathcal{L}$-formülü olduğunu varsayabiliriz. Sonunda adları unuturuz ve $a$, $\mathfrak{K}$ içinde bir parametre sıralısı olur.

**Adım 1: sayılabilir bir çift.** $\mathcal{L}_P$, yeni bir tekli $P$ yüklemiyle birlikte $\mathcal{L}$ olsun. $(\mathfrak{N}, M)$, $\mathfrak{N}$'yi $P = M$ ile zenginleştiren $\mathcal{L}_P$-yapısı olsun. Bir $\psi$ $\mathcal{L}$-formülü için $\psi^P$, bütün niceleyicilerin $P$ üzerinde dolaştığı formül olsun. $M$ içindeki $b$ için, ancak ve ancak $\mathfrak{M} \models \psi(b)$ ise $(\mathfrak{N}, M) \models \psi^P(b)$ olur. Demek ki şu olguları, $(\mathfrak{N}, M)$ içinde doğru olan $\mathcal{L}_P$-cümleleri ifade eder:

- $P$ sabitleri içerir ve $\mathcal{L}$'nin fonksiyonları altında kapalıdır;
- her $\psi(y)$ $\mathcal{L}$-formülü için $\forall y \in P \; (\psi^P(y) \leftrightarrow \psi(y))$, dolayısıyla $P$ bir elemanter alt yapıdır;
- en az bir eleman $P$ içinde değildir;
- $\varphi$'nin her çözümünün bütün bileşenleri $P$ içindedir ve her $k \in \mathbb{N}$ için $\varphi$'nin en az $k$ çözümü vardır.

$\Sigma$, $T$ ile birlikte bu cümlelerin kümesi olsun. $\Sigma$'nın bir modeli, $\varphi$ formülüyle $T$'nin bir Vaught çiftidir. @thm:mstr-downward gereğince $(\mathfrak{N}, M)$'nin sayılabilir bir $(\mathfrak{N}_0, M_0)$ elemanter alt yapısı vardır ve bu, $\Sigma$'nın bir modelidir.

**Adım 2: aynı tipleri olan homojen modeller.** Sayılabilir $\mathcal{L}_P$-yapılarından şu zinciri kurarız:
$$ (\mathfrak{N}_0, M_0) \preccurlyeq (\mathfrak{N}_1, M_1) \preccurlyeq (\mathfrak{N}_2, M_2) \preccurlyeq \cdots . $$
$(\mathfrak{N}_i, M_i)$ verilmiş olsun. Sayılabilir sayıda formül kümesi yazar ve her birinin $(\mathfrak{N}_i, M_i)$ içinde bir kısmi tip olduğunu gösteririz.

1. $N_i$ içindeki her $b$ sıralısı için, $\mathfrak{N}_i \models \psi(b)$ olan $\psi^P(x)$ formüllerinin, $x$'in her $x_j$ bileşeni için $P(x_j)$ ile birlikte kümesi. *Bunlardan alınan herhangi sonlu sayıda formülün ortak bir çözümü vardır:* $\psi$, sonlu sayıda $\psi_k$ formülünün tümel evetlemesi olsun. O zaman $\mathfrak{N}_i \models \exists x \, \psi$, dolayısıyla $\mathfrak{M}_i \models \exists x \, \psi$ olur. $M_i$ içindeki bir çözüm $\psi_k^P$ formüllerini sağlar.
2. $M_i$ içinde, $\mathfrak{M}_i$ içindeki tipleri aynı olan bütün $b, c$ sonlu sıralıları ve her $d \in M_i$ için, $\mathfrak{M}_i \models \psi(d, b)$ olan $\psi^P(x, c)$ formüllerinin $P(x)$ ile birlikte kümesi. *Bunlardan alınan herhangi sonlu sayıda formülün ortak bir çözümü vardır:* bunların tümel evetlemesi için $\mathfrak{M}_i \models \exists x \, \psi(x, b)$ olur ve $b$ ile $c$'nin tipleri aynıdır. Demek ki $\mathfrak{M}_i \models \exists x \, \psi(x, c)$ olur.
3. $N_i$ içinde, $\mathfrak{N}_i$ içindeki tipleri aynı olan bütün $b, c$ sonlu sıralıları ve her $d \in N_i$ için, $\mathfrak{N}_i \models \psi(d, b)$ olan $\psi(x, c)$ formüllerinin kümesi. Aynı nedenle bunlardan alınan herhangi sonlu sayıda formülün ortak bir çözümü vardır.

Sayılabilir sayıda sonlu sıralı vardır, dolayısıyla bunlar sayılabilir sayıda kısmi tiptir. @prop:mtyp-realize önermesinin 2. maddesi gereğince sayılabilir bir $(\mathfrak{N}_{i+1}, M_{i+1})$ elemanter genişlemesi bunların hepsini gerçekler.

$(\mathfrak{N}', M')$ zincirin birleşimi olsun. Her üyenin bir elemanter genişlemesidir (@thm:mstr-elementary-chain), dolayısıyla $\Sigma$'nın sayılabilir bir modelidir. Ayrıca her $i$ için $\mathfrak{M}_i \preccurlyeq \mathfrak{M}'$ ve $\mathfrak{N}_i \preccurlyeq \mathfrak{N}'$ olur.

*$\mathfrak{M}'$ homojendir.* $b, c$, $M'$ içinde tipleri aynı olan sonlu sıralılar ve $d \in M'$ olsun. Bütün bu elemanlar bir $M_i$ içindedir. 2. madde gereğince bir $e \in M_{i+1}$ için $\operatorname{tp}(e, c) = \operatorname{tp}(d, b)$ olur. Aynı yolla, 3. madde gereğince $\mathfrak{N}'$ homojendir.

*Aynı tipler.* $M'$ içindeki bir sıralının $\mathfrak{M}'$ ve $\mathfrak{N}'$ içindeki tipleri aynıdır. $N'$ içindeki bir $b$ sıralısı bir $N_i$ içindedir ve 1. madde gereğince $M_{i+1}$ içindeki bir sıralının tipi onunkiyle aynıdır. Demek ki iki modelde aynı tipler gerçeklenir ve @prop:mtyp-homogeneous-unique gereğince $\mathfrak{M}' \cong \mathfrak{N}'$ olur.

**Adım 3: $\omega_1$ uzunluğunda bir zincir.** Adım 2'nin $\mathfrak{M}' \preccurlyeq \mathfrak{N}'$ çifti için $\mathfrak{M} \preccurlyeq \mathfrak{N}$ yazarız. $\mathfrak{M}_0 = \mathfrak{M}$ olan ve $\mathfrak{M}_\alpha \cong \mathfrak{M}$, $\varphi(\mathfrak{M}_\alpha) = \varphi(\mathfrak{M})$ ve $M_\alpha \neq M_{\alpha + 1}$ koşullarını sağlayan, $\mathcal{L}$-yapılarından oluşan bir $(\mathfrak{M}_\alpha)_{\alpha < \omega_1}$ elemanter zinciri kurarız.

*Ardıl.* $g \colon \mathfrak{M} \to \mathfrak{M}_\alpha$ bir izomorfizma olsun. $M_\alpha$'ya, $N \setminus M$'nin elemanlarının yerine yeni elemanlar ekleyin. Bu, bir $\mathfrak{M}_{\alpha + 1} \succcurlyeq \mathfrak{M}_\alpha$ yapısı ve $g$'yi genişleten bir $h \colon \mathfrak{N} \to \mathfrak{M}_{\alpha + 1}$ izomorfizması verir. O zaman $\mathfrak{M}_{\alpha + 1} \cong \mathfrak{N} \cong \mathfrak{M}$ olur. Ayrıca $\varphi(\mathfrak{M}_{\alpha + 1}) = h(\varphi(\mathfrak{N})) = h(\varphi(\mathfrak{M})) = \varphi(\mathfrak{M}_\alpha)$ olur.

*Limit.* $\lambda < \omega_1$ bir limit ordinal, $\mathfrak{M}_\lambda$ da $\alpha < \lambda$ olan $\mathfrak{M}_\alpha$'ların birleşimi olsun. Sayılabilirdir ve her $\mathfrak{M}_\alpha$'nın bir elemanter genişlemesidir. $M_\lambda$ içindeki her sonlu sıralı bir $M_\alpha$ içindedir ve $\mathfrak{M}_\alpha \cong \mathfrak{M}$ homojendir. Demek ki $\mathfrak{M}_\lambda$ homojendir ve $\mathfrak{M}$ ile aynı tipleri gerçekler. @prop:mtyp-homogeneous-unique gereğince $\mathfrak{M}_\lambda \cong \mathfrak{M}$ olur. $\varphi(\mathfrak{M}_\lambda)$'nın bir elemanı bir $\varphi(\mathfrak{M}_\alpha) = \varphi(\mathfrak{M})$ içindedir.

**Adım 4: birleşim.** $\mathfrak{K}$ bütün zincirin birleşimi olsun. $T$'nin bir modelidir. Her adım bir eleman ekler ve her $M_\alpha$ sayılabilirdir, dolayısıyla $\lvert K \rvert = \aleph_1$ olur. $\varphi(\mathfrak{K}) = \varphi(\mathfrak{M})$ de sayılabilir ve sonsuzdur.
:::

@fig:mcat-two-cardinal, Adım 3'ün zincirini gösterir.

::: figure fig:mcat-two-cardinal {fig=f8-mcat-two-cardinal width=0.95}
$\omega_1$ uzunluğundaki zincir. Her adım, son modelin üstüne çiftin bir kopyasını koyar ve zincirin her modeli birincisine izomorftur. Bir limit ordinalde birleşim yine ona izomorftur. $\varphi$'nin kümesi hepsinde aynıdır. Resim $\omega$ ile $\omega_1$ arasındaki ordinallerin çoğunu göstermez.
:::

İspat $T$'nin ω-kararlı olduğunu kullanmaz. Adım 2'nin nedeni limit adımlarıdır: tipleri sabit olan sayılabilir homojen modellerin bir birleşimi yine aynı modeldir. Bu, zincirin $\omega$'dan sonra sürmesini sağlar. $\omega_1$ adımdan sonra modeller artık sayılabilir değildir ve akıl yürütme sona erer. Daha büyük büyüklükler için farklı bir düşünceye ihtiyacımız var.

::: check chk:mcat-vaughtian

1. $\mathfrak{M}$, $\varphi(\mathfrak{M})$ sonlu olan bir model olsun. Her $\mathfrak{N} \succcurlyeq \mathfrak{M}$ için neden $\varphi(\mathfrak{N}) = \varphi(\mathfrak{M})$ olur?
2. Hepsi sonsuz olan sonsuz sayıda sınıflı bir denklik bağıntısının teorisi için bir Vaught çifti verin.
3. Adım 2'nin hangi maddesi $\mathfrak{M}'$ ile $\mathfrak{N}'$'nün aynı tipleri gerçeklemesini sağlar?
4. Adım 3'ün zinciri neden $\aleph_2$ büyüklüğünde bir modele kadar sürmez?
:::
